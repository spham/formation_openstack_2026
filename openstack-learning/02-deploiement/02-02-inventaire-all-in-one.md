# Configuration de l'Inventaire All-in-One

## Introduction

L'inventaire Ansible définit les hôtes cibles et leur répartition en groupes fonctionnels. Pour un déploiement OpenStack "all-in-one", tous les services s'exécutent sur une seule machine, ce qui simplifie la configuration mais concentre tous les rôles (control, network, compute, storage) sur le même nœud.

La configuration all-in-one est parfaite pour un lab, du développement, ou un environnement de production léger avec des besoins modestes. Elle permet de se familiariser avec OpenStack sans la complexité d'un déploiement multi-nœuds. Cependant, elle n'offre pas de haute disponibilité : si le serveur tombe, tout l'environnement est indisponible.

Sur votre serveur Hetzner (AX41/AX52/AX102), l'inventaire all-in-one utilisera localhost avec une connexion locale Ansible. Les groupes de l'inventaire (control, network, compute, storage) seront tous mappés sur ce même hôte.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-01-kolla-ansible-introduction|Introduction à Kolla-Ansible]]
- Kolla-Ansible installé dans un environnement virtuel Python
- Les fichiers de configuration copiés dans `/etc/kolla/`
- Une compréhension de base des inventaires Ansible

## Points à Apprendre

### [[Structure de l'inventaire]]
- Format INI vs YAML
- Groupes et hôtes
- Variables d'inventaire

### [[Groupes fonctionnels Kolla]]
- control, network, compute, storage
- monitoring, deployment
- Groupes combinés

### [[Configuration locale vs SSH]]
- ansible_connection=local
- Configuration SSH pour multi-node
- Ansible become

### [[Variables d'hôte]]
- Interfaces réseau
- Backend storage
- Options spécifiques

## Structure de l'Inventaire

```mermaid
graph TB
    subgraph "Inventaire All-in-One"
        subgraph "Groupes Fonctionnels"
            CONTROL[control<br>API, Scheduler, Conductor]
            NETWORK[network<br>L3, DHCP, Metadata]
            COMPUTE[compute<br>Nova Compute, Libvirt]
            STORAGE[storage<br>Cinder Volume]
            MONITORING[monitoring<br>Prometheus, Grafana]
        end

        HOST[localhost<br>ansible_connection=local]

        CONTROL --> HOST
        NETWORK --> HOST
        COMPUTE --> HOST
        STORAGE --> HOST
        MONITORING --> HOST
    end

    subgraph "Services Déployés"
        KEYSTONE[Keystone]
        NOVA[Nova]
        NEUTRON[Neutron]
        GLANCE[Glance]
        CINDER[Cinder]
        HORIZON[Horizon]
    end

    HOST --> KEYSTONE
    HOST --> NOVA
    HOST --> NEUTRON
    HOST --> GLANCE
    HOST --> CINDER
    HOST --> HORIZON
```

## Fichier Inventaire All-in-One

```ini
# /etc/kolla/all-in-one
#
# Inventaire pour déploiement OpenStack mono-nœud
# Tous les services sur localhost

# =============================================================================
# IMPORTANT: Ne modifiez que les sections marquées [CONFIGURABLE]
# =============================================================================

# -----------------------------------------------------------------------------
# Control Plane Services
# Services: Keystone, Glance, Nova API, Neutron Server, Cinder API, Horizon
# -----------------------------------------------------------------------------
[control]
localhost ansible_connection=local

# -----------------------------------------------------------------------------
# Network Services
# Services: Neutron L3, DHCP, Metadata agents
# -----------------------------------------------------------------------------
[network]
localhost ansible_connection=local

# -----------------------------------------------------------------------------
# Compute Services
# Services: Nova Compute, Nova Libvirt
# -----------------------------------------------------------------------------
[compute]
localhost ansible_connection=local

# -----------------------------------------------------------------------------
# Storage Services
# Services: Cinder Volume (LVM, Ceph, etc.)
# -----------------------------------------------------------------------------
[storage]
localhost ansible_connection=local

# -----------------------------------------------------------------------------
# Monitoring Services (optionnel)
# Services: Prometheus, Grafana, Alertmanager
# -----------------------------------------------------------------------------
[monitoring]
localhost ansible_connection=local

# -----------------------------------------------------------------------------
# Deployment Host
# D'où Kolla-Ansible est exécuté
# -----------------------------------------------------------------------------
[deployment]
localhost ansible_connection=local

# =============================================================================
# GROUPES COMBINÉS - NE PAS MODIFIER
# =============================================================================

[baremetal:children]
control
network
compute
storage
monitoring

# Chrony NTP servers
[chrony-server:children]
control

# Chrony NTP clients
[chrony:children]
baremetal

# HAProxy load balancer
[loadbalancer:children]
network

# MariaDB database
[mariadb:children]
control

# RabbitMQ message queue
[rabbitmq:children]
control

# Memcached cache
[memcached:children]
control

# Open vSwitch
[openvswitch:children]
network
compute

# Et autres groupes...
```

## Format YAML (Alternative)

```yaml
# /etc/kolla/all-in-one.yml
# Format YAML équivalent

all:
  children:
    control:
      hosts:
        localhost:
          ansible_connection: local
    network:
      hosts:
        localhost:
          ansible_connection: local
    compute:
      hosts:
        localhost:
          ansible_connection: local
    storage:
      hosts:
        localhost:
          ansible_connection: local
    monitoring:
      hosts:
        localhost:
          ansible_connection: local
    deployment:
      hosts:
        localhost:
          ansible_connection: local

    # Groupes combinés
    baremetal:
      children:
        control:
        network:
        compute:
        storage:
        monitoring:
```

## Variables d'Hôte

```ini
# Variables spécifiques à un hôte
# Peuvent être dans l'inventaire ou dans host_vars/

[control]
localhost ansible_connection=local network_interface=enp0s31f6

# Ou via fichier séparé:
# /etc/kolla/host_vars/localhost.yml
```

```yaml
# /etc/kolla/host_vars/localhost.yml
---
# Interface réseau principale
network_interface: enp0s31f6

# Interface externe (peut être la même)
neutron_external_interface: enp0s31f6

# Backend de stockage Cinder
cinder_backend: lvm

# Volume group pour Cinder
cinder_volume_group: cinder-volumes
```

## Comparaison All-in-One vs Multi-Node

```mermaid
graph LR
    subgraph "All-in-One"
        AIO[Single Server<br>Control + Network<br>+ Compute + Storage]
    end

    subgraph "Multi-Node"
        CTRL[Controller 1-3<br>Control + Network]
        COMP1[Compute 1]
        COMP2[Compute 2]
        COMPN[Compute N]
        STOR[Storage Nodes]

        CTRL --> COMP1
        CTRL --> COMP2
        CTRL --> COMPN
        CTRL --> STOR
    end
```

### Quand utiliser All-in-One

| Scénario | All-in-One | Multi-Node |
|----------|------------|------------|
| Lab/Apprentissage | ✅ | ❌ Overkill |
| Dev/Test | ✅ | ❌ |
| POC client | ✅ | Dépend |
| Prod <10 VMs | ✅ | Optionnel |
| Prod >10 VMs | ❌ | ✅ |
| HA requise | ❌ | ✅ |

## Vérification de l'Inventaire

```bash
# Activer l'environnement
source /opt/kolla-venv/bin/activate

# Tester l'inventaire
ansible -i /etc/kolla/all-in-one all -m ping

# Résultat attendu:
# localhost | SUCCESS => {
#     "changed": false,
#     "ping": "pong"
# }

# Lister les hôtes par groupe
ansible -i /etc/kolla/all-in-one --list-hosts control
ansible -i /etc/kolla/all-in-one --list-hosts compute
ansible -i /etc/kolla/all-in-one --list-hosts storage

# Voir l'inventaire complet
ansible-inventory -i /etc/kolla/all-in-one --list
```

## Personnalisation pour Hetzner

```ini
# /etc/kolla/all-in-one - Version Hetzner
#
# Adaptations spécifiques pour serveur dédié Hetzner

[control]
localhost ansible_connection=local become=true

[network]
localhost ansible_connection=local become=true

[compute]
localhost ansible_connection=local become=true

[storage]
localhost ansible_connection=local become=true

[monitoring]
localhost ansible_connection=local become=true

[deployment]
localhost ansible_connection=local

# Variables globales pour tous les hôtes
[all:vars]
# Si vous n'êtes pas root, définir l'utilisateur avec sudo
ansible_user=deploy
ansible_become=true
ansible_become_method=sudo

# Interface réseau Hetzner (adapter selon votre serveur)
# Trouver avec: ip link show
network_interface=enp0s31f6

# Désactiver les vérifications de clé hôte (localhost)
ansible_host_key_checking=false
```

## Passage à Multi-Node (Future)

```ini
# /etc/kolla/multinode - Exemple pour évolution future
#
# 3 contrôleurs HA + N compute nodes

[control]
controller-1 ansible_host=10.0.0.11
controller-2 ansible_host=10.0.0.12
controller-3 ansible_host=10.0.0.13

[network]
controller-1
controller-2
controller-3

[compute]
compute-1 ansible_host=10.0.0.21
compute-2 ansible_host=10.0.0.22
compute-3 ansible_host=10.0.0.23

[storage]
storage-1 ansible_host=10.0.0.31
storage-2 ansible_host=10.0.0.32
storage-3 ansible_host=10.0.0.33

[monitoring]
controller-1

[deployment]
localhost ansible_connection=local

[all:vars]
ansible_user=deploy
ansible_become=true
ansible_python_interpreter=/usr/bin/python3
```

## Erreurs Courantes à Éviter

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| Pas de connexion locale | "SSH connection failed" | Vérifier ansible_connection=local |
| Permission denied | Cannot run as root | Ajouter become=true |
| Python introuvable | interpreter not found | Spécifier ansible_python_interpreter |
| Host not found | Unreachable | Vérifier nom d'hôte/IP |
| Groupe manquant | Service non déployé | Vérifier que l'hôte est dans le bon groupe |

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Comprenez la différence entre inventaire all-in-one et multi-node
- [ ] Savez tester l'inventaire avec `ansible -i /etc/kolla/all-in-one all -m ping`
- [ ] Comprenez les groupes fonctionnels : control, network, compute, storage
- [ ] Savez lister les hôtes d'un groupe avec `ansible-inventory`
- [ ] Avez identifié votre interface réseau principale avec `ip link show`

## Ressources

- [Ansible Inventory](https://docs.ansible.com/ansible/latest/inventory_guide/)
- [Kolla-Ansible Inventory](https://docs.openstack.org/kolla-ansible/latest/user/multinode.html)
- [Ansible Connection Plugins](https://docs.ansible.com/ansible/latest/plugins/connection.html)

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-03-globals-yml-configuration|Configuration globals.yml]]
