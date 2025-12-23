# Troubleshooting Compute OpenStack

## Introduction

Les problèmes compute dans OpenStack touchent Nova et ses interactions avec libvirt/KVM. Les symptômes courants incluent : échec de création d'instances, instances bloquées dans un état (BUILDING, ERROR), problèmes de migration, performances dégradées, ou hyperviseurs non disponibles. Le diagnostic nécessite d'explorer les logs Nova, l'état des hyperviseurs, et la configuration libvirt.

La nature distribuée de Nova (API, scheduler, conductor, compute) implique que les erreurs peuvent survenir à différents niveaux. Une erreur de scheduling n'a pas la même cause qu'une erreur au niveau du compute node. Les logs sont essentiels pour identifier le composant fautif.

Cette documentation fournit les techniques de troubleshooting pour les problèmes compute les plus fréquents, avec les commandes de diagnostic et les solutions éprouvées.

## Prérequis

- [[openstack-learning/01-concepts/01-04-nova-compute|Compréhension de l'architecture Nova]]
- Connaissance de libvirt/KVM et de la virtualisation
- Maîtrise des commandes virsh pour le debug
- Compréhension du scheduling et du placement dans Nova

## Points à Apprendre

### [[Diagnostic instances]]
### [[État des hyperviseurs]]
### [[Problèmes de scheduling]]
### [[Migrations]]
### [[Performance compute]]

## Architecture Nova

```mermaid
graph TD
    subgraph "Controller"
        API[nova-api]
        SCHED[nova-scheduler]
        COND[nova-conductor]
        PLACE[placement]
    end

    subgraph "Compute Nodes"
        COMP1[nova-compute 1]
        COMP2[nova-compute 2]
        LIB1[libvirt 1]
        LIB2[libvirt 2]
    end

    subgraph "Services"
        DB[(MariaDB)]
        MQ[RabbitMQ]
    end

    API --> MQ
    MQ --> SCHED
    SCHED --> PLACE
    SCHED --> MQ
    MQ --> COND
    COND --> DB
    MQ --> COMP1 & COMP2
    COMP1 --> LIB1
    COMP2 --> LIB2
```

## Diagnostic d'Instance

### Instance en Erreur

```bash
#!/bin/bash
# diagnose-instance.sh

source /etc/kolla/admin-openrc.sh
INSTANCE_ID=$1

echo "=== Instance Diagnostic ==="

# Informations générales
echo "=== General Info ==="
openstack server show ${INSTANCE_ID}

# Historique des actions
echo ""
echo "=== Action History ==="
openstack server event list ${INSTANCE_ID}

# Dernière action détaillée
LAST_EVENT=$(openstack server event list ${INSTANCE_ID} -f value -c "Request ID" | head -1)
openstack server event show ${INSTANCE_ID} ${LAST_EVENT}

# Console log
echo ""
echo "=== Console Log (last 50 lines) ==="
openstack console log show ${INSTANCE_ID} --lines 50

# Fault message
echo ""
echo "=== Fault Message ==="
openstack server show ${INSTANCE_ID} -f value -c fault

# Localisation
HYPERVISOR=$(openstack server show ${INSTANCE_ID} -f value -c "OS-EXT-SRV-ATTR:host")
echo "Hypervisor: ${HYPERVISOR}"
```

### Instance Bloquée BUILDING

```bash
# Vérifier le timeout
openstack server show ${INSTANCE_ID} -f value -c created
openstack server show ${INSTANCE_ID} -f value -c updated

# Logs nova-compute sur l'hyperviseur
HYPERVISOR=$(openstack server show ${INSTANCE_ID} -f value -c "OS-EXT-SRV-ATTR:host")
ssh ${HYPERVISOR} "docker logs nova_compute 2>&1 | grep ${INSTANCE_ID} | tail -50"

# Logs nova-conductor
docker logs nova_conductor 2>&1 | grep ${INSTANCE_ID} | tail -50

# Vérifier l'état libvirt
ssh ${HYPERVISOR} "docker exec nova_libvirt virsh list --all | grep -i ${INSTANCE_ID:0:8}"

# Reset si bloqué
openstack server set --state error ${INSTANCE_ID}
openstack server rebuild ${INSTANCE_ID}
```

### Instance en ERROR

```bash
# Message d'erreur
openstack server show ${INSTANCE_ID} -c fault -f yaml

# Logs détaillés
REQ_ID=$(openstack server event list ${INSTANCE_ID} -f value -c "Request ID" | head -1)
docker logs nova_api 2>&1 | grep "${REQ_ID}" | tail -20
docker logs nova_scheduler 2>&1 | grep "${REQ_ID}" | tail -20
docker logs nova_conductor 2>&1 | grep "${REQ_ID}" | tail -20

# Si erreur "No valid host found"
# Voir section Scheduling ci-dessous
```

## Troubleshooting Hyperviseurs

### Vérifier l'État

```bash
# Liste des hyperviseurs
openstack hypervisor list

# Détails d'un hyperviseur
openstack hypervisor show compute-01

# Services compute
openstack compute service list

# Statistiques
openstack hypervisor stats show

# Capacité par hyperviseur
openstack hypervisor list -c "Hypervisor Hostname" -c "vCPUs Used" -c "vCPUs" -c "Memory MB Used" -c "Memory MB" -c "State"
```

### Hyperviseur Down

```bash
HYPERVISOR="compute-01"

# Vérifier le service
openstack compute service list --host ${HYPERVISOR}

# Ping l'hyperviseur
ping -c3 ${HYPERVISOR}

# Vérifier le container nova-compute
ssh ${HYPERVISOR} "docker ps | grep nova_compute"
ssh ${HYPERVISOR} "docker logs nova_compute 2>&1 | tail -50"

# Vérifier RabbitMQ connectivity
ssh ${HYPERVISOR} "docker logs nova_compute 2>&1 | grep -i rabbit | tail -20"

# Vérifier libvirt
ssh ${HYPERVISOR} "docker exec nova_libvirt virsh version"
ssh ${HYPERVISOR} "docker logs nova_libvirt 2>&1 | tail -50"

# Redémarrer le service
ssh ${HYPERVISOR} "docker restart nova_compute"

# Forcer l'état si vraiment down
openstack compute service set --disable ${HYPERVISOR} nova-compute
openstack compute service set --enable ${HYPERVISOR} nova-compute
```

### Ressources Incohérentes

```bash
# Synchroniser le resource tracker
ssh ${HYPERVISOR} "docker exec nova_compute nova-manage cell_v2 update_cell"

# Forcer la mise à jour
openstack compute service set --disable --disable-reason "sync" ${HYPERVISOR} nova-compute
openstack compute service set --enable ${HYPERVISOR} nova-compute

# Vérifier Placement
openstack resource provider list
openstack resource provider show --allocations ${HYPERVISOR_UUID}

# Corriger les allocations orphelines
nova-manage placement heal_allocations
```

## Problèmes de Scheduling

### "No Valid Host Found"

```bash
#!/bin/bash
# debug-scheduling.sh

FLAVOR=$1
IMAGE=$2
NETWORK=$3

echo "=== Scheduling Debug ==="

# Vérifier les hyperviseurs disponibles
echo "Available hypervisors:"
openstack hypervisor list --matching enabled

# Vérifier les ressources
echo ""
echo "Resource usage:"
openstack hypervisor stats show

# Vérifier le flavor
echo ""
echo "Flavor requirements:"
openstack flavor show ${FLAVOR}

VCPUS=$(openstack flavor show ${FLAVOR} -f value -c vcpus)
RAM=$(openstack flavor show ${FLAVOR} -f value -c ram)
DISK=$(openstack flavor show ${FLAVOR} -f value -c disk)

echo "Required: ${VCPUS} vCPUs, ${RAM}MB RAM, ${DISK}GB disk"

# Vérifier chaque hyperviseur
echo ""
echo "Per-hypervisor capacity:"
for HV in $(openstack hypervisor list -f value -c "Hypervisor Hostname"); do
    FREE_VCPU=$(openstack hypervisor show ${HV} -f value -c vcpus_used)
    TOTAL_VCPU=$(openstack hypervisor show ${HV} -f value -c vcpus)
    FREE_RAM=$(openstack hypervisor show ${HV} -f value -c free_ram_mb)

    echo "${HV}: vCPUs ${FREE_VCPU}/${TOTAL_VCPU}, Free RAM: ${FREE_RAM}MB"
done

# Vérifier les filtres scheduler
echo ""
echo "Scheduler filters (check nova.conf):"
docker exec nova_scheduler grep -E "enabled_filters|available_filters" /etc/nova/nova.conf

# Logs scheduler
echo ""
echo "Scheduler logs for last failed attempt:"
docker logs nova_scheduler 2>&1 | grep -i "filter\|no valid host" | tail -20
```

### Problèmes d'Affinity/Anti-Affinity

```bash
# Vérifier les server groups
openstack server group list

# Détails d'un groupe
openstack server group show ${GROUP_ID}

# Membres d'un groupe
openstack server list --all-projects | grep ${GROUP_ID}

# Logs scheduler pour les hints
docker logs nova_scheduler 2>&1 | grep "scheduler_hints" | tail -20
```

## Problèmes de Migration

### Live Migration Échoue

```bash
INSTANCE_ID=$1
TARGET_HOST=$2

# Vérifier la compatibilité
openstack server show ${INSTANCE_ID} -c "OS-EXT-SRV-ATTR:host"

# Logs de migration
docker logs nova_compute 2>&1 | grep -i migration | tail -50

# Vérifier libvirt connectivity entre hosts
SOURCE=$(openstack server show ${INSTANCE_ID} -f value -c "OS-EXT-SRV-ATTR:host")
ssh ${SOURCE} "docker exec nova_libvirt virsh -c qemu+tcp://${TARGET_HOST}/system list"

# Vérifier la configuration libvirt
ssh ${SOURCE} "docker exec nova_libvirt cat /etc/libvirt/libvirtd.conf | grep -E 'listen|auth'"

# Vérifier le réseau de migration
ssh ${SOURCE} "ping -c3 ${TARGET_HOST}"

# Forcer l'annulation si bloqué
nova live-migration-abort ${INSTANCE_ID}
```

### Cold Migration / Resize

```bash
# État de la migration
openstack server migration list --server ${INSTANCE_ID}

# Confirmer ou annuler
openstack server resize confirm ${INSTANCE_ID}
# ou
openstack server resize revert ${INSTANCE_ID}

# Logs
docker logs nova_conductor 2>&1 | grep -i resize | tail -50
```

## Problèmes Libvirt/KVM

```bash
HYPERVISOR=$1

# État libvirt
ssh ${HYPERVISOR} "docker exec nova_libvirt virsh list --all"

# Capacités
ssh ${HYPERVISOR} "docker exec nova_libvirt virsh capabilities"

# Dominfo d'une instance
ssh ${HYPERVISOR} "docker exec nova_libvirt virsh dominfo ${INSTANCE_NAME}"

# Console d'une instance
ssh ${HYPERVISOR} "docker exec nova_libvirt virsh console ${INSTANCE_NAME}"

# Logs libvirt
ssh ${HYPERVISOR} "docker logs nova_libvirt 2>&1 | tail -100"

# Vérifier QEMU
ssh ${HYPERVISOR} "docker exec nova_libvirt qemu-system-x86_64 --version"

# Vérifier les erreurs
ssh ${HYPERVISOR} "docker exec nova_libvirt cat /var/log/libvirt/qemu/${INSTANCE_NAME}.log 2>/dev/null | tail -50"
```

## Diagramme de Troubleshooting

```mermaid
flowchart TD
    START[Instance Error] --> GET_FAULT[Get Fault Message]

    GET_FAULT --> TYPE{Error Type?}

    TYPE --> |No valid host| SCHED[Check Scheduler]
    TYPE --> |Build failed| BUILD[Check Compute]
    TYPE --> |Network error| NET[Check Neutron]
    TYPE --> |Storage error| STOR[Check Cinder/Glance]

    SCHED --> CHECK_CAPACITY{Resources Available?}
    CHECK_CAPACITY --> |No| ADD_CAPACITY[Add compute nodes]
    CHECK_CAPACITY --> |Yes| CHECK_FILTERS{Filters OK?}
    CHECK_FILTERS --> |No| FIX_FILTERS[Adjust filters]
    CHECK_FILTERS --> |Yes| CHECK_PLACEMENT[Check Placement]

    BUILD --> CHECK_LIBVIRT{Libvirt OK?}
    CHECK_LIBVIRT --> |No| FIX_LIBVIRT[Restart libvirt]
    CHECK_LIBVIRT --> |Yes| CHECK_IMAGE{Image OK?}
    CHECK_IMAGE --> |No| FIX_IMAGE[Re-download image]
    CHECK_IMAGE --> |Yes| CHECK_DISK{Disk space?}
```

## Scripts de Maintenance

### Nettoyer les Instances Orphelines

```bash
#!/bin/bash
# cleanup-orphan-instances.sh

source /etc/kolla/admin-openrc.sh

# Instances en ERROR depuis plus de 24h
OLD_ERRORS=$(openstack server list --all-projects --status ERROR -f value -c ID -c Created | \
    while read ID CREATED; do
        if [ $(date -d "${CREATED}" +%s) -lt $(date -d "24 hours ago" +%s) ]; then
            echo ${ID}
        fi
    done)

for INST in ${OLD_ERRORS}; do
    echo "Cleaning up: ${INST}"
    openstack server delete ${INST} --force
done
```

### Reset Instance State

```bash
#!/bin/bash
# reset-instance-state.sh

INSTANCE_ID=$1
source /etc/kolla/admin-openrc.sh

# Reset to error then delete task
nova reset-state --active ${INSTANCE_ID}

# Si ça ne marche pas, forcer à error puis rebuild
openstack server set --state error ${INSTANCE_ID}
openstack server rebuild ${INSTANCE_ID}
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "No valid host found" | Pas de capacité | Vérifier hyperviseurs/quotas |
| "Build aborted" | Timeout | Augmenter timeout, vérifier réseau |
| "Unrescue failed" | État incohérent | Reset state |
| "Live migration failed" | libvirt connectivity | Vérifier firewall/ports |
| "Image too large" | Espace disque | Nettoyer _base, augmenter disk |

## Checkpoint

- [ ] Je comprends l'architecture distribuée de Nova (API, scheduler, conductor, compute)
- [ ] Je sais diagnostiquer les instances en état ERROR ou bloquées
- [ ] Je maîtrise le troubleshooting des hyperviseurs et de leurs capacités
- [ ] Je peux résoudre les problèmes de scheduling (no valid host)
- [ ] Je sais débugger les migrations (live migration et cold migration)

## Ressources

- [Nova Troubleshooting](https://docs.openstack.org/nova/latest/admin/troubleshooting.html)
- [Libvirt Debugging](https://wiki.libvirt.org/page/Debugging)
- [Nova Admin Guide](https://docs.openstack.org/nova/latest/admin/index.html)

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-08-troubleshooting-stockage]]
