# Architecture OpenStack - Vue d'Ensemble

## Introduction

OpenStack est une plateforme cloud open-source composée de nombreux services indépendants mais interconnectés. Comprendre cette architecture est fondamental avant de déployer ou d'utiliser OpenStack. Contrairement aux clouds publics où l'infrastructure est abstraite, OpenStack vous expose à la complexité sous-jacente, ce qui est à la fois sa force (flexibilité totale) et son défi (courbe d'apprentissage).

L'architecture d'OpenStack suit le modèle "shared-nothing" : chaque service est autonome, communique via des APIs REST, et utilise une base de données et un système de messaging dédiés. Cette conception permet une scalabilité horizontale et une résilience aux pannes, mais implique de comprendre les dépendances entre services pour diagnostiquer les problèmes.

Les services OpenStack sont organisés en couches : les services d'infrastructure (compute, storage, network), les services de support (identity, image, placement), et les services optionnels (orchestration, containers, bare-metal). Pour un déploiement minimal fonctionnel, seuls 6 services sont absolument nécessaires : Keystone, Glance, Placement, Nova, Neutron, et optionnellement Horizon pour l'interface web.

## Prérequis

Avant de commencer cette section, vous devez avoir complété la Phase 0 :
- [[00-01-hetzner-serveurs-dedies|Serveurs dédiés Hetzner]] - Commande et configuration des serveurs
- [[00-02-reseau-vswitch|Réseau et vSwitch]] - Concepts réseau Hetzner
- [[00-03-installation-os|Installation OS]] - Debian/Ubuntu configuré
- [[00-04-preparation-kolla|Préparation pour Kolla-Ansible]] - Prérequis système

## Points à Apprendre

### [[Services Core OpenStack]]
- Les 6 services indispensables
- Leur rôle et responsabilités
- Dépendances entre services

### [[Communication inter-services]]
- API REST et endpoints
- Message queue (RabbitMQ)
- Base de données (MariaDB/MySQL)

### [[Topologie de déploiement]]
- All-in-one vs Multi-node
- Control plane vs Compute nodes
- Haute disponibilité

### [[Versioning et releases]]
- Cycle de release (6 mois)
- Stratégie SLURP (Skip Level Upgrade)
- Microversions API

## Architecture Globale

```mermaid
graph TB
    subgraph "Clients"
        CLI[OpenStack CLI]
        HORIZON[Horizon Dashboard]
        TERRAFORM[Terraform]
        API_CLIENT[API Clients]
    end

    subgraph "API Layer"
        KEYSTONE_API[Keystone API<br>:5000]
        NOVA_API[Nova API<br>:8774]
        NEUTRON_API[Neutron API<br>:9696]
        GLANCE_API[Glance API<br>:9292]
        CINDER_API[Cinder API<br>:8776]
        PLACEMENT_API[Placement API<br>:8778]
    end

    subgraph "Message Queue"
        RABBIT[RabbitMQ<br>:5672]
    end

    subgraph "Database"
        MARIADB[(MariaDB<br>:3306)]
    end

    subgraph "Compute Services"
        NOVA_SCHED[Nova Scheduler]
        NOVA_COND[Nova Conductor]
        NOVA_COMP[Nova Compute]
    end

    subgraph "Network Services"
        NEUTRON_SRV[Neutron Server]
        NEUTRON_AGENT[OVS Agent]
        NEUTRON_L3[L3 Agent]
        NEUTRON_DHCP[DHCP Agent]
    end

    subgraph "Storage Services"
        GLANCE_REG[Glance Registry]
        CINDER_SCHED[Cinder Scheduler]
        CINDER_VOL[Cinder Volume]
    end

    CLI --> KEYSTONE_API
    HORIZON --> KEYSTONE_API
    TERRAFORM --> KEYSTONE_API
    API_CLIENT --> KEYSTONE_API

    KEYSTONE_API --> MARIADB

    NOVA_API --> RABBIT
    NOVA_API --> MARIADB
    NOVA_SCHED --> RABBIT
    NOVA_COND --> RABBIT
    NOVA_COMP --> RABBIT

    NEUTRON_API --> RABBIT
    NEUTRON_API --> MARIADB
    NEUTRON_SRV --> RABBIT

    GLANCE_API --> MARIADB
    CINDER_API --> RABBIT
    CINDER_API --> MARIADB
```

## Flux de Création d'une Instance

```mermaid
sequenceDiagram
    participant User
    participant Keystone
    participant Nova API
    participant Placement
    participant Scheduler
    participant Conductor
    participant Compute
    participant Neutron
    participant Glance

    User->>Keystone: 1. Authentification
    Keystone-->>User: Token

    User->>Nova API: 2. POST /servers (avec token)
    Nova API->>Nova API: Valider requête

    Nova API->>Placement: 3. Trouver ressources
    Placement-->>Nova API: Candidats disponibles

    Nova API->>Scheduler: 4. Scheduler instance
    Scheduler->>Placement: Vérifier ressources
    Scheduler->>Conductor: 5. Build instance

    Conductor->>Glance: 6. Récupérer image
    Glance-->>Conductor: Image URL

    Conductor->>Neutron: 7. Créer port réseau
    Neutron-->>Conductor: Port créé

    Conductor->>Compute: 8. Spawn instance
    Compute->>Compute: Créer VM (libvirt/KVM)

    Compute-->>User: 9. Instance ACTIVE
```

## Services Détaillés

| Service | Nom de code | Port | Rôle |
|---------|-------------|------|------|
| Identity | Keystone | 5000 | Authentification, autorisation, catalogue |
| Compute | Nova | 8774 | Gestion des instances (VMs) |
| Network | Neutron | 9696 | Réseaux virtuels, routage, security groups |
| Image | Glance | 9292 | Stockage et gestion des images |
| Block Storage | Cinder | 8776 | Volumes persistants |
| Placement | Placement | 8778 | Inventaire des ressources |
| Dashboard | Horizon | 80/443 | Interface web |
| Orchestration | Heat | 8004 | Templates d'infrastructure |

## Composants Internes

### Message Queue (RabbitMQ)

```mermaid
graph LR
    subgraph "RabbitMQ"
        EXCHANGE[Exchange]
        Q_NOVA[Queue Nova]
        Q_NEUTRON[Queue Neutron]
        Q_CINDER[Queue Cinder]
    end

    NOVA_API[Nova API] -->|Publish| EXCHANGE
    EXCHANGE --> Q_NOVA
    EXCHANGE --> Q_NEUTRON
    EXCHANGE --> Q_CINDER

    Q_NOVA --> NOVA_COMPUTE[Nova Compute]
    Q_NEUTRON --> NEUTRON_AGENT[Neutron Agent]
    Q_CINDER --> CINDER_VOLUME[Cinder Volume]
```

### Base de Données

```mermaid
erDiagram
    KEYSTONE ||--o{ PROJECTS : contains
    KEYSTONE ||--o{ USERS : contains
    PROJECTS ||--o{ INSTANCES : owns
    PROJECTS ||--o{ NETWORKS : owns
    PROJECTS ||--o{ VOLUMES : owns

    INSTANCES ||--o{ PORTS : has
    INSTANCES }|--|| FLAVORS : uses
    INSTANCES }|--|| IMAGES : boots_from
    VOLUMES }|--o| INSTANCES : attached_to
```

## Topologies de Déploiement

### All-in-One (Lab/Dev)

```mermaid
graph TB
    subgraph "Single Node"
        subgraph "Control Plane"
            API[APIs]
            DB[Database]
            MQ[Message Queue]
        end

        subgraph "Compute"
            NOVA_C[Nova Compute]
            LIBVIRT[Libvirt/KVM]
        end

        subgraph "Network"
            OVS[Open vSwitch]
            AGENTS[Network Agents]
        end

        subgraph "Storage"
            LVM[LVM Backend]
        end

        subgraph "VMs"
            VM1[Instance 1]
            VM2[Instance 2]
        end
    end

    API --> NOVA_C
    NOVA_C --> LIBVIRT
    LIBVIRT --> VM1
    LIBVIRT --> VM2
    OVS --> VM1
    OVS --> VM2
    LVM --> VM1
    LVM --> VM2
```

### Multi-Node (Production)

```mermaid
graph TB
    subgraph "Control Plane (3 nodes HA)"
        CTRL1[Controller 1]
        CTRL2[Controller 2]
        CTRL3[Controller 3]
        VIP[VIP HAProxy]
    end

    subgraph "Compute Nodes"
        COMP1[Compute 1<br>Nova + KVM]
        COMP2[Compute 2<br>Nova + KVM]
        COMP3[Compute N<br>Nova + KVM]
    end

    subgraph "Storage Nodes"
        STOR1[Storage 1<br>Ceph OSD]
        STOR2[Storage 2<br>Ceph OSD]
        STOR3[Storage 3<br>Ceph OSD]
    end

    VIP --> CTRL1
    VIP --> CTRL2
    VIP --> CTRL3

    CTRL1 --> COMP1
    CTRL1 --> COMP2
    CTRL1 --> COMP3

    COMP1 --> STOR1
    COMP2 --> STOR2
    COMP3 --> STOR3
```

## Versions OpenStack

| Version | Nom | Date | Support |
|---------|-----|------|---------|
| 2025.2 | Flamingo | Oct 2025 | SLURP |
| 2025.1 | Epoxy | Apr 2025 | Standard |
| 2024.2 | Dalmatian | Oct 2024 | SLURP |
| 2024.1 | Caracal | Apr 2024 | Standard |
| 2023.2 | Bobcat | Oct 2023 | SLURP |

> **SLURP** (Skip Level Upgrade Release Process) : Versions avec support étendu, permettant des upgrades directs de SLURP à SLURP.

## Erreurs Courantes à Éviter

| Erreur | Conséquence | Solution |
|--------|-------------|----------|
| Ignorer Placement | "No valid host found" | Toujours vérifier placement-status |
| Négliger le message queue | Services désynchronisés | Monitorer RabbitMQ |
| Base de données surchargée | Latence API | Connection pooling, replicas |
| Endpoints mal configurés | Erreurs d'authentification | Vérifier keystone endpoint list |
| Microversions incompatibles | Appels API échouent | Spécifier la microversion |

## Commandes de Diagnostic

```bash
# Vérifier les services
openstack service list

# État des endpoints
openstack endpoint list

# Services Nova
openstack compute service list

# Agents Neutron
openstack network agent list

# Ressources Placement
openstack resource provider list
```

## Ressources

- [OpenStack Architecture Design Guide](https://docs.openstack.org/arch-design/)
- [OpenStack Services Overview](https://www.openstack.org/software/project-navigator/)
- [Release Schedule](https://releases.openstack.org/)
- [API Reference](https://docs.openstack.org/api-quick-start/)

## Automatisation

### Script de vérification des services OpenStack

```bash
#!/bin/bash
set -euo pipefail

# Vérification des services OpenStack running
echo "==> Vérification de l'architecture OpenStack"

# Source des credentials admin
if [ -f /etc/kolla/admin-openrc.sh ]; then
  source /etc/kolla/admin-openrc.sh
else
  echo "ERREUR: /etc/kolla/admin-openrc.sh non trouvé"
  exit 1
fi

# Vérifier les services
echo ""
echo "1. Services enregistrés dans Keystone:"
openstack service list -f table

# Vérifier les endpoints
echo ""
echo "2. Endpoints disponibles:"
openstack endpoint list -f table

# Vérifier les services Nova
echo ""
echo "3. Services Nova:"
openstack compute service list -f table

# Vérifier les agents Neutron
echo ""
echo "4. Agents Neutron:"
openstack network agent list -f table

# Vérifier Placement
echo ""
echo "5. Resource Providers (Placement):"
openstack resource provider list -f table

# Résumé
echo ""
echo "==> Vérification terminée avec succès"
echo "Tous les services core OpenStack sont opérationnels"
```

> **Note** : Ce script vérifie que tous les services core d'OpenStack (Keystone, Nova, Neutron, Glance, Cinder, Placement) sont correctement démarrés et enregistrés dans le catalogue de services.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je comprends la différence entre les services core et optionnels d'OpenStack
- [ ] Je sais identifier les composants d'infrastructure (Nova, Neutron, Cinder) et de support (Keystone, Placement)
- [ ] Je comprends le flux de création d'une instance et les services impliqués
- [ ] Je connais la différence entre un déploiement all-in-one et multi-node
- [ ] Je sais interpréter la sortie des commandes de diagnostic (service list, endpoint list)

---

**Prochaine étape** : [[01-concepts/01-02-api-rest-principes|API REST OpenStack - Principes et Utilisation]]
