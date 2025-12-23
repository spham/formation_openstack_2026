# Ansible avec OpenStack

## Introduction

Ansible est l'outil de configuration management idéal pour compléter Terraform dans un workflow OpenStack. Tandis que Terraform excelle dans la création d'infrastructure (instances, réseaux, volumes), Ansible prend le relais pour la configuration des systèmes : installation de packages, configuration de services, déploiement d'applications. Cette séparation des responsabilités suit le principe "right tool for the job".

L'intégration d'Ansible avec OpenStack va au-delà de la simple configuration post-déploiement. Le module `openstack.cloud` permet aussi de provisionner des ressources directement, et l'inventaire dynamique récupère automatiquement les instances et leurs métadonnées. Cela offre une flexibilité maximale selon les besoins du projet.

Cette documentation couvre l'installation et configuration d'Ansible pour OpenStack, les modules essentiels, et les patterns de playbooks pour la configuration d'instances.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir complété [[openstack-learning/04-terraform/04-06-pipeline-gitlab-ci|Phase 4 : Terraform]] - Comprendre le provisioning d'infrastructure
- Maîtriser les bases d'Ansible (playbooks, inventaire, rôles)
- Avoir un environnement OpenStack fonctionnel avec des credentials valides
- Connaître Python et pip pour installer les dépendances

## Points à Apprendre

### [[Installation Ansible OpenStack]]
### [[Collection openstack.cloud]]
### [[Authentification Ansible]]
### [[Playbooks de base]]
### [[Patterns de configuration]]

## Installation

```bash
# Installer Ansible
pip install ansible

# Installer la collection OpenStack
ansible-galaxy collection install openstack.cloud

# Vérifier l'installation
ansible-galaxy collection list | grep openstack

# Dépendances Python
pip install openstacksdk
```

### Structure de Projet Ansible

```
ansible-openstack/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   └── openstack.yml          # Inventaire dynamique
├── group_vars/
│   ├── all.yml
│   ├── webservers.yml
│   └── databases.yml
├── host_vars/
│   └── specific-host.yml
├── roles/
│   ├── common/
│   ├── webserver/
│   └── database/
├── playbooks/
│   ├── site.yml
│   ├── provision.yml
│   └── configure.yml
└── clouds.yaml
```

## Configuration

```ini
# ansible.cfg
[defaults]
inventory = inventory/
roles_path = roles/
remote_user = ubuntu
private_key_file = ~/.ssh/id_rsa
host_key_checking = False
retry_files_enabled = False

# Optimisations
forks = 20
pipelining = True
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400

[inventory]
enable_plugins = openstack, yaml, ini

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o UserKnownHostsFile=/dev/null
pipelining = True
```

### Authentification clouds.yaml

```yaml
# clouds.yaml (même format que pour le CLI)
clouds:
  mycloud:
    auth:
      auth_url: https://keystone.example.com:5000/v3
      username: ansible-user
      password: secure_password
      project_name: production
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
    # Pour Ansible
    ansible:
      use_floating_ip: true
      expand_hostvars: true

  # Environnement de développement
  devcloud:
    auth:
      auth_url: https://keystone.example.com:5000/v3
      application_credential_id: "abc123"
      application_credential_secret: "xyz789"
    region_name: RegionOne
```

## Modules OpenStack Essentiels

### Gestion des Instances

```yaml
# playbooks/provision.yml
---
- name: Provision OpenStack resources
  hosts: localhost
  gather_facts: false
  vars:
    cloud_name: mycloud
    prefix: ansible-demo

  tasks:
    - name: Create security group
      openstack.cloud.security_group:
        cloud: "{{ cloud_name }}"
        name: "{{ prefix }}-sg"
        description: "Security group for Ansible demo"

    - name: Add SSH rule
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud_name }}"
        security_group: "{{ prefix }}-sg"
        protocol: tcp
        port_range_min: 22
        port_range_max: 22
        remote_ip_prefix: 0.0.0.0/0

    - name: Create keypair
      openstack.cloud.keypair:
        cloud: "{{ cloud_name }}"
        name: "{{ prefix }}-key"
        public_key_file: ~/.ssh/id_rsa.pub

    - name: Create instance
      openstack.cloud.server:
        cloud: "{{ cloud_name }}"
        name: "{{ prefix }}-server"
        image: ubuntu-22.04
        flavor: m1.small
        key_name: "{{ prefix }}-key"
        security_groups:
          - "{{ prefix }}-sg"
        network: private-net
        auto_ip: true
        wait: true
        timeout: 300
        meta:
          role: webserver
          environment: demo
      register: server

    - name: Show server info
      debug:
        msg: "Server {{ server.server.name }} created with IP {{ server.server.public_v4 }}"

    - name: Wait for SSH
      wait_for:
        host: "{{ server.server.public_v4 }}"
        port: 22
        delay: 10
        timeout: 300
```

### Gestion des Volumes

```yaml
- name: Manage volumes
  hosts: localhost
  gather_facts: false
  vars:
    cloud_name: mycloud

  tasks:
    - name: Create volume
      openstack.cloud.volume:
        cloud: "{{ cloud_name }}"
        name: data-volume
        size: 100
        volume_type: ssd
      register: volume

    - name: Attach volume to server
      openstack.cloud.server_volume:
        cloud: "{{ cloud_name }}"
        server: my-server
        volume: data-volume
        device: /dev/vdb
```

### Gestion du Réseau

```yaml
- name: Create network infrastructure
  hosts: localhost
  gather_facts: false
  vars:
    cloud_name: mycloud
    prefix: ansible-net

  tasks:
    - name: Create network
      openstack.cloud.network:
        cloud: "{{ cloud_name }}"
        name: "{{ prefix }}-network"
        state: present

    - name: Create subnet
      openstack.cloud.subnet:
        cloud: "{{ cloud_name }}"
        network_name: "{{ prefix }}-network"
        name: "{{ prefix }}-subnet"
        cidr: 192.168.50.0/24
        gateway_ip: 192.168.50.1
        dns_nameservers:
          - 8.8.8.8
          - 8.8.4.4

    - name: Create router
      openstack.cloud.router:
        cloud: "{{ cloud_name }}"
        name: "{{ prefix }}-router"
        network: external-net
        interfaces:
          - "{{ prefix }}-subnet"
```

## Playbooks de Configuration

```yaml
# playbooks/configure-webservers.yml
---
- name: Configure webservers
  hosts: webservers
  become: true
  vars:
    nginx_port: 80
    app_user: www-data

  pre_tasks:
    - name: Wait for cloud-init to complete
      wait_for:
        path: /var/lib/cloud/instance/boot-finished
        timeout: 600

    - name: Update apt cache
      apt:
        update_cache: true
        cache_valid_time: 3600

  roles:
    - common
    - webserver

  tasks:
    - name: Deploy application config
      template:
        src: templates/app.conf.j2
        dest: /etc/app/config.yml
        owner: "{{ app_user }}"
        mode: '0644'
      notify: Restart application

  handlers:
    - name: Restart application
      service:
        name: myapp
        state: restarted
```

### Rôle Common

```yaml
# roles/common/tasks/main.yml
---
- name: Set timezone
  timezone:
    name: Europe/Paris

- name: Install common packages
  apt:
    name:
      - vim
      - curl
      - wget
      - htop
      - tree
      - jq
      - unzip
    state: present

- name: Configure SSH
  template:
    src: sshd_config.j2
    dest: /etc/ssh/sshd_config
    validate: 'sshd -t -f %s'
  notify: Restart SSH

- name: Configure sysctl
  sysctl:
    name: "{{ item.key }}"
    value: "{{ item.value }}"
    sysctl_file: /etc/sysctl.d/99-ansible.conf
    reload: true
  loop: "{{ sysctl_settings | dict2items }}"

# roles/common/defaults/main.yml
---
sysctl_settings:
  net.ipv4.ip_forward: 1
  net.core.somaxconn: 65535
  vm.swappiness: 10
```

### Rôle Webserver

```yaml
# roles/webserver/tasks/main.yml
---
- name: Install Nginx
  apt:
    name: nginx
    state: present

- name: Create webroot
  file:
    path: /var/www/{{ vhost_name }}
    state: directory
    owner: www-data
    group: www-data
    mode: '0755'

- name: Configure Nginx vhost
  template:
    src: vhost.conf.j2
    dest: /etc/nginx/sites-available/{{ vhost_name }}
  notify: Reload Nginx

- name: Enable vhost
  file:
    src: /etc/nginx/sites-available/{{ vhost_name }}
    dest: /etc/nginx/sites-enabled/{{ vhost_name }}
    state: link
  notify: Reload Nginx

- name: Start Nginx
  service:
    name: nginx
    state: started
    enabled: true

# roles/webserver/handlers/main.yml
---
- name: Reload Nginx
  service:
    name: nginx
    state: reloaded

# roles/webserver/templates/vhost.conf.j2
server {
    listen {{ nginx_port }};
    server_name {{ vhost_name }};
    root /var/www/{{ vhost_name }};

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/{{ vhost_name }}_access.log;
    error_log /var/log/nginx/{{ vhost_name }}_error.log;
}
```

## Diagramme Workflow

```mermaid
graph TD
    subgraph "Provisioning"
        TF[Terraform] --> |Crée infrastructure| OS[OpenStack]
        OS --> INST[Instances]
        OS --> NET[Réseaux]
        OS --> VOL[Volumes]
    end

    subgraph "Configuration"
        INV[Inventaire Dynamique] --> |Récupère hosts| INST
        ANS[Ansible] --> |Configure| INST
        INV --> ANS
    end

    subgraph "Ansible Playbooks"
        ANS --> COMMON[Role: common]
        ANS --> WEB[Role: webserver]
        ANS --> DB[Role: database]
        ANS --> APP[Role: application]
    end

    style TF fill:#7B68EE
    style ANS fill:#EE0000
```

## Variables et Facts OpenStack

```yaml
# group_vars/all.yml
---
# Variables globales
cloud_name: mycloud
ssh_user: ubuntu
ssh_key: ~/.ssh/id_rsa

# Configuration commune
common_packages:
  - vim
  - curl
  - htop

ntp_servers:
  - 0.pool.ntp.org
  - 1.pool.ntp.org
```

```yaml
# Utiliser les metadata OpenStack comme variables
- name: Use OpenStack metadata
  hosts: all
  tasks:
    - name: Show instance metadata
      debug:
        msg: |
          Instance: {{ inventory_hostname }}
          Role: {{ openstack.metadata.role | default('unknown') }}
          Environment: {{ openstack.metadata.environment | default('dev') }}
          Private IP: {{ openstack.private_v4 }}
          Public IP: {{ openstack.public_v4 | default('none') }}
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "No module named openstacksdk" | SDK non installé | `pip install openstacksdk` |
| "Unable to authenticate" | clouds.yaml invalide | Vérifier auth config |
| "SSH connection refused" | Instance pas prête | Ajouter wait_for sur SSH |
| "Timeout waiting for server" | Ressources insuffisantes | Vérifier quotas OpenStack |
| "Host unreachable" | IP incorrecte | Vérifier floating IP assignée |

## Ressources

- [Ansible OpenStack Collection](https://docs.ansible.com/ansible/latest/collections/openstack/cloud/index.html)
- [OpenStack SDK for Python](https://docs.openstack.org/openstacksdk/latest/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/tips_tricks/index.html)

## Automatisation

### Playbook Ansible Complet

```yaml
---
# playbooks/provision-and-configure.yml
- name: Provision OpenStack infrastructure
  hosts: localhost
  gather_facts: false
  vars:
    cloud_name: mycloud
    project_name: demo-app
    ssh_key_file: ~/.ssh/id_rsa.pub

  tasks:
    # Security Group
    - name: Create security group
      openstack.cloud.security_group:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-sg"
        description: "Security group for {{ project_name }}"

    - name: Add SSH rule
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud_name }}"
        security_group: "{{ project_name }}-sg"
        protocol: tcp
        port_range_min: 22
        port_range_max: 22
        remote_ip_prefix: 0.0.0.0/0

    - name: Add HTTP/HTTPS rules
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud_name }}"
        security_group: "{{ project_name }}-sg"
        protocol: tcp
        port_range_min: "{{ item }}"
        port_range_max: "{{ item }}"
        remote_ip_prefix: 0.0.0.0/0
      loop: [80, 443]

    # Keypair
    - name: Create keypair
      openstack.cloud.keypair:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-key"
        public_key_file: "{{ ssh_key_file }}"

    # Instances
    - name: Create web servers
      openstack.cloud.server:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-web-{{ item }}"
        image: ubuntu-22.04
        flavor: m1.small
        key_name: "{{ project_name }}-key"
        security_groups:
          - default
          - "{{ project_name }}-sg"
        network: private-net
        auto_ip: true
        wait: true
        meta:
          role: webserver
          environment: production
          project: "{{ project_name }}"
      loop: [1, 2, 3]
      register: web_servers

    - name: Wait for SSH on all servers
      wait_for:
        host: "{{ item.server.public_v4 }}"
        port: 22
        delay: 10
        timeout: 300
      loop: "{{ web_servers.results }}"

- name: Configure web servers
  hosts: all
  become: true
  gather_facts: true

  pre_tasks:
    - name: Wait for cloud-init to complete
      wait_for:
        path: /var/lib/cloud/instance/boot-finished
        timeout: 600

    - name: Update apt cache
      apt:
        update_cache: true
        cache_valid_time: 3600

  tasks:
    - name: Install packages
      apt:
        name:
          - nginx
          - docker.io
          - docker-compose
          - certbot
          - python3-certbot-nginx
        state: present

    - name: Start and enable services
      systemd:
        name: "{{ item }}"
        state: started
        enabled: true
      loop:
        - nginx
        - docker

    - name: Add ubuntu user to docker group
      user:
        name: ubuntu
        groups: docker
        append: true

    - name: Configure Nginx
      template:
        src: templates/nginx-default.conf.j2
        dest: /etc/nginx/sites-available/default
        owner: root
        group: root
        mode: '0644'
      notify: Reload Nginx

  handlers:
    - name: Reload Nginx
      systemd:
        name: nginx
        state: reloaded
```

> **PRA** : Ce playbook permet de provisionner et configurer une infrastructure web complète (security groups, instances, Nginx) de manière reproductible et idempotente.

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai installé la collection openstack.cloud et vérifié les dépendances
- [ ] Je sais configurer clouds.yaml pour l'authentification Ansible
- [ ] J'ai créé un playbook de provisioning avec les modules server, network, volume
- [ ] Je comprends la différence entre hosts: localhost et hosts: all dans les playbooks
- [ ] J'ai testé la configuration d'une instance avec un rôle Ansible

---

**Prochaine étape** : [[openstack-learning/05-provisioning/05-02-inventaire-dynamique|Inventaire Dynamique OpenStack]]
