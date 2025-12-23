# Packer pour Images OpenStack

## Introduction

Packer automatise la création d'images machine (golden images) pour OpenStack. Plutôt que de configurer chaque instance au démarrage avec cloud-init, Packer pré-installe et configure tout dans une image réutilisable. Cela accélère le déploiement, garantit la cohérence entre instances, et réduit la surface d'attaque en évitant les installations à la volée.

Le workflow typique : Packer lance une instance temporaire, exécute des provisioners (shell, Ansible, Chef, etc.), puis crée un snapshot de l'instance comme nouvelle image. Cette image est ensuite utilisée par Terraform ou la CLI pour déployer des instances identiques et immédiatement opérationnelles.

Cette documentation couvre la création d'images OpenStack avec Packer, l'intégration avec Ansible pour la configuration, et les bonnes pratiques pour un pipeline d'images automatisé.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir complété [[openstack-learning/05-provisioning/05-04-cloud-init-avance|05-04 : Cloud-Init Avancé]] - Comprendre l'initialisation des instances
- Maîtriser le service Glance (voir [[openstack-learning/01-concepts/01-06-glance-images|Glance]])
- Connaître HCL (langage de configuration HashiCorp)
- Savoir scripter en bash pour les provisioners

## Points à Apprendre

### [[Configuration Packer OpenStack]]
### [[Provisioners]]
### [[Variables et templates]]
### [[Pipeline CI/CD images]]
### [[Optimisation des images]]

## Installation

```bash
# macOS
brew tap hashicorp/tap
brew install hashicorp/tap/packer

# Linux
wget https://releases.hashicorp.com/packer/1.10.0/packer_1.10.0_linux_amd64.zip
unzip packer_1.10.0_linux_amd64.zip
sudo mv packer /usr/local/bin/

# Vérifier
packer version

# Installer le plugin OpenStack
packer plugins install github.com/hashicorp/openstack
```

## Configuration de Base

### Structure du Projet

```
packer-images/
├── templates/
│   ├── base-ubuntu.pkr.hcl
│   ├── web-server.pkr.hcl
│   └── kubernetes-node.pkr.hcl
├── scripts/
│   ├── base-setup.sh
│   ├── docker-install.sh
│   └── cleanup.sh
├── ansible/
│   ├── playbooks/
│   │   ├── base.yml
│   │   └── webserver.yml
│   └── roles/
│       └── ...
├── variables/
│   ├── common.pkrvars.hcl
│   ├── dev.pkrvars.hcl
│   └── prod.pkrvars.hcl
└── Makefile
```

### Template Image de Base

```hcl
# templates/base-ubuntu.pkr.hcl

packer {
  required_plugins {
    openstack = {
      version = ">= 1.1.0"
      source  = "github.com/hashicorp/openstack"
    }
    ansible = {
      version = ">= 1.1.0"
      source  = "github.com/hashicorp/ansible"
    }
  }
}

# Variables
variable "openstack_auth_url" {
  type = string
}

variable "openstack_username" {
  type    = string
  default = env("OS_USERNAME")
}

variable "openstack_password" {
  type      = string
  sensitive = true
  default   = env("OS_PASSWORD")
}

variable "openstack_project" {
  type    = string
  default = env("OS_PROJECT_NAME")
}

variable "openstack_domain" {
  type    = string
  default = "Default"
}

variable "openstack_region" {
  type    = string
  default = "RegionOne"
}

variable "source_image_name" {
  type    = string
  default = "ubuntu-22.04"
}

variable "flavor" {
  type    = string
  default = "m1.medium"
}

variable "network" {
  type    = string
  default = "private-net"
}

variable "floating_ip_pool" {
  type    = string
  default = "external-net"
}

variable "security_groups" {
  type    = list(string)
  default = ["default", "ssh"]
}

variable "image_name" {
  type    = string
  default = "ubuntu-base"
}

variable "image_version" {
  type    = string
  default = "1.0.0"
}

# Locals
locals {
  timestamp  = formatdate("YYYYMMDD-HHmmss", timestamp())
  image_name = "${var.image_name}-${var.image_version}-${local.timestamp}"
}

# Source
source "openstack" "base" {
  # Authentication
  identity_endpoint = var.openstack_auth_url
  username          = var.openstack_username
  password          = var.openstack_password
  tenant_name       = var.openstack_project
  domain_name       = var.openstack_domain
  region            = var.openstack_region

  # Source image
  source_image_name = var.source_image_name
  flavor            = var.flavor

  # Network
  networks          = [var.network]
  floating_ip_pool  = var.floating_ip_pool
  security_groups   = var.security_groups

  # SSH
  ssh_username         = "ubuntu"
  ssh_timeout          = "10m"
  ssh_keypair_name     = "packer-build"
  temporary_key_pair_name = "packer-${local.timestamp}"

  # Output image
  image_name = local.image_name
  image_metadata = {
    os_distro    = "ubuntu"
    os_version   = "22.04"
    build_date   = local.timestamp
    version      = var.image_version
    managed_by   = "packer"
  }
}

# Build
build {
  sources = ["source.openstack.base"]

  # Wait for cloud-init
  provisioner "shell" {
    inline = [
      "cloud-init status --wait",
      "sleep 10"
    ]
  }

  # Base configuration
  provisioner "shell" {
    scripts = [
      "${path.root}/../scripts/base-setup.sh"
    ]
    execute_command = "sudo -S sh -c '{{ .Vars }} {{ .Path }}'"
  }

  # Ansible configuration
  provisioner "ansible" {
    playbook_file = "${path.root}/../ansible/playbooks/base.yml"
    user          = "ubuntu"
    use_proxy     = false
    extra_arguments = [
      "--extra-vars", "ansible_become=true"
    ]
  }

  # Cleanup
  provisioner "shell" {
    script          = "${path.root}/../scripts/cleanup.sh"
    execute_command = "sudo -S sh -c '{{ .Vars }} {{ .Path }}'"
  }
}
```

## Scripts Provisioners

### Base Setup

```bash
#!/bin/bash
# scripts/base-setup.sh

set -ex

# Update system
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get upgrade -y

# Install common packages
apt-get install -y \
  curl \
  wget \
  vim \
  htop \
  tree \
  jq \
  unzip \
  ca-certificates \
  gnupg \
  lsb-release \
  apt-transport-https \
  software-properties-common

# Configure timezone
timedatectl set-timezone Europe/Paris

# Configure sysctl
cat > /etc/sysctl.d/99-custom.conf <<EOF
net.ipv4.ip_forward = 1
net.core.somaxconn = 65535
vm.swappiness = 10
EOF
sysctl -p /etc/sysctl.d/99-custom.conf

# Security hardening
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config

# Install Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Add ubuntu user to docker group
usermod -aG docker ubuntu

# Enable services
systemctl enable docker
```

### Cleanup

```bash
#!/bin/bash
# scripts/cleanup.sh

set -ex

# Clean apt
apt-get autoremove -y
apt-get clean
rm -rf /var/lib/apt/lists/*

# Clean cloud-init
cloud-init clean --logs --seed

# Clean temp files
rm -rf /tmp/*
rm -rf /var/tmp/*

# Clean logs
truncate -s 0 /var/log/*.log
truncate -s 0 /var/log/**/*.log 2>/dev/null || true
rm -rf /var/log/*.gz
rm -rf /var/log/**/*.gz 2>/dev/null || true

# Clean SSH keys (regenerated at first boot)
rm -f /etc/ssh/ssh_host_*

# Clean machine-id (regenerated at first boot)
truncate -s 0 /etc/machine-id

# Clean shell history
rm -f /root/.bash_history
rm -f /home/*/.bash_history

# Sync filesystem
sync
```

## Image Spécialisée

```hcl
# templates/web-server.pkr.hcl

source "openstack" "web" {
  # ... même configuration que base ...
  source_image_name = "ubuntu-base-1.0.0"  # Notre image de base
  image_name        = "web-server-${var.image_version}-${local.timestamp}"
}

build {
  sources = ["source.openstack.web"]

  # Configuration Nginx
  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx certbot python3-certbot-nginx",
      "sudo systemctl enable nginx"
    ]
  }

  # Configuration files
  provisioner "file" {
    source      = "${path.root}/../files/nginx/nginx.conf"
    destination = "/tmp/nginx.conf"
  }

  provisioner "shell" {
    inline = [
      "sudo mv /tmp/nginx.conf /etc/nginx/nginx.conf",
      "sudo nginx -t"
    ]
  }

  # Ansible pour configuration avancée
  provisioner "ansible" {
    playbook_file = "${path.root}/../ansible/playbooks/webserver.yml"
    user          = "ubuntu"
    extra_arguments = [
      "--extra-vars", "ansible_become=true",
      "--extra-vars", "nginx_worker_processes=auto"
    ]
  }

  provisioner "shell" {
    script = "${path.root}/../scripts/cleanup.sh"
    execute_command = "sudo -S sh -c '{{ .Vars }} {{ .Path }}'"
  }
}
```

## Variables et Environnements

```hcl
# variables/common.pkrvars.hcl
openstack_auth_url   = "https://keystone.example.com:5000/v3"
openstack_region     = "RegionOne"
openstack_domain     = "Default"
flavor               = "m1.medium"
network              = "build-network"
floating_ip_pool     = "external-net"
security_groups      = ["default", "packer-build"]
```

```hcl
# variables/prod.pkrvars.hcl
openstack_project = "production-images"
image_name        = "prod-ubuntu-base"
```

```bash
# Build
packer build \
  -var-file=variables/common.pkrvars.hcl \
  -var-file=variables/prod.pkrvars.hcl \
  -var "image_version=1.2.0" \
  templates/base-ubuntu.pkr.hcl
```

## Pipeline GitLab CI/CD

```yaml
# .gitlab-ci.yml

stages:
  - validate
  - build
  - test
  - promote

variables:
  PACKER_VERSION: "1.10.0"

.packer_template: &packer_template
  image: hashicorp/packer:${PACKER_VERSION}
  before_script:
    - packer plugins install github.com/hashicorp/openstack
    - packer plugins install github.com/hashicorp/ansible

validate:
  stage: validate
  <<: *packer_template
  script:
    - packer init templates/
    - packer validate -var-file=variables/common.pkrvars.hcl templates/
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

build:base:
  stage: build
  <<: *packer_template
  script:
    - |
      packer build \
        -var-file=variables/common.pkrvars.hcl \
        -var "openstack_username=${OS_USERNAME}" \
        -var "openstack_password=${OS_PASSWORD}" \
        -var "openstack_project=${OS_PROJECT_NAME}" \
        -var "image_version=${CI_COMMIT_SHORT_SHA}" \
        -machine-readable \
        templates/base-ubuntu.pkr.hcl | tee build.log
    - grep 'artifact,0,id' build.log | cut -d',' -f6 > image_id.txt
  artifacts:
    paths:
      - image_id.txt
      - build.log
    expire_in: 1 week
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
  environment:
    name: image-build

test:image:
  stage: test
  image: python:3.11
  script:
    - pip install python-openstackclient ansible
    - |
      # Lancer une instance de test
      IMAGE_ID=$(cat image_id.txt)
      openstack server create \
        --image ${IMAGE_ID} \
        --flavor m1.small \
        --network test-network \
        --key-name test-key \
        --wait \
        packer-test-${CI_PIPELINE_ID}
    - |
      # Tests basiques
      SERVER_IP=$(openstack server show packer-test-${CI_PIPELINE_ID} -f value -c addresses | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}')
      ansible all -i "${SERVER_IP}," -u ubuntu --private-key ${TEST_SSH_KEY} -m ping
    - |
      # Cleanup
      openstack server delete packer-test-${CI_PIPELINE_ID}
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

promote:
  stage: promote
  script:
    - |
      IMAGE_ID=$(cat image_id.txt)
      # Rendre l'image publique ou la copier vers un autre projet
      openstack image set \
        --property promoted=true \
        --property promoted_at=$(date -Iseconds) \
        ${IMAGE_ID}
  rules:
    - if: '$CI_COMMIT_TAG'
      when: manual
```

## Diagramme Workflow

```mermaid
graph TD
    subgraph "Packer Build"
        START[Start] --> LAUNCH[Launch Instance]
        LAUNCH --> WAIT[Wait Cloud-Init]
        WAIT --> SHELL1[Shell: Base Setup]
        SHELL1 --> ANSIBLE[Ansible Provisioner]
        ANSIBLE --> SHELL2[Shell: Cleanup]
        SHELL2 --> SNAPSHOT[Create Snapshot]
        SNAPSHOT --> TERMINATE[Terminate Instance]
        TERMINATE --> IMAGE[New Image]
    end

    subgraph "Pipeline CI/CD"
        COMMIT[Git Commit] --> VALIDATE[Packer Validate]
        VALIDATE --> BUILD[Packer Build]
        BUILD --> TEST[Test Image]
        TEST --> PROMOTE[Promote to Production]
    end

    subgraph "Deployment"
        IMAGE --> TERRAFORM[Terraform]
        IMAGE --> CLI[OpenStack CLI]
        TERRAFORM --> INSTANCES[Instances]
        CLI --> INSTANCES
    end
```

## Bonnes Pratiques

### Layers d'Images

```mermaid
graph BT
    BASE[Base Image<br>OS + Security + Common Tools]
    DOCKER[Docker Image<br>+ Docker + Registry Auth]
    WEB[Web Server Image<br>+ Nginx + Certs]
    K8S[K8s Node Image<br>+ Kubelet + CNI]
    APP[App Image<br>+ Application Code]

    BASE --> DOCKER
    DOCKER --> WEB
    DOCKER --> K8S
    WEB --> APP
```

### Makefile

```makefile
# Makefile

.PHONY: validate build-base build-web clean

PACKER_VARS := -var-file=variables/common.pkrvars.hcl

validate:
	packer init templates/
	packer validate $(PACKER_VARS) templates/

build-base:
	packer build $(PACKER_VARS) \
		-var "image_version=$(VERSION)" \
		templates/base-ubuntu.pkr.hcl

build-web: build-base
	packer build $(PACKER_VARS) \
		-var "image_version=$(VERSION)" \
		-var "source_image_name=ubuntu-base-$(VERSION)" \
		templates/web-server.pkr.hcl

clean:
	rm -rf packer_cache/
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "SSH timeout" | Instance pas accessible | Vérifier security groups et floating IP |
| "Image not found" | Source image inexistante | Vérifier le nom exact |
| "Quota exceeded" | Trop d'images | Nettoyer les anciennes images |
| "Build cancelled" | Timeout global | Augmenter `ssh_timeout` |
| "Provisioner failed" | Script en erreur | Ajouter `set -ex` pour debug |

## Ressources

- [Packer OpenStack Builder](https://developer.hashicorp.com/packer/plugins/builders/openstack)
- [Packer Provisioners](https://developer.hashicorp.com/packer/docs/provisioners)
- [Packer Best Practices](https://developer.hashicorp.com/packer/guides/packer-on-cicd)

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai installé Packer et le plugin OpenStack
- [ ] J'ai créé un template Packer qui build une image de base Ubuntu
- [ ] Je sais utiliser les provisioners shell et Ansible dans Packer
- [ ] J'ai compris l'importance du script de cleanup pour réduire la taille d'image
- [ ] J'ai testé le déploiement d'instances depuis mon image personnalisée

---

**Prochaine étape** : [[openstack-learning/05-provisioning/05-06-integration-terraform-ansible|Intégration Terraform et Ansible]]
