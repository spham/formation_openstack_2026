# Troubleshooting Stockage OpenStack

## Introduction

Les problèmes de stockage dans OpenStack touchent principalement Cinder (block storage), Glance (images), et le backend de stockage (LVM, Ceph, NFS). Les symptômes courants incluent : échec de création de volumes, volumes bloqués en état "creating" ou "deleting", attachement/détachement qui échoue, et performances dégradées.

Le diagnostic dépend fortement du backend utilisé. Un problème LVM nécessite de vérifier les volumes groups et l'espace disponible, tandis qu'un problème Ceph implique la santé du cluster. Cette documentation couvre les techniques de troubleshooting pour les backends les plus courants.

## Prérequis

- [[openstack-learning/01-concepts/01-06-cinder-stockage|Compréhension de l'architecture Cinder]]
- [[openstack-learning/01-concepts/01-07-glance-images|Compréhension de Glance]]
- Connaissance de LVM, Ceph RBD ou du backend de stockage utilisé
- Maîtrise des commandes de diagnostic de stockage

## Points à Apprendre

### [[Diagnostic Cinder]]
### [[Backend LVM]]
### [[Backend Ceph]]
### [[Problèmes Glance]]
### [[Attachement volumes]]

## Architecture Stockage

```mermaid
graph TD
    subgraph "Services"
        CINDER_API[cinder-api]
        CINDER_SCHED[cinder-scheduler]
        CINDER_VOL[cinder-volume]
        GLANCE_API[glance-api]
    end

    subgraph "Backends"
        LVM[LVM]
        CEPH[Ceph RBD]
        NFS[NFS]
        SWIFT[Swift]
    end

    subgraph "Consumers"
        NOVA[Nova Compute]
        INSTANCES[Instances]
    end

    CINDER_API --> CINDER_SCHED --> CINDER_VOL
    CINDER_VOL --> LVM & CEPH & NFS
    GLANCE_API --> SWIFT & CEPH

    NOVA --> CINDER_API
    INSTANCES --> |iSCSI/RBD| LVM & CEPH
```

## Diagnostic Cinder

### État des Services

```bash
#!/bin/bash
# cinder-health-check.sh

source /etc/kolla/admin-openrc.sh

echo "=== Cinder Services ==="
openstack volume service list

echo ""
echo "=== Volume Backends ==="
cinder get-pools --detail

echo ""
echo "=== Volumes in Error ==="
openstack volume list --all-projects --status error

echo ""
echo "=== Volumes Creating (stuck?) ==="
openstack volume list --all-projects --status creating

echo ""
echo "=== Snapshots in Error ==="
openstack volume snapshot list --all-projects --status error
```

### Volume Bloqué

```bash
VOLUME_ID=$1

# État du volume
openstack volume show ${VOLUME_ID}

# Historique des actions
# Pas d'équivalent direct, checker les logs

# Logs cinder-volume
docker logs cinder_volume 2>&1 | grep ${VOLUME_ID} | tail -50

# Logs cinder-scheduler
docker logs cinder_scheduler 2>&1 | grep ${VOLUME_ID} | tail -20

# Reset state
cinder reset-state --state available ${VOLUME_ID}

# Ou forcer la suppression
cinder reset-state --state error ${VOLUME_ID}
openstack volume delete ${VOLUME_ID} --force
```

### Création Échoue

```bash
# Vérifier la capacité
cinder get-pools --detail

# Vérifier le quota
openstack quota show ${PROJECT_ID}

# Logs détaillés
docker logs cinder_volume 2>&1 | grep -i error | tail -50

# Vérifier le backend spécifique (voir sections suivantes)
```

## Troubleshooting LVM

```bash
# Vérifier le Volume Group
docker exec cinder_volume vgs

# Espace disponible
docker exec cinder_volume vgs -o +vg_free

# Liste des Logical Volumes
docker exec cinder_volume lvs

# Vérifier un volume spécifique
docker exec cinder_volume lvdisplay /dev/cinder-volumes/volume-${VOLUME_ID}

# Vérifier l'iSCSI target
docker exec cinder_volume targetcli ls

# Sessions iSCSI actives
docker exec cinder_volume iscsiadm -m session

# Problème de thin pool
docker exec cinder_volume lvs -o +data_percent,metadata_percent

# Extend thin pool si nécessaire
docker exec cinder_volume lvextend -L +50G cinder-volumes/cinder-volumes-pool
```

### Volumes LVM Orphelins

```bash
#!/bin/bash
# cleanup-orphan-lvm.sh

# Liste des volumes Cinder
CINDER_VOLS=$(openstack volume list --all-projects -f value -c ID)

# Liste des LVs
docker exec cinder_volume lvs --noheadings -o lv_name | grep "volume-" | while read LV; do
    VOL_ID=$(echo ${LV} | sed 's/volume-//')
    if ! echo "${CINDER_VOLS}" | grep -q ${VOL_ID}; then
        echo "Orphan LV found: ${LV}"
        # docker exec cinder_volume lvremove -f cinder-volumes/${LV}
    fi
done
```

## Troubleshooting Ceph

```bash
# Santé du cluster
docker exec ceph_mon ceph status
docker exec ceph_mon ceph health detail

# État des OSDs
docker exec ceph_mon ceph osd tree
docker exec ceph_mon ceph osd stat

# Pools
docker exec ceph_mon ceph osd pool ls detail

# Espace utilisé
docker exec ceph_mon ceph df

# Images RBD (volumes Cinder)
docker exec ceph_mon rbd ls volumes

# Info sur un volume
docker exec ceph_mon rbd info volumes/volume-${VOLUME_ID}

# Watchers (qui utilise le volume)
docker exec ceph_mon rbd status volumes/volume-${VOLUME_ID}

# Si volume bloqué par un watcher mort
docker exec ceph_mon rbd lock list volumes/volume-${VOLUME_ID}
docker exec ceph_mon rbd lock remove volumes/volume-${VOLUME_ID} ${LOCK_ID} ${LOCKER}
```

### Problèmes Ceph Courants

```bash
# PGs degraded/undersized
docker exec ceph_mon ceph health detail
docker exec ceph_mon ceph pg stat

# Identifier les PGs problématiques
docker exec ceph_mon ceph pg dump_stuck stale
docker exec ceph_mon ceph pg dump_stuck inactive
docker exec ceph_mon ceph pg dump_stuck unclean

# Recovery en cours
docker exec ceph_mon ceph -s
docker exec ceph_mon ceph progress

# Slow OSD
docker exec ceph_mon ceph osd perf

# OSD down
docker exec ceph_mon ceph osd tree | grep down
# Vérifier les logs de l'OSD
docker logs ceph_osd_${OSD_ID}
```

## Problèmes d'Attachement

```bash
VOLUME_ID=$1
INSTANCE_ID=$2

# État de l'attachement
openstack volume show ${VOLUME_ID} -c attachments

# Logs nova-compute
HYPERVISOR=$(openstack server show ${INSTANCE_ID} -f value -c "OS-EXT-SRV-ATTR:host")
ssh ${HYPERVISOR} "docker logs nova_compute 2>&1 | grep ${VOLUME_ID} | tail -30"

# Vérifier l'iSCSI (LVM backend)
ssh ${HYPERVISOR} "iscsiadm -m session"
ssh ${HYPERVISOR} "lsblk"

# Vérifier RBD (Ceph backend)
ssh ${HYPERVISOR} "docker exec nova_libvirt rbd showmapped"

# Forcer le détachement
openstack server remove volume ${INSTANCE_ID} ${VOLUME_ID}

# Si ça ne marche pas, reset + force
cinder reset-state --state available --attach-status detached ${VOLUME_ID}
```

### Volume Bloqué en "In-Use"

```bash
# Vérifier qui utilise le volume
openstack volume show ${VOLUME_ID} -c attachments -f yaml

# Si l'instance n'existe plus
openstack server show ${INSTANCE_ID} 2>/dev/null || echo "Instance doesn't exist"

# Forcer le reset
cinder reset-state --state available --attach-status detached ${VOLUME_ID}

# Pour LVM, vérifier les targets iSCSI
docker exec cinder_volume targetcli ls | grep ${VOLUME_ID}

# Pour Ceph, vérifier les locks
docker exec ceph_mon rbd lock list volumes/volume-${VOLUME_ID}
```

## Troubleshooting Glance

```bash
# État du service
openstack image list --all

# Image bloquée
openstack image show ${IMAGE_ID}

# Logs Glance
docker logs glance_api 2>&1 | grep ${IMAGE_ID} | tail -50

# Vérifier le backend storage
# Pour Swift
openstack object list glance

# Pour fichier local
docker exec glance_api ls -la /var/lib/glance/images/

# Reset image state
glance image-update --property status=active ${IMAGE_ID}

# Supprimer image bloquée
openstack image delete ${IMAGE_ID}
# Si refuse
glance image-update --property status=pending_delete ${IMAGE_ID}
glance-manage db purge_deleted
```

## Diagramme Troubleshooting

```mermaid
flowchart TD
    START[Volume Problem] --> CHECK_STATE{Volume State?}

    CHECK_STATE --> |creating| CHECK_BACKEND[Check Backend]
    CHECK_STATE --> |error| GET_ERROR[Get Error Message]
    CHECK_STATE --> |in-use| CHECK_ATTACH[Check Attachments]
    CHECK_STATE --> |deleting| CHECK_DELETE[Check Delete Logs]

    CHECK_BACKEND --> |LVM| CHECK_VG[Check VG Space]
    CHECK_BACKEND --> |Ceph| CHECK_CEPH[Check Ceph Health]

    CHECK_VG --> |Full| EXTEND_VG[Extend VG]
    CHECK_VG --> |OK| CHECK_TARGET[Check iSCSI]

    CHECK_CEPH --> |Unhealthy| FIX_CEPH[Fix Ceph Cluster]
    CHECK_CEPH --> |OK| CHECK_RBD[Check RBD]

    CHECK_ATTACH --> FORCE_DETACH[Force Detach]
    CHECK_DELETE --> FORCE_DELETE[Force Delete]

    GET_ERROR --> ANALYZE[Analyze Logs]
    ANALYZE --> FIX[Apply Fix]
```

## Scripts de Maintenance

### Vérification Quotidienne

```bash
#!/bin/bash
# storage-daily-check.sh

source /etc/kolla/admin-openrc.sh

echo "=== Storage Daily Check ==="
echo "Date: $(date)"

# Services
echo ""
echo "=== Cinder Services ==="
openstack volume service list -f table

# Capacité
echo ""
echo "=== Storage Capacity ==="
cinder get-pools --detail

# Volumes en erreur
echo ""
echo "=== Problem Volumes ==="
openstack volume list --all-projects --status error
openstack volume list --all-projects --status creating

# Ceph (si utilisé)
if docker ps | grep -q ceph_mon; then
    echo ""
    echo "=== Ceph Health ==="
    docker exec ceph_mon ceph status
fi

# LVM (si utilisé)
if docker ps | grep -q cinder_volume; then
    echo ""
    echo "=== LVM Status ==="
    docker exec cinder_volume vgs -o +vg_free
fi
```

### Nettoyage Volumes Orphelins

```bash
#!/bin/bash
# cleanup-orphan-volumes.sh

source /etc/kolla/admin-openrc.sh

# Volumes en error depuis plus de 7 jours
CUTOFF=$(date -d "7 days ago" +%Y-%m-%dT%H:%M:%S)

openstack volume list --all-projects --status error -f value -c ID -c "Created At" | \
while read ID CREATED; do
    if [[ "${CREATED}" < "${CUTOFF}" ]]; then
        echo "Deleting old error volume: ${ID}"
        openstack volume delete ${ID} --force
    fi
done
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "No valid backend" | Backend down | Restart cinder-volume |
| "Volume is busy" | Toujours attaché | Force detach |
| "Exceeded quota" | Limite atteinte | Augmenter quota |
| "Pool full" | Plus d'espace | Ajouter stockage |
| "RBD lock held" | Lock orphelin | Supprimer le lock |

## Checkpoint

- [ ] Je comprends l'architecture de stockage Cinder et ses différents backends
- [ ] Je sais diagnostiquer les volumes bloqués (creating, deleting, error)
- [ ] Je maîtrise le troubleshooting LVM (vgs, lvs, thin pool)
- [ ] Je sais débugger les problèmes Ceph (santé cluster, OSDs, RBD)
- [ ] Je peux résoudre les problèmes d'attachement et de détachement de volumes

## Ressources

- [Cinder Admin Guide](https://docs.openstack.org/cinder/latest/admin/)
- [Ceph Troubleshooting](https://docs.ceph.com/en/latest/rados/troubleshooting/)
- [Glance Admin Guide](https://docs.openstack.org/glance/latest/admin/)

## Automatisation

### Script de Diagnostic Stockage Complet (Cinder/LVM/Ceph)

```bash
#!/bin/bash
# storage-diagnostic.sh - Diagnostic Cinder/LVM/Ceph complet

set -euo pipefail

VOLUME_ID=${1:-""}
REPORT_FILE="/tmp/storage-diagnostic-$(date +%Y%m%d-%H%M%S).txt"

# Fonctions
log_section() {
    echo "" | tee -a ${REPORT_FILE}
    echo "========================================" | tee -a ${REPORT_FILE}
    echo "$1" | tee -a ${REPORT_FILE}
    echo "========================================" | tee -a ${REPORT_FILE}
}

log() {
    echo "$1" | tee -a ${REPORT_FILE}
}

source /etc/kolla/admin-openrc.sh

# Mode: Global ou volume spécifique
if [ -z "${VOLUME_ID}" ]; then
    log_section "DIAGNOSTIC STOCKAGE - GLOBAL"
    DIAGNOSTIC_MODE="global"
else
    log_section "DIAGNOSTIC STOCKAGE - Volume: ${VOLUME_ID}"
    DIAGNOSTIC_MODE="volume"
fi

# 1. Services Cinder
log_section "1. CINDER SERVICES"
openstack volume service list | tee -a ${REPORT_FILE}

SERVICES_DOWN=$(openstack volume service list -f value | grep -c "down" || true)
if [ ${SERVICES_DOWN} -gt 0 ]; then
    log "WARNING: ${SERVICES_DOWN} Cinder services are down!"
fi

# 2. Backends et pools
log_section "2. STORAGE BACKENDS AND POOLS"
cinder get-pools --detail | tee -a ${REPORT_FILE}

# 3. Volume spécifique
if [ "${DIAGNOSTIC_MODE}" == "volume" ]; then
    log_section "3. VOLUME DETAILS"

    openstack volume show ${VOLUME_ID} | tee -a ${REPORT_FILE}

    VOL_STATUS=$(openstack volume show ${VOLUME_ID} -f value -c status)
    VOL_SIZE=$(openstack volume show ${VOLUME_ID} -f value -c size)
    ATTACH_STATUS=$(openstack volume show ${VOLUME_ID} -f value -c attachments)
    BACKEND=$(openstack volume show ${VOLUME_ID} -f value -c "os-vol-host-attr:host" | cut -d@ -f2 | cut -d# -f1)

    log ""
    log "Status: ${VOL_STATUS}"
    log "Size: ${VOL_SIZE} GB"
    log "Backend: ${BACKEND}"
    log "Attachments: ${ATTACH_STATUS}"

    # Cinder logs pour ce volume
    log_section "4. CINDER VOLUME LOGS"
    docker logs cinder_volume 2>&1 | grep ${VOLUME_ID} | tail -50 | tee -a ${REPORT_FILE}

else
    # Mode global
    log_section "3. VOLUMES IN ERROR"
    openstack volume list --all-projects --status error | tee -a ${REPORT_FILE}

    ERROR_COUNT=$(openstack volume list --all-projects --status error -f value | wc -l || true)
    log "Total volumes in ERROR: ${ERROR_COUNT}"

    log_section "4. VOLUMES CREATING (potential stuck)"
    openstack volume list --all-projects --status creating | tee -a ${REPORT_FILE}

    log_section "5. VOLUMES DELETING (potential stuck)"
    openstack volume list --all-projects --status deleting | tee -a ${REPORT_FILE}
fi

# Détecter le backend type (LVM ou Ceph)
BACKEND_TYPE="unknown"
if docker ps | grep -q ceph_mon; then
    BACKEND_TYPE="ceph"
elif docker ps | grep -q cinder_volume; then
    if docker exec cinder_volume vgs 2>/dev/null | grep -q cinder-volumes; then
        BACKEND_TYPE="lvm"
    fi
fi

log_section "5. BACKEND TYPE DETECTION"
log "Detected backend: ${BACKEND_TYPE}"

# Diagnostic spécifique au backend
if [ "${BACKEND_TYPE}" == "lvm" ]; then
    log_section "6. LVM BACKEND DIAGNOSTIC"

    log "Volume Groups:"
    docker exec cinder_volume vgs -o +vg_free | tee -a ${REPORT_FILE}

    log ""
    log "Logical Volumes:"
    docker exec cinder_volume lvs | tee -a ${REPORT_FILE}

    log ""
    log "Thin Pool Status:"
    docker exec cinder_volume lvs -o +data_percent,metadata_percent | grep pool | tee -a ${REPORT_FILE}

    # Vérifier si le thin pool est plein
    POOL_USAGE=$(docker exec cinder_volume lvs --noheadings -o data_percent | head -1 | tr -d ' ')
    if [ -n "${POOL_USAGE}" ]; then
        POOL_USAGE_INT=${POOL_USAGE%.*}
        if [ ${POOL_USAGE_INT} -gt 90 ]; then
            log "WARNING: Thin pool usage > 90%!"
        fi
    fi

    log ""
    log "iSCSI Targets:"
    docker exec cinder_volume targetcli ls 2>/dev/null | tee -a ${REPORT_FILE} || log "targetcli not available"

elif [ "${BACKEND_TYPE}" == "ceph" ]; then
    log_section "6. CEPH BACKEND DIAGNOSTIC"

    log "Ceph Cluster Status:"
    docker exec ceph_mon ceph status | tee -a ${REPORT_FILE}

    log ""
    log "Ceph Health:"
    docker exec ceph_mon ceph health detail | tee -a ${REPORT_FILE}

    log ""
    log "Ceph Pools:"
    docker exec ceph_mon ceph osd pool ls detail | tee -a ${REPORT_FILE}

    log ""
    log "Ceph Space Usage:"
    docker exec ceph_mon ceph df | tee -a ${REPORT_FILE}

    log ""
    log "OSDs Status:"
    docker exec ceph_mon ceph osd tree | tee -a ${REPORT_FILE}

    # Vérifier les OSDs down
    OSDS_DOWN=$(docker exec ceph_mon ceph osd tree | grep -c " down " || true)
    if [ ${OSDS_DOWN} -gt 0 ]; then
        log "WARNING: ${OSDS_DOWN} OSDs are down!"
    fi

    # Si volume spécifique
    if [ "${DIAGNOSTIC_MODE}" == "volume" ]; then
        log ""
        log "RBD Image for volume ${VOLUME_ID}:"
        docker exec ceph_mon rbd info volumes/volume-${VOLUME_ID} 2>&1 | tee -a ${REPORT_FILE} || log "RBD image not found"

        log ""
        log "RBD Watchers:"
        docker exec ceph_mon rbd status volumes/volume-${VOLUME_ID} 2>&1 | tee -a ${REPORT_FILE} || log "No watchers"
    fi
fi

# 7. Glance (images)
log_section "7. GLANCE IMAGES"
openstack image list --limit 10 | tee -a ${REPORT_FILE}

IMAGES_ERROR=$(openstack image list --status error -f value | wc -l || true)
if [ ${IMAGES_ERROR} -gt 0 ]; then
    log "WARNING: ${IMAGES_ERROR} images in ERROR status"
    openstack image list --status error | tee -a ${REPORT_FILE}
fi

# 8. Summary
log_section "8. DIAGNOSTIC SUMMARY"

ISSUES=0

if [ ${SERVICES_DOWN} -gt 0 ]; then
    log "ISSUE: ${SERVICES_DOWN} Cinder services are down"
    ISSUES=$((ISSUES + 1))
fi

if [ "${DIAGNOSTIC_MODE}" == "volume" ]; then
    if [ "${VOL_STATUS}" == "error" ]; then
        log "ISSUE: Volume is in ERROR state"
        ISSUES=$((ISSUES + 1))
    fi
fi

if [ "${DIAGNOSTIC_MODE}" == "global" ]; then
    if [ ${ERROR_COUNT} -gt 0 ]; then
        log "ISSUE: ${ERROR_COUNT} volumes in ERROR state"
        ISSUES=$((ISSUES + 1))
    fi
fi

if [ "${BACKEND_TYPE}" == "ceph" ] && [ ${OSDS_DOWN} -gt 0 ]; then
    log "ISSUE: ${OSDS_DOWN} Ceph OSDs are down"
    ISSUES=$((ISSUES + 1))
fi

log ""
if [ ${ISSUES} -eq 0 ]; then
    log "STATUS: No critical storage issues detected"
else
    log "STATUS: ${ISSUES} critical issue(s) found"
    log "RECOMMENDATION: Review logs above for detailed error messages"
fi

log ""
log "Full report saved to: ${REPORT_FILE}"

echo ""
echo "========================================="
echo "Storage diagnostic completed!"
echo "Report: ${REPORT_FILE}"
echo "========================================="
```

> **PRA** : Ce script de diagnostic détecte automatiquement le backend de stockage (LVM ou Ceph) et effectue les vérifications appropriées. Il peut analyser un volume spécifique ou l'ensemble de l'infrastructure de stockage, accélérant le troubleshooting lors d'incidents.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-09-securite-hardening]]
