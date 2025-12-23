# Intégration Terraform et Ansible

## Introduction

L'intégration de Terraform et Ansible combine le meilleur des deux outils : Terraform pour le provisioning déclaratif d'infrastructure (instances, réseaux, volumes) et Ansible pour la configuration des systèmes (packages, services, applications). Cette séparation des responsabilités suit le principe "right tool for the job" et facilite la maintenance.

Plusieurs patterns d'intégration existent : Terraform génère l'inventaire Ansible dynamiquement, déclenche Ansible via provisioner, ou les deux outils s'exécutent séquentiellement dans une pipeline CI/CD. Le choix dépend de la complexité du projet et des besoins de réexécution indépendante.

Cette documentation présente les différents patterns d'intégration, leurs avantages et inconvénients, avec des exemples concrets pour OpenStack.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir complété [[openstack-learning/05-provisioning/05-03-modules-openstack-ansible|05-03 : Modules OpenStack Ansible]] - Maîtriser les modules Ansible
- Maîtriser Terraform (voir [[openstack-learning/04-terraform/04-01-introduction-terraform|Phase 4 : Terraform]])
- Comprendre le concept de séparation provisioning/configuration
- Connaître les provisioners Terraform et les inventaires Ansible

## Points à Apprendre

### [[Patterns d'intégration]]
### [[Inventaire dynamique Terraform]]
### [[Provisioner Ansible]]
### [[Pipeline séquentielle]]
### [[State partagé]]

## Pattern 1: Inventaire Généré par Terraform

```hcl
# terraform/outputs.tf

output "ansible_inventory" {
  value = templatefile("${path.module}/templates/inventory.tpl", {
    webservers = [
      for server in openstack_compute_instance_v2.web : {
        name       = server.name
        ip         = server.access_ip_v4
        floating   = openstack_networking_floatingip_v2.web[server.name].address
        private_ip = server.network[0].fixed_ip_v4
      }
    ]
    databases = [
      for server in openstack_compute_instance_v2.db : {
        name       = server.name
        ip         = server.access_ip_v4
        private_ip = server.network[0].fixed_ip_v4
      }
    ]
    ssh_user    = var.ssh_user
    ssh_key     = var.ssh_private_key_path
    environment = var.environment
  })
}

resource "local_file" "ansible_inventory" {
  content  = templatefile("${path.module}/templates/inventory.tpl", {
    # ... même contenu ...
  })
  filename = "${path.module}/../ansible/inventory/openstack.yml"
}
```

### Template d'Inventaire

```yaml
# terraform/templates/inventory.tpl
---
all:
  vars:
    ansible_user: ${ssh_user}
    ansible_ssh_private_key_file: ${ssh_key}
    ansible_python_interpreter: /usr/bin/python3
    environment: ${environment}

  children:
    webservers:
      hosts:
%{ for server in webservers ~}
        ${server.name}:
          ansible_host: ${server.floating}
          private_ip: ${server.private_ip}
%{ endfor ~}

    databases:
      hosts:
%{ for server in databases ~}
        ${server.name}:
          ansible_host: ${server.ip}
          private_ip: ${server.private_ip}
%{ endfor ~}

    production:
      children:
        webservers:
        databases:
```

### Workflow

```bash
#!/bin/bash
# deploy.sh

set -e

# 1. Terraform
cd terraform
terraform init
terraform apply -auto-approve

# 2. Attendre que les instances soient prêtes
echo "Waiting for instances to be ready..."
sleep 30

# 3. Ansible
cd ../ansible
ansible-playbook -i inventory/openstack.yml playbooks/site.yml
```

## Pattern 2: Provisioner Ansible dans Terraform

```hcl
# terraform/main.tf

resource "openstack_compute_instance_v2" "web" {
  count = var.web_count

  name            = "web-${count.index + 1}"
  image_id        = data.openstack_images_image_v2.ubuntu.id
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = openstack_compute_keypair_v2.deploy.name
  security_groups = ["default", "web-sg"]

  network {
    uuid = openstack_networking_network_v2.private.id
  }
}

resource "openstack_networking_floatingip_v2" "web" {
  count = var.web_count
  pool  = var.floating_ip_pool
}

resource "openstack_compute_floatingip_associate_v2" "web" {
  count       = var.web_count
  floating_ip = openstack_networking_floatingip_v2.web[count.index].address
  instance_id = openstack_compute_instance_v2.web[count.index].id
}

# Attendre que l'instance soit accessible
resource "null_resource" "wait_for_instance" {
  count = var.web_count

  depends_on = [openstack_compute_floatingip_associate_v2.web]

  provisioner "remote-exec" {
    inline = ["cloud-init status --wait"]

    connection {
      type        = "ssh"
      user        = var.ssh_user
      host        = openstack_networking_floatingip_v2.web[count.index].address
      private_key = file(var.ssh_private_key_path)
      timeout     = "5m"
    }
  }
}

# Exécuter Ansible
resource "null_resource" "ansible_provision" {
  depends_on = [null_resource.wait_for_instance]

  triggers = {
    instance_ids = join(",", openstack_compute_instance_v2.web[*].id)
    playbook_hash = filemd5("${path.module}/../ansible/playbooks/webserver.yml")
  }

  provisioner "local-exec" {
    command = <<-EOT
      ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook \
        -i '${join(",", openstack_networking_floatingip_v2.web[*].address)},' \
        -u ${var.ssh_user} \
        --private-key ${var.ssh_private_key_path} \
        ${path.module}/../ansible/playbooks/webserver.yml
    EOT
  }
}
```

## Pattern 3: Inventaire Dynamique OpenStack

```yaml
# ansible/inventory/openstack.yml
---
plugin: openstack.cloud.openstack
clouds:
  - mycloud

compose:
  ansible_host: public_v4 | default(private_v4)
  ansible_user: "'ubuntu'"

keyed_groups:
  - key: metadata.role
    prefix: role
  - key: metadata.environment
    prefix: env
  - key: metadata.terraform_workspace
    prefix: workspace

groups:
  managed_by_terraform: metadata.managed_by == 'terraform'
```

```hcl
# terraform/main.tf

resource "openstack_compute_instance_v2" "web" {
  # ...

  metadata = {
    role                 = "webserver"
    environment          = var.environment
    terraform_workspace  = terraform.workspace
    managed_by           = "terraform"
  }
}
```

```yaml
# ansible/playbooks/site.yml
---
- name: Configure all Terraform-managed instances
  hosts: managed_by_terraform
  become: true
  roles:
    - common

- name: Configure web servers
  hosts: role_webserver
  become: true
  roles:
    - nginx

- name: Configure databases
  hosts: role_database
  become: true
  roles:
    - postgresql
```

## Pattern 4: Pipeline CI/CD Séquentielle

```yaml
# .gitlab-ci.yml

stages:
  - validate
  - infrastructure
  - configuration
  - test

variables:
  TF_ROOT: ${CI_PROJECT_DIR}/terraform
  ANSIBLE_ROOT: ${CI_PROJECT_DIR}/ansible

# Terraform stages
terraform:validate:
  stage: validate
  image: hashicorp/terraform:1.6
  script:
    - cd ${TF_ROOT}
    - terraform init
    - terraform validate
    - terraform fmt -check

terraform:plan:
  stage: validate
  image: hashicorp/terraform:1.6
  script:
    - cd ${TF_ROOT}
    - terraform init
    - terraform plan -out=tfplan
  artifacts:
    paths:
      - ${TF_ROOT}/tfplan
      - ${TF_ROOT}/.terraform

terraform:apply:
  stage: infrastructure
  image: hashicorp/terraform:1.6
  script:
    - cd ${TF_ROOT}
    - terraform apply -auto-approve tfplan
    # Générer l'inventaire
    - terraform output -raw ansible_inventory > ${ANSIBLE_ROOT}/inventory/terraform.yml
  artifacts:
    paths:
      - ${ANSIBLE_ROOT}/inventory/terraform.yml
  dependencies:
    - terraform:plan
  environment:
    name: ${CI_COMMIT_REF_NAME}
  when: manual

# Ansible stages
ansible:lint:
  stage: validate
  image: cytopia/ansible-lint
  script:
    - cd ${ANSIBLE_ROOT}
    - ansible-lint playbooks/

ansible:configure:
  stage: configuration
  image: cytopia/ansible:latest
  script:
    - cd ${ANSIBLE_ROOT}
    # Attendre que les instances soient prêtes
    - sleep 60
    # Exécuter Ansible
    - ansible-playbook -i inventory/terraform.yml playbooks/site.yml
  dependencies:
    - terraform:apply
  environment:
    name: ${CI_COMMIT_REF_NAME}

# Tests
test:infrastructure:
  stage: test
  image: python:3.11
  script:
    - pip install ansible testinfra
    - cd ${ANSIBLE_ROOT}
    - py.test --ansible-inventory=inventory/terraform.yml tests/
  dependencies:
    - ansible:configure
```

## Terraform avec Ansible Collection

```hcl
# Utiliser Ansible directement depuis Terraform via provisioner

resource "null_resource" "configure_servers" {
  depends_on = [openstack_compute_instance_v2.web]

  # Déclencher quand les instances ou les playbooks changent
  triggers = {
    instance_ids  = join(",", openstack_compute_instance_v2.web[*].id)
    playbook_hash = filesha256("${path.module}/../ansible/playbooks/site.yml")
    roles_hash    = sha256(join("", [
      for f in fileset("${path.module}/../ansible/roles", "**") :
      filesha256("${path.module}/../ansible/roles/${f}")
    ]))
  }

  # Créer un inventaire temporaire
  provisioner "local-exec" {
    command = <<-EOT
      cat > /tmp/inventory_${self.id}.yml << 'EOF'
      all:
        hosts:
      %{ for idx, ip in openstack_networking_floatingip_v2.web[*].address ~}
          web-${idx + 1}:
            ansible_host: ${ip}
      %{ endfor ~}
        vars:
          ansible_user: ubuntu
          ansible_ssh_private_key_file: ${var.ssh_private_key_path}
      EOF
    EOT
  }

  # Exécuter Ansible
  provisioner "local-exec" {
    command = <<-EOT
      ANSIBLE_HOST_KEY_CHECKING=False \
      ansible-playbook \
        -i /tmp/inventory_${self.id}.yml \
        ${path.module}/../ansible/playbooks/site.yml \
        --extra-vars "environment=${var.environment}"
    EOT
  }

  # Nettoyer
  provisioner "local-exec" {
    command = "rm -f /tmp/inventory_${self.id}.yml"
    when    = destroy
  }
}
```

## Diagramme des Patterns

```mermaid
graph TD
    subgraph "Pattern 1: Inventaire Généré"
        TF1[Terraform Apply] --> INV1[Génère Inventory File]
        INV1 --> ANS1[Ansible Playbook]
    end

    subgraph "Pattern 2: Provisioner"
        TF2[Terraform Apply] --> PROV[null_resource provisioner]
        PROV --> ANS2[ansible-playbook inline]
    end

    subgraph "Pattern 3: Inventaire Dynamique"
        TF3[Terraform Apply] --> META[Instance Metadata]
        META --> PLUGIN[OpenStack Inventory Plugin]
        PLUGIN --> ANS3[Ansible Playbook]
    end

    subgraph "Pattern 4: CI/CD Pipeline"
        TF4[Terraform Stage] --> ART[Artifact: Inventory]
        ART --> ANS4[Ansible Stage]
    end
```

## Structure de Projet Intégrée

```
project/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── provider.tf
│   └── templates/
│       └── inventory.tpl
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── openstack.yml       # Inventaire dynamique
│   │   └── terraform.yml       # Généré par Terraform
│   ├── group_vars/
│   │   ├── all.yml
│   │   ├── webservers.yml
│   │   └── databases.yml
│   ├── roles/
│   │   ├── common/
│   │   ├── nginx/
│   │   └── postgresql/
│   └── playbooks/
│       ├── site.yml
│       └── deploy.yml
├── scripts/
│   ├── deploy.sh
│   └── destroy.sh
├── .gitlab-ci.yml
└── Makefile
```

## Makefile Unifié

```makefile
# Makefile

.PHONY: init plan apply configure deploy destroy

# Variables
TERRAFORM_DIR := terraform
ANSIBLE_DIR := ansible
ENVIRONMENT ?= dev

# Terraform
init:
	cd $(TERRAFORM_DIR) && terraform init

plan:
	cd $(TERRAFORM_DIR) && terraform plan -var-file=environments/$(ENVIRONMENT).tfvars

apply:
	cd $(TERRAFORM_DIR) && terraform apply -auto-approve -var-file=environments/$(ENVIRONMENT).tfvars
	cd $(TERRAFORM_DIR) && terraform output -raw ansible_inventory > ../$(ANSIBLE_DIR)/inventory/terraform.yml

# Ansible
configure:
	cd $(ANSIBLE_DIR) && ansible-playbook -i inventory/terraform.yml playbooks/site.yml

# Combined
deploy: apply
	@echo "Waiting for instances to be ready..."
	@sleep 60
	$(MAKE) configure

destroy:
	cd $(TERRAFORM_DIR) && terraform destroy -auto-approve -var-file=environments/$(ENVIRONMENT).tfvars

# Testing
test:
	cd $(ANSIBLE_DIR) && ansible-playbook -i inventory/terraform.yml playbooks/site.yml --check --diff

lint:
	cd $(TERRAFORM_DIR) && terraform fmt -check
	cd $(ANSIBLE_DIR) && ansible-lint playbooks/
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Host unreachable" | Instance pas encore prête | Ajouter wait_for ou sleep |
| "Inventory empty" | Inventaire pas généré | Vérifier terraform output |
| "SSH key denied" | Mauvaise clé | Vérifier key_pair dans instance |
| "Provisioner failed" | Erreur Ansible | Lancer Ansible manuellement pour debug |
| "State mismatch" | Ansible modifie infra | Garder Ansible pour config seulement |

## Ressources

- [Terraform Provisioners](https://developer.hashicorp.com/terraform/language/resources/provisioners)
- [Ansible OpenStack Inventory](https://docs.ansible.com/ansible/latest/collections/openstack/cloud/openstack_inventory.html)
- [Infrastructure as Code Best Practices](https://www.terraform.io/docs/cloud/guides/recommended-practices)

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai implémenté un pattern d'intégration Terraform-Ansible (inventaire généré ou provisioner)
- [ ] Je comprends quand utiliser Terraform vs Ansible (infrastructure vs configuration)
- [ ] J'ai utilisé les métadonnées OpenStack pour le groupement automatique dans Ansible
- [ ] Je sais passer des outputs Terraform comme variables à Ansible
- [ ] J'ai créé un workflow complet de déploiement (infrastructure + configuration)

---

**Prochaine étape** : [[openstack-learning/05-provisioning/05-07-gitlab-ci-provisioning|GitLab CI/CD pour Provisioning]]
