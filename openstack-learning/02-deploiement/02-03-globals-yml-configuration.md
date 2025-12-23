# Configuration globals.yml

## Introduction

Le fichier `globals.yml` est le cœur de la configuration Kolla-Ansible. C'est ici que vous définissez quels services déployer, comment configurer le réseau, quel backend de stockage utiliser, et de nombreuses autres options. Une configuration bien pensée de ce fichier est essentielle pour un déploiement réussi.

Le fichier contient des centaines d'options possibles, mais seules quelques dizaines sont généralement modifiées pour un déploiement standard. La plupart des valeurs par défaut sont sensées et fonctionnent bien. Pour un déploiement all-in-one sur Hetzner, vous devrez principalement configurer les interfaces réseau, activer les services souhaités, et définir quelques paramètres de stockage.

Cette documentation se concentre sur les options essentielles et les configurations recommandées pour votre contexte. Le fichier complet avec toutes les options est disponible dans la documentation officielle Kolla-Ansible.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-02-inventaire-all-in-one|Configuration de l'inventaire]]
- Un inventaire all-in-one fonctionnel et testé
- Identifié votre interface réseau principale
- Compris les services core OpenStack (voir [[openstack-learning/01-concepts/01-02-services-core|services core]])

## Points à Apprendre

### [[Options de base]]
- kolla_base_distro
- openstack_release
- kolla_internal_vip_address

### [[Configuration réseau]]
- network_interface
- neutron_external_interface
- neutron_plugin_agent

### [[Services à activer]]
- Services core vs optionnels
- Enable/disable patterns
- Dépendances entre services

### [[Backends de stockage]]
- Glance backend
- Cinder backend (LVM, Ceph)
- Nova instance storage

## Structure du Fichier

```yaml
# /etc/kolla/globals.yml
#
# Configuration principale Kolla-Ansible
# Documentation: https://docs.openstack.org/kolla-ansible/latest/reference/

########################
# Version et distribution
########################
kolla_base_distro: "ubuntu"
openstack_release: "2024.1"  # Caracal

########################
# Réseau
########################
network_interface: "enp0s31f6"
neutron_external_interface: "enp0s31f6"
kolla_internal_vip_address: "10.0.0.254"

########################
# Services activés
########################
enable_cinder: "yes"
enable_horizon: "yes"

########################
# Configuration des services
########################
nova_compute_virt_type: "kvm"
```

## Configuration Complète Recommandée

```yaml
# /etc/kolla/globals.yml
# Configuration pour déploiement all-in-one sur Hetzner
# ======================================================

#######################
# Kolla options
#######################
# Distribution de base pour les images Docker
kolla_base_distro: "ubuntu"

# Source des images: "binary" (paquets) ou "source" (depuis git)
kolla_install_type: "source"

# Version OpenStack (2024.1 = Caracal, 2024.2 = Dalmatian)
openstack_release: "2024.1"

# Répertoire de configuration Kolla
node_custom_config: "/etc/kolla/config"

#######################
# Networking options
#######################
# Interface réseau principale (management, API)
# IMPORTANT: Adapter selon votre serveur Hetzner
# Trouver avec: ip link show
network_interface: "enp0s31f6"

# Interface pour le trafic externe Neutron
# Peut être la même que network_interface en all-in-one
neutron_external_interface: "enp0s31f6"

# Adresse VIP interne (pour HAProxy si multi-node)
# En all-in-one, utiliser l'IP du serveur ou une IP virtuelle
kolla_internal_vip_address: "10.0.0.1"

# FQDN externe (pour les certificats TLS)
kolla_external_fqdn: "openstack.example.com"

# Activer TLS sur l'API externe
kolla_enable_tls_external: "no"

#######################
# Docker options
#######################
# Registry Docker (quay.io par défaut, ou votre registry local)
# docker_registry: "quay.io"
# docker_namespace: "openstack.kolla"

# Si vous utilisez un registry local:
docker_registry: "localhost:5000"
docker_namespace: "kolla"

# Pull policy
docker_pull_policy: "missing"

#######################
# OpenStack options
#######################
# Région OpenStack
openstack_region_name: "RegionOne"

# Type de virtualisation Nova
nova_compute_virt_type: "kvm"

#######################
# Services Core (toujours activés)
#######################
enable_keystone: "yes"
enable_glance: "yes"
enable_nova: "yes"
enable_neutron: "yes"
enable_placement: "yes"

#######################
# Services additionnels
#######################
# Dashboard web
enable_horizon: "yes"

# Block storage
enable_cinder: "yes"
enable_cinder_backend_lvm: "yes"
cinder_volume_group: "cinder-volumes"

# Orchestration (optionnel si vous utilisez Terraform)
enable_heat: "no"

# Load Balancer (utile pour K8s, mais complexe)
enable_octavia: "no"

# Telemetry (optionnel)
enable_ceilometer: "no"
enable_gnocchi: "no"
enable_aodh: "no"

# Container orchestration native (optionnel)
enable_magnum: "no"

# Bare metal (optionnel)
enable_ironic: "no"

# DNS as a Service (optionnel)
enable_designate: "no"

#######################
# Neutron configuration
#######################
# Plugin réseau: openvswitch ou linuxbridge
neutron_plugin_agent: "openvswitch"

# Type de réseau tenant par défaut
neutron_tenant_network_types: "vxlan"

# Type de réseau externe
neutron_external_network_type: "flat"

# Nom du réseau physique externe
neutron_external_network_name: "physnet1"

#######################
# Cinder configuration
#######################
# Backend LVM
cinder_backend_ceph: "no"
cinder_backend_lvm: "yes"
cinder_volume_group: "cinder-volumes"

#######################
# Glance configuration
#######################
# Backend de stockage des images
glance_backend_file: "yes"
glance_backend_ceph: "no"

#######################
# Nova configuration
#######################
# Ratio d'overcommit CPU (4:1 par défaut)
# nova_cpu_allocation_ratio: 4.0

# Console VNC
nova_console: "novnc"

#######################
# HAProxy configuration
#######################
# Activer HAProxy (utile même en all-in-one pour le proxy)
enable_haproxy: "yes"

# Keepalived (HA, pas nécessaire en all-in-one)
enable_keepalived: "no"

#######################
# Logging & Monitoring
#######################
# Logs centralisés
enable_central_logging: "no"

# Prometheus/Grafana
enable_prometheus: "no"
enable_grafana: "no"
```

## Arbre de Décision Configuration

```mermaid
flowchart TD
    A[Configuration globals.yml] --> B{All-in-One ?}

    B -->|Oui| C[kolla_internal_vip_address<br>= IP du serveur]
    B -->|Non| D[kolla_internal_vip_address<br>= VIP partagée]

    C --> E{TLS nécessaire ?}
    E -->|Oui| F[kolla_enable_tls_external: yes]
    E -->|Non| G[kolla_enable_tls_external: no]

    G --> H{Storage backend ?}
    H -->|LVM| I[enable_cinder_backend_lvm: yes<br>cinder_volume_group: cinder-volumes]
    H -->|Ceph| J[enable_cinder_backend_ceph: yes]

    I --> K{Kubernetes prévu ?}
    K -->|Oui| L[enable_octavia: yes<br>enable_heat: no]
    K -->|Non| M[enable_octavia: no]

    L --> N[Configuration terminée]
    M --> N
```

## Configuration Réseau Détaillée

```mermaid
graph TB
    subgraph "Serveur Hetzner"
        subgraph "Interface Physique"
            ETH[enp0s31f6<br>IP: xxx.xxx.xxx.100]
        end

        subgraph "Kolla Configuration"
            NET_INT[network_interface<br>API/Management traffic]
            EXT_INT[neutron_external_interface<br>VM external traffic]
        end

        subgraph "OpenStack Networks"
            MGMT[Management Network<br>10.0.0.0/24]
            PROVIDER[Provider Network<br>External/Floating IPs]
        end
    end

    ETH --> NET_INT
    ETH --> EXT_INT
    NET_INT --> MGMT
    EXT_INT --> PROVIDER
```

### Identifier l'interface réseau

```bash
# Lister les interfaces
ip link show

# Trouver l'interface avec l'IP publique
ip -4 addr show | grep -E "inet.*scope global"

# Résultat typique Hetzner:
# inet xxx.xxx.xxx.100/32 scope global enp0s31f6

# Utiliser ce nom dans globals.yml
# network_interface: "enp0s31f6"
# neutron_external_interface: "enp0s31f6"
```

## Services et Dépendances

```mermaid
graph LR
    subgraph "Core (obligatoire)"
        KEYSTONE[Keystone]
        GLANCE[Glance]
        NOVA[Nova]
        NEUTRON[Neutron]
        PLACEMENT[Placement]
    end

    subgraph "Infrastructure"
        MARIADB[MariaDB]
        RABBIT[RabbitMQ]
        MEMCACHED[Memcached]
    end

    subgraph "Recommandé"
        HORIZON[Horizon]
        CINDER[Cinder]
    end

    subgraph "Optionnel"
        HEAT[Heat]
        OCTAVIA[Octavia]
        BARBICAN[Barbican]
    end

    MARIADB --> KEYSTONE
    MARIADB --> GLANCE
    MARIADB --> NOVA
    MARIADB --> NEUTRON

    RABBIT --> NOVA
    RABBIT --> NEUTRON
    RABBIT --> CINDER

    KEYSTONE --> GLANCE
    KEYSTONE --> NOVA
    KEYSTONE --> NEUTRON
    KEYSTONE --> CINDER

    NOVA --> PLACEMENT
    NOVA --> GLANCE
    NOVA --> NEUTRON

    HEAT --> NOVA
    HEAT --> NEUTRON
    OCTAVIA --> NEUTRON
```

## Validation de la Configuration

```bash
# Vérifier la syntaxe YAML
python3 -c "import yaml; yaml.safe_load(open('/etc/kolla/globals.yml'))"

# Tester la configuration avec Kolla
source /opt/kolla-venv/bin/activate
kolla-ansible -i /etc/kolla/all-in-one prechecks

# Voir les variables effectives
ansible -i /etc/kolla/all-in-one all -m debug -a "var=network_interface"
```

## Configuration Personnalisée par Service

```bash
# Structure pour configs personnalisées
mkdir -p /etc/kolla/config/nova
mkdir -p /etc/kolla/config/neutron
mkdir -p /etc/kolla/config/cinder

# Exemple: Nova custom config
cat > /etc/kolla/config/nova.conf << 'EOF'
[DEFAULT]
# Configurations additionnelles Nova
cpu_allocation_ratio = 4.0
ram_allocation_ratio = 1.0

[libvirt]
cpu_mode = host-passthrough
EOF
```

## Erreurs Courantes à Éviter

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| Interface inexistante | Network unreachable | Vérifier nom interface avec `ip link` |
| VIP hors réseau | Services inaccessibles | VIP doit être accessible |
| VG Cinder manquant | Cinder volume fail | Créer VG avant deploy |
| Release incompatible | Image pull fail | Vérifier release dans registry |
| YAML invalide | Parse error | Valider syntaxe YAML |
| Service désactivé | Endpoint missing | Vérifier enable_* |

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Avez configuré `network_interface` avec le bon nom d'interface réseau
- [ ] Comprenez la différence entre services core (obligatoires) et optionnels
- [ ] Avez défini `kolla_internal_vip_address` avec l'IP de votre serveur
- [ ] Savez valider la syntaxe YAML de votre fichier globals.yml
- [ ] Avez activé Cinder avec le backend LVM si vous prévoyez d'utiliser des volumes

## Ressources

- [Kolla-Ansible globals.yml Reference](https://docs.openstack.org/kolla-ansible/latest/reference/)
- [Service Configuration](https://docs.openstack.org/kolla-ansible/latest/reference/deployment-and-evaluation-guide.html)
- [Network Configuration](https://docs.openstack.org/kolla-ansible/latest/admin/production-architecture-guide.html)

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-04-bootstrap-servers|Bootstrap des serveurs]]
