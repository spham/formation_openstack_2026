# Kolla-Ansible - Introduction

## Introduction

Kolla-Ansible est la méthode de déploiement OpenStack recommandée pour les environnements de production de petite à moyenne taille. Il utilise Ansible pour orchestrer le déploiement de services OpenStack conteneurisés dans Docker. Cette approche combine les avantages de l'isolation des conteneurs avec la puissance de l'automatisation Ansible.

Contrairement aux installations traditionnelles "bare-metal" qui mélangent les dépendances de tous les services, Kolla empaquette chaque service OpenStack dans son propre conteneur Docker avec ses dépendances exactes. Cela simplifie les mises à jour (rolling upgrades), le rollback, et le debugging. Chaque conteneur expose ses logs et peut être redémarré indépendamment.

Kolla-Ansible est particulièrement adapté à votre contexte : déploiement sur serveur dédié Hetzner, profil DevOps/MLOps avec expérience Ansible. Les alternatives comme DevStack (développement uniquement), OpenStack-Ansible (plus complexe), ou TripleO (orienté telco) ne correspondent pas aussi bien à un déploiement production sur hardware dédié.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Compris les concepts de base d'OpenStack : [[openstack-learning/01-concepts/01-01-architecture-globale|architecture globale]], [[openstack-learning/01-concepts/01-02-services-core|services core]]
- Une connaissance de base d'Ansible et Docker
- Un serveur dédié Hetzner configuré (voir [[openstack-learning/00-prerequis/00-01-serveur-hetzner|configuration serveur]])
- Un accès SSH root ou sudo au serveur

## Points à Apprendre

### [[Architecture Kolla-Ansible]]
- Structure du projet
- Conteneurs vs services
- Inventory et groupes

### [[Prérequis système]]
- Versions supportées (Ubuntu, CentOS)
- Python et dépendances
- Docker configuration

### [[Modes de déploiement]]
- All-in-one (mono-nœud)
- Multi-node (production)
- HA (haute disponibilité)

### [[Images Kolla]]
- Sources officielles
- Build custom
- Registry local

## Architecture Kolla

```mermaid
graph TB
    subgraph "Deploy Node"
        KOLLA[Kolla-Ansible<br>Playbooks]
        VENV[Python venv<br>ansible, kolla-ansible]
    end

    subgraph "Target Node(s)"
        DOCKER[Docker Engine]

        subgraph "Control Plane Containers"
            MARIADB[MariaDB]
            RABBIT[RabbitMQ]
            KEYSTONE[Keystone]
            GLANCE[Glance API]
            NOVA_API[Nova API]
            NEUTRON[Neutron Server]
            HORIZON[Horizon]
        end

        subgraph "Compute Containers"
            NOVA_COMP[Nova Compute]
            NOVA_LIB[Nova Libvirt]
            OVS[OVS Agent]
        end

        subgraph "Storage Containers"
            CINDER_VOL[Cinder Volume]
        end
    end

    KOLLA -->|SSH + Ansible| DOCKER
    DOCKER --> MARIADB
    DOCKER --> RABBIT
    DOCKER --> KEYSTONE
    DOCKER --> NOVA_COMP
    DOCKER --> CINDER_VOL
```

## Structure du Projet Kolla-Ansible

```
kolla-ansible/
├── ansible/
│   ├── inventory/
│   │   ├── all-in-one          # Inventory mono-nœud
│   │   └── multinode           # Inventory multi-nœuds
│   ├── group_vars/
│   │   └── all.yml             # Variables globales
│   └── roles/                  # Rôles par service
│       ├── keystone/
│       ├── nova/
│       ├── neutron/
│       └── ...
├── etc/
│   └── kolla/
│       ├── globals.yml         # Configuration principale
│       └── passwords.yml       # Mots de passe générés
├── tools/
│   └── kolla-ansible           # Script wrapper
└── doc/
```

## Installation de Kolla-Ansible

### Préparation de l'environnement

```bash
# Créer un environnement virtuel Python
python3 -m venv /opt/kolla-venv
source /opt/kolla-venv/bin/activate

# Mettre à jour pip
pip install -U pip

# Installer Ansible (version compatible)
pip install 'ansible-core>=2.15,<2.17'

# Installer Kolla-Ansible (version stable)
pip install kolla-ansible

# Vérifier l'installation
kolla-ansible --version
ansible --version
```

### Créer la structure de configuration

```bash
# Créer le répertoire de configuration
sudo mkdir -p /etc/kolla

# Copier les fichiers de configuration par défaut
sudo cp -r /opt/kolla-venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla/

# Copier les inventaires
sudo cp /opt/kolla-venv/share/kolla-ansible/ansible/inventory/* /etc/kolla/

# Générer les mots de passe
kolla-genpwd

# Vérifier
ls -la /etc/kolla/
# globals.yml  passwords.yml  all-in-one  multinode
```

## Inventaire All-in-One

```ini
# /etc/kolla/all-in-one
# Configuration pour déploiement mono-nœud

[control]
localhost ansible_connection=local

[network]
localhost ansible_connection=local

[compute]
localhost ansible_connection=local

[storage]
localhost ansible_connection=local

[monitoring]
localhost ansible_connection=local

[deployment]
localhost ansible_connection=local

# Groupes combinés (ne pas modifier)
[baremetal:children]
control
network
compute
storage
monitoring
```

## Workflow de Déploiement

```mermaid
sequenceDiagram
    participant Admin
    participant Kolla as Kolla-Ansible
    participant Docker
    participant Services

    Admin->>Kolla: 1. kolla-ansible bootstrap-servers
    Kolla->>Docker: Installer Docker, configurer système
    Docker-->>Kolla: Prêt

    Admin->>Kolla: 2. kolla-ansible prechecks
    Kolla->>Docker: Vérifier prérequis
    Docker-->>Kolla: OK/Erreurs

    Admin->>Kolla: 3. kolla-ansible deploy
    Kolla->>Docker: Pull images
    Kolla->>Docker: Créer conteneurs
    Docker->>Services: Démarrer services

    loop Pour chaque service
        Kolla->>Services: Configurer
        Services-->>Kolla: Ready
    end

    Admin->>Kolla: 4. kolla-ansible post-deploy
    Kolla->>Services: Générer clouds.yaml, admin-openrc
    Kolla-->>Admin: Déploiement terminé
```

## Commandes Kolla-Ansible

```bash
# Activer l'environnement
source /opt/kolla-venv/bin/activate

# Bootstrap (préparation des hôtes)
kolla-ansible -i /etc/kolla/all-in-one bootstrap-servers

# Vérification des prérequis
kolla-ansible -i /etc/kolla/all-in-one prechecks

# Pull des images (optionnel, fait automatiquement)
kolla-ansible -i /etc/kolla/all-in-one pull

# Déploiement
kolla-ansible -i /etc/kolla/all-in-one deploy

# Post-déploiement (génère credentials)
kolla-ansible -i /etc/kolla/all-in-one post-deploy

# Reconfiguration (après modification globals.yml)
kolla-ansible -i /etc/kolla/all-in-one reconfigure

# Arrêt des services
kolla-ansible -i /etc/kolla/all-in-one stop

# Destruction complète
kolla-ansible -i /etc/kolla/all-in-one destroy --yes-i-really-really-mean-it
```

## Conteneurs Kolla Typiques

```bash
# Lister les conteneurs après déploiement
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Conteneurs typiques:
# - mariadb
# - rabbitmq
# - memcached
# - keystone
# - keystone_fernet
# - glance_api
# - placement_api
# - nova_api
# - nova_conductor
# - nova_scheduler
# - nova_novncproxy
# - nova_compute
# - nova_libvirt
# - neutron_server
# - neutron_openvswitch_agent
# - neutron_l3_agent
# - neutron_dhcp_agent
# - neutron_metadata_agent
# - openvswitch_db
# - openvswitch_vswitchd
# - cinder_api
# - cinder_scheduler
# - cinder_volume
# - horizon
# - haproxy (si HA)
# - keepalived (si HA)
```

## Logs et Debugging

```bash
# Logs d'un conteneur
docker logs keystone

# Suivre les logs en temps réel
docker logs -f nova_compute

# Entrer dans un conteneur
docker exec -it keystone bash

# Fichiers de configuration (dans le conteneur)
docker exec keystone cat /etc/keystone/keystone.conf

# Logs centralisés (si activé)
ls /var/log/kolla/
```

## Comparaison des Méthodes de Déploiement

| Méthode | Complexité | Production | HA | Cas d'usage |
|---------|------------|------------|----|-|
| DevStack | Faible | Non | Non | Dev/Test uniquement |
| Kolla-Ansible | Moyenne | Oui | Oui | Production PME |
| OpenStack-Ansible | Élevée | Oui | Oui | Large scale |
| TripleO | Très élevée | Oui | Oui | Telco/NFV |
| Microstack | Faible | Non | Non | Edge/IoT |

## Erreurs Courantes à Éviter

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| Python version | Erreur import | Utiliser venv avec Python 3.8+ |
| Ansible version | Déprécations | Installer version compatible |
| Docker non démarré | Connexion refusée | systemctl start docker |
| Réseau mal configuré | Services inaccessibles | Vérifier network_interface |
| Espace disque | Conteneurs fail | Libérer espace, resize LV |
| Passwords non générés | Auth fail | kolla-genpwd |

## Ressources

- [Kolla-Ansible Documentation](https://docs.openstack.org/kolla-ansible/latest/)
- [Kolla-Ansible Quick Start](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)
- [Kolla Images](https://docs.openstack.org/kolla/latest/)
- [OpenStack Releases](https://releases.openstack.org/)

## Automatisation

### Script d'Installation Kolla-Ansible

```bash
#!/bin/bash
# install-kolla-ansible.sh
set -euo pipefail

# Variables
KOLLA_VENV_PATH="${KOLLA_VENV_PATH:-/opt/kolla-venv}"
KOLLA_CONFIG_DIR="${KOLLA_CONFIG_DIR:-/etc/kolla}"
ANSIBLE_VERSION="${ANSIBLE_VERSION:-2.16}"
KOLLA_VERSION="${KOLLA_VERSION:-17.3.0}"

echo "=== Installation Kolla-Ansible ==="

# 1. Vérifier les prérequis
echo "[1/5] Vérification des prérequis"
if ! command -v python3 &> /dev/null; then
    echo "Erreur: python3 n'est pas installé"
    exit 1
fi

PYTHON_VERSION=$(python3 --version | awk '{print $2}' | cut -d. -f1,2)
echo "Python version: $PYTHON_VERSION"

# 2. Créer l'environnement virtuel
echo "[2/5] Création de l'environnement virtuel"
if [ -d "$KOLLA_VENV_PATH" ]; then
    echo "Environnement existant détecté, nettoyage..."
    rm -rf "$KOLLA_VENV_PATH"
fi

python3 -m venv "$KOLLA_VENV_PATH"
source "$KOLLA_VENV_PATH/bin/activate"

# 3. Installer les dépendances
echo "[3/5] Installation des dépendances"
pip install -U pip setuptools wheel
pip install "ansible-core>=${ANSIBLE_VERSION},<2.17"
pip install "kolla-ansible==${KOLLA_VERSION}"

# Vérification
kolla-ansible --version
ansible --version

# 4. Créer la structure de configuration
echo "[4/5] Création de la structure de configuration"
sudo mkdir -p "$KOLLA_CONFIG_DIR"
sudo cp -r "$KOLLA_VENV_PATH/share/kolla-ansible/etc_examples/kolla/"* "$KOLLA_CONFIG_DIR/"
sudo cp "$KOLLA_VENV_PATH/share/kolla-ansible/ansible/inventory/"* "$KOLLA_CONFIG_DIR/"

# 5. Générer les mots de passe
echo "[5/5] Génération des mots de passe"
kolla-genpwd

# Permissions
sudo chmod 755 "$KOLLA_CONFIG_DIR"
sudo chown -R $USER:$USER "$KOLLA_CONFIG_DIR" 2>/dev/null || true

echo ""
echo "=== Installation terminée ==="
echo "Environnement: $KOLLA_VENV_PATH"
echo "Configuration: $KOLLA_CONFIG_DIR"
echo ""
echo "Pour activer l'environnement:"
echo "  source $KOLLA_VENV_PATH/bin/activate"
echo ""
echo "Prochaines étapes:"
echo "  1. Éditer $KOLLA_CONFIG_DIR/globals.yml"
echo "  2. Éditer $KOLLA_CONFIG_DIR/all-in-one"
echo "  3. Lancer: kolla-ansible -i $KOLLA_CONFIG_DIR/all-in-one bootstrap-servers"
```

> **PRA** : Ce script permet de réinstaller rapidement Kolla-Ansible en cas de reconstruction du serveur de déploiement.

### Activation Automatique

```bash
# Ajouter au ~/.bashrc pour activation automatique
cat >> ~/.bashrc << 'EOF'

# Kolla-Ansible environment
if [ -f /opt/kolla-venv/bin/activate ]; then
    source /opt/kolla-venv/bin/activate
fi
EOF
```

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Comprenez la différence entre Kolla-Ansible et les autres méthodes de déploiement OpenStack
- [ ] Avez installé kolla-ansible dans un environnement virtuel Python
- [ ] Savez lister les conteneurs Docker avec `docker ps` et consulter leurs logs
- [ ] Comprenez le workflow de déploiement : bootstrap > prechecks > deploy > post-deploy
- [ ] Avez créé la structure de configuration `/etc/kolla/` avec les fichiers globals.yml et passwords.yml

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-02-inventaire-all-in-one|Configuration de l'inventaire all-in-one]]
