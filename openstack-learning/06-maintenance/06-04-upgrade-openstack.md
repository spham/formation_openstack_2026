# Upgrade OpenStack

## Introduction

L'upgrade d'OpenStack est une opération critique qui nécessite une planification minutieuse. Chaque release majeure (Antelope, Bobcat, Caracal) apporte des nouvelles fonctionnalités mais aussi des changements d'API, des dépréciations, et des modifications de schéma de base de données. Une stratégie d'upgrade bien exécutée minimise les temps d'arrêt et les risques.

Avec Kolla-Ansible, l'upgrade bénéficie de l'automatisation : les containers sont mis à jour de manière ordonnée, les migrations de base de données sont gérées automatiquement, et le rollback est facilité par la nature containerisée du déploiement. Cependant, la préparation reste essentielle.

Cette documentation couvre la planification d'un upgrade, les procédures détaillées avec Kolla-Ansible, la gestion des problèmes courants, et les tests de validation post-upgrade.

## Prérequis

- [[openstack-learning/06-maintenance/06-03-backup-restoration|Stratégie de backup et restauration testée]]
- [[openstack-learning/02-deploiement/02-01-kolla-ansible-bases|Maîtrise de Kolla-Ansible]]
- Fenêtre de maintenance planifiée et approuvée
- Environnement de test pour valider l'upgrade
- Release notes de la version cible lues et comprises

## Points à Apprendre

### [[Planification upgrade]]
### [[Procédure Kolla-Ansible]]
### [[Migrations base de données]]
### [[Tests validation]]
### [[Rollback]]

## Versions OpenStack

```mermaid
timeline
    title OpenStack Releases
    2023 : Antelope (2023.1) : Bobcat (2023.2)
    2024 : Caracal (2024.1) : Dalmatian (2024.2)
    2025 : Epoxy (2025.1) : Future
```

## Planification de l'Upgrade

### Checklist Pré-Upgrade

```markdown
## 1. Préparation (J-7)
- [ ] Lire les release notes de la version cible
- [ ] Identifier les dépréciations qui nous concernent
- [ ] Vérifier la compatibilité des versions (Python, OS, dépendances)
- [ ] Tester l'upgrade sur un environnement de staging
- [ ] Planifier la fenêtre de maintenance
- [ ] Informer les utilisateurs

## 2. Backups (J-1)
- [ ] Backup complet des bases de données MariaDB
- [ ] Backup des configurations (/etc/kolla)
- [ ] Snapshot des volumes critiques
- [ ] Vérifier que les backups sont restaurables
- [ ] Documenter l'état actuel (versions, configs)

## 3. Validation Pré-Upgrade (H-2)
- [ ] Vérifier l'état de santé du cluster
- [ ] Résoudre les alertes en cours
- [ ] Vérifier l'espace disque disponible
- [ ] Vérifier la connectivité réseau
- [ ] S'assurer qu'aucune opération longue est en cours

## 4. Communication
- [ ] Envoyer la notification de maintenance
- [ ] Préparer le plan de communication en cas de problème
- [ ] S'assurer que l'équipe est disponible
```

### Script de Vérification Pré-Upgrade

```bash
#!/bin/bash
# pre-upgrade-check.sh

source /etc/kolla/admin-openrc.sh

echo "=== Pre-Upgrade Health Check ==="
echo ""

# Vérifier les services OpenStack
echo "Checking OpenStack services..."
openstack service list -f table

# Vérifier les agents Neutron
echo ""
echo "Checking Neutron agents..."
openstack network agent list -f table

# Vérifier les hyperviseurs
echo ""
echo "Checking compute services..."
openstack compute service list -f table

# Vérifier les instances en erreur
echo ""
echo "Checking for instances in error state..."
ERROR_VMS=$(openstack server list --all-projects --status ERROR -f value -c ID | wc -l)
if [ ${ERROR_VMS} -gt 0 ]; then
    echo "WARNING: ${ERROR_VMS} instances in ERROR state!"
    openstack server list --all-projects --status ERROR
fi

# Vérifier les migrations en cours
echo ""
echo "Checking for active migrations..."
MIGRATIONS=$(openstack server migration list --all-projects --status running -f value | wc -l)
if [ ${MIGRATIONS} -gt 0 ]; then
    echo "ERROR: ${MIGRATIONS} migrations in progress!"
    exit 1
fi

# Vérifier l'espace disque
echo ""
echo "Checking disk space..."
df -h / /var/lib/docker /var/lib/mysql 2>/dev/null

# Vérifier les containers
echo ""
echo "Checking container status..."
docker ps --filter "status=exited" --format "table {{.Names}}\t{{.Status}}"

# Vérifier Galera cluster
echo ""
echo "Checking Galera cluster..."
docker exec mariadb mysql -u root -p${DATABASE_PASSWORD} -e "SHOW STATUS LIKE 'wsrep_cluster_size';"

echo ""
echo "=== Pre-upgrade check completed ==="
```

## Procédure d'Upgrade Kolla-Ansible

### Étape 1 : Mettre à jour Kolla-Ansible

```bash
# Backup de l'environnement actuel
cp -r /etc/kolla /etc/kolla.backup.$(date +%Y%m%d)

# Mettre à jour Kolla-Ansible
cd /opt/kolla-ansible
git fetch --all
git checkout stable/caracal  # ou la version cible

# Mettre à jour les dépendances
pip install -U pip
pip install -r requirements.txt

# Régénérer la configuration si nécessaire
kolla-genpwd  # Seulement pour nouveaux mots de passe
kolla-ansible -i /etc/kolla/inventory genconfig
```

### Étape 2 : Pull des Nouvelles Images

```bash
# Télécharger les nouvelles images
kolla-ansible -i /etc/kolla/inventory pull

# Vérifier les images téléchargées
docker images | grep -E "^kolla|^quay.io/openstack"
```

### Étape 3 : Upgrade

```bash
# Upgrade avec précautions
kolla-ansible -i /etc/kolla/inventory upgrade \
    --yes-i-really-really-mean-it

# Ou upgrade par service pour plus de contrôle
kolla-ansible -i /etc/kolla/inventory upgrade --tags keystone
kolla-ansible -i /etc/kolla/inventory upgrade --tags nova
kolla-ansible -i /etc/kolla/inventory upgrade --tags neutron
kolla-ansible -i /etc/kolla/inventory upgrade --tags cinder
kolla-ansible -i /etc/kolla/inventory upgrade --tags glance
```

### Étape 4 : Migrations de Base de Données

```bash
# Les migrations sont normalement automatiques, mais vérifier :

# Keystone
docker exec keystone keystone-manage db_sync

# Nova
docker exec nova_api nova-manage api_db sync
docker exec nova_api nova-manage db sync
docker exec nova_api nova-manage cell_v2 map_cell0
docker exec nova_api nova-manage cell_v2 simple_cell_setup

# Neutron
docker exec neutron_server neutron-db-manage upgrade heads

# Cinder
docker exec cinder_api cinder-manage db sync

# Vérifier qu'il n'y a pas d'erreurs
docker logs keystone 2>&1 | tail -50
docker logs nova_api 2>&1 | tail -50
```

## Validation Post-Upgrade

```bash
#!/bin/bash
# post-upgrade-validation.sh

source /etc/kolla/admin-openrc.sh

echo "=== Post-Upgrade Validation ==="

# Vérifier les versions
echo ""
echo "Checking OpenStack versions..."
openstack versions show

# Vérifier les services
echo ""
echo "Checking service status..."
openstack service list
openstack endpoint list

# Test Keystone
echo ""
echo "Testing Keystone..."
openstack token issue
openstack project list

# Test Nova
echo ""
echo "Testing Nova..."
openstack flavor list
openstack image list
openstack hypervisor list

# Test Neutron
echo ""
echo "Testing Neutron..."
openstack network list
openstack router list
openstack network agent list

# Test Cinder
echo ""
echo "Testing Cinder..."
openstack volume service list
openstack volume list --all-projects

# Test création d'instance (optionnel)
echo ""
echo "Creating test instance..."
TEST_NET=$(openstack network list -f value -c ID | head -1)
openstack server create \
    --image cirros \
    --flavor m1.tiny \
    --network ${TEST_NET} \
    upgrade-test-vm \
    --wait

# Vérifier l'instance
openstack server show upgrade-test-vm

# Nettoyer
openstack server delete upgrade-test-vm --wait

echo ""
echo "=== Validation completed ==="
```

## Diagramme Processus d'Upgrade

```mermaid
flowchart TD
    START[Début Upgrade] --> CHECK[Health Check]
    CHECK --> |OK| BACKUP[Backup Complet]
    CHECK --> |Erreurs| FIX[Résoudre Problèmes]
    FIX --> CHECK

    BACKUP --> PULL[Pull Nouvelles Images]
    PULL --> UPGRADE[Kolla Upgrade]

    UPGRADE --> |Keystone| KEY[Upgrade Keystone]
    KEY --> |Nova| NOV[Upgrade Nova]
    NOV --> |Neutron| NEU[Upgrade Neutron]
    NEU --> |Cinder| CIN[Upgrade Cinder]
    CIN --> |Glance| GLA[Upgrade Glance]
    GLA --> |Autres| OTHER[Autres Services]

    OTHER --> MIGRATE[Migrations DB]
    MIGRATE --> VALIDATE[Validation]

    VALIDATE --> |OK| DONE[Upgrade Terminé]
    VALIDATE --> |Erreur| ROLLBACK[Rollback]
    ROLLBACK --> RESTORE[Restaurer Backup]
    RESTORE --> RESTART[Redéployer Version Précédente]
```

## Rollback

```bash
#!/bin/bash
# rollback-upgrade.sh

echo "=== Starting Rollback ==="

# Arrêter les services
kolla-ansible -i /etc/kolla/inventory stop --yes-i-really-really-mean-it

# Restaurer la configuration
cp -r /etc/kolla /etc/kolla.failed.$(date +%Y%m%d)
cp -r /etc/kolla.backup.* /etc/kolla

# Restaurer les bases de données
./restore-mariadb.sh /var/backup/mariadb/pre-upgrade-backup.sql.gz

# Redéployer l'ancienne version
cd /opt/kolla-ansible
git checkout stable/antelope  # Version précédente
pip install -r requirements.txt

# Pull anciennes images
kolla-ansible -i /etc/kolla/inventory pull

# Redéployer
kolla-ansible -i /etc/kolla/inventory deploy

echo "=== Rollback completed ==="
```

## Upgrade sans Interruption

```bash
# Pour les environnements HA, upgrade rolling

# Upgrade controller par controller
for CTRL in controller1 controller2 controller3; do
    echo "Upgrading ${CTRL}..."

    # Upgrade ce nœud uniquement
    kolla-ansible -i /etc/kolla/inventory upgrade \
        --limit ${CTRL} \
        --yes-i-really-really-mean-it

    # Attendre que le nœud soit stable
    sleep 60

    # Vérifier la santé
    ./health-check.sh ${CTRL}
done

# Upgrade compute nodes (peut être parallélisé par batch)
COMPUTE_BATCH_SIZE=5
COMPUTE_NODES=$(grep compute /etc/kolla/inventory | grep -v "^\[" | cut -d' ' -f1)

echo "${COMPUTE_NODES}" | xargs -n${COMPUTE_BATCH_SIZE} -P1 bash -c '
    for NODE in "$@"; do
        kolla-ansible -i /etc/kolla/inventory upgrade \
            --limit ${NODE} \
            --tags nova,neutron \
            --yes-i-really-really-mean-it &
    done
    wait
' _
```

## Release Notes - Points Critiques

### Antelope → Bobcat

```yaml
# Changements importants
deprecated:
  - nova-consoleauth  # Supprimé
  - placement standalone  # Maintenant intégré

new_features:
  - nova: Unified limits
  - neutron: OVN improvements

breaking_changes:
  - API microversions minimum augmentées
  - Configuration policy.json → policy.yaml
```

### Bobcat → Caracal

```yaml
deprecated:
  - Cinder backup drivers legacy

new_features:
  - Keystone: Federation improvements
  - Nova: Cross-cell resize

config_changes:
  - Nouveau format logging
  - Nouvelles options Neutron OVN
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "DB migration failed" | Schema incompatible | Vérifier les migrations pending |
| "Service won't start" | Config obsolète | Mettre à jour la config |
| "API version mismatch" | Client trop ancien | Mettre à jour openstackclient |
| "Container keeps restarting" | Dépendance manquante | Vérifier les logs |
| "Galera sync failed" | Cluster désynchronisé | Resync Galera |

## Checkpoint

- [ ] J'ai lu et compris les release notes de la version cible
- [ ] J'ai effectué un backup complet avant l'upgrade
- [ ] J'ai testé l'upgrade sur un environnement de staging
- [ ] J'ai exécuté un upgrade avec succès via Kolla-Ansible
- [ ] J'ai validé tous les services après l'upgrade et documenté la procédure

## Ressources

- [OpenStack Release Notes](https://releases.openstack.org/)
- [Kolla-Ansible Upgrade Guide](https://docs.openstack.org/kolla-ansible/latest/user/operating-kolla.html#upgrading)
- [OpenStack Upgrade Checklist](https://docs.openstack.org/operations-guide/ops-upgrades.html)

## Automatisation

### Script d'Upgrade Automatisé avec Rollback

```bash
#!/bin/bash
# openstack-upgrade.sh - Upgrade automatisé OpenStack avec checks et rollback

set -euo pipefail

# Configuration
TARGET_RELEASE=${1:-"caracal"}
BACKUP_DIR="/var/backup/pre-upgrade-$(date +%Y%m%d)"
LOG_FILE="/var/log/openstack-upgrade.log"
KOLLA_ANSIBLE_DIR="/opt/kolla-ansible"

# Fonctions
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*" | tee -a ${LOG_FILE}
}

error() {
    log "ERROR: $*"
    exit 1
}

# Vérifications pré-upgrade
pre_upgrade_checks() {
    log "=== Vérifications pré-upgrade ==="

    # Vérifier que tous les services sont UP
    source /etc/kolla/admin-openrc.sh

    log "Checking OpenStack services..."
    openstack compute service list --format value | grep -q "down" && error "Compute services down detected"
    openstack network agent list --format value | grep -q "xxx" && error "Network agents down detected"

    # Vérifier l'espace disque
    log "Checking disk space..."
    DISK_AVAIL=$(df /var/lib/docker --output=pcent | tail -1 | tr -d ' %')
    if [ ${DISK_AVAIL} -gt 80 ]; then
        error "Disk space > 80% used"
    fi

    # Vérifier qu'il n'y a pas de migrations en cours
    log "Checking for active migrations..."
    MIGRATIONS=$(openstack server migration list --all-projects --status running -f value | wc -l)
    if [ ${MIGRATIONS} -gt 0 ]; then
        error "Active migrations detected"
    fi

    log "Pre-upgrade checks PASSED"
}

# Backup complet avant upgrade
create_backup() {
    log "=== Création du backup pré-upgrade ==="

    mkdir -p ${BACKUP_DIR}

    # Backup MariaDB
    log "Backing up MariaDB..."
    DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)
    docker exec mariadb mysqldump \
        -u root -p"${DB_PASSWORD}" \
        --all-databases \
        --single-transaction \
        | gzip > ${BACKUP_DIR}/mariadb-pre-upgrade.sql.gz

    # Backup configs
    log "Backing up configurations..."
    tar -czf ${BACKUP_DIR}/kolla-configs.tar.gz /etc/kolla /etc/ansible

    # Sauvegarder la version actuelle
    openstack versions show > ${BACKUP_DIR}/versions-before.txt

    log "Backup créé: ${BACKUP_DIR}"
}

# Upgrade Kolla-Ansible
upgrade_kolla_ansible() {
    log "=== Upgrade de Kolla-Ansible ==="

    cd ${KOLLA_ANSIBLE_DIR}

    # Backup de la branche actuelle
    CURRENT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
    log "Current branch: ${CURRENT_BRANCH}"

    # Checkout de la nouvelle version
    log "Checking out stable/${TARGET_RELEASE}..."
    git fetch --all
    git checkout stable/${TARGET_RELEASE} || error "Failed to checkout ${TARGET_RELEASE}"

    # Mise à jour des dépendances
    log "Updating Python dependencies..."
    pip install -U pip
    pip install -r requirements.txt

    log "Kolla-Ansible upgraded to ${TARGET_RELEASE}"
}

# Pull des nouvelles images
pull_images() {
    log "=== Téléchargement des nouvelles images ==="

    kolla-ansible -i /etc/kolla/inventory pull || error "Failed to pull images"

    log "Images pulled successfully"
}

# Upgrade OpenStack
perform_upgrade() {
    log "=== Upgrade OpenStack ==="

    # Upgrade par service pour un meilleur contrôle
    SERVICES="keystone glance nova neutron cinder horizon"

    for SERVICE in ${SERVICES}; do
        log "Upgrading ${SERVICE}..."
        kolla-ansible -i /etc/kolla/inventory upgrade --tags ${SERVICE} --yes-i-really-really-mean-it || {
            error "Failed to upgrade ${SERVICE}"
        }
        sleep 10
    done

    log "OpenStack upgraded successfully"
}

# Vérifications post-upgrade
post_upgrade_checks() {
    log "=== Vérifications post-upgrade ==="

    source /etc/kolla/admin-openrc.sh

    # Vérifier les versions
    log "Checking versions..."
    openstack versions show > ${BACKUP_DIR}/versions-after.txt

    # Vérifier les services
    log "Checking service status..."
    openstack service list || error "Service list failed"
    openstack compute service list || error "Compute service list failed"
    openstack network agent list || error "Network agent list failed"

    # Test de création d'instance
    log "Testing instance creation..."
    TEST_NET=$(openstack network list -f value -c ID | head -1)
    openstack server create \
        --image cirros \
        --flavor m1.tiny \
        --network ${TEST_NET} \
        upgrade-test-$(date +%s) \
        --wait || error "Failed to create test instance"

    # Nettoyer l'instance de test
    openstack server delete upgrade-test-$(date +%s) --wait

    log "Post-upgrade checks PASSED"
}

# Rollback en cas d'échec
rollback() {
    log "=== ROLLBACK ==="
    log "Restoring from backup: ${BACKUP_DIR}"

    # Arrêter les services
    kolla-ansible -i /etc/kolla/inventory stop --yes-i-really-really-mean-it

    # Restaurer MariaDB
    DB_PASSWORD=$(grep -oP 'database_password: \K.*' /etc/kolla/passwords.yml)
    zcat ${BACKUP_DIR}/mariadb-pre-upgrade.sql.gz | \
        docker exec -i mariadb mysql -u root -p"${DB_PASSWORD}"

    # Restaurer configs
    tar -xzf ${BACKUP_DIR}/kolla-configs.tar.gz -C /

    # Revenir à l'ancienne version de Kolla
    cd ${KOLLA_ANSIBLE_DIR}
    git checkout ${CURRENT_BRANCH}
    pip install -r requirements.txt

    # Redéployer
    kolla-ansible -i /etc/kolla/inventory deploy

    log "Rollback completed"
}

# Main
main() {
    log "=========================================="
    log "OpenStack Upgrade vers ${TARGET_RELEASE}"
    log "=========================================="

    # Trap pour rollback automatique en cas d'erreur
    trap rollback ERR

    pre_upgrade_checks
    create_backup
    upgrade_kolla_ansible
    pull_images
    perform_upgrade
    post_upgrade_checks

    log "=========================================="
    log "Upgrade terminé avec succès!"
    log "=========================================="
}

# Exécution
if [ $# -eq 0 ]; then
    echo "Usage: $0 <target-release>"
    echo "Example: $0 caracal"
    exit 1
fi

main "$@"
```

> **PRA** : Ce script automatise l'upgrade OpenStack avec des vérifications pré/post-upgrade et un mécanisme de rollback automatique en cas d'échec. Il permet de minimiser les erreurs humaines et d'accélérer les opérations d'upgrade.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-05-scaling-services]]
