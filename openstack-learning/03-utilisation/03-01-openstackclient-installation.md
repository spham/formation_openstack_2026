# Installation et Configuration du Client OpenStack

## Introduction

Le client OpenStack (python-openstackclient) est l'outil en ligne de commande unifié pour interagir avec tous les services OpenStack. C'est l'interface principale pour les opérations quotidiennes, l'automatisation, et le scripting. Maîtriser ce CLI est essentiel pour tout administrateur ou utilisateur avancé d'OpenStack.

Le client unifié a remplacé les anciens clients spécifiques par service (nova, neutron, glance, etc.). La commande `openstack` suit une syntaxe cohérente `openstack <resource> <action>` qui simplifie l'apprentissage et l'utilisation. Les anciens clients existent toujours mais sont dépréciés.

L'authentification se fait soit via des variables d'environnement (fichier openrc), soit via un fichier `clouds.yaml` qui permet de gérer plusieurs clouds et projets facilement. Le format clouds.yaml est recommandé car plus flexible et plus facile à versionner.

## Prérequis

Avant de commencer ce module, vous devez avoir :
- [[openstack-learning/02-deploiement/02-07-verification-deploiement|Déploiement OpenStack terminé]] avec Kolla-Ansible
- Accès réseau au serveur OpenStack depuis votre poste de travail
- Fichier `/etc/kolla/admin-openrc.sh` généré par Kolla-Ansible
- Connaissance de base de Python et des environnements virtuels

## Points à Apprendre

### [[Installation du client]]
- Via pip
- Dépendances
- Mise à jour

### [[Fichiers d'authentification]]
- Variables d'environnement (openrc)
- Format clouds.yaml
- Sécurité des credentials

### [[Configuration avancée]]
- Autocomplétion
- Output formats
- Aliases et shortcuts

### [[Multi-cloud]]
- Gestion de plusieurs clouds
- Switch entre projets
- Automatisation

## Installation

### Via pip (Recommandé)

```bash
# Créer un environnement virtuel dédié
python3 -m venv ~/.venv/openstack
source ~/.venv/openstack/bin/activate

# Installer le client OpenStack
pip install python-openstackclient

# Installer les plugins additionnels si nécessaire
pip install python-heatclient      # Si Heat activé
pip install python-octaviaclient   # Si Octavia activé
pip install python-magnumclient    # Si Magnum activé

# Vérifier l'installation
openstack --version
# openstack 6.x.x

# Alias pour activer rapidement
echo 'alias os-activate="source ~/.venv/openstack/bin/activate"' >> ~/.bashrc
```

### Via Package Manager

```bash
# Ubuntu/Debian
apt install python3-openstackclient

# Note: la version peut être ancienne, pip est préférable
```

### Mise à Jour

```bash
source ~/.venv/openstack/bin/activate
pip install --upgrade python-openstackclient
```

## Configuration de l'Authentification

### Option 1 : Fichier openrc (Variables d'environnement)

```bash
# /etc/kolla/admin-openrc.sh (généré par Kolla)
# ou créer manuellement:

cat > ~/openstack-admin.rc << 'EOF'
# OpenStack Authentication
export OS_AUTH_URL=http://keystone.example.com:5000/v3
export OS_PROJECT_NAME=admin
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USERNAME=admin
export OS_PASSWORD=VotreMotDePasse
export OS_USER_DOMAIN_NAME=Default
export OS_REGION_NAME=RegionOne
export OS_INTERFACE=public
export OS_IDENTITY_API_VERSION=3
EOF

# Utilisation
source ~/openstack-admin.rc
openstack token issue
```

### Option 2 : clouds.yaml (Recommandé)

```yaml
# ~/.config/openstack/clouds.yaml
clouds:
  # Cloud admin
  mycloud-admin:
    auth:
      auth_url: http://keystone.example.com:5000/v3
      username: admin
      password: AdminPassword
      project_name: admin
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
    interface: public
    identity_api_version: 3

  # Projet production
  mycloud-production:
    auth:
      auth_url: http://keystone.example.com:5000/v3
      username: devops
      password: DevOpsPassword
      project_name: production
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
    interface: public
    identity_api_version: 3

  # Projet développement
  mycloud-dev:
    auth:
      auth_url: http://keystone.example.com:5000/v3
      username: developer
      password: DevPassword
      project_name: development
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
```

```bash
# Utilisation avec clouds.yaml
export OS_CLOUD=mycloud-admin
openstack server list

# Ou directement dans la commande
openstack --os-cloud mycloud-production server list

# Lister les clouds configurés
openstack --help | grep "os-cloud"
```

### Sécurisation des Credentials

```yaml
# ~/.config/openstack/secure.yaml
# Fichier séparé pour les mots de passe (chmod 600)

clouds:
  mycloud-admin:
    auth:
      password: SuperSecretPassword

  mycloud-production:
    auth:
      password: ProdPassword
```

```bash
# Permissions restrictives
chmod 600 ~/.config/openstack/clouds.yaml
chmod 600 ~/.config/openstack/secure.yaml
```

## Autocomplétion

### Bash

```bash
# Générer le script d'autocomplétion
openstack complete > ~/.openstack_complete.bash

# Ajouter au .bashrc
echo 'source ~/.openstack_complete.bash' >> ~/.bashrc
source ~/.bashrc

# Test: taper 'openstack ser' puis TAB
openstack ser<TAB>
# -> server, service
```

### Zsh

```bash
# Pour zsh
openstack complete --shell zsh > ~/.openstack_complete.zsh
echo 'source ~/.openstack_complete.zsh' >> ~/.zshrc
```

## Formats de Sortie

```bash
# Format par défaut (table)
openstack server list

# JSON (pour parsing)
openstack server list -f json

# YAML
openstack server list -f yaml

# CSV
openstack server list -f csv

# Value (une valeur par ligne, sans header)
openstack server list -f value -c Name -c Status

# Shell (pour export en variables)
openstack server show myserver -f shell
# name="myserver"
# status="ACTIVE"

# Colonnes spécifiques
openstack server list -c ID -c Name -c Status

# Wide (toutes les colonnes)
openstack server list --long
```

## Alias et Shortcuts Utiles

```bash
# ~/.bashrc ou ~/.zshrc

# Activation de l'environnement
alias os='source ~/.venv/openstack/bin/activate && source ~/openstack-admin.rc'

# Commandes fréquentes
alias osl='openstack server list'
alias osn='openstack network list'
alias osv='openstack volume list'
alias osi='openstack image list'
alias osf='openstack flavor list'

# Création rapide d'instance
alias os-create='openstack server create --image ubuntu-22.04 --flavor m1.small --network private-net --key-name default-key'

# Logs d'instance
os-logs() {
    openstack console log show "$1" | tail -50
}

# Console URL
os-console() {
    openstack console url show "$1" | grep url
}

# SSH via floating IP
os-ssh() {
    local instance=$1
    local user=${2:-ubuntu}
    local ip=$(openstack server show "$instance" -f value -c addresses | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | tail -1)
    ssh "$user@$ip"
}

# Créer instance avec floating IP
os-quick() {
    local name=$1
    openstack server create --image ubuntu-22.04 --flavor m1.small --network private-net --key-name default-key --wait "$name"
    local fip=$(openstack floating ip create external-net -f value -c floating_ip_address)
    openstack server add floating ip "$name" "$fip"
    echo "Instance: $name"
    echo "Floating IP: $fip"
    echo "SSH: ssh ubuntu@$fip"
}
```

## Configuration Avancée

### Fichier de Configuration Client

```ini
# ~/.config/openstack/openstack.conf
[DEFAULT]
# Timeout des requêtes (secondes)
timeout = 60

# Format de sortie par défaut
format = table

# Colonnes par défaut pour server list
# [server_list]
# columns = ID, Name, Status, Networks
```

### Variables d'Environnement Utiles

```bash
# Debug mode
export OS_DEBUG=1
openstack server list  # Affiche les requêtes HTTP

# Désactiver le debug
unset OS_DEBUG

# Cache des tokens (améliore les performances)
export OS_TOKEN_CACHE_DIR=~/.cache/openstack
```

## Multi-Cloud Management

```mermaid
graph TB
    subgraph "Configuration"
        CLOUDS[clouds.yaml]
    end

    subgraph "Clouds"
        ADMIN[mycloud-admin]
        PROD[mycloud-production]
        DEV[mycloud-dev]
        OTHER[other-cloud]
    end

    subgraph "Usage"
        CMD1["OS_CLOUD=mycloud-admin<br>openstack server list"]
        CMD2["openstack --os-cloud mycloud-production<br>server create..."]
    end

    CLOUDS --> ADMIN
    CLOUDS --> PROD
    CLOUDS --> DEV
    CLOUDS --> OTHER

    CMD1 --> ADMIN
    CMD2 --> PROD
```

```bash
# Script pour switcher facilement
cloud() {
    export OS_CLOUD=$1
    echo "Switched to cloud: $1"
    openstack token issue -f value -c project_id > /dev/null && echo "Authentication OK"
}

# Utilisation
cloud mycloud-admin
cloud mycloud-production
```

## Test de la Configuration

```bash
# Test rapide
openstack token issue

# Test complet
echo "=== Test Configuration OpenStack CLI ==="

echo -n "Authentication: "
openstack token issue &>/dev/null && echo "OK" || echo "FAILED"

echo -n "Services: "
openstack service list -f value -c Name | wc -l | xargs -I {} echo "{} services"

echo -n "Endpoints: "
openstack endpoint list --interface public -f value | wc -l | xargs -I {} echo "{} endpoints"

echo -n "Compute: "
openstack compute service list &>/dev/null && echo "OK" || echo "FAILED"

echo -n "Network: "
openstack network list &>/dev/null && echo "OK" || echo "FAILED"

echo "=== Configuration OK ==="
```

## Erreurs Courantes à Éviter

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Missing required auth" | Variables manquantes | Vérifier OS_* ou clouds.yaml |
| "401 Unauthorized" | Mauvais credentials | Vérifier username/password |
| "SSL certificate verify failed" | Certificat non reconnu | `export OS_CACERT=/path/to/ca.crt` |
| "Connection refused" | URL incorrecte | Vérifier OS_AUTH_URL |
| Command not found | Client non installé | `pip install python-openstackclient` |

## Ressources

- [OpenStackClient Documentation](https://docs.openstack.org/python-openstackclient/latest/)
- [clouds.yaml Configuration](https://docs.openstack.org/python-openstackclient/latest/configuration/index.html)
- [Command Reference](https://docs.openstack.org/python-openstackclient/latest/cli/command-list.html)

## Automatisation

### Script bash : Installation et configuration automatique

```bash
#!/bin/bash
set -euo pipefail

# Script d'installation et configuration du client OpenStack
# Usage: ./setup-openstack-client.sh

VENV_PATH="${HOME}/.venv/openstack"
CLOUDS_DIR="${HOME}/.config/openstack"

# Couleurs
GREEN='\033[0;32m'
BLUE='\033[0;34m'
NC='\033[0m'

echo -e "${BLUE}=== Installation OpenStack Client ===${NC}"

# 1. Créer environnement virtuel
if [ ! -d "$VENV_PATH" ]; then
    echo "Creating virtual environment..."
    python3 -m venv "$VENV_PATH"
fi

# 2. Activer et installer
source "$VENV_PATH/bin/activate"
pip install --upgrade pip
pip install python-openstackclient

# 3. Créer répertoire de configuration
mkdir -p "$CLOUDS_DIR"

# 4. Générer clouds.yaml si non existant
if [ ! -f "$CLOUDS_DIR/clouds.yaml" ]; then
    cat > "$CLOUDS_DIR/clouds.yaml" << 'EOF'
clouds:
  mycloud:
    auth:
      auth_url: ${OS_AUTH_URL:-http://localhost:5000/v3}
      username: ${OS_USERNAME:-admin}
      password: ${OS_PASSWORD}
      project_name: ${OS_PROJECT_NAME:-admin}
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
    interface: public
    identity_api_version: 3
EOF
    chmod 600 "$CLOUDS_DIR/clouds.yaml"
    echo -e "${GREEN}Created clouds.yaml template${NC}"
fi

# 5. Autocomplétion bash
if [ -n "$BASH_VERSION" ]; then
    openstack complete > ~/.openstack_complete.bash
    if ! grep -q "openstack_complete.bash" ~/.bashrc; then
        echo "source ~/.openstack_complete.bash" >> ~/.bashrc
    fi
fi

# 6. Alias utiles
if ! grep -q "alias os-activate" ~/.bashrc 2>/dev/null; then
    cat >> ~/.bashrc << EOF

# OpenStack aliases
alias os-activate='source ${VENV_PATH}/bin/activate'
alias osl='openstack server list'
alias onl='openstack network list'
alias ovl='openstack volume list'
alias oil='openstack image list'
EOF
fi

echo -e "${GREEN}Installation complete!${NC}"
echo "Run: source ~/.bashrc && os-activate"
```

### Script Python : Vérification de configuration

```python
#!/usr/bin/env python3
"""
Vérifie la configuration OpenStack et teste la connectivité
"""
import os
import sys
from pathlib import Path

def check_environment():
    """Vérifie les variables d'environnement OpenStack"""
    required_vars = [
        'OS_AUTH_URL', 'OS_USERNAME', 'OS_PASSWORD',
        'OS_PROJECT_NAME', 'OS_USER_DOMAIN_NAME'
    ]

    missing = [var for var in required_vars if not os.getenv(var)]

    if missing:
        print(f"❌ Variables manquantes: {', '.join(missing)}")
        return False

    print("✅ Variables d'environnement OK")
    return True

def check_clouds_yaml():
    """Vérifie l'existence de clouds.yaml"""
    clouds_path = Path.home() / '.config' / 'openstack' / 'clouds.yaml'

    if clouds_path.exists():
        print(f"✅ clouds.yaml trouvé: {clouds_path}")
        return True
    else:
        print(f"⚠️  clouds.yaml absent: {clouds_path}")
        return False

def test_connection():
    """Teste la connexion OpenStack"""
    try:
        import openstack
        conn = openstack.connect()

        # Test simple
        conn.authorize()
        project = conn.current_project

        print(f"✅ Connexion réussie au projet: {project.name}")

        # Lister les services
        services = list(conn.identity.services())
        print(f"✅ Services disponibles: {len(services)}")

        return True

    except Exception as e:
        print(f"❌ Erreur de connexion: {e}")
        return False

if __name__ == '__main__':
    print("=== Vérification Configuration OpenStack ===\n")

    checks = [
        check_environment(),
        check_clouds_yaml(),
        test_connection()
    ]

    if all(checks):
        print("\n✅ Configuration complète et fonctionnelle")
        sys.exit(0)
    else:
        print("\n❌ Configuration incomplète")
        sys.exit(1)
```

> **PRA** : Ces scripts permettent d'installer et configurer automatiquement le client OpenStack sur un nouveau poste de travail, avec vérification de la configuration.

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Avez installé python-openstackclient dans un environnement virtuel
- [ ] Savez créer et configurer un fichier `clouds.yaml` avec plusieurs clouds
- [ ] Comprenez la différence entre les variables d'environnement (openrc) et clouds.yaml
- [ ] Avez configuré l'autocomplétion bash/zsh pour le client OpenStack
- [ ] Avez testé avec succès l'authentification (`openstack token issue`)

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-02-commandes-essentielles]]
