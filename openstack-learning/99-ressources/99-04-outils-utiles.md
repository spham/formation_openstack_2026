# Outils Utiles pour OpenStack

## Introduction

Au-delà des outils officiels OpenStack, de nombreux outils tiers facilitent l'administration, le déploiement, le monitoring et le troubleshooting. Cette page recense les outils les plus utiles classés par catégorie.

## Prérequis

Aucun - ressource consultable à tout moment

## Déploiement

### Kolla-Ansible
- **Description**: Déploiement containerisé OpenStack
- **Usage**: Production
- **URL**: https://docs.openstack.org/kolla-ansible/

### DevStack
- **Description**: Déploiement de développement
- **Usage**: Dev/Test
- **URL**: https://docs.openstack.org/devstack/
```bash
git clone https://opendev.org/openstack/devstack
cd devstack
./stack.sh
```

### MicroStack
- **Description**: OpenStack en snap
- **Usage**: POC/Edge
- **URL**: https://microstack.run/
```bash
sudo snap install microstack --beta
sudo microstack init --auto
```

### TripleO
- **Description**: OpenStack on OpenStack
- **Usage**: Production (Red Hat)
- **URL**: https://docs.openstack.org/tripleo-docs/

### OpenStack-Ansible
- **Description**: Déploiement Ansible natif
- **Usage**: Production
- **URL**: https://docs.openstack.org/openstack-ansible/

## CLI et SDK

### python-openstackclient
- **Description**: CLI unifié officiel
```bash
pip install python-openstackclient
openstack --help
```

### openstacksdk
- **Description**: SDK Python officiel
```python
import openstack
conn = openstack.connect(cloud='mycloud')
for server in conn.compute.servers():
    print(server.name)
```

### gophercloud
- **Description**: SDK Go
- **URL**: https://github.com/gophercloud/gophercloud

### shade (deprecated)
- **Description**: Remplacé par openstacksdk
- Migrer vers openstacksdk

## Infrastructure as Code

### Terraform Provider
```hcl
terraform {
  required_providers {
    openstack = {
      source = "terraform-provider-openstack/openstack"
    }
  }
}

resource "openstack_compute_instance_v2" "test" {
  name      = "test-instance"
  image_id  = "xxx"
  flavor_id = "yyy"
}
```

### Ansible Collection
```yaml
- name: Create server
  openstack.cloud.server:
    cloud: mycloud
    name: test-server
    image: ubuntu-22.04
    flavor: m1.small
```

### Pulumi
- **Description**: IaC en langages de programmation
- **URL**: https://www.pulumi.com/docs/clouds/openstack/

## Monitoring

### Prometheus + Grafana
- **Exporters**:
  - openstack-exporter
  - node_exporter
  - libvirt_exporter
  - ceph_exporter

### Monasca
- **Description**: Monitoring as a Service pour OpenStack
- **URL**: https://docs.openstack.org/monasca/

### Ceilometer
- **Description**: Telemetry service OpenStack
- **URL**: https://docs.openstack.org/ceilometer/

### Cloudkitty
- **Description**: Rating/Billing
- **URL**: https://docs.openstack.org/cloudkitty/

## Logging

### Fluentd/Fluent Bit
- Collecteur de logs léger
- Intégration native Kolla

### ELK Stack
- Elasticsearch, Logstash, Kibana
- Déployable via Kolla

### Loki
- Alternative légère à ELK
- Intégration Grafana native

## Backup

### Freezer
- **Description**: Backup as a Service OpenStack
- **URL**: https://docs.openstack.org/freezer/

### Trove
- **Description**: Database as a Service (avec backup intégré)
- **URL**: https://docs.openstack.org/trove/

### Scripts Personnalisés
```bash
# Backup MariaDB
mysqldump --all-databases | gzip > backup.sql.gz

# Backup volumes Cinder
openstack volume backup create --name backup-$(date +%Y%m%d) myvolume
```

## Debugging

### Rally
- **Description**: Benchmarking et tests de charge
- **URL**: https://docs.openstack.org/rally/
```bash
rally deployment create --fromenv --name my-deploy
rally task start samples/tasks/nova/boot.yaml
rally task report --out report.html
```

### Tempest
- **Description**: Tests d'intégration OpenStack
- **URL**: https://docs.openstack.org/tempest/
```bash
tempest run --regex test_servers
```

### OSProfiler
- **Description**: Tracing distribué pour OpenStack
- **URL**: https://docs.openstack.org/osprofiler/

### OVS Tools
```bash
# Debug Open vSwitch
ovs-vsctl show
ovs-ofctl dump-flows br-int
ovs-appctl ofproto/trace br-int in_port=1
```

## Sécurité

### Bandit
- **Description**: Analyse de sécurité Python
```bash
pip install bandit
bandit -r /path/to/openstack/project
```

### Anchor
- **Description**: PKI service pour OpenStack
- **URL**: https://docs.openstack.org/anchor/

### Barbican
- **Description**: Key Management Service
- **URL**: https://docs.openstack.org/barbican/

## Gestion des Images

### Packer
```hcl
source "openstack" "ubuntu" {
  image_name   = "custom-ubuntu"
  source_image = "ubuntu-22.04"
  flavor       = "m1.medium"
  ssh_username = "ubuntu"
}

build {
  sources = ["source.openstack.ubuntu"]
  provisioner "shell" {
    script = "setup.sh"
  }
}
```

### DIB (diskimage-builder)
- **Description**: Outil officiel de création d'images
- **URL**: https://docs.openstack.org/diskimage-builder/
```bash
pip install diskimage-builder
disk-image-create ubuntu vm -o custom-image
```

## Orchestration

### Heat
- Service officiel OpenStack
- Templates YAML (HOT)

### Terraform
- Multi-cloud
- State management

### Ansible
- Configuration management
- Playbooks déclaratifs

### Mistral
- **Description**: Workflow as a Service
- **URL**: https://docs.openstack.org/mistral/

## Utilitaires Divers

### clouds-yaml Generator
```python
#!/usr/bin/env python3
import yaml

cloud = {
    'clouds': {
        'mycloud': {
            'auth': {
                'auth_url': 'https://keystone:5000/v3',
                'username': 'admin',
                'password': 'secret',
                'project_name': 'admin',
                'user_domain_name': 'Default',
                'project_domain_name': 'Default',
            },
            'region_name': 'RegionOne',
        }
    }
}

print(yaml.dump(cloud))
```

### OpenRC Generator
```bash
#!/bin/bash
export OS_AUTH_URL=https://keystone:5000/v3
export OS_PROJECT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD=secret
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_REGION_NAME=RegionOne
export OS_IDENTITY_API_VERSION=3
```

### Quota Calculator
```python
#!/usr/bin/env python3
import openstack

conn = openstack.connect(cloud='mycloud')

for project in conn.identity.projects():
    quotas = conn.compute.get_quota_set(project.id)
    print(f"{project.name}: {quotas.instances} instances, {quotas.cores} cores, {quotas.ram}MB RAM")
```

## Résumé par Catégorie

| Catégorie | Outil Recommandé | Alternative |
|-----------|------------------|-------------|
| Déploiement | Kolla-Ansible | OpenStack-Ansible |
| IaC | Terraform | Ansible |
| Monitoring | Prometheus/Grafana | Monasca |
| Logging | ELK | Loki |
| Backup | Scripts + Cinder | Freezer |
| Testing | Rally + Tempest | - |
| Images | Packer | DIB |
| Orchestration | Heat | Terraform |

## Checkpoint

- [ ] J'ai identifié les outils pertinents pour mes besoins (déploiement, IaC, monitoring)
- [ ] J'ai installé python-openstackclient et openstacksdk dans mon environnement
- [ ] Je connais la différence entre DevStack, MicroStack et Kolla-Ansible
- [ ] J'ai exploré le Terraform Provider OpenStack et la collection Ansible openstack.cloud
- [ ] J'ai consulté les outils de monitoring (Prometheus/Grafana) et de debugging (Rally/Tempest)

---

**Voir aussi**: [[openstack-learning/99-ressources/99-01-liens-documentation|99-01-liens-documentation]] | [[openstack-learning/99-ressources/99-05-glossaire|99-05-glossaire]]
