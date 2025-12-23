# Cinder - Service Block Storage

## Introduction

Cinder fournit le stockage bloc persistant pour OpenStack, équivalent à AWS EBS. Contrairement au disque éphémère des instances qui disparaît à la suppression de la VM, les volumes Cinder persistent indépendamment et peuvent être attachés/détachés de différentes instances. C'est essentiel pour les données applicatives, bases de données, et tout workload stateful.

Cinder abstrait différents backends de stockage derrière une API uniforme. Les backends les plus courants sont LVM (Local Volume Manager) pour les déploiements simples, Ceph RBD pour le stockage distribué, et les solutions enterprise (NetApp, EMC, Pure Storage). Le choix du backend impacte les fonctionnalités disponibles (snapshots, clones, réplication) et les performances.

L'architecture de Cinder comprend trois composants : l'API qui reçoit les requêtes, le Scheduler qui choisit le backend approprié, et le Volume service qui interagit avec le backend de stockage. Sur un déploiement Kolla all-in-one avec LVM, un volume group dédié (typiquement `cinder-volumes`) est utilisé comme pool de stockage.

## Prérequis

- [[01-concepts/01-03-keystone-identite|Keystone]] - Quotas et isolation des volumes par projet

## Points à Apprendre

### [[Types de volumes]]
- Volumes standards
- Volumes bootables
- Encrypted volumes

### [[Backends Cinder]]
- LVM (default)
- Ceph RBD
- NFS
- Backends commerciaux

### [[Snapshots et backups]]
- Snapshots (point-in-time)
- Backups (vers Swift/Object)
- Clones rapides

### [[Volume Types]]
- Définition et création
- Extra specs
- QoS policies

### [[Attachement aux instances]]
- Attach/Detach
- Multi-attach
- Boot from volume

## Architecture Cinder

```mermaid
graph TB
    subgraph "Control Plane"
        API[Cinder API<br>:8776]
        SCHED[Cinder Scheduler]
    end

    subgraph "Volume Services"
        VOL1[Cinder Volume<br>Backend: LVM]
        VOL2[Cinder Volume<br>Backend: Ceph]
    end

    subgraph "Storage Backends"
        LVM[(LVM<br>cinder-volumes VG)]
        CEPH[(Ceph RBD<br>Pool volumes)]
    end

    subgraph "Compute"
        NOVA[Nova Compute]
        VM[Instance]
    end

    API --> SCHED
    SCHED --> VOL1
    SCHED --> VOL2

    VOL1 --> LVM
    VOL2 --> CEPH

    NOVA --> API
    LVM --> VM
    CEPH --> VM
```

## Flux de Création de Volume

```mermaid
sequenceDiagram
    participant User
    participant API as Cinder API
    participant Scheduler
    participant Volume as Cinder Volume
    participant Backend as LVM/Ceph

    User->>API: POST /volumes
    API->>API: Valider quota

    API->>Scheduler: schedule_create_volume
    Scheduler->>Scheduler: Sélectionner backend

    Scheduler->>Volume: create_volume (RPC)

    Volume->>Backend: Créer LV/RBD
    Backend-->>Volume: Volume créé

    Volume->>Volume: Mettre à jour DB
    Volume-->>User: Volume available
```

## Commandes Essentielles

### Gestion des volumes

```bash
# Lister les volumes
openstack volume list

# Créer un volume vide
openstack volume create \
  --size 50 \
  --description "Data volume" \
  data-vol-01

# Créer depuis une image (bootable)
openstack volume create \
  --size 20 \
  --image ubuntu-22.04 \
  --bootable \
  boot-vol-01

# Créer depuis un snapshot
openstack volume create \
  --size 50 \
  --snapshot my-snapshot \
  restored-vol

# Détails d'un volume
openstack volume show data-vol-01
```

### Attachement

```bash
# Attacher à une instance
openstack server add volume my-instance data-vol-01

# Spécifier le device
openstack server add volume my-instance data-vol-01 --device /dev/vdb

# Détacher
openstack server remove volume my-instance data-vol-01

# Voir les attachements
openstack volume show data-vol-01 -c attachments
```

### Snapshots

```bash
# Créer un snapshot
openstack volume snapshot create \
  --volume data-vol-01 \
  --description "Before upgrade" \
  snapshot-pre-upgrade

# Lister les snapshots
openstack volume snapshot list

# Restaurer (créer volume depuis snapshot)
openstack volume create \
  --snapshot snapshot-pre-upgrade \
  --size 50 \
  restored-data

# Supprimer un snapshot
openstack volume snapshot delete snapshot-pre-upgrade
```

### Backups

```bash
# Créer un backup (vers Swift)
openstack volume backup create \
  --name backup-data-vol \
  --description "Weekly backup" \
  data-vol-01

# Backup incrémental
openstack volume backup create \
  --name backup-data-vol-incr \
  --incremental \
  data-vol-01

# Lister les backups
openstack volume backup list

# Restaurer un backup
openstack volume backup restore backup-data-vol restored-vol

# Supprimer
openstack volume backup delete backup-data-vol
```

### Volume Types

```bash
# Lister les types
openstack volume type list

# Créer un type avec backend spécifique
openstack volume type create \
  --property volume_backend_name=lvm \
  --description "Local LVM storage" \
  standard

openstack volume type create \
  --property volume_backend_name=ceph \
  --description "Ceph distributed storage" \
  distributed

# Créer volume avec type
openstack volume create \
  --size 100 \
  --type distributed \
  ceph-vol-01
```

## Boot from Volume

```mermaid
graph LR
    subgraph "Option 1: Ephemeral"
        IMG1[Image] --> DISK1[Disque éphémère<br>Perdu si VM supprimée]
        DISK1 --> VM1[Instance]
    end

    subgraph "Option 2: Boot from Volume"
        IMG2[Image] --> VOL[Volume Cinder<br>Persistant]
        VOL --> VM2[Instance]
    end
```

```bash
# Créer une instance qui boot depuis un volume
openstack server create \
  --flavor m1.small \
  --volume boot-vol-01 \
  --network private-net \
  --key-name my-key \
  persistent-instance

# Ou créer volume + instance en une commande
openstack server create \
  --flavor m1.small \
  --image ubuntu-22.04 \
  --boot-from-volume 40 \
  --network private-net \
  --key-name my-key \
  boot-from-vol-instance

# Option: supprimer le volume quand l'instance est supprimée
openstack server create \
  --flavor m1.small \
  --image ubuntu-22.04 \
  --boot-from-volume 40 \
  --block-device delete_on_termination=true \
  --network private-net \
  auto-delete-vol-instance
```

## Configuration LVM (Kolla)

```yaml
# /etc/kolla/globals.yml
enable_cinder: "yes"
enable_cinder_backend_lvm: "yes"

# Volume group à utiliser
cinder_volume_group: "cinder-volumes"
```

```bash
# Préparer le VG sur l'hôte (avant déploiement)
# Identifier le disque/partition disponible
lsblk

# Créer le PV
pvcreate /dev/nvme1n1

# Créer le VG
vgcreate cinder-volumes /dev/nvme1n1

# Vérifier
vgdisplay cinder-volumes
```

## États des Volumes

```mermaid
stateDiagram-v2
    [*] --> creating
    creating --> available: success
    creating --> error: failure

    available --> attaching: attach
    available --> deleting: delete
    available --> uploading: upload-to-image

    attaching --> in-use: success
    in-use --> detaching: detach
    detaching --> available: success

    in-use --> backing-up: backup
    backing-up --> in-use: complete

    available --> extending: extend
    extending --> available: success

    deleting --> [*]: success

    error --> deleting: force-delete
```

## Multi-Attach

```bash
# Créer un type multi-attach (nécessite backend compatible)
openstack volume type create \
  --property multiattach="<is> True" \
  multi-attach-type

# Créer un volume multi-attach
openstack volume create \
  --size 100 \
  --type multi-attach-type \
  shared-vol

# Attacher à plusieurs instances
openstack server add volume instance-1 shared-vol
openstack server add volume instance-2 shared-vol

# Note: nécessite un filesystem cluster (GFS2, OCFS2)
```

## Extend Volume

```bash
# Vérifier la taille actuelle
openstack volume show data-vol-01 -c size

# Étendre (volume doit être detached ou instance arrêtée selon driver)
openstack volume set --size 100 data-vol-01

# Dans l'instance, après réattachement:
# Étendre la partition
growpart /dev/vdb 1

# Étendre le filesystem
resize2fs /dev/vdb1   # ext4
xfs_growfs /dev/vdb1  # xfs
```

## Erreurs Courantes à Éviter

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| VG non créé | "volume backend not available" | Créer cinder-volumes VG |
| Quota dépassé | "VolumeLimitExceeded" | Augmenter quota |
| Volume en-use | "Invalid volume state" | Détacher d'abord |
| Snapshot en cours | Suppression bloquée | Attendre ou annuler |
| Espace VG plein | Création échoue | Ajouter disque au VG |
| Thin pool saturé | I/O errors | Surveiller utilisation |

## Diagnostic

```bash
# État des services Cinder
openstack volume service list

# Logs
docker logs cinder_api
docker logs cinder_scheduler
docker logs cinder_volume

# Vérifier le VG
vgdisplay cinder-volumes
lvs

# Stats des pools
openstack volume backend pool list

# Vérifier attachement côté Nova
openstack server show my-instance -c volumes_attached
```

## Ressources

- [Cinder Documentation](https://docs.openstack.org/cinder/latest/)
- [Cinder API Reference](https://docs.openstack.org/api-ref/block-storage/)
- [LVM Backend](https://docs.openstack.org/cinder/latest/configuration/block-storage/drivers/lvm-volume-driver.html)
- [Ceph RBD Backend](https://docs.openstack.org/cinder/latest/configuration/block-storage/drivers/ceph-rbd-volume-driver.html)

## Automatisation

### Script de vérification Cinder

```bash
#!/bin/bash
set -euo pipefail

echo "==> Vérification de Cinder (Block Storage)"

# Source credentials
source /etc/kolla/admin-openrc.sh

# Vérifier les services Cinder
echo ""
echo "1. Services Cinder:"
openstack volume service list -f table

SERVICES_UP=$(openstack volume service list -f value -c State | grep -c "up" || echo "0")
SERVICES_TOTAL=$(openstack volume service list -f value | wc -l)
echo "✓ ${SERVICES_UP}/${SERVICES_TOTAL} services actifs"

# Vérifier les backends et pools
echo ""
echo "2. Backends de stockage disponibles:"
openstack volume backend pool list -f table 2>/dev/null || echo "  ⚠ Commande non disponible"

# Vérifier les volume types
echo ""
echo "3. Volume Types:"
openstack volume type list -f table
TYPE_COUNT=$(openstack volume type list -f value | wc -l)
echo "✓ ${TYPE_COUNT} volume type(s)"

# Vérifier les volumes
echo ""
echo "4. Volumes créés:"
VOLUME_COUNT=$(openstack volume list --all-projects -f value | wc -l)
echo "✓ ${VOLUME_COUNT} volume(s)"

if [ "$VOLUME_COUNT" -gt 0 ]; then
  openstack volume list --all-projects -f table

  # Statistiques par état
  echo ""
  echo "5. Répartition par état:"
  openstack volume list --all-projects -f value -c Status | sort | uniq -c
fi

# Vérifier le VG LVM si disponible
if command -v vgs &> /dev/null; then
  echo ""
  echo "6. Volume Group LVM (si configuré):"
  vgs cinder-volumes 2>/dev/null || echo "  ⚠ VG cinder-volumes non trouvé"
fi

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Cinder: ${SERVICES_UP} services, ${TYPE_COUNT} types, ${VOLUME_COUNT} volumes"
```

> **Note** : Ce script vérifie que les services Cinder sont actifs, liste les backends de stockage et les volumes créés, et vérifie le volume group LVM si configuré.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je comprends la différence entre disque éphémère et volume persistant
- [ ] Je sais créer, attacher, et détacher des volumes Cinder
- [ ] J'ai testé la création de snapshots et la restauration depuis un snapshot
- [ ] Je comprends le concept de boot from volume et ses avantages
- [ ] Je sais étendre un volume et redimensionner le filesystem dans l'instance

---

**Prochaine étape** : [[01-concepts/01-08-horizon-dashboard|Horizon - Dashboard Web]]
