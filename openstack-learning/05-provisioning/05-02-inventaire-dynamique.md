# Inventaire Dynamique OpenStack

## Introduction

L'inventaire dynamique Ansible interroge l'API OpenStack en temps réel pour découvrir les instances et leurs attributs. Contrairement à un inventaire statique qui nécessite une mise à jour manuelle, l'inventaire dynamique reflète toujours l'état actuel de l'infrastructure. C'est essentiel dans un environnement cloud où les instances sont créées et détruites fréquemment.

Le plugin d'inventaire OpenStack récupère non seulement la liste des instances, mais aussi leurs métadonnées, adresses IP, security groups, et autres attributs. Ces informations deviennent des variables Ansible (hostvars) utilisables dans les playbooks. Les métadonnées définies lors de la création d'instance permettent de grouper automatiquement les hosts.

Cette documentation explique la configuration de l'inventaire dynamique, le filtrage des instances, le groupement par métadonnées, et les patterns pour environnements complexes.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir complété [[openstack-learning/05-provisioning/05-01-ansible-avec-openstack|05-01 : Ansible avec OpenStack]] - Installation et configuration de base
- Comprendre le concept d'inventaire Ansible (statique vs dynamique)
- Avoir des instances OpenStack avec des métadonnées définies
- Connaître la syntaxe YAML et les filtres Jinja2

## Points à Apprendre

### [[Configuration du plugin]]
### [[Filtrage des instances]]
### [[Groupement automatique]]
### [[Composition d'inventaire]]
### [[Cache et performance]]

## Configuration de Base

```yaml
# inventory/openstack.yml
---
plugin: openstack.cloud.openstack

# Utiliser la configuration clouds.yaml
clouds:
  - mycloud

# Préférer les floating IPs pour la connexion
private: false

# Étendre les hostvars avec tous les attributs
expand_hostvars: true

# Utiliser le nom de l'instance comme hostname
hostnames:
  - name

# Composer les groupes
compose:
  ansible_host: public_v4 | default(private_v4, true)
  ansible_user: "'ubuntu'"

# Groupes basés sur les métadonnées
keyed_groups:
  # Groupe par rôle (metadata.role)
  - key: metadata.role
    prefix: role
    separator: "_"

  # Groupe par environnement
  - key: metadata.environment
    prefix: env
    separator: "_"

  # Groupe par flavor
  - key: flavor.name
    prefix: flavor
    separator: "_"

  # Groupe par image
  - key: image.name | default('unknown')
    prefix: image
    separator: "_"

  # Groupe par security group
  - key: security_groups | map(attribute='name') | list
    prefix: sg
    separator: "_"

# Groupes statiques
groups:
  # Toutes les instances OpenStack
  openstack: true

  # Instances avec floating IP
  public: public_v4 is defined and public_v4 != ""

  # Instances dans un réseau spécifique
  private_network: "'private-net' in addresses.keys()"
```

## Filtrage des Instances

```yaml
# inventory/openstack-filtered.yml
---
plugin: openstack.cloud.openstack

clouds:
  - mycloud

# Filtrer uniquement les instances actives
filters:
  vm_state: active
  # Ou par metadata
  # metadata:
  #   managed_by: ansible

# Filtrer par projet (si multiple projets)
# all_projects: true
# project_id: abc123...

# Exclure certaines instances
exclude_host_filters:
  - name.startswith('temp-')
  - name.endswith('-test')

# Limite le nombre d'instances (debugging)
# limit: 10

compose:
  ansible_host: public_v4 | default(private_v4, true)
  ansible_user: metadata.ssh_user | default('ubuntu', true)

keyed_groups:
  - key: metadata.role
    prefix: role
    separator: "_"
  - key: metadata.environment
    prefix: env
    separator: "_"
```

## Groupement Avancé

```yaml
# inventory/openstack-advanced.yml
---
plugin: openstack.cloud.openstack

clouds:
  - mycloud

expand_hostvars: true

compose:
  # Variables d'accès
  ansible_host: >-
    public_v4 if public_v4 else private_v4
  ansible_user: >-
    metadata.ssh_user | default('ubuntu')
  ansible_ssh_private_key_file: >-
    '~/.ssh/' + metadata.ssh_key | default('id_rsa')

  # Variables applicatives basées sur metadata
  app_role: metadata.role | default('worker')
  app_env: metadata.environment | default('dev')
  app_tier: metadata.tier | default('backend')

keyed_groups:
  # Role: webserver, database, cache, etc.
  - key: metadata.role
    prefix: role
    default_value: unassigned

  # Environment: dev, staging, production
  - key: metadata.environment
    prefix: env
    default_value: dev

  # Tier: frontend, backend, data
  - key: metadata.tier
    prefix: tier
    default_value: backend

  # Région/AZ
  - key: location.zone | default('nova')
    prefix: az

  # Groupes multiples depuis une liste
  - key: metadata.groups.split(',') if metadata.groups is defined else []
    prefix: ""
    separator: ""

groups:
  # Groupes conditionnels
  loadbalancers: metadata.role == 'loadbalancer'
  webservers: metadata.role == 'webserver'
  databases: metadata.role == 'database'
  caches: metadata.role == 'cache'

  # Par taille
  small_instances: flavor.vcpus <= 2
  large_instances: flavor.vcpus >= 8

  # Avec GPU
  gpu_instances: flavor.name is search('gpu')

  # Production uniquement
  production: metadata.environment == 'production'
```

## Multi-Cloud et Multi-Environnement

```yaml
# inventory/multi-cloud.yml
---
plugin: openstack.cloud.openstack

# Tous les clouds définis dans clouds.yaml
clouds:
  - production
  - staging
  - development

# Préfixer les groupes par le nom du cloud
keyed_groups:
  - key: cloud
    prefix: cloud

  - key: metadata.role
    prefix: role

compose:
  ansible_host: public_v4 | default(private_v4)
  cloud_env: cloud
```

### Structure clouds.yaml Multi-Environnement

```yaml
# ~/.config/openstack/clouds.yaml
clouds:
  production:
    auth:
      auth_url: https://prod-keystone.example.com:5000/v3
      application_credential_id: "prod-id"
      application_credential_secret: "prod-secret"
    region_name: RegionOne

  staging:
    auth:
      auth_url: https://staging-keystone.example.com:5000/v3
      application_credential_id: "staging-id"
      application_credential_secret: "staging-secret"
    region_name: RegionOne

  development:
    auth:
      auth_url: https://dev-keystone.example.com:5000/v3
      application_credential_id: "dev-id"
      application_credential_secret: "dev-secret"
    region_name: RegionOne
```

## Composition d'Inventaires

```yaml
# inventory/combined/01-openstack.yml
---
plugin: openstack.cloud.openstack
clouds:
  - mycloud

keyed_groups:
  - key: metadata.role
    prefix: role
```

```yaml
# inventory/combined/02-static.yml
---
all:
  children:
    bastion:
      hosts:
        bastion-01:
          ansible_host: 203.0.113.10
          ansible_user: admin

    monitoring:
      hosts:
        prometheus:
          ansible_host: 10.0.0.100
        grafana:
          ansible_host: 10.0.0.101

  vars:
    ansible_python_interpreter: /usr/bin/python3
```

```ini
# ansible.cfg
[defaults]
inventory = inventory/combined/
```

## Cache pour Performance

```yaml
# inventory/openstack-cached.yml
---
plugin: openstack.cloud.openstack

clouds:
  - mycloud

# Activer le cache
cache: true
cache_plugin: jsonfile
cache_connection: /tmp/ansible_openstack_inventory
cache_timeout: 300  # 5 minutes

# Forcer le rafraîchissement
# ansible-inventory -i inventory/openstack-cached.yml --refresh-cache --list

compose:
  ansible_host: public_v4 | default(private_v4)

keyed_groups:
  - key: metadata.role
    prefix: role
```

```ini
# ansible.cfg - Configuration globale du cache
[inventory]
cache = true
cache_plugin = jsonfile
cache_connection = /tmp/ansible_inventory_cache
cache_timeout = 300
```

## Utilisation dans les Playbooks

```yaml
# playbooks/site.yml
---
- name: Configure all servers
  hosts: openstack
  become: true
  roles:
    - common

- name: Configure web tier
  hosts: role_webserver
  become: true
  roles:
    - nginx
    - ssl

- name: Configure app tier
  hosts: role_application
  become: true
  roles:
    - java
    - spring-boot

- name: Configure database tier
  hosts: role_database
  become: true
  roles:
    - postgresql

- name: Production-specific tasks
  hosts: env_production
  become: true
  tasks:
    - name: Enable enhanced monitoring
      include_role:
        name: monitoring
        tasks_from: production
```

### Accès aux Hostvars OpenStack

```yaml
- name: Use OpenStack instance metadata
  hosts: all
  tasks:
    - name: Show instance details
      debug:
        msg: |
          Name: {{ inventory_hostname }}
          ID: {{ openstack.id }}
          Status: {{ openstack.status }}
          Created: {{ openstack.created }}

          Flavor: {{ openstack.flavor.name }}
          vCPUs: {{ openstack.flavor.vcpus }}
          RAM: {{ openstack.flavor.ram }}MB

          Image: {{ openstack.image.name | default('N/A') }}

          Private IP: {{ openstack.private_v4 }}
          Public IP: {{ openstack.public_v4 | default('N/A') }}

          Metadata:
          {% for key, value in openstack.metadata.items() %}
            {{ key }}: {{ value }}
          {% endfor %}

    - name: Set facts from metadata
      set_fact:
        app_role: "{{ openstack.metadata.role }}"
        app_environment: "{{ openstack.metadata.environment }}"
      when: openstack.metadata.role is defined
```

## Diagramme Inventaire Dynamique

```mermaid
graph LR
    subgraph "OpenStack"
        API[API Nova]
        INST1[Instance 1<br>role=web]
        INST2[Instance 2<br>role=web]
        INST3[Instance 3<br>role=db]
        INST4[Instance 4<br>role=cache]
    end

    subgraph "Ansible Inventory Plugin"
        PLUGIN[openstack.cloud.openstack]
        CACHE[(Cache JSON)]
    end

    subgraph "Groupes Générés"
        ALL[all]
        ROLE_WEB[role_web]
        ROLE_DB[role_db]
        ROLE_CACHE[role_cache]
        OPENSTACK[openstack]
    end

    API --> PLUGIN
    PLUGIN --> CACHE
    PLUGIN --> ALL

    INST1 --> ROLE_WEB
    INST2 --> ROLE_WEB
    INST3 --> ROLE_DB
    INST4 --> ROLE_CACHE

    ROLE_WEB --> ALL
    ROLE_DB --> ALL
    ROLE_CACHE --> ALL
    ALL --> OPENSTACK
```

## Commandes Utiles

```bash
# Lister l'inventaire
ansible-inventory -i inventory/openstack.yml --list

# Format graph
ansible-inventory -i inventory/openstack.yml --graph

# Voir les variables d'un host
ansible-inventory -i inventory/openstack.yml --host web-server-01

# Rafraîchir le cache
ansible-inventory -i inventory/openstack.yml --refresh-cache --list

# Tester la connexion
ansible -i inventory/openstack.yml role_webserver -m ping

# Lister les hosts d'un groupe
ansible -i inventory/openstack.yml role_webserver --list-hosts
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "No hosts matched" | Filtre trop restrictif | Vérifier filters et metadata |
| "Unable to connect" | Mauvaise IP utilisée | Vérifier compose.ansible_host |
| "Authentication failed" | clouds.yaml incorrect | Tester avec `openstack server list` |
| "Plugin not found" | Collection non installée | `ansible-galaxy collection install openstack.cloud` |
| "Cache stale" | Inventaire pas à jour | `--refresh-cache` |

## Ressources

- [OpenStack Inventory Plugin](https://docs.ansible.com/ansible/latest/collections/openstack/cloud/openstack_inventory.html)
- [Ansible Dynamic Inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_dynamic_inventory.html)
- [Constructed Inventory](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/constructed_inventory.html)

## Automatisation

### Configuration Inventaire Dynamique Complète

```yaml
# inventory/openstack-production.yml
---
plugin: openstack.cloud.openstack

# Multi-cloud configuration
clouds:
  - production
  - staging
  - development

# Préférer les floating IPs
private: false
expand_hostvars: true

# Cache pour performance
cache: true
cache_plugin: jsonfile
cache_connection: /tmp/ansible_openstack_cache
cache_timeout: 300

# Hostname resolution
hostnames:
  - name
  - private_v4
  - public_v4

# Variables d'accès composées
compose:
  ansible_host: public_v4 | default(private_v4, true)
  ansible_user: metadata.ssh_user | default('ubuntu', true)
  ansible_ssh_private_key_file: "'~/.ssh/' + metadata.ssh_key | default('id_rsa')"
  ansible_python_interpreter: /usr/bin/python3

  # Variables métier depuis metadata
  app_role: metadata.role | default('worker')
  app_environment: metadata.environment | default('dev')
  app_tier: metadata.tier | default('backend')
  app_project: metadata.project | default('unknown')

# Groupes basés sur metadata
keyed_groups:
  # Par rôle
  - key: metadata.role
    prefix: role
    separator: "_"
    default_value: unassigned

  # Par environnement
  - key: metadata.environment
    prefix: env
    separator: "_"
    default_value: dev

  # Par tier applicatif
  - key: metadata.tier
    prefix: tier
    separator: "_"
    default_value: backend

  # Par projet
  - key: metadata.project
    prefix: project
    separator: "_"

  # Par cloud
  - key: cloud
    prefix: cloud
    separator: "_"

  # Par flavor (sizing)
  - key: flavor.name
    prefix: flavor
    separator: "_"

  # Par image
  - key: image.name | default('unknown')
    prefix: image
    separator: "_"

  # Par zone de disponibilité
  - key: location.zone | default('nova')
    prefix: az
    separator: "_"

# Groupes conditionnels
groups:
  # Toutes les instances OpenStack
  openstack: true

  # Par connectivité
  public: public_v4 is defined and public_v4 != ""
  private_only: public_v4 is not defined or public_v4 == ""

  # Par fonction
  loadbalancers: metadata.role == 'loadbalancer'
  webservers: metadata.role == 'webserver'
  appservers: metadata.role == 'appserver'
  databases: metadata.role == 'database'
  caches: metadata.role == 'cache'

  # Par sizing
  small_instances: flavor.vcpus <= 2
  medium_instances: flavor.vcpus > 2 and flavor.vcpus <= 4
  large_instances: flavor.vcpus > 4

  # Par environnement
  production: metadata.environment == 'production'
  staging: metadata.environment == 'staging'
  development: metadata.environment == 'development'

  # Managed by Terraform
  terraform_managed: metadata.managed_by == 'terraform'

  # GPU instances
  gpu_instances: flavor.name is search('gpu')

# Filtres
filters:
  # Uniquement les instances actives
  vm_state: active

# Exclure certains patterns
exclude_host_filters:
  - name.startswith('temp-')
  - name.startswith('test-')
  - name.endswith('-deprecated')
```

> **PRA** : Cette configuration d'inventaire dynamique permet de découvrir automatiquement toutes les instances OpenStack et de les organiser en groupes logiques par rôle, environnement, tier et projet, facilitant l'application de playbooks ciblés.

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai configuré un inventaire dynamique OpenStack et listé mes instances
- [ ] Je comprends le fonctionnement des keyed_groups et du groupement automatique
- [ ] J'ai filtré des instances par métadonnées (role, environment)
- [ ] Je sais utiliser compose pour définir ansible_host et variables personnalisées
- [ ] J'ai testé le cache de l'inventaire pour améliorer les performances

---

**Prochaine étape** : [[openstack-learning/05-provisioning/05-03-modules-openstack-ansible|Modules OpenStack pour Ansible]]
