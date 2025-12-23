# Backup et Restauration OpenStack

## Introduction

Une stratégie de backup robuste est essentielle pour toute infrastructure OpenStack en production. Les sauvegardes concernent plusieurs niveaux : les bases de données des services (Keystone, Nova, etc.), les configurations Kolla-Ansible, les volumes Cinder, les images Glance, et potentiellement les données des instances. La capacité à restaurer rapidement après un incident détermine le RTO (Recovery Time Objective).

La complexité d'OpenStack impose une approche structurée : backup des bases de données MariaDB (ou PostgreSQL), sauvegarde des fichiers de configuration, snapshots réguliers des volumes persistants. Les sauvegardes doivent être testées régulièrement pour garantir leur fiabilité.

Cette documentation couvre les stratégies de backup pour chaque composant, l'automatisation avec scripts et outils, et les procédures de restauration testées.

## Prérequis

- [[openstack-learning/02-deploiement/02-01-kolla-ansible-bases|Compréhension du déploiement Kolla-Ansible]]
- Accès SSH et privilèges root sur tous les nœuds
- Connaissance de MariaDB/Galera, LVM et Ceph selon votre configuration
- Espace de stockage suffisant pour les backups

## Points à Apprendre

### [[Backup bases de données]]
### [[Backup configurations]]
### [[Backup volumes Cinder]]
### [[Automatisation backups]]
### [[Procédures de restauration]]

## Stratégie de Backup

```mermaid
graph TD
    subgraph "Données Critiques"
        DB[(Bases de données<br>MariaDB/Galera)]
        CONFIG[Configurations<br>Kolla/OpenStack]
        VOLUMES[(Volumes Cinder)]
        IMAGES[(Images Glance)]
    end

    subgraph "Backup Methods"
        DUMP[mysqldump<br>Backup logique]
        MARIABACK[mariabackup<br>Backup physique]
        RSYNC[rsync<br>Fichiers]
        SNAP[Snapshots<br>Cinder/LVM]
    end

    subgraph "Storage"
        LOCAL[Stockage Local]
        S3[Object Storage<br>S3/Swift]
        REMOTE[Serveur Distant]
    end

    DB --> DUMP & MARIABACK
    CONFIG --> RSYNC
    VOLUMES --> SNAP
    IMAGES --> RSYNC

    DUMP & MARIABACK & RSYNC & SNAP --> LOCAL
    LOCAL --> S3 & REMOTE
```

## Backup Base de Données MariaDB

### Backup Complet

```bash
#!/bin/bash
# backup-mariadb.sh

set -e

# Variables
BACKUP_DIR="/var/backup/mariadb"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/openstack_backup_${DATE}.sql.gz"
RETENTION_DAYS=7

# Créer le répertoire
mkdir -p ${BACKUP_DIR}

# Récupérer le mot de passe depuis passwords.yml
DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)

# Backup avec mysqldump
docker exec mariadb mysqldump \
    -u root \
    -p"${DB_PASSWORD}" \
    --all-databases \
    --single-transaction \
    --quick \
    --routines \
    --triggers \
    --events \
    | gzip > ${BACKUP_FILE}

# Vérifier le backup
if [ -f ${BACKUP_FILE} ] && [ $(stat -c%s ${BACKUP_FILE}) -gt 1000 ]; then
    echo "Backup successful: ${BACKUP_FILE}"

    # Checksum
    sha256sum ${BACKUP_FILE} > ${BACKUP_FILE}.sha256

    # Nettoyage des anciens backups
    find ${BACKUP_DIR} -name "*.sql.gz" -mtime +${RETENTION_DAYS} -delete
    find ${BACKUP_DIR} -name "*.sha256" -mtime +${RETENTION_DAYS} -delete
else
    echo "Backup failed!"
    exit 1
fi

# Upload vers stockage distant (optionnel)
# aws s3 cp ${BACKUP_FILE} s3://backup-bucket/mariadb/
# openstack object create backups ${BACKUP_FILE}
```

### Backup avec Mariabackup (Hot Backup)

```bash
#!/bin/bash
# backup-mariadb-hot.sh

set -e

BACKUP_DIR="/var/backup/mariadb-hot"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_PATH="${BACKUP_DIR}/${DATE}"
DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)

mkdir -p ${BACKUP_PATH}

# Backup incrémental préparé
docker exec mariadb mariabackup \
    --backup \
    --target-dir=/backup/${DATE} \
    --user=root \
    --password="${DB_PASSWORD}" \
    --galera-info

# Préparer le backup
docker exec mariadb mariabackup \
    --prepare \
    --target-dir=/backup/${DATE}

# Compresser
tar -czf ${BACKUP_PATH}.tar.gz -C ${BACKUP_DIR} ${DATE}
rm -rf ${BACKUP_PATH}

echo "Hot backup completed: ${BACKUP_PATH}.tar.gz"
```

### Backup Par Base de Données

```bash
#!/bin/bash
# backup-individual-dbs.sh

BACKUP_DIR="/var/backup/mariadb/individual"
DATE=$(date +%Y%m%d_%H%M%S)
DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)

# Liste des bases OpenStack
DATABASES="keystone nova nova_api nova_cell0 neutron cinder glance heat placement"

mkdir -p ${BACKUP_DIR}/${DATE}

for DB in ${DATABASES}; do
    docker exec mariadb mysqldump \
        -u root \
        -p"${DB_PASSWORD}" \
        --single-transaction \
        --quick \
        ${DB} | gzip > ${BACKUP_DIR}/${DATE}/${DB}.sql.gz

    echo "Backed up: ${DB}"
done

# Archive
tar -czf ${BACKUP_DIR}/openstack_dbs_${DATE}.tar.gz -C ${BACKUP_DIR}/${DATE} .
rm -rf ${BACKUP_DIR}/${DATE}
```

## Backup Configurations

```bash
#!/bin/bash
# backup-configs.sh

set -e

BACKUP_DIR="/var/backup/configs"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/openstack_configs_${DATE}.tar.gz"

mkdir -p ${BACKUP_DIR}

# Fichiers à sauvegarder
tar -czf ${BACKUP_FILE} \
    /etc/kolla \
    /etc/ansible \
    /var/lib/kolla/config_files \
    --exclude='*.pyc' \
    --exclude='__pycache__'

# Sauvegarder aussi le passwords.yml chiffré
if [ -f /etc/kolla/passwords.yml ]; then
    cp /etc/kolla/passwords.yml ${BACKUP_DIR}/passwords_${DATE}.yml
    # Chiffrer avec GPG
    gpg --symmetric --cipher-algo AES256 \
        -o ${BACKUP_DIR}/passwords_${DATE}.yml.gpg \
        ${BACKUP_DIR}/passwords_${DATE}.yml
    rm ${BACKUP_DIR}/passwords_${DATE}.yml
fi

echo "Config backup completed: ${BACKUP_FILE}"
```

## Backup Volumes Cinder

### Script de Snapshot Automatique

```bash
#!/bin/bash
# backup-cinder-volumes.sh

set -e

source /etc/kolla/admin-openrc.sh

RETENTION_DAYS=7
DATE=$(date +%Y%m%d)

# Lister les volumes à sauvegarder (avec metadata backup=true)
VOLUMES=$(openstack volume list --status available -f value -c ID)

for VOLUME_ID in ${VOLUMES}; do
    VOLUME_NAME=$(openstack volume show ${VOLUME_ID} -f value -c name)

    # Vérifier si le volume a le tag backup
    BACKUP_TAG=$(openstack volume show ${VOLUME_ID} -f value -c properties | grep -o 'backup=true' || true)

    if [ -n "${BACKUP_TAG}" ]; then
        SNAPSHOT_NAME="${VOLUME_NAME}-backup-${DATE}"

        echo "Creating snapshot for volume: ${VOLUME_NAME}"

        openstack volume snapshot create \
            --volume ${VOLUME_ID} \
            --description "Automated backup ${DATE}" \
            --force \
            ${SNAPSHOT_NAME}
    fi
done

# Nettoyage des anciens snapshots
CUTOFF_DATE=$(date -d "-${RETENTION_DAYS} days" +%Y%m%d)

for SNAPSHOT in $(openstack volume snapshot list -f value -c ID -c Name | grep "backup-"); do
    SNAP_ID=$(echo $SNAPSHOT | awk '{print $1}')
    SNAP_NAME=$(echo $SNAPSHOT | awk '{print $2}')
    SNAP_DATE=$(echo $SNAP_NAME | grep -oP 'backup-\K\d{8}')

    if [ -n "${SNAP_DATE}" ] && [ "${SNAP_DATE}" -lt "${CUTOFF_DATE}" ]; then
        echo "Deleting old snapshot: ${SNAP_NAME}"
        openstack volume snapshot delete ${SNAP_ID}
    fi
done
```

### Backup vers Object Storage

```bash
#!/bin/bash
# backup-volume-to-swift.sh

source /etc/kolla/admin-openrc.sh

VOLUME_ID=$1
CONTAINER="volume-backups"

if [ -z "${VOLUME_ID}" ]; then
    echo "Usage: $0 <volume-id>"
    exit 1
fi

# Créer un backup Cinder (vers Swift)
openstack volume backup create \
    --name "backup-$(date +%Y%m%d-%H%M%S)" \
    --container ${CONTAINER} \
    --description "Automated backup" \
    ${VOLUME_ID}

echo "Backup initiated for volume ${VOLUME_ID}"
```

## Automatisation avec Cron

```bash
# /etc/cron.d/openstack-backup

# Backup MariaDB tous les jours à 2h
0 2 * * * root /opt/scripts/backup-mariadb.sh >> /var/log/backup-mariadb.log 2>&1

# Backup configurations tous les jours à 3h
0 3 * * * root /opt/scripts/backup-configs.sh >> /var/log/backup-configs.log 2>&1

# Snapshot volumes tous les jours à 4h
0 4 * * * root /opt/scripts/backup-cinder-volumes.sh >> /var/log/backup-volumes.log 2>&1

# Backup hebdomadaire complet le dimanche
0 1 * * 0 root /opt/scripts/backup-full.sh >> /var/log/backup-full.log 2>&1

# Vérification des backups quotidienne
0 6 * * * root /opt/scripts/verify-backups.sh >> /var/log/verify-backups.log 2>&1
```

## Restauration

### Restauration MariaDB

```bash
#!/bin/bash
# restore-mariadb.sh

set -e

BACKUP_FILE=$1

if [ -z "${BACKUP_FILE}" ]; then
    echo "Usage: $0 <backup-file.sql.gz>"
    exit 1
fi

if [ ! -f "${BACKUP_FILE}" ]; then
    echo "Backup file not found: ${BACKUP_FILE}"
    exit 1
fi

# Vérifier le checksum
if [ -f "${BACKUP_FILE}.sha256" ]; then
    sha256sum -c ${BACKUP_FILE}.sha256 || exit 1
fi

DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)

# Arrêter les services OpenStack
echo "Stopping OpenStack services..."
kolla-ansible -i /etc/kolla/inventory stop --yes-i-really-really-mean-it

# Restaurer
echo "Restoring database..."
zcat ${BACKUP_FILE} | docker exec -i mariadb mysql -u root -p"${DB_PASSWORD}"

# Redémarrer les services
echo "Starting OpenStack services..."
kolla-ansible -i /etc/kolla/inventory deploy

echo "Restoration completed!"
```

### Restauration Base Individuelle

```bash
#!/bin/bash
# restore-single-db.sh

DATABASE=$1
BACKUP_FILE=$2

if [ -z "${DATABASE}" ] || [ -z "${BACKUP_FILE}" ]; then
    echo "Usage: $0 <database-name> <backup-file.sql.gz>"
    exit 1
fi

DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)

# Recréer la base
docker exec mariadb mysql -u root -p"${DB_PASSWORD}" -e "DROP DATABASE IF EXISTS ${DATABASE}; CREATE DATABASE ${DATABASE};"

# Restaurer
zcat ${BACKUP_FILE} | docker exec -i mariadb mysql -u root -p"${DB_PASSWORD}" ${DATABASE}

echo "Database ${DATABASE} restored from ${BACKUP_FILE}"
```

### Restauration Volume Cinder

```bash
#!/bin/bash
# restore-volume.sh

source /etc/kolla/admin-openrc.sh

BACKUP_ID=$1
VOLUME_NAME=$2

if [ -z "${BACKUP_ID}" ]; then
    echo "Usage: $0 <backup-id> [volume-name]"
    echo "List backups: openstack volume backup list"
    exit 1
fi

# Restaurer le volume
if [ -n "${VOLUME_NAME}" ]; then
    openstack volume backup restore --name ${VOLUME_NAME} ${BACKUP_ID}
else
    openstack volume backup restore ${BACKUP_ID}
fi

echo "Volume restoration initiated from backup ${BACKUP_ID}"
```

## Script de Vérification

```bash
#!/bin/bash
# verify-backups.sh

BACKUP_DIR="/var/backup"
ERRORS=0

echo "=== Backup Verification Report ==="
echo "Date: $(date)"
echo ""

# Vérifier les backups MariaDB
echo "MariaDB Backups:"
LATEST_DB=$(ls -t ${BACKUP_DIR}/mariadb/*.sql.gz 2>/dev/null | head -1)
if [ -n "${LATEST_DB}" ]; then
    AGE=$(( ($(date +%s) - $(stat -c %Y ${LATEST_DB})) / 3600 ))
    SIZE=$(du -h ${LATEST_DB} | cut -f1)
    echo "  Latest: $(basename ${LATEST_DB})"
    echo "  Age: ${AGE} hours"
    echo "  Size: ${SIZE}"

    if [ ${AGE} -gt 25 ]; then
        echo "  WARNING: Backup older than 25 hours!"
        ERRORS=$((ERRORS + 1))
    fi

    # Vérifier l'intégrité
    if gzip -t ${LATEST_DB} 2>/dev/null; then
        echo "  Integrity: OK"
    else
        echo "  Integrity: FAILED!"
        ERRORS=$((ERRORS + 1))
    fi
else
    echo "  ERROR: No backups found!"
    ERRORS=$((ERRORS + 1))
fi

echo ""

# Vérifier les backups de config
echo "Config Backups:"
LATEST_CFG=$(ls -t ${BACKUP_DIR}/configs/*.tar.gz 2>/dev/null | head -1)
if [ -n "${LATEST_CFG}" ]; then
    AGE=$(( ($(date +%s) - $(stat -c %Y ${LATEST_CFG})) / 3600 ))
    echo "  Latest: $(basename ${LATEST_CFG})"
    echo "  Age: ${AGE} hours"

    if [ ${AGE} -gt 25 ]; then
        echo "  WARNING: Backup older than 25 hours!"
        ERRORS=$((ERRORS + 1))
    fi
else
    echo "  ERROR: No backups found!"
    ERRORS=$((ERRORS + 1))
fi

echo ""
echo "=== Summary ==="
if [ ${ERRORS} -eq 0 ]; then
    echo "All backups OK"
    exit 0
else
    echo "ERRORS: ${ERRORS} issues found"
    exit 1
fi
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Access denied" | Mauvais password | Vérifier passwords.yml |
| "Table doesn't exist" | Restore partiel | Restaurer toutes les DBs |
| "Backup corrupted" | Interruption backup | Revérifier avec gzip -t |
| "No space left" | Disk plein | Nettoyer ou augmenter stockage |
| "Lock wait timeout" | Tables lockées | Utiliser --single-transaction |

## Checkpoint

- [ ] J'ai mis en place une stratégie de backup complète (DB, configs, volumes)
- [ ] J'ai testé la restauration de MariaDB depuis un backup
- [ ] J'ai automatisé les backups quotidiens avec cron
- [ ] J'ai vérifié l'intégrité des backups avec des checksums
- [ ] J'ai documenté la procédure de restauration complète

## Ressources

- [MariaDB Backup Documentation](https://mariadb.com/kb/en/backup-and-restore-overview/)
- [Cinder Backup Guide](https://docs.openstack.org/cinder/latest/admin/blockstorage-volume-backups.html)
- [OpenStack Operations Guide - Backup](https://docs.openstack.org/operations-guide/ops-backup-recovery.html)

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-04-upgrade-openstack]]
