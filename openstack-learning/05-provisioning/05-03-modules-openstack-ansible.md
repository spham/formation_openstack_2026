# Modules OpenStack pour Ansible

## Introduction

La collection `openstack.cloud` fournit plus de 100 modules pour gérer tous les aspects d'OpenStack via Ansible. Ces modules permettent le provisioning complet d'infrastructure : instances, réseaux, volumes, images, security groups, et bien plus. Ils offrent une alternative ou un complément à Terraform, particulièrement utile pour l'intégration dans des workflows Ansible existants.

Chaque module est idempotent : exécuter un playbook plusieurs fois produit le même résultat. Les modules utilisent le SDK OpenStack (openstacksdk) et supportent toutes les méthodes d'authentification standard. La syntaxe YAML d'Ansible rend les définitions d'infrastructure lisibles et maintenables.

Cette documentation présente les modules les plus utilisés par catégorie, avec des exemples pratiques pour le provisioning d'infrastructure complète.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir complété [[openstack-learning/05-provisioning/05-02-inventaire-dynamique|05-02 : Inventaire Dynamique]] - Comprendre la découverte d'instances
- Maîtriser les playbooks Ansible (tasks, loops, register, when)
- Connaître les services OpenStack de base (Compute, Network, Storage, Identity)
- Savoir utiliser la CLI OpenStack pour vérifier les ressources créées

## Points à Apprendre

### [[Modules Compute]]
### [[Modules Network]]
### [[Modules Storage]]
### [[Modules Identity]]
### [[Modules Image]]

## Modules Compute

### openstack.cloud.server

```yaml
- name: Create compute instances
  hosts: localhost
  gather_facts: false
  vars:
    cloud: mycloud
    instances:
      - name: web-01
        flavor: m1.small
        image: ubuntu-22.04
        network: private-net
        security_groups: [default, web-sg]
        metadata:
          role: webserver
          env: production
      - name: web-02
        flavor: m1.small
        image: ubuntu-22.04
        network: private-net
        security_groups: [default, web-sg]
        metadata:
          role: webserver
          env: production

  tasks:
    - name: Create instances
      openstack.cloud.server:
        cloud: "{{ cloud }}"
        name: "{{ item.name }}"
        image: "{{ item.image }}"
        flavor: "{{ item.flavor }}"
        network: "{{ item.network }}"
        key_name: default-key
        security_groups: "{{ item.security_groups }}"
        meta: "{{ item.metadata }}"
        auto_ip: true
        wait: true
        timeout: 600
      loop: "{{ instances }}"
      register: created_servers

    - name: Display server IPs
      debug:
        msg: "{{ item.server.name }}: {{ item.server.public_v4 }}"
      loop: "{{ created_servers.results }}"
```

### Server avec Boot from Volume

```yaml
- name: Create server with boot volume
  openstack.cloud.server:
    cloud: mycloud
    name: persistent-server
    flavor: m1.medium
    key_name: default-key
    network: private-net
    boot_from_volume: true
    volume_size: 50
    image: ubuntu-22.04
    terminate_volume: false  # Garder le volume après suppression
    wait: true

- name: Create server from existing volume
  openstack.cloud.server:
    cloud: mycloud
    name: restored-server
    flavor: m1.medium
    key_name: default-key
    network: private-net
    boot_volume: existing-boot-volume
    wait: true
```

### Keypairs et Server Groups

```yaml
- name: Create keypair from file
  openstack.cloud.keypair:
    cloud: mycloud
    name: ansible-key
    public_key_file: "{{ lookup('env', 'HOME') }}/.ssh/id_rsa.pub"

- name: Create keypair inline
  openstack.cloud.keypair:
    cloud: mycloud
    name: generated-key
    state: present
  register: keypair

- name: Save private key
  copy:
    content: "{{ keypair.keypair.private_key }}"
    dest: "~/.ssh/generated-key.pem"
    mode: '0600'
  when: keypair.keypair.private_key is defined

- name: Create anti-affinity server group
  openstack.cloud.server_group:
    cloud: mycloud
    name: web-servers-group
    policies:
      - anti-affinity

- name: Create server in group
  openstack.cloud.server:
    cloud: mycloud
    name: web-ha-01
    image: ubuntu-22.04
    flavor: m1.small
    network: private-net
    key_name: ansible-key
    scheduler_hints:
      group: web-servers-group
```

## Modules Network

### Réseau Complet

```yaml
- name: Create complete network infrastructure
  hosts: localhost
  gather_facts: false
  vars:
    cloud: mycloud
    prefix: myproject

  tasks:
    - name: Create network
      openstack.cloud.network:
        cloud: "{{ cloud }}"
        name: "{{ prefix }}-network"
        state: present
      register: network

    - name: Create subnet
      openstack.cloud.subnet:
        cloud: "{{ cloud }}"
        network_name: "{{ network.network.name }}"
        name: "{{ prefix }}-subnet"
        cidr: 192.168.100.0/24
        gateway_ip: 192.168.100.1
        enable_dhcp: true
        dns_nameservers:
          - 8.8.8.8
          - 8.8.4.4
        allocation_pool_start: 192.168.100.10
        allocation_pool_end: 192.168.100.250
      register: subnet

    - name: Create router
      openstack.cloud.router:
        cloud: "{{ cloud }}"
        name: "{{ prefix }}-router"
        network: external-net
        interfaces:
          - "{{ subnet.subnet.name }}"
      register: router
```

### Security Groups

```yaml
- name: Create security groups
  hosts: localhost
  gather_facts: false
  vars:
    cloud: mycloud

  tasks:
    - name: Create base security group
      openstack.cloud.security_group:
        cloud: "{{ cloud }}"
        name: base-sg
        description: "Base security group with SSH and ICMP"

    - name: Add SSH rule
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud }}"
        security_group: base-sg
        protocol: tcp
        port_range_min: 22
        port_range_max: 22
        remote_ip_prefix: 0.0.0.0/0
        direction: ingress

    - name: Add ICMP rule
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud }}"
        security_group: base-sg
        protocol: icmp
        remote_ip_prefix: 0.0.0.0/0
        direction: ingress

    - name: Create web security group
      openstack.cloud.security_group:
        cloud: "{{ cloud }}"
        name: web-sg
        description: "Web servers security group"

    - name: Add HTTP/HTTPS rules
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud }}"
        security_group: web-sg
        protocol: tcp
        port_range_min: "{{ item }}"
        port_range_max: "{{ item }}"
        remote_ip_prefix: 0.0.0.0/0
        direction: ingress
      loop:
        - 80
        - 443
```

### Floating IPs

```yaml
- name: Manage floating IPs
  hosts: localhost
  gather_facts: false

  tasks:
    - name: Allocate floating IP
      openstack.cloud.floating_ip:
        cloud: mycloud
        network: external-net
        state: present
      register: fip

    - name: Associate floating IP to server
      openstack.cloud.floating_ip:
        cloud: mycloud
        server: web-server-01
        floating_ip_address: "{{ fip.floating_ip.floating_ip_address }}"
        network: external-net
        state: present

    - name: Alternative - auto-assign floating IP
      openstack.cloud.server:
        cloud: mycloud
        name: auto-fip-server
        image: ubuntu-22.04
        flavor: m1.small
        network: private-net
        auto_ip: true  # Assigne automatiquement une floating IP
```

## Modules Storage

### Volumes

```yaml
- name: Manage block storage
  hosts: localhost
  gather_facts: false
  vars:
    cloud: mycloud

  tasks:
    - name: Create volume
      openstack.cloud.volume:
        cloud: "{{ cloud }}"
        name: data-volume
        size: 100
        volume_type: ssd
        description: "Data storage volume"
      register: volume

    - name: Create volume from image
      openstack.cloud.volume:
        cloud: "{{ cloud }}"
        name: boot-volume
        size: 40
        image: ubuntu-22.04
        bootable: true

    - name: Attach volume to server
      openstack.cloud.server_volume:
        cloud: "{{ cloud }}"
        server: my-server
        volume: data-volume
        device: /dev/vdb

    - name: Create snapshot
      openstack.cloud.volume_snapshot:
        cloud: "{{ cloud }}"
        volume: data-volume
        name: "data-snapshot-{{ ansible_date_time.date }}"
        description: "Daily backup"
        force: true  # Snapshot même si attaché

    - name: Create volume from snapshot
      openstack.cloud.volume:
        cloud: "{{ cloud }}"
        name: restored-volume
        snapshot_id: "{{ snapshot.volume_snapshot.id }}"
        size: 100
```

## Modules Identity

```yaml
- name: Manage identity resources
  hosts: localhost
  gather_facts: false
  vars:
    cloud: admin-cloud  # Nécessite des droits admin

  tasks:
    - name: Create project
      openstack.cloud.project:
        cloud: "{{ cloud }}"
        name: new-project
        description: "New project for team X"
        domain_id: default
        enabled: true

    - name: Create user
      openstack.cloud.identity_user:
        cloud: "{{ cloud }}"
        name: new-user
        password: secure_password
        email: user@example.com
        default_project: new-project
        domain: default

    - name: Assign role to user
      openstack.cloud.role_assignment:
        cloud: "{{ cloud }}"
        user: new-user
        role: member
        project: new-project

    - name: Create application credential
      openstack.cloud.identity_application_credential:
        cloud: mycloud  # En tant qu'utilisateur
        name: automation-cred
        description: "Credential for automation"
        roles:
          - name: member
        expires_at: "2025-12-31T23:59:59"
      register: app_cred

    - name: Save application credential
      debug:
        msg: "ID: {{ app_cred.application_credential.id }}, Secret: {{ app_cred.application_credential.secret }}"
```

## Modules Image

```yaml
- name: Manage images
  hosts: localhost
  gather_facts: false
  vars:
    cloud: mycloud

  tasks:
    - name: Upload image from URL
      openstack.cloud.image:
        cloud: "{{ cloud }}"
        name: custom-ubuntu
        container_format: bare
        disk_format: qcow2
        filename: /tmp/ubuntu.qcow2
        properties:
          os_distro: ubuntu
          os_version: "22.04"
          hw_scsi_model: virtio-scsi
          hw_disk_bus: scsi
        is_public: false

    - name: Get image info
      openstack.cloud.image_info:
        cloud: "{{ cloud }}"
        image: ubuntu-22.04
      register: image_info

    - name: Display image details
      debug:
        var: image_info.images[0]
```

## Playbook Infrastructure Complète

```yaml
# playbooks/provision-infrastructure.yml
---
- name: Provision complete infrastructure
  hosts: localhost
  gather_facts: false
  vars:
    cloud: mycloud
    project_name: myapp
    environment: production

  tasks:
    # Network
    - name: Create network
      openstack.cloud.network:
        cloud: "{{ cloud }}"
        name: "{{ project_name }}-{{ environment }}-net"
      register: network

    - name: Create subnet
      openstack.cloud.subnet:
        cloud: "{{ cloud }}"
        network_name: "{{ network.network.name }}"
        name: "{{ project_name }}-{{ environment }}-subnet"
        cidr: 10.0.1.0/24
        dns_nameservers: [8.8.8.8, 8.8.4.4]
      register: subnet

    - name: Create router
      openstack.cloud.router:
        cloud: "{{ cloud }}"
        name: "{{ project_name }}-{{ environment }}-router"
        network: external-net
        interfaces:
          - "{{ subnet.subnet.name }}"

    # Security Groups
    - name: Create security groups
      include_tasks: tasks/security-groups.yml

    # Instances
    - name: Create web servers
      openstack.cloud.server:
        cloud: "{{ cloud }}"
        name: "{{ project_name }}-web-{{ item }}"
        image: ubuntu-22.04
        flavor: m1.small
        network: "{{ network.network.name }}"
        key_name: default-key
        security_groups: [base-sg, web-sg]
        auto_ip: true
        meta:
          role: webserver
          environment: "{{ environment }}"
          project: "{{ project_name }}"
        wait: true
      loop: "{{ range(1, 3) | list }}"
      register: web_servers

    - name: Create database server
      openstack.cloud.server:
        cloud: "{{ cloud }}"
        name: "{{ project_name }}-db-01"
        image: ubuntu-22.04
        flavor: m1.medium
        network: "{{ network.network.name }}"
        key_name: default-key
        security_groups: [base-sg, database-sg]
        boot_from_volume: true
        volume_size: 50
        meta:
          role: database
          environment: "{{ environment }}"
      register: db_server

    # Volumes
    - name: Create data volume for database
      openstack.cloud.volume:
        cloud: "{{ cloud }}"
        name: "{{ project_name }}-db-data"
        size: 100

    - name: Attach data volume
      openstack.cloud.server_volume:
        cloud: "{{ cloud }}"
        server: "{{ db_server.server.name }}"
        volume: "{{ project_name }}-db-data"

    # Output
    - name: Display infrastructure summary
      debug:
        msg: |
          Infrastructure provisioned:
          - Network: {{ network.network.name }}
          - Subnet: {{ subnet.subnet.cidr }}
          - Web servers:
          {% for server in web_servers.results %}
            - {{ server.server.name }}: {{ server.server.public_v4 }}
          {% endfor %}
          - Database: {{ db_server.server.name }} ({{ db_server.server.private_v4 }})
```

## Diagramme Modules

```mermaid
graph TD
    subgraph "openstack.cloud Collection"
        subgraph "Compute"
            SERVER[server]
            KEYPAIR[keypair]
            SERVERGROUP[server_group]
            FLAVOR_INFO[flavor_info]
        end

        subgraph "Network"
            NETWORK[network]
            SUBNET[subnet]
            ROUTER[router]
            SG[security_group]
            SG_RULE[security_group_rule]
            FIP[floating_ip]
            PORT[port]
        end

        subgraph "Storage"
            VOLUME[volume]
            VOLUME_SNAP[volume_snapshot]
            SERVER_VOL[server_volume]
        end

        subgraph "Image"
            IMAGE[image]
            IMAGE_INFO[image_info]
        end

        subgraph "Identity"
            PROJECT[project]
            USER[identity_user]
            ROLE[role_assignment]
        end
    end

    PLAYBOOK[Ansible Playbook] --> SERVER
    PLAYBOOK --> NETWORK
    PLAYBOOK --> VOLUME
    PLAYBOOK --> IMAGE
    PLAYBOOK --> PROJECT
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Resource not found" | Nom/ID incorrect | Vérifier avec openstack CLI |
| "Quota exceeded" | Limite atteinte | Vérifier/augmenter quotas |
| "Conflict" | Ressource existe déjà | Utiliser state: present (idempotent) |
| "Timeout" | Création trop longue | Augmenter timeout |
| "Permission denied" | Droits insuffisants | Vérifier rôle utilisateur |

## Ressources

- [openstack.cloud Collection Docs](https://docs.ansible.com/ansible/latest/collections/openstack/cloud/index.html)
- [Module Index](https://docs.ansible.com/ansible/latest/collections/openstack/cloud/#modules)
- [OpenStack SDK](https://docs.openstack.org/openstacksdk/latest/)

## Automatisation

### Playbook Infrastructure Complète avec Tous les Modules

```yaml
---
# playbooks/full-infrastructure.yml
- name: Deploy complete infrastructure with all OpenStack modules
  hosts: localhost
  gather_facts: false
  vars:
    cloud_name: mycloud
    project_name: full-stack
    environment: production
    admin_cidr: 203.0.113.0/24

  tasks:
    # === NETWORK ===
    - name: Create network
      openstack.cloud.network:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-network"
        state: present
      register: network

    - name: Create subnet
      openstack.cloud.subnet:
        cloud: "{{ cloud_name }}"
        network_name: "{{ network.network.name }}"
        name: "{{ project_name }}-subnet"
        cidr: 10.0.100.0/24
        gateway_ip: 10.0.100.1
        enable_dhcp: true
        dns_nameservers:
          - 8.8.8.8
          - 1.1.1.1
        allocation_pool_start: 10.0.100.10
        allocation_pool_end: 10.0.100.250
      register: subnet

    - name: Create router
      openstack.cloud.router:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-router"
        network: external-net
        interfaces:
          - "{{ subnet.subnet.name }}"

    # === SECURITY GROUPS ===
    - name: Create base security group
      openstack.cloud.security_group:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-base-sg"
        description: "Base security for all instances"

    - name: Add base security rules
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud_name }}"
        security_group: "{{ project_name }}-base-sg"
        protocol: "{{ item.proto }}"
        port_range_min: "{{ item.port_min | default(omit) }}"
        port_range_max: "{{ item.port_max | default(omit) }}"
        remote_ip_prefix: "{{ item.cidr }}"
        direction: ingress
      loop:
        - { proto: tcp, port_min: 22, port_max: 22, cidr: "{{ admin_cidr }}" }
        - { proto: icmp, cidr: "0.0.0.0/0" }

    - name: Create web security group
      openstack.cloud.security_group:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-web-sg"
        description: "Web servers security group"

    - name: Add web security rules
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud_name }}"
        security_group: "{{ project_name }}-web-sg"
        protocol: tcp
        port_range_min: "{{ item }}"
        port_range_max: "{{ item }}"
        remote_ip_prefix: 0.0.0.0/0
        direction: ingress
      loop: [80, 443]

    - name: Create database security group
      openstack.cloud.security_group:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-db-sg"
        description: "Database servers security group"

    - name: Add database security rules
      openstack.cloud.security_group_rule:
        cloud: "{{ cloud_name }}"
        security_group: "{{ project_name }}-db-sg"
        protocol: tcp
        port_range_min: "{{ item }}"
        port_range_max: "{{ item }}"
        remote_group: "{{ project_name }}-web-sg"
        direction: ingress
      loop: [3306, 5432]

    # === KEYPAIR ===
    - name: Create keypair
      openstack.cloud.keypair:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-key"
        public_key_file: ~/.ssh/id_rsa.pub

    # === VOLUMES ===
    - name: Create database boot volume
      openstack.cloud.volume:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-db-boot"
        size: 50
        image: ubuntu-22.04
        bootable: true
        volume_type: ssd

    - name: Create database data volume
      openstack.cloud.volume:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-db-data"
        size: 200
        volume_type: ssd
        description: "PostgreSQL data volume"

    # === INSTANCES ===
    - name: Create web servers
      openstack.cloud.server:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-web-{{ item }}"
        image: ubuntu-22.04
        flavor: m1.medium
        key_name: "{{ project_name }}-key"
        security_groups:
          - "{{ project_name }}-base-sg"
          - "{{ project_name }}-web-sg"
        network: "{{ network.network.name }}"
        auto_ip: true
        wait: true
        timeout: 600
        meta:
          role: webserver
          environment: "{{ environment }}"
          project: "{{ project_name }}"
          tier: frontend
      loop: [1, 2, 3]
      register: web_servers

    - name: Create database server from volume
      openstack.cloud.server:
        cloud: "{{ cloud_name }}"
        name: "{{ project_name }}-db-01"
        flavor: m1.large
        key_name: "{{ project_name }}-key"
        security_groups:
          - "{{ project_name }}-base-sg"
          - "{{ project_name }}-db-sg"
        network: "{{ network.network.name }}"
        boot_volume: "{{ project_name }}-db-boot"
        wait: true
        meta:
          role: database
          environment: "{{ environment }}"
          project: "{{ project_name }}"
          tier: data
      register: db_server

    - name: Attach data volume to database
      openstack.cloud.server_volume:
        cloud: "{{ cloud_name }}"
        server: "{{ db_server.server.name }}"
        volume: "{{ project_name }}-db-data"
        device: /dev/vdb

    # === FLOATING IPs ===
    - name: Allocate floating IPs for web servers
      openstack.cloud.floating_ip:
        cloud: "{{ cloud_name }}"
        server: "{{ item.server.name }}"
        network: external-net
        wait: true
      loop: "{{ web_servers.results }}"
      register: web_fips

    # === SNAPSHOTS ===
    - name: Create volume snapshot for backup
      openstack.cloud.volume_snapshot:
        cloud: "{{ cloud_name }}"
        volume: "{{ project_name }}-db-data"
        name: "{{ project_name }}-db-snapshot-{{ ansible_date_time.date }}"
        description: "Daily backup"
        force: true

    # === OUTPUTS ===
    - name: Display infrastructure summary
      debug:
        msg: |
          === Infrastructure Deployed ===
          Network: {{ network.network.name }} ({{ subnet.subnet.cidr }})
          Router: {{ project_name }}-router

          Web Servers:
          {% for server in web_servers.results %}
          - {{ server.server.name }}: {{ server.server.public_v4 }}
          {% endfor %}

          Database Server:
          - {{ db_server.server.name }}: {{ db_server.server.private_v4 }}

          Volumes:
          - {{ project_name }}-db-boot (50GB SSD)
          - {{ project_name }}-db-data (200GB SSD)

          Security Groups:
          - {{ project_name }}-base-sg (SSH + ICMP)
          - {{ project_name }}-web-sg (HTTP/HTTPS)
          - {{ project_name }}-db-sg (MySQL/PostgreSQL)

    - name: Save infrastructure state
      copy:
        content: |
          {
            "network_id": "{{ network.network.id }}",
            "subnet_id": "{{ subnet.subnet.id }}",
            "web_servers": {{ web_servers.results | to_json }},
            "database": {{ db_server | to_json }}
          }
        dest: "/tmp/{{ project_name }}-infrastructure.json"
```

> **PRA** : Ce playbook complet démontre l'utilisation de tous les modules essentiels openstack.cloud pour provisionner une infrastructure complète (réseau, security groups, volumes, instances) de manière déclarative et reproductible.

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai utilisé les modules server, network, subnet, router pour créer une infrastructure
- [ ] Je sais gérer les security groups et leurs règles avec Ansible
- [ ] J'ai créé et attaché des volumes avec les modules volume et server_volume
- [ ] Je comprends l'idempotence des modules (state: present)
- [ ] J'ai écrit un playbook complet de provisioning d'infrastructure

---

**Prochaine étape** : [[openstack-learning/05-provisioning/05-04-cloud-init-avance|Cloud-Init Avancé]]
