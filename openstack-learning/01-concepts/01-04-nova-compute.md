# Nova - Service Compute

## Introduction

Nova est le cœur computationnel d'OpenStack, responsable de la gestion du cycle de vie complet des instances (machines virtuelles). C'est le service le plus complexe de la plateforme, composé de multiples sous-services qui communiquent via une file de messages. Nova orchestre la création, le démarrage, l'arrêt, la migration et la suppression des VMs.

Nova ne virtualise pas directement : il s'appuie sur des hyperviseurs comme KVM/QEMU (le plus courant), VMware, Hyper-V, ou même des conteneurs. Sur un déploiement Kolla-Ansible typique avec KVM, Nova interagit avec libvirt pour contrôler les VMs. Le service Nova Compute tourne sur chaque nœud hyperviseur et rapporte l'état des instances au control plane.

Le processus de création d'une instance implique plusieurs composants Nova : l'API reçoit la requête, le Scheduler choisit le meilleur nœud de calcul, le Conductor orchestre les appels aux autres services (Glance, Neutron, Cinder), et le Compute crée effectivement la VM via l'hyperviseur. Comprendre ce flux est essentiel pour diagnostiquer les problèmes de provisioning.

## Prérequis

- [[01-concepts/01-03-keystone-identite|Keystone]] - Authentification et gestion des projets

## Points à Apprendre

### [[Composants Nova]]
- Nova API, Scheduler, Conductor, Compute
- Nova VNC Proxy, Metadata, Serialproxy
- Interaction avec libvirt

### [[Flavors]]
- Définition et création
- vCPU, RAM, disque
- Extra specs et metadata

### [[Instances lifecycle]]
- États possibles (ACTIVE, BUILD, ERROR...)
- Actions (start, stop, reboot, resize...)
- Rescue mode

### [[Scheduler et Placement]]
- Filtres et poids
- Resource providers
- Traits et aggregates

### [[Migration]]
- Live migration vs cold migration
- Prérequis (shared storage)
- Evacuation

## Architecture Nova

```mermaid
graph TB
    subgraph "Control Plane"
        API[Nova API<br>:8774]
        SCHED[Nova Scheduler]
        COND[Nova Conductor]
        CONSOLE[Nova NoVNCProxy<br>:6080]
        META[Nova Metadata<br>:8775]
    end

    subgraph "Message Queue"
        RABBIT[RabbitMQ]
    end

    subgraph "Compute Node 1"
        COMP1[Nova Compute]
        LIBVIRT1[libvirtd]
        KVM1[KVM]
        VM1[VMs...]
    end

    subgraph "Compute Node 2"
        COMP2[Nova Compute]
        LIBVIRT2[libvirtd]
        KVM2[KVM]
        VM2[VMs...]
    end

    API --> RABBIT
    SCHED --> RABBIT
    COND --> RABBIT
    COMP1 --> RABBIT
    COMP2 --> RABBIT

    COMP1 --> LIBVIRT1 --> KVM1 --> VM1
    COMP2 --> LIBVIRT2 --> KVM2 --> VM2

    CONSOLE --> VM1
    CONSOLE --> VM2
```

## Flux de Création d'Instance

```mermaid
sequenceDiagram
    participant Client
    participant API as Nova API
    participant Conductor
    participant Scheduler
    participant Placement
    participant Glance
    participant Neutron
    participant Compute
    participant Libvirt

    Client->>API: POST /servers
    API->>API: Valider requête

    API->>Conductor: build_instance (RPC)

    Conductor->>Scheduler: select_destinations
    Scheduler->>Placement: GET /allocation_candidates
    Placement-->>Scheduler: Liste de compute nodes

    Scheduler->>Scheduler: Appliquer filtres
    Scheduler->>Scheduler: Calculer poids
    Scheduler-->>Conductor: compute_node_1 sélectionné

    Conductor->>Placement: Claim resources
    Conductor->>Glance: GET image
    Conductor->>Neutron: Create port

    Conductor->>Compute: build_and_run_instance (RPC)

    Compute->>Compute: Préparer instance
    Compute->>Libvirt: Définir VM (XML)
    Libvirt->>Libvirt: Créer disque
    Libvirt->>Libvirt: Configurer réseau
    Libvirt->>Libvirt: Démarrer VM

    Compute-->>Client: Instance ACTIVE
```

## Commandes Essentielles

### Gestion des instances

```bash
# Lister les instances
openstack server list
openstack server list --all-projects  # Admin seulement

# Créer une instance
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --key-name my-keypair \
  --security-group default \
  my-instance

# Avec user-data (cloud-init)
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --key-name my-keypair \
  --user-data cloud-init.yaml \
  my-instance

# Détails d'une instance
openstack server show my-instance

# Console log
openstack console log show my-instance

# Console VNC
openstack console url show my-instance
```

### Actions sur les instances

```bash
# Arrêter
openstack server stop my-instance

# Démarrer
openstack server start my-instance

# Redémarrer (soft/hard)
openstack server reboot my-instance
openstack server reboot --hard my-instance

# Suspendre (RAM sur disque)
openstack server suspend my-instance
openstack server resume my-instance

# Mettre en pause (RAM conservée)
openstack server pause my-instance
openstack server unpause my-instance

# Supprimer
openstack server delete my-instance

# Forcer suppression
openstack server delete --force my-instance
```

### Flavors

```bash
# Lister les flavors
openstack flavor list

# Créer un flavor
openstack flavor create \
  --vcpus 2 \
  --ram 4096 \
  --disk 40 \
  --ephemeral 0 \
  --public \
  m1.medium

# Flavor avec extra specs
openstack flavor create \
  --vcpus 4 \
  --ram 8192 \
  --disk 80 \
  --property hw:cpu_policy=dedicated \
  --property hw:mem_page_size=large \
  m1.performance

# Voir les extra specs
openstack flavor show m1.performance -c properties
```

### Services Compute

```bash
# État des services Nova
openstack compute service list

# Désactiver un compute (maintenance)
openstack compute service set --disable \
  --disable-reason "Hardware maintenance" \
  compute-node-1 nova-compute

# Réactiver
openstack compute service set --enable compute-node-1 nova-compute
```

## États des Instances

```mermaid
stateDiagram-v2
    [*] --> BUILD: create
    BUILD --> ACTIVE: success
    BUILD --> ERROR: failure

    ACTIVE --> SHUTOFF: stop
    ACTIVE --> PAUSED: pause
    ACTIVE --> SUSPENDED: suspend
    ACTIVE --> SHELVED: shelve
    ACTIVE --> REBOOT: reboot
    ACTIVE --> RESIZE: resize
    ACTIVE --> MIGRATING: migrate

    SHUTOFF --> ACTIVE: start
    PAUSED --> ACTIVE: unpause
    SUSPENDED --> ACTIVE: resume
    SHELVED --> ACTIVE: unshelve
    REBOOT --> ACTIVE: complete
    RESIZE --> VERIFY_RESIZE: complete
    VERIFY_RESIZE --> ACTIVE: confirm
    VERIFY_RESIZE --> ACTIVE: revert
    MIGRATING --> ACTIVE: complete

    ERROR --> ACTIVE: rebuild

    ACTIVE --> DELETED: delete
    SHUTOFF --> DELETED: delete
    ERROR --> DELETED: delete
```

## Scheduler et Filtres

```mermaid
graph TD
    subgraph "Scheduler Pipeline"
        REQ[Request:<br>2 vCPU, 4GB RAM]

        subgraph "Filtres (élimination)"
            F1[AvailabilityZoneFilter]
            F2[ComputeCapabilitiesFilter]
            F3[ImagePropertiesFilter]
            F4[ServerGroupFilter]
        end

        subgraph "Poids (classement)"
            W1[RAMWeigher]
            W2[DiskWeigher]
            W3[MetricsWeigher]
        end

        RESULT[Node sélectionné]
    end

    subgraph "Compute Nodes"
        N1[Node 1<br>16 vCPU, 32GB<br>Score: 0.8]
        N2[Node 2<br>8 vCPU, 16GB<br>Score: 0.5]
        N3[Node 3<br>Disabled]
    end

    REQ --> F1 --> F2 --> F3 --> F4
    F4 --> N1
    F4 --> N2
    F4 -.->|Filtré| N3

    N1 --> W1
    N2 --> W1
    W1 --> W2 --> W3 --> RESULT

    RESULT --> N1
```

## Migration d'Instances

```bash
# Cold migration (instance arrêtée)
openstack server migrate my-instance
openstack server resize --confirm my-instance

# Live migration (instance en cours)
openstack server migrate --live-migration my-instance

# Live migration vers un host spécifique
openstack server migrate --live-migration \
  --host compute-node-2 \
  my-instance

# Évacuation (node en panne)
openstack server evacuate my-instance --host compute-node-2
```

```mermaid
sequenceDiagram
    participant Admin
    participant Nova
    participant Source as Compute Source
    participant Dest as Compute Dest
    participant Libvirt

    Admin->>Nova: migrate --live-migration

    Nova->>Source: Préparer migration
    Nova->>Dest: Préparer réception

    Source->>Dest: Pré-copie mémoire
    Note over Source,Dest: Itérations de synchro RAM

    Source->>Dest: Migration finale
    Source->>Source: Arrêter VM source

    Dest->>Libvirt: Démarrer VM
    Dest-->>Admin: Migration terminée
```

## Configuration Nova (Kolla)

```yaml
# /etc/kolla/config/nova.conf
[DEFAULT]
# CPU overcommit ratio
cpu_allocation_ratio = 4.0

# RAM overcommit ratio
ram_allocation_ratio = 1.0

# Disk overcommit ratio
disk_allocation_ratio = 1.0

[libvirt]
virt_type = kvm
cpu_mode = host-passthrough

[scheduler]
# Filtres actifs
enabled_filters = AvailabilityZoneFilter,ComputeFilter,ComputeCapabilitiesFilter,ImagePropertiesFilter,ServerGroupAntiAffinityFilter,ServerGroupAffinityFilter
```

## Erreurs Courantes à Éviter

| Erreur | Message | Solution |
|--------|---------|----------|
| Pas de ressources | "No valid host was found" | Vérifier Placement, quotas, filtres |
| Image incompatible | "Image is unacceptable" | Vérifier format image, hw properties |
| Network invalide | "Network not found" | Vérifier le réseau existe dans le projet |
| Keypair manquant | "Keypair not found" | Créer la keypair avant |
| Quota dépassé | "Quota exceeded" | Augmenter les quotas |
| Hyperviseur down | "Compute service disabled" | Vérifier nova-compute |

## Diagnostic

```bash
# Pourquoi "No valid host" ?
nova-manage placement heal_allocations
openstack resource provider list
openstack resource provider inventory list <provider-uuid>

# Logs Nova
docker logs nova_api
docker logs nova_scheduler
docker logs nova_compute

# État détaillé instance
openstack server show my-instance -c fault
```

## Ressources

- [Nova Documentation](https://docs.openstack.org/nova/latest/)
- [Nova API Reference](https://docs.openstack.org/api-ref/compute/)
- [Scheduler Filters](https://docs.openstack.org/nova/latest/admin/scheduling.html)
- [Live Migration](https://docs.openstack.org/nova/latest/admin/live-migration.html)

## Automatisation

### Script de vérification Nova

```bash
#!/bin/bash
set -euo pipefail

echo "==> Vérification de Nova (Compute)"

# Source credentials
source /etc/kolla/admin-openrc.sh

# Vérifier les services Nova
echo ""
echo "1. Services Nova:"
openstack compute service list -f table

# Compter les services actifs
SERVICES_UP=$(openstack compute service list -f value -c State | grep -c "up" || echo "0")
SERVICES_TOTAL=$(openstack compute service list -f value | wc -l)
echo "✓ ${SERVICES_UP}/${SERVICES_TOTAL} services actifs"

# Vérifier les hypervisors
echo ""
echo "2. Hyperviseurs disponibles:"
openstack hypervisor list -f table
HYPERVISOR_COUNT=$(openstack hypervisor list -f value | wc -l)
echo "✓ ${HYPERVISOR_COUNT} hyperviseur(s)"

# Statistiques des hyperviseurs
if [ "$HYPERVISOR_COUNT" -gt 0 ]; then
  echo ""
  echo "3. Statistiques de capacité:"
  openstack hypervisor stats show -f table
fi

# Vérifier les flavors
echo ""
echo "4. Flavors disponibles:"
openstack flavor list -f table
FLAVOR_COUNT=$(openstack flavor list -f value | wc -l)
echo "✓ ${FLAVOR_COUNT} flavor(s) configuré(s)"

# Vérifier les instances
echo ""
echo "5. Instances en cours d'exécution:"
INSTANCE_COUNT=$(openstack server list --all-projects -f value | wc -l)
echo "✓ ${INSTANCE_COUNT} instance(s) active(s)"

if [ "$INSTANCE_COUNT" -gt 0 ]; then
  openstack server list --all-projects -f table
fi

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Nova: ${HYPERVISOR_COUNT} hyperviseur(s), ${FLAVOR_COUNT} flavor(s), ${INSTANCE_COUNT} instance(s)"
```

> **Note** : Ce script vérifie que tous les services Nova sont opérationnels, liste les hyperviseurs disponibles et affiche les statistiques de capacité.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je comprends le rôle de chaque composant Nova (API, Scheduler, Conductor, Compute)
- [ ] Je sais créer des flavors avec différentes configurations de ressources
- [ ] Je comprends le flux complet de création d'une instance
- [ ] Je connais les différents états d'une instance (ACTIVE, SHUTOFF, ERROR, etc.)
- [ ] J'ai testé les opérations de base : créer, arrêter, démarrer, supprimer une instance

---

**Prochaine étape** : [[01-concepts/01-05-neutron-reseau|Neutron - Service Réseau]]
