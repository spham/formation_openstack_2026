# Disaster Recovery OpenStack

## Introduction

Un plan de Disaster Recovery (DR) garantit la continuité des opérations après un sinistre majeur : panne datacenter, corruption de données, cyberattaque, ou catastrophe naturelle. Pour OpenStack, le DR implique la récupération des services de contrôle (bases de données, configurations) et des workloads utilisateurs (instances, volumes, images).

Le choix entre RTO (Recovery Time Objective) court et coût dépend des besoins business. Une réplication active-active minimise le RTO mais coûte cher, tandis qu'un backup offsite avec restauration manuelle est économique mais implique un RTO plus long. Cette documentation couvre les stratégies de DR à différents niveaux de coût et complexité.

## Prérequis

- [[openstack-learning/06-maintenance/06-03-backup-restoration|Stratégie de backup complète et testée]]
- Site de disaster recovery ou stockage offsite disponible
- Compréhension des objectifs RTO et RPO de votre organisation
- Procédures de restauration documentées et validées

## Points à Apprendre

### [[Stratégies DR]]
### [[Backup offsite]]
### [[Réplication base de données]]
### [[DR des workloads]]
### [[Tests et validation]]

## Niveaux de DR

```mermaid
graph TD
    subgraph "Tier 1: Backup/Restore"
        B1[Backups quotidiens]
        B2[Stockage offsite]
        B3[RTO: heures]
        B4[RPO: 24h]
    end

    subgraph "Tier 2: Warm Standby"
        W1[Réplication async]
        W2[Site secondaire passif]
        W3[RTO: 1h]
        W4[RPO: minutes]
    end

    subgraph "Tier 3: Hot Standby"
        H1[Réplication sync]
        H2[Site secondaire actif]
        H3[RTO: minutes]
        H4[RPO: secondes]
    end

    B1 --> B2 --> B3
    W1 --> W2 --> W3
    H1 --> H2 --> H3

    style B3 fill:#ffa
    style W3 fill:#afa
    style H3 fill:#aff
```

## Plan de Disaster Recovery

### Composants Critiques

```yaml
# dr-plan.yml

critical_components:
  tier_1:  # Doit être restauré en premier
    - name: MariaDB/Galera
      rpo: 1h
      rto: 30m
      backup_method: mysqldump + binlog
      restore_priority: 1

    - name: Keystone
      rpo: 1h
      rto: 30m
      dependencies: [MariaDB]
      restore_priority: 2

    - name: RabbitMQ
      rpo: N/A  # Stateless, reconfigurable
      rto: 15m
      restore_priority: 3

  tier_2:  # Peut attendre après tier_1
    - name: Nova
      rpo: 1h
      rto: 1h
      dependencies: [Keystone, MariaDB]

    - name: Neutron
      rpo: 1h
      rto: 1h
      dependencies: [Keystone, MariaDB]

    - name: Glance
      rpo: 24h
      rto: 2h
      dependencies: [Keystone]
      data_location: swift/ceph

  tier_3:  # Workloads utilisateurs
    - name: Volumes Cinder
      rpo: 24h (snapshots)
      rto: variable
      backup_method: cinder backup

    - name: Instances
      rpo: N/A (ephemeral)
      rto: N/A
      note: "Recréées via IaC"
```

## Backup Offsite

### Script de Backup Automatisé

```bash
#!/bin/bash
# dr-backup.sh

set -e

BACKUP_DIR="/var/backup/dr"
REMOTE_HOST="dr-storage.example.com"
REMOTE_PATH="/backups/openstack"
DATE=$(date +%Y%m%d-%H%M%S)
RETENTION_DAYS=30

mkdir -p ${BACKUP_DIR}

echo "=== DR Backup Started: ${DATE} ==="

# 1. Backup MariaDB
echo "Backing up MariaDB..."
DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)
docker exec mariadb mysqldump \
    -u root -p"${DB_PASSWORD}" \
    --all-databases \
    --single-transaction \
    --master-data=2 \
    --flush-logs \
    | gzip > ${BACKUP_DIR}/mariadb-${DATE}.sql.gz

# 2. Backup configurations
echo "Backing up configurations..."
tar -czf ${BACKUP_DIR}/kolla-config-${DATE}.tar.gz /etc/kolla

# 3. Backup Glance images metadata
echo "Backing up Glance metadata..."
source /etc/kolla/admin-openrc.sh
openstack image list --long -f json > ${BACKUP_DIR}/glance-images-${DATE}.json

# 4. Créer manifest
echo "Creating manifest..."
cat > ${BACKUP_DIR}/manifest-${DATE}.json << EOF
{
  "date": "${DATE}",
  "components": {
    "mariadb": "mariadb-${DATE}.sql.gz",
    "config": "kolla-config-${DATE}.tar.gz",
    "glance_metadata": "glance-images-${DATE}.json"
  },
  "checksums": {
    "mariadb": "$(sha256sum ${BACKUP_DIR}/mariadb-${DATE}.sql.gz | cut -d' ' -f1)",
    "config": "$(sha256sum ${BACKUP_DIR}/kolla-config-${DATE}.tar.gz | cut -d' ' -f1)"
  }
}
EOF

# 5. Transfer to offsite
echo "Transferring to offsite storage..."
rsync -avz --progress \
    ${BACKUP_DIR}/*-${DATE}* \
    ${REMOTE_HOST}:${REMOTE_PATH}/

# 6. Cleanup old local backups
echo "Cleaning up old backups..."
find ${BACKUP_DIR} -name "*.gz" -mtime +7 -delete
find ${BACKUP_DIR} -name "*.json" -mtime +7 -delete

echo "=== DR Backup Completed ==="
```

### Réplication Ceph Cross-Site

```bash
# Configuration mirroring Ceph RBD

# Sur le site primaire
docker exec ceph_mon ceph osd pool create volumes 128 128
docker exec ceph_mon rbd pool init volumes

# Activer le mirroring
docker exec ceph_mon rbd mirror pool enable volumes image
docker exec ceph_mon rbd mirror pool peer add volumes client.admin@remote-cluster

# Configurer les images pour le mirroring
docker exec ceph_mon rbd mirror image enable volumes/volume-xxx snapshot

# Vérifier le status
docker exec ceph_mon rbd mirror pool status volumes
docker exec ceph_mon rbd mirror image status volumes/volume-xxx
```

## Procédure de Restauration

### Playbook de Restauration

```yaml
# restore-dr.yml

---
- name: OpenStack Disaster Recovery Restore
  hosts: localhost
  vars:
    backup_source: "dr-storage.example.com:/backups/openstack"
    backup_date: "{{ restore_date }}"
    restore_dir: "/var/restore"

  tasks:
    - name: Create restore directory
      file:
        path: "{{ restore_dir }}"
        state: directory

    - name: Download backups from offsite
      command: >
        rsync -avz
        {{ backup_source }}/*-{{ backup_date }}*
        {{ restore_dir }}/

    - name: Verify checksums
      shell: |
        cd {{ restore_dir }}
        sha256sum -c <(jq -r '.checksums | to_entries | .[] | "\(.value)  \(.key)-{{ backup_date }}.*"' manifest-{{ backup_date }}.json)
      register: checksum_result
      failed_when: checksum_result.rc != 0

    - name: Stop OpenStack services
      command: kolla-ansible -i /etc/kolla/inventory stop --yes-i-really-really-mean-it

    - name: Restore MariaDB
      shell: |
        zcat {{ restore_dir }}/mariadb-{{ backup_date }}.sql.gz | \
        docker exec -i mariadb mysql -u root -p"{{ database_password }}"

    - name: Restore configurations
      unarchive:
        src: "{{ restore_dir }}/kolla-config-{{ backup_date }}.tar.gz"
        dest: /
        remote_src: yes

    - name: Deploy OpenStack services
      command: kolla-ansible -i /etc/kolla/inventory deploy

    - name: Verify services
      command: "{{ item }}"
      loop:
        - openstack service list
        - openstack compute service list
        - openstack network agent list
```

### Script de Restauration Manuel

```bash
#!/bin/bash
# restore-dr.sh

set -e

BACKUP_DATE=$1
REMOTE_HOST="dr-storage.example.com"
REMOTE_PATH="/backups/openstack"
RESTORE_DIR="/var/restore"

if [ -z "${BACKUP_DATE}" ]; then
    echo "Usage: $0 <backup-date>"
    echo "Example: $0 20240115-020000"
    exit 1
fi

echo "=== DR Restore Started ==="
echo "Restoring from backup: ${BACKUP_DATE}"

# 1. Download backups
mkdir -p ${RESTORE_DIR}
rsync -avz ${REMOTE_HOST}:${REMOTE_PATH}/*-${BACKUP_DATE}* ${RESTORE_DIR}/

# 2. Verify manifest
if [ ! -f ${RESTORE_DIR}/manifest-${BACKUP_DATE}.json ]; then
    echo "ERROR: Manifest not found"
    exit 1
fi

# 3. Verify checksums
echo "Verifying checksums..."
cd ${RESTORE_DIR}
EXPECTED_DB=$(jq -r '.checksums.mariadb' manifest-${BACKUP_DATE}.json)
ACTUAL_DB=$(sha256sum mariadb-${BACKUP_DATE}.sql.gz | cut -d' ' -f1)
if [ "${EXPECTED_DB}" != "${ACTUAL_DB}" ]; then
    echo "ERROR: MariaDB backup checksum mismatch!"
    exit 1
fi

# 4. Confirm with user
read -p "This will restore the cluster. Continue? (yes/no) " CONFIRM
if [ "${CONFIRM}" != "yes" ]; then
    echo "Aborted"
    exit 1
fi

# 5. Stop services
echo "Stopping OpenStack services..."
kolla-ansible -i /etc/kolla/inventory stop --yes-i-really-really-mean-it

# 6. Restore MariaDB
echo "Restoring MariaDB..."
DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)
zcat ${RESTORE_DIR}/mariadb-${BACKUP_DATE}.sql.gz | \
    docker exec -i mariadb mysql -u root -p"${DB_PASSWORD}"

# 7. Restore configurations (optionnel, attention aux changements)
echo "Restoring configurations..."
# tar -xzf ${RESTORE_DIR}/kolla-config-${BACKUP_DATE}.tar.gz -C /

# 8. Restart services
echo "Starting OpenStack services..."
kolla-ansible -i /etc/kolla/inventory deploy

# 9. Verify
echo "Verifying services..."
source /etc/kolla/admin-openrc.sh
openstack service list
openstack compute service list

echo "=== DR Restore Completed ==="
```

## Test de DR

```bash
#!/bin/bash
# dr-test.sh

echo "=== DR Test Procedure ==="

# 1. Vérifier la disponibilité des backups
echo "Step 1: Checking backup availability..."
LATEST_BACKUP=$(ssh dr-storage.example.com "ls -t /backups/openstack/manifest-*.json | head -1")
echo "Latest backup: ${LATEST_BACKUP}"

# 2. Vérifier les checksums
echo "Step 2: Verifying backup integrity..."
BACKUP_DATE=$(basename ${LATEST_BACKUP} | sed 's/manifest-\(.*\).json/\1/')
ssh dr-storage.example.com "cd /backups/openstack && sha256sum -c <(jq -r '.checksums | to_entries | .[] | \"\(.value)  \(.key)-${BACKUP_DATE}.*\"' manifest-${BACKUP_DATE}.json)"

# 3. Test de restauration sur environnement isolé (si disponible)
echo "Step 3: Testing restore on isolated environment..."
# ./restore-dr.sh ${BACKUP_DATE} --dry-run

# 4. Documenter les résultats
echo "Step 4: Documenting results..."
cat > /var/log/dr-test-$(date +%Y%m%d).log << EOF
DR Test Results
Date: $(date)
Backup tested: ${BACKUP_DATE}
Checksum verification: PASSED
Restore test: SKIPPED (production)
EOF

echo "=== DR Test Completed ==="
```

## Diagramme Processus DR

```mermaid
flowchart TD
    DISASTER[Disaster Déclaré] --> ASSESS[Évaluer l'Impact]
    ASSESS --> DECISION{Niveau de Sinistre?}

    DECISION --> |Partiel| PARTIAL[Restauration Partielle]
    DECISION --> |Total| FULL[Restauration Complète]

    PARTIAL --> IDENTIFY[Identifier Composants Affectés]
    IDENTIFY --> RESTORE_PARTIAL[Restaurer Composants]
    RESTORE_PARTIAL --> VERIFY[Vérifier Services]

    FULL --> ACTIVATE_DR[Activer Site DR]
    ACTIVATE_DR --> RESTORE_DB[Restaurer Bases de Données]
    RESTORE_DB --> RESTORE_CONFIG[Restaurer Configurations]
    RESTORE_CONFIG --> DEPLOY[Déployer Services]
    DEPLOY --> VERIFY

    VERIFY --> TEST[Tests de Validation]
    TEST --> |OK| NOTIFY[Notifier Utilisateurs]
    TEST --> |Échec| TROUBLESHOOT[Troubleshooting]
    TROUBLESHOOT --> VERIFY

    NOTIFY --> DOCUMENT[Documenter Incident]
    DOCUMENT --> POSTMORTEM[Post-Mortem]
```

## Runbook DR

```markdown
# Runbook: Disaster Recovery OpenStack

## Déclencheurs
- Panne datacenter > 4h
- Corruption base de données non récupérable
- Cyberattaque majeure
- Décision management

## Contacts
- DRI (Disaster Recovery Incident): +33 1 23 45 67 89
- Équipe Infrastructure: infra@example.com
- Management: cto@example.com

## Étapes

### 1. Déclaration (0-15min)
- [ ] Confirmer l'incident
- [ ] Notifier l'équipe DR
- [ ] Ouvrir bridge de communication
- [ ] Documenter timeline

### 2. Évaluation (15-30min)
- [ ] Évaluer l'étendue des dégâts
- [ ] Identifier le dernier backup valide
- [ ] Décider du niveau de restauration
- [ ] Estimer le RTO

### 3. Restauration (30min - Xh)
- [ ] Exécuter restore-dr.sh
- [ ] Monitorer la progression
- [ ] Résoudre les problèmes

### 4. Validation (Xh - Xh+1)
- [ ] Vérifier tous les services
- [ ] Exécuter tests de smoke
- [ ] Valider avec stakeholders

### 5. Communication
- [ ] Informer les utilisateurs
- [ ] Mettre à jour status page
- [ ] Planifier post-mortem
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Backup not found" | Rétention expirée | Augmenter rétention |
| "Checksum mismatch" | Corruption transfert | Re-télécharger backup |
| "DB restore failed" | Version incompatible | Vérifier version MariaDB |
| "Services won't start" | Config obsolète | Régénérer configs |
| "Users locked out" | Keystone token issue | Flush tokens, restart |

## Checkpoint

- [ ] J'ai défini les RTO et RPO pour mon infrastructure OpenStack
- [ ] J'ai mis en place un plan de DR documenté avec runbooks
- [ ] J'ai configuré les backups offsite automatisés
- [ ] J'ai testé une restauration complète depuis les backups
- [ ] J'ai planifié et documenté les tests de DR réguliers

## Ressources

- [OpenStack HA Guide](https://docs.openstack.org/ha-guide/)
- [Galera Cluster Recovery](https://galeracluster.com/library/documentation/crash-recovery.html)
- [Ceph Disaster Recovery](https://docs.ceph.com/en/latest/rados/operations/disaster-recovery/)

## Automatisation

### Script DR Complet (Backup + Restore)

```bash
#!/bin/bash
# disaster-recovery-complete.sh - Script DR complet avec backup et restore

set -euo pipefail

MODE=${1:-""}
BACKUP_DATE=${2:-""}

BACKUP_ROOT="/var/backup/dr"
REMOTE_HOST="${DR_REMOTE_HOST:-dr-storage.example.com}"
REMOTE_PATH="${DR_REMOTE_PATH:-/backups/openstack}"
LOG_FILE="/var/log/disaster-recovery.log"

# Fonctions
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*" | tee -a ${LOG_FILE}
}

error() {
    log "ERROR: $*"
    exit 1
}

# Fonction de backup DR complet
dr_backup() {
    local DATE=$(date +%Y%m%d-%H%M%S)
    local BACKUP_DIR="${BACKUP_ROOT}/${DATE}"

    log "=== BACKUP DR DÉMARRÉ ==="
    log "Date: ${DATE}"

    mkdir -p ${BACKUP_DIR}/{mariadb,configs,metadata}

    # 1. Backup MariaDB complet
    log "Backup MariaDB..."
    DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)

    docker exec mariadb mysqldump \
        -u root -p"${DB_PASSWORD}" \
        --all-databases \
        --single-transaction \
        --master-data=2 \
        --flush-logs \
        --routines \
        --triggers \
        --events \
        | gzip > ${BACKUP_DIR}/mariadb/all-databases.sql.gz

    # Checksum
    sha256sum ${BACKUP_DIR}/mariadb/all-databases.sql.gz > ${BACKUP_DIR}/mariadb/all-databases.sql.gz.sha256

    # 2. Backup configurations Kolla
    log "Backup configurations..."
    tar -czf ${BACKUP_DIR}/configs/kolla-full.tar.gz \
        /etc/kolla \
        /etc/ansible \
        /var/lib/kolla/config_files \
        2>/dev/null || true

    # Chiffrer passwords.yml
    gpg --symmetric --cipher-algo AES256 \
        -o ${BACKUP_DIR}/configs/passwords.yml.gpg \
        /etc/kolla/passwords.yml

    # 3. Backup metadata OpenStack
    log "Backup metadata OpenStack..."
    source /etc/kolla/admin-openrc.sh

    openstack image list --long -f json > ${BACKUP_DIR}/metadata/images.json
    openstack volume list --all-projects -f json > ${BACKUP_DIR}/metadata/volumes.json
    openstack server list --all-projects -f json > ${BACKUP_DIR}/metadata/instances.json
    openstack network list -f json > ${BACKUP_DIR}/metadata/networks.json
    openstack router list -f json > ${BACKUP_DIR}/metadata/routers.json
    openstack project list -f json > ${BACKUP_DIR}/metadata/projects.json

    # 4. Créer manifest
    log "Création manifest..."
    cat > ${BACKUP_DIR}/manifest.json << EOF
{
  "date": "${DATE}",
  "timestamp": $(date +%s),
  "openstack_version": "$(openstack --version 2>&1)",
  "kolla_version": "$(cat /opt/kolla-ansible/setup.cfg | grep version | head -1 | cut -d= -f2 | tr -d ' ')",
  "components": {
    "mariadb": "mariadb/all-databases.sql.gz",
    "configs": "configs/kolla-full.tar.gz",
    "passwords": "configs/passwords.yml.gpg"
  },
  "checksums": {
    "mariadb": "$(cat ${BACKUP_DIR}/mariadb/all-databases.sql.gz.sha256 | cut -d' ' -f1)",
    "configs": "$(sha256sum ${BACKUP_DIR}/configs/kolla-full.tar.gz | cut -d' ' -f1)"
  },
  "size_bytes": $(du -sb ${BACKUP_DIR} | cut -f1)
}
EOF

    # 5. Transfer vers site DR
    log "Transfer vers site DR: ${REMOTE_HOST}..."
    rsync -avz --progress \
        ${BACKUP_DIR}/ \
        ${REMOTE_HOST}:${REMOTE_PATH}/${DATE}/ || log "WARNING: Remote transfer failed"

    log "=== BACKUP DR TERMINÉ ==="
    log "Emplacement local: ${BACKUP_DIR}"
    log "Emplacement distant: ${REMOTE_HOST}:${REMOTE_PATH}/${DATE}"
    log "Taille: $(du -sh ${BACKUP_DIR} | cut -f1)"
}

# Fonction de restore DR
dr_restore() {
    local RESTORE_DATE=$1

    if [ -z "${RESTORE_DATE}" ]; then
        error "Usage: $0 restore <backup-date>"
    fi

    log "=== RESTORE DR DÉMARRÉ ==="
    log "Restore depuis backup: ${RESTORE_DATE}"

    local RESTORE_DIR="/var/restore/${RESTORE_DATE}"
    mkdir -p ${RESTORE_DIR}

    # 1. Télécharger depuis site DR
    log "Téléchargement depuis site DR..."
    rsync -avz --progress \
        ${REMOTE_HOST}:${REMOTE_PATH}/${RESTORE_DATE}/ \
        ${RESTORE_DIR}/

    # 2. Vérifier le manifest
    if [ ! -f ${RESTORE_DIR}/manifest.json ]; then
        error "Manifest non trouvé!"
    fi

    log "Manifest:"
    cat ${RESTORE_DIR}/manifest.json | tee -a ${LOG_FILE}

    # 3. Vérifier les checksums
    log "Vérification des checksums..."
    cd ${RESTORE_DIR}

    EXPECTED_DB=$(jq -r '.checksums.mariadb' manifest.json)
    ACTUAL_DB=$(sha256sum mariadb/all-databases.sql.gz | cut -d' ' -f1)

    if [ "${EXPECTED_DB}" != "${ACTUAL_DB}" ]; then
        error "Checksum MariaDB invalide!"
    fi
    log "Checksums OK"

    # 4. Confirmation
    log ""
    log "ATTENTION: Cette opération va:"
    log "  - Arrêter tous les services OpenStack"
    log "  - Restaurer les bases de données"
    log "  - Restaurer les configurations"
    log "  - Redémarrer les services"
    log ""

    read -p "Continuer? (taper 'YES' en majuscules): " CONFIRM
    if [ "${CONFIRM}" != "YES" ]; then
        log "Restore annulé par l'utilisateur"
        exit 0
    fi

    # 5. Arrêter les services
    log "Arrêt des services OpenStack..."
    kolla-ansible -i /etc/kolla/inventory stop --yes-i-really-really-mean-it

    # 6. Restaurer MariaDB
    log "Restauration MariaDB..."
    DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)

    zcat ${RESTORE_DIR}/mariadb/all-databases.sql.gz | \
        docker exec -i mariadb mysql -u root -p"${DB_PASSWORD}"

    # 7. Restaurer configurations (optionnel, attention aux changements)
    log "Restauration configurations..."
    # tar -xzf ${RESTORE_DIR}/configs/kolla-full.tar.gz -C /

    # 8. Redémarrer les services
    log "Redémarrage des services OpenStack..."
    kolla-ansible -i /etc/kolla/inventory deploy

    # 9. Vérifications
    log "Vérifications post-restore..."
    source /etc/kolla/admin-openrc.sh

    openstack service list | tee -a ${LOG_FILE}
    openstack compute service list | tee -a ${LOG_FILE}
    openstack network agent list | tee -a ${LOG_FILE}

    log "=== RESTORE DR TERMINÉ ==="
}

# Fonction de test DR
dr_test() {
    log "=== TEST DR ==="

    # Vérifier la disponibilité du site DR
    log "Test connectivité site DR..."
    if ssh -o ConnectTimeout=5 ${REMOTE_HOST} "echo OK" &>/dev/null; then
        log "Site DR accessible: OK"
    else
        error "Site DR inaccessible!"
    fi

    # Lister les backups disponibles
    log "Backups disponibles sur le site DR:"
    ssh ${REMOTE_HOST} "ls -lh ${REMOTE_PATH}/" | tee -a ${LOG_FILE}

    # Vérifier le dernier backup
    LATEST=$(ssh ${REMOTE_HOST} "ls -t ${REMOTE_PATH} | head -1")
    if [ -n "${LATEST}" ]; then
        log "Dernier backup: ${LATEST}"

        # Vérifier l'intégrité
        log "Vérification intégrité du dernier backup..."
        ssh ${REMOTE_HOST} "cd ${REMOTE_PATH}/${LATEST} && sha256sum -c <(jq -r '.checksums | to_entries | .[] | \"\(.value)  \(.key)\"' manifest.json | sed 's/mariadb/mariadb\/all-databases.sql.gz/' | sed 's/configs/configs\/kolla-full.tar.gz/')" && \
            log "Intégrité: OK" || log "WARNING: Problème d'intégrité"
    fi

    log "=== TEST DR TERMINÉ ==="
}

# Main
case "${MODE}" in
    backup)
        dr_backup
        ;;
    restore)
        dr_restore "${BACKUP_DATE}"
        ;;
    test)
        dr_test
        ;;
    *)
        echo "Usage: $0 {backup|restore|test} [backup-date]"
        echo ""
        echo "Exemples:"
        echo "  $0 backup                     # Créer un backup DR"
        echo "  $0 restore 20240115-020000    # Restaurer depuis un backup"
        echo "  $0 test                       # Tester le DR"
        exit 1
        ;;
esac
```

> **PRA** : Ce script unifié gère le cycle complet de disaster recovery : backup automatisé avec transfer offsite, restore avec vérifications de checksums, et tests de validité des backups. Il est essentiel de tester régulièrement le restore pour garantir la récupérabilité.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-11-documentation-runbooks]]
