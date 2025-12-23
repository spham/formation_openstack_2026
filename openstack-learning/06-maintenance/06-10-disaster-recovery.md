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

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-11-documentation-runbooks]]
