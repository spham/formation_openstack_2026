# Premier Déploiement OpenStack

## Introduction

C'est le moment de vérité : le déploiement de votre infrastructure OpenStack. Cette étape prend généralement 20 à 45 minutes selon la puissance du serveur et la vitesse de téléchargement des images Docker. C'est un processus largement automatisé, mais qui peut échouer pour diverses raisons.

Le déploiement se déroule en plusieurs phases : pull des images Docker, création des conteneurs, configuration de chaque service, et validation des endpoints. Kolla-Ansible respecte l'ordre des dépendances : d'abord l'infrastructure (MariaDB, RabbitMQ, Memcached), puis l'identité (Keystone), puis les services core (Glance, Placement, Nova, Neutron, Cinder), et enfin les services auxiliaires (Horizon).

Cette documentation couvre les étapes prechecks et deploy, les erreurs les plus courantes et leurs solutions, ainsi que les commandes de validation post-déploiement.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-04-bootstrap-servers|Bootstrap des serveurs]]
- Un système bootstrapé avec Docker fonctionnel
- Au moins 1-2 heures devant vous (le déploiement est long)
- Une connexion Internet stable pour télécharger les images Docker

## Points à Apprendre

### [[Prechecks]]
- Vérifications pré-déploiement
- Résolution des warnings
- Validation de la configuration

### [[Déploiement]]
- Phases du déploiement
- Monitoring de la progression
- Logs en temps réel

### [[Gestion des erreurs]]
- Erreurs courantes
- Stratégies de reprise
- Rollback

### [[Validation post-deploy]]
- Tests de santé
- Endpoints fonctionnels
- Premier accès

## Workflow de Déploiement

```mermaid
sequenceDiagram
    participant Admin
    participant Kolla as Kolla-Ansible
    participant Docker
    participant Services

    Admin->>Kolla: 1. kolla-ansible prechecks

    rect rgb(255, 240, 200)
        Note over Kolla: Vérifications
        Kolla->>Kolla: Valider configuration
        Kolla->>Docker: Vérifier Docker
        Kolla->>Kolla: Vérifier ports libres
        Kolla-->>Admin: OK ou ERREURS
    end

    Admin->>Kolla: 2. kolla-ansible deploy

    rect rgb(200, 240, 200)
        Note over Kolla,Docker: Phase 1: Infrastructure
        Kolla->>Docker: Deploy MariaDB
        Kolla->>Docker: Deploy RabbitMQ
        Kolla->>Docker: Deploy Memcached
    end

    rect rgb(200, 220, 255)
        Note over Kolla,Services: Phase 2: Identity
        Kolla->>Docker: Deploy Keystone
        Kolla->>Services: Bootstrap Keystone DB
        Kolla->>Services: Créer endpoints
    end

    rect rgb(220, 200, 255)
        Note over Kolla,Services: Phase 3: Core Services
        Kolla->>Docker: Deploy Glance
        Kolla->>Docker: Deploy Placement
        Kolla->>Docker: Deploy Nova
        Kolla->>Docker: Deploy Neutron
        Kolla->>Docker: Deploy Cinder
    end

    rect rgb(255, 200, 200)
        Note over Kolla,Services: Phase 4: Dashboard
        Kolla->>Docker: Deploy Horizon
        Kolla->>Docker: Deploy HAProxy
    end

    Kolla-->>Admin: Déploiement terminé

    Admin->>Kolla: 3. kolla-ansible post-deploy
    Kolla-->>Admin: Credentials générés
```

## Étape 1 : Prechecks

```bash
# Activer l'environnement
source /opt/kolla-venv/bin/activate

# Exécuter les vérifications préalables
kolla-ansible -i /etc/kolla/all-in-one prechecks
```

### Sortie Attendue (Success)

```
PLAY [Gather facts for all hosts] ***********************************************
ok: [localhost]

PLAY [Apply role prechecks] *****************************************************

TASK [prechecks : Checking Docker version] **************************************
ok: [localhost]

TASK [prechecks : Checking if 'MountFlags' for Docker is configured] ***********
ok: [localhost]

TASK [prechecks : Checking empty passwords in passwords.yml] ********************
ok: [localhost]

TASK [prechecks : Checking if kolla_internal_vip_address is set] ****************
ok: [localhost]

TASK [prechecks : Checking ports are not occupied] ******************************
ok: [localhost]

...

PLAY RECAP **********************************************************************
localhost                  : ok=85   changed=0    unreachable=0    failed=0
```

### Erreurs Courantes Prechecks

```bash
# Erreur: Port déjà utilisé
# TASK [prechecks : Checking port 3306 is not occupied]
# fatal: [localhost]: FAILED! => {"msg": "Port 3306 is already in use"}

# Solution: Trouver et arrêter le service
sudo lsof -i :3306
sudo systemctl stop mysql
# Ou dans globals.yml: utiliser un port différent

# Erreur: Docker version trop ancienne
# Solution:
apt-get update && apt-get install -y docker-ce docker-ce-cli

# Erreur: Passwords vides
# Solution:
kolla-genpwd

# Erreur: VIP unreachable
# Solution: Vérifier que l'IP est accessible sur l'interface réseau
```

## Étape 2 : Déploiement

```bash
# Lancer le déploiement
kolla-ansible -i /etc/kolla/all-in-one deploy

# Avec verbosité pour debug
kolla-ansible -i /etc/kolla/all-in-one deploy -v

# Déployer seulement certains services
kolla-ansible -i /etc/kolla/all-in-one deploy --tags keystone,glance
```

### Monitoring de la Progression

```bash
# Dans un autre terminal, surveiller les conteneurs
watch -n 2 'docker ps --format "table {{.Names}}\t{{.Status}}"'

# Surveiller les logs d'un service spécifique
docker logs -f keystone

# Surveiller l'utilisation ressources
htop
```

### Durée Estimée par Phase

| Phase | Services | Durée estimée |
|-------|----------|---------------|
| Infrastructure | MariaDB, RabbitMQ, Memcached | 3-5 min |
| Identity | Keystone | 2-3 min |
| Image | Glance | 2-3 min |
| Compute | Placement, Nova | 5-8 min |
| Network | Neutron, OVS | 5-8 min |
| Storage | Cinder | 3-5 min |
| Dashboard | Horizon, HAProxy | 3-5 min |
| **Total** | | **25-40 min** |

## Gestion des Erreurs de Déploiement

```mermaid
flowchart TD
    A[Erreur durant deploy] --> B{Type d'erreur}

    B -->|Image pull fail| C[Vérifier registry/réseau]
    B -->|Container fail to start| D[Vérifier logs conteneur]
    B -->|DB bootstrap fail| E[Vérifier MariaDB]
    B -->|Service timeout| F[Augmenter timeout]

    C --> C1[docker pull manuellement<br>Vérifier credentials registry]
    D --> D1[docker logs <container><br>Analyser erreur]
    E --> E1[docker logs mariadb<br>Vérifier espace disque]
    F --> F1[Modifier ansible.cfg<br>timeout = 300]

    C1 --> G[Relancer deploy]
    D1 --> G
    E1 --> G
    F1 --> G

    G --> H{Succès ?}
    H -->|Oui| I[Continuer post-deploy]
    H -->|Non| J[Analyser avec -vvv]
```

### Erreurs Fréquentes et Solutions

```bash
# Erreur: Image pull failed
# Solution 1: Vérifier la connectivité au registry
docker pull quay.io/openstack.kolla/keystone:2024.1-ubuntu-jammy

# Solution 2: Utiliser un registry local
# Voir [[00-05-docker-registry-local]]

# Erreur: Container exited immediately
# Diagnostic:
docker logs mariadb
docker inspect mariadb

# Erreur: Database connection refused
# Vérifier MariaDB:
docker exec -it mariadb mysql -u root -p
# Mot de passe dans /etc/kolla/passwords.yml

# Erreur: Keystone bootstrap failed
# Cause probable: MariaDB pas prêt
# Solution:
docker restart mariadb
sleep 30
# Relancer deploy

# Erreur: Timeout during service registration
# Solution: Augmenter le timeout
cat >> /etc/kolla/ansible.cfg << 'EOF'
[defaults]
timeout = 300
EOF
```

### Reprise après Erreur

```bash
# Relancer tout le déploiement (idempotent)
kolla-ansible -i /etc/kolla/all-in-one deploy

# Relancer à partir d'un service spécifique
kolla-ansible -i /etc/kolla/all-in-one deploy --tags nova

# Ignorer les erreurs sur un service (déconseillé)
kolla-ansible -i /etc/kolla/all-in-one deploy --skip-tags cinder

# Reset complet et recommencer
kolla-ansible -i /etc/kolla/all-in-one destroy --yes-i-really-really-mean-it
kolla-ansible -i /etc/kolla/all-in-one deploy
```

## Étape 3 : Post-Deploy

```bash
# Générer les fichiers d'authentification
kolla-ansible -i /etc/kolla/all-in-one post-deploy
```

### Fichiers Générés

```bash
# Fichier d'authentification shell
ls -la /etc/kolla/admin-openrc.sh

# Fichier clouds.yaml
ls -la /etc/kolla/clouds.yaml

# Afficher le contenu
cat /etc/kolla/admin-openrc.sh
```

### Configuration du Client

```bash
# Option 1: Sourcer le fichier RC
source /etc/kolla/admin-openrc.sh
openstack service list

# Option 2: Utiliser clouds.yaml
mkdir -p ~/.config/openstack
cp /etc/kolla/clouds.yaml ~/.config/openstack/
export OS_CLOUD=kolla-admin
openstack service list
```

## Validation Post-Déploiement

### Tests Rapides

```bash
# Vérifier les services
openstack service list

# Vérifier les endpoints
openstack endpoint list

# Vérifier les compute services
openstack compute service list

# Vérifier les network agents
openstack network agent list

# Vérifier Keystone
openstack token issue
```

### Script de Validation Complet

```bash
#!/bin/bash
# validate-deployment.sh

source /etc/kolla/admin-openrc.sh

echo "=== Validation Déploiement OpenStack ==="

# Services
echo -e "\n[Services enregistrés]"
openstack service list -f table

# Endpoints
echo -e "\n[Endpoints]"
openstack endpoint list --interface public -f table

# Compute
echo -e "\n[Services Compute]"
openstack compute service list -f table

# Network
echo -e "\n[Agents Network]"
openstack network agent list -f table

# Images (devrait être vide)
echo -e "\n[Images]"
openstack image list -f table

# Networks (devrait être vide)
echo -e "\n[Networks]"
openstack network list -f table

# Horizon
echo -e "\n[Horizon Dashboard]"
VIP=$(grep kolla_internal_vip_address /etc/kolla/globals.yml | awk '{print $2}' | tr -d '"')
curl -s -o /dev/null -w "HTTP Status: %{http_code}\n" http://${VIP}/

echo -e "\n=== Validation terminée ==="
```

## Accès à Horizon

```bash
# Récupérer l'URL et le mot de passe admin
VIP=$(grep kolla_internal_vip_address /etc/kolla/globals.yml | awk '{print $2}' | tr -d '"')
ADMIN_PASS=$(grep keystone_admin_password /etc/kolla/passwords.yml | awk '{print $2}')

echo "URL: http://${VIP}/"
echo "Username: admin"
echo "Password: ${ADMIN_PASS}"
```

## Erreurs Courantes à Éviter

| Erreur | Cause | Solution |
|--------|-------|----------|
| Timeout pendant deploy | Réseau lent, serveur surchargé | Augmenter timeout, réessayer |
| DB sync failed | MariaDB pas stable | Redémarrer mariadb, wait, retry |
| OVS agent not running | Module kernel manquant | modprobe openvswitch |
| Keystone 503 | Service pas ready | Attendre, vérifier logs |
| Horizon 500 | Memcached/Keystone issue | Vérifier chaîne de dépendances |

## Ressources

- [Kolla-Ansible Deployment Guide](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)
- [Troubleshooting Guide](https://docs.openstack.org/kolla-ansible/latest/user/troubleshooting.html)
- [OpenStack Operations Guide](https://docs.openstack.org/operations-guide/)

## Automatisation

### Script de Déploiement Complet

```bash
#!/bin/bash
# deploy-openstack.sh
set -euo pipefail

# Variables
KOLLA_VENV="${KOLLA_VENV:-/opt/kolla-venv}"
INVENTORY="${INVENTORY:-/etc/kolla/all-in-one}"
SKIP_PRECHECKS="${SKIP_PRECHECKS:-no}"
LOG_DIR="/var/log/kolla-deploy"

mkdir -p "$LOG_DIR"
DEPLOY_LOG="$LOG_DIR/deploy-$(date +%Y%m%d_%H%M%S).log"

echo "=== Déploiement OpenStack avec Kolla-Ansible ===" | tee -a "$DEPLOY_LOG"
echo "Début: $(date)" | tee -a "$DEPLOY_LOG"

# Activer l'environnement
source "$KOLLA_VENV/bin/activate"

# Fonction de logging
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$DEPLOY_LOG"
}

# Étape 1: Prechecks
if [ "$SKIP_PRECHECKS" != "yes" ]; then
    log "[1/3] Exécution des prechecks..."
    if kolla-ansible -i "$INVENTORY" prechecks 2>&1 | tee -a "$DEPLOY_LOG"; then
        log "✅ Prechecks réussis"
    else
        log "❌ Prechecks échoués"
        exit 1
    fi
else
    log "[1/3] Prechecks ignorés (SKIP_PRECHECKS=yes)"
fi

# Étape 2: Deploy
log "[2/3] Déploiement OpenStack..."
log "Cette étape peut prendre 30-60 minutes..."

START_TIME=$(date +%s)

if kolla-ansible -i "$INVENTORY" deploy 2>&1 | tee -a "$DEPLOY_LOG"; then
    END_TIME=$(date +%s)
    DURATION=$((END_TIME - START_TIME))
    log "✅ Déploiement réussi en $((DURATION/60)) minutes"
else
    log "❌ Déploiement échoué"
    log "Vérifiez les logs: $DEPLOY_LOG"
    exit 1
fi

# Étape 3: Post-deploy
log "[3/3] Génération des credentials..."
if kolla-ansible -i "$INVENTORY" post-deploy 2>&1 | tee -a "$DEPLOY_LOG"; then
    log "✅ Post-deploy réussi"
else
    log "⚠️  Post-deploy échoué (peut être ignoré si déjà fait)"
fi

# Vérification finale
log ""
log "=== Vérification du déploiement ==="

# Conteneurs
CONTAINERS=$(docker ps -q --filter "label=kolla_service" | wc -l)
log "Conteneurs actifs: $CONTAINERS"

# Credentials
if [ -f /etc/kolla/admin-openrc.sh ]; then
    log "✅ Fichier admin-openrc.sh généré"

    source /etc/kolla/admin-openrc.sh

    # Test token
    if openstack token issue &>/dev/null; then
        log "✅ Authentification fonctionnelle"

        # Services
        SERVICES=$(openstack service list -f value | wc -l)
        log "Services enregistrés: $SERVICES"
    else
        log "⚠️  Échec d'authentification (vérifier Keystone)"
    fi
else
    log "⚠️  Fichier admin-openrc.sh non trouvé"
fi

log ""
log "=== Déploiement terminé ==="
log "Fin: $(date)"
log "Logs: $DEPLOY_LOG"
echo ""
echo "Prochaine étape:"
echo "  source /etc/kolla/admin-openrc.sh"
echo "  openstack service list"
```

> **PRA** : Ce script exécute le cycle complet prechecks + deploy + post-deploy avec logging.

### Monitoring du Déploiement

```bash
#!/bin/bash
# monitor-deploy.sh
# À lancer dans un terminal séparé pendant le déploiement

watch -n 5 '
echo "=== Déploiement OpenStack - Monitoring ==="
echo ""
echo "[Conteneurs Kolla]"
docker ps --filter "label=kolla_service" --format "{{.Names}}: {{.Status}}" | tail -10
echo ""
echo "[Ressources système]"
echo "CPU: $(top -bn1 | grep "Cpu(s)" | awk "{print \$2}" | cut -d% -f1)%"
echo "RAM: $(free -h | awk "/^Mem:/{print \$3 \"/\" \$2}")"
echo "Disque /var: $(df -h /var | awk "NR==2{print \$3 \"/\" \$2 \" (\" \$5 \")\"}")"
echo ""
echo "[Dernières lignes du log]"
tail -5 /var/log/kolla-deploy/*.log 2>/dev/null || echo "Aucun log trouvé"
'
```

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Avez exécuté avec succès `kolla-ansible prechecks` sans erreurs critiques
- [ ] Avez déployé OpenStack avec `kolla-ansible deploy` (tous les conteneurs running)
- [ ] Avez exécuté `kolla-ansible post-deploy` et obtenu les fichiers credentials
- [ ] Pouvez émettre un token avec `openstack token issue`
- [ ] Tous les endpoints sont listés dans le catalogue (`openstack endpoint list`)

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-06-post-deploy-init|Initialisation post-déploiement]]
