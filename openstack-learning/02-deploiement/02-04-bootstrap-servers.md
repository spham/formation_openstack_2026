# Bootstrap des Serveurs

## Introduction

L'étape bootstrap-servers prépare les hôtes cibles pour le déploiement OpenStack. C'est la première commande Kolla-Ansible à exécuter après avoir configuré l'inventaire et globals.yml. Elle installe Docker, configure le système d'exploitation, et s'assure que tous les prérequis sont en place.

Cette étape est idempotente : vous pouvez la relancer plusieurs fois sans problème. Elle détecte ce qui est déjà configuré et n'applique que les changements nécessaires. C'est utile si vous modifiez la configuration système ou ajoutez de nouveaux nœuds à votre déploiement.

Pour un déploiement all-in-one, le bootstrap configure localhost. En multi-node, il s'exécute sur tous les hôtes de l'inventaire via SSH. Les tâches incluent l'installation de Docker, la configuration du storage driver, les réglages système (sysctl, limites), et la préparation des répertoires.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-03-globals-yml-configuration|Configuration globals.yml]]
- Un fichier globals.yml correctement configuré
- Un accès SSH root ou sudo au serveur
- Au moins 50GB d'espace disque libre sur `/var`

## Points à Apprendre

### [[Prérequis avant bootstrap]]
- État du système
- Packages nécessaires
- Configuration réseau

### [[Tâches du bootstrap]]
- Installation Docker
- Configuration système
- Création des répertoires

### [[Résolution des erreurs]]
- Erreurs courantes
- Logs et debugging
- Relance partielle

### [[Vérification post-bootstrap]]
- Tests de validation
- État des services
- Préparation pour prechecks

## Flux du Bootstrap

```mermaid
sequenceDiagram
    participant Admin
    participant Kolla as Kolla-Ansible
    participant System as Système Hôte
    participant Docker

    Admin->>Kolla: kolla-ansible bootstrap-servers

    rect rgb(200, 220, 240)
        Note over Kolla,System: Phase 1: Préparation système
        Kolla->>System: Installer packages base
        Kolla->>System: Configurer sysctl
        Kolla->>System: Configurer /etc/hosts
    end

    rect rgb(220, 240, 200)
        Note over Kolla,Docker: Phase 2: Installation Docker
        Kolla->>System: Ajouter repo Docker
        Kolla->>System: Installer Docker CE
        Kolla->>Docker: Configurer daemon.json
        Kolla->>Docker: Démarrer Docker
    end

    rect rgb(240, 220, 200)
        Note over Kolla,System: Phase 3: Configuration finale
        Kolla->>System: Créer /etc/kolla
        Kolla->>System: Permissions et ownership
        Kolla->>System: Configurer chrony/NTP
    end

    Kolla-->>Admin: Bootstrap complete
```

## Prérequis Avant Bootstrap

```bash
# Vérifier l'OS
cat /etc/os-release
# Ubuntu 22.04 ou 24.04 recommandé

# Vérifier la connectivité réseau
ping -c 3 google.com

# Vérifier l'espace disque
df -h /
df -h /var
# Minimum: 50GB libre sur /var

# Vérifier la RAM
free -h
# Minimum: 32GB pour all-in-one

# S'assurer que l'utilisateur peut sudo (si non-root)
sudo whoami
```

## Exécution du Bootstrap

```bash
# Activer l'environnement virtuel
source /opt/kolla-venv/bin/activate

# Exécuter le bootstrap
kolla-ansible -i /etc/kolla/all-in-one bootstrap-servers

# Avec verbose pour debug
kolla-ansible -i /etc/kolla/all-in-one bootstrap-servers -v

# Très verbose
kolla-ansible -i /etc/kolla/all-in-one bootstrap-servers -vvv
```

### Sortie Attendue

```
PLAY [Gather facts for all hosts] ***********************************************
ok: [localhost]

PLAY [Apply role baremetal] *****************************************************

TASK [baremetal : Ensure localhost in /etc/hosts] *******************************
ok: [localhost]

TASK [baremetal : Install apt packages] *****************************************
changed: [localhost]

TASK [baremetal : Install Docker] ***********************************************
changed: [localhost]

TASK [baremetal : Start Docker] *************************************************
ok: [localhost]

...

PLAY RECAP **********************************************************************
localhost                  : ok=42   changed=15   unreachable=0    failed=0
```

## Ce que fait le Bootstrap

### 1. Configuration Système

```bash
# Packages installés
apt-get install -y \
  python3-pip \
  python3-dev \
  libffi-dev \
  gcc \
  libssl-dev \
  python3-selinux \
  python3-setuptools \
  python3-venv

# Configuration sysctl appliquée
cat > /etc/sysctl.d/99-kolla.conf << 'EOF'
net.ipv4.ip_forward = 1
net.ipv4.conf.all.rp_filter = 0
net.ipv4.conf.default.rp_filter = 0
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sysctl -p /etc/sysctl.d/99-kolla.conf
```

### 2. Installation Docker

```bash
# Repository Docker ajouté
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Docker installé
apt-get install -y docker-ce docker-ce-cli containerd.io

# Configuration daemon.json
cat > /etc/docker/daemon.json << 'EOF'
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
EOF

# Service démarré et activé
systemctl enable docker
systemctl start docker
```

### 3. Répertoires Kolla

```bash
# Création des répertoires
mkdir -p /etc/kolla
mkdir -p /var/log/kolla
mkdir -p /etc/kolla/config

# Permissions
chown -R 42400:42400 /var/log/kolla
chmod 755 /etc/kolla
```

## Vérification Post-Bootstrap

```bash
# Docker fonctionne ?
docker info
docker run --rm hello-world

# Configuration système
sysctl net.ipv4.ip_forward
# Doit retourner: net.ipv4.ip_forward = 1

# Répertoires créés ?
ls -la /etc/kolla/
ls -la /var/log/kolla/

# Version Docker
docker --version
# Docker version 24.x ou supérieur
```

### Script de Vérification Complet

```bash
#!/bin/bash
# verify-bootstrap.sh

echo "=== Vérification Bootstrap Kolla ==="

# Docker
echo -e "\n[Docker]"
if systemctl is-active --quiet docker; then
  echo "✅ Docker service actif"
  docker --version
else
  echo "❌ Docker non actif"
fi

# sysctl
echo -e "\n[Sysctl]"
IP_FWD=$(sysctl -n net.ipv4.ip_forward)
if [ "$IP_FWD" == "1" ]; then
  echo "✅ IP forwarding activé"
else
  echo "❌ IP forwarding désactivé"
fi

# Répertoires
echo -e "\n[Répertoires]"
for dir in /etc/kolla /var/log/kolla; do
  if [ -d "$dir" ]; then
    echo "✅ $dir existe"
  else
    echo "❌ $dir manquant"
  fi
done

# Espace disque
echo -e "\n[Espace disque]"
df -h / /var 2>/dev/null | head -3

# RAM
echo -e "\n[Mémoire]"
free -h | head -2

echo -e "\n=== Fin de vérification ==="
```

## Résolution des Erreurs Courantes

```mermaid
flowchart TD
    A[Erreur Bootstrap] --> B{Type d'erreur ?}

    B -->|Package install fail| C[Vérifier apt/repo]
    B -->|Docker fail| D[Vérifier prérequis Docker]
    B -->|Permission denied| E[Vérifier sudo/become]
    B -->|Network error| F[Vérifier connectivité]

    C --> C1[apt update<br>apt install -f]
    D --> D1[Désinstaller Docker ancien<br>Nettoyer containerd]
    E --> E1[Configurer ansible_become<br>dans inventory]
    F --> F1[Vérifier DNS<br>Proxy si nécessaire]

    C1 --> G[Relancer bootstrap]
    D1 --> G
    E1 --> G
    F1 --> G
```

### Erreurs Fréquentes

```bash
# Erreur: Docker installation failed
# Solution: Nettoyer et réinstaller
apt-get remove -y docker docker-engine docker.io containerd runc
rm -rf /var/lib/docker
apt-get update
# Relancer bootstrap

# Erreur: Permission denied
# Solution: Vérifier become dans inventory
# ansible_become=true
# ansible_become_method=sudo

# Erreur: Cannot connect to Docker daemon
# Solution:
systemctl restart docker
usermod -aG docker $USER
# Se reconnecter ou: newgrp docker

# Erreur: apt lock
# Solution: Attendre ou forcer
sudo rm /var/lib/apt/lists/lock
sudo rm /var/cache/apt/archives/lock
sudo rm /var/lib/dpkg/lock*
sudo dpkg --configure -a
```

## Relance Partielle

```bash
# Relancer seulement les tâches Docker
kolla-ansible -i /etc/kolla/all-in-one bootstrap-servers \
  --tags docker

# Relancer seulement la configuration système
kolla-ansible -i /etc/kolla/all-in-one bootstrap-servers \
  --tags baremetal

# Sauter certaines tâches
kolla-ansible -i /etc/kolla/all-in-one bootstrap-servers \
  --skip-tags docker
```

## Checklist Finale

| Élément | Vérifié | Commande de vérification |
|---------|---------|-------------------------|
| Docker running | ☐ | `systemctl is-active docker` |
| Docker version | ☐ | `docker --version` |
| IP forwarding | ☐ | `sysctl net.ipv4.ip_forward` |
| /etc/kolla exists | ☐ | `ls -la /etc/kolla` |
| /var/log/kolla exists | ☐ | `ls -la /var/log/kolla` |
| Disk space | ☐ | `df -h /var` |
| Memory | ☐ | `free -h` |

## Ressources

- [Kolla-Ansible Quick Start](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)
- [Docker Installation](https://docs.docker.com/engine/install/ubuntu/)
- [Ansible Become](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_privilege_escalation.html)

## Automatisation

### Commande Bootstrap Automatisée

```bash
#!/bin/bash
# run-bootstrap.sh
set -euo pipefail

# Variables
KOLLA_VENV="${KOLLA_VENV:-/opt/kolla-venv}"
INVENTORY="${INVENTORY:-/etc/kolla/all-in-one}"
VERBOSE="${VERBOSE:-}"

echo "=== Bootstrap des Serveurs Kolla-Ansible ==="

# Activer l'environnement
if [ ! -d "$KOLLA_VENV" ]; then
    echo "❌ Environnement virtuel non trouvé: $KOLLA_VENV"
    exit 1
fi

source "$KOLLA_VENV/bin/activate"

# Vérifier l'inventaire
if [ ! -f "$INVENTORY" ]; then
    echo "❌ Inventaire non trouvé: $INVENTORY"
    exit 1
fi

# Test de connectivité
echo -e "\n[1/3] Test de connectivité Ansible"
if ! ansible -i "$INVENTORY" all -m ping &>/dev/null; then
    echo "❌ Échec de connectivité Ansible"
    exit 1
fi
echo "✅ Connectivité OK"

# Lancer le bootstrap
echo -e "\n[2/3] Exécution du bootstrap"
kolla-ansible -i "$INVENTORY" bootstrap-servers $VERBOSE

# Vérification post-bootstrap
echo -e "\n[3/3] Vérification post-bootstrap"

# Docker
if systemctl is-active --quiet docker; then
    echo "✅ Docker actif"
    docker --version
else
    echo "❌ Docker non actif"
    exit 1
fi

# sysctl
IP_FWD=$(sysctl -n net.ipv4.ip_forward 2>/dev/null || echo 0)
if [ "$IP_FWD" == "1" ]; then
    echo "✅ IP forwarding activé"
else
    echo "❌ IP forwarding désactivé"
    exit 1
fi

# Répertoires
for dir in /etc/kolla /var/log/kolla; do
    if [ -d "$dir" ]; then
        echo "✅ Répertoire $dir existe"
    else
        echo "❌ Répertoire $dir manquant"
        exit 1
    fi
done

echo -e "\n✅ Bootstrap terminé avec succès"
echo ""
echo "Prochaine étape: kolla-ansible -i $INVENTORY prechecks"
```

> **PRA** : Ce script exécute le bootstrap avec vérifications pré et post-exécution.

### Script de Vérification Post-Bootstrap

```bash
#!/bin/bash
# verify-bootstrap.sh
set -euo pipefail

echo "=== Vérification Bootstrap Kolla ==="

PASS=0
FAIL=0

check() {
    if eval "$2" &>/dev/null; then
        echo "✅ $1"
        ((PASS++))
    else
        echo "❌ $1"
        ((FAIL++))
    fi
}

# Docker
echo -e "\n[Docker]"
check "Docker installé" "command -v docker"
check "Docker actif" "systemctl is-active docker"
check "Docker version >= 20" "[ \$(docker version --format '{{.Server.Version}}' | cut -d. -f1) -ge 20 ]"

# Sysctl
echo -e "\n[Sysctl]"
check "IP forwarding activé" "[ \$(sysctl -n net.ipv4.ip_forward) -eq 1 ]"
check "Bridge netfilter" "[ \$(sysctl -n net.bridge.bridge-nf-call-iptables 2>/dev/null || echo 0) -eq 1 ]"

# Répertoires
echo -e "\n[Répertoires]"
check "/etc/kolla existe" "[ -d /etc/kolla ]"
check "/var/log/kolla existe" "[ -d /var/log/kolla ]"
check "/etc/kolla/config existe" "[ -d /etc/kolla/config ]"

# Fichiers de config
echo -e "\n[Configuration]"
check "globals.yml existe" "[ -f /etc/kolla/globals.yml ]"
check "passwords.yml existe" "[ -f /etc/kolla/passwords.yml ]"
check "Inventaire existe" "[ -f /etc/kolla/all-in-one ]"

# Ressources système
echo -e "\n[Ressources]"
check "RAM >= 16GB" "[ \$(free -g | awk '/^Mem:/{print \$2}') -ge 16 ]"
check "Espace disque /var >= 50GB" "[ \$(df -BG /var | awk 'NR==2{print \$4}' | tr -d G) -ge 50 ]"

# Résumé
echo -e "\n=== Résumé ==="
echo "Réussis: $PASS"
echo "Échoués: $FAIL"

if [ $FAIL -eq 0 ]; then
    echo -e "\n✅ Système prêt pour le déploiement"
    exit 0
else
    echo -e "\n⚠️  Vérifiez les éléments échoués"
    exit 1
fi
```

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Avez exécuté avec succès `kolla-ansible bootstrap-servers`
- [ ] Docker est installé et fonctionne (`docker --version` et `docker ps`)
- [ ] Le paramètre sysctl `net.ipv4.ip_forward` est à 1
- [ ] Les répertoires `/etc/kolla` et `/var/log/kolla` existent
- [ ] Savez où consulter les logs en cas d'erreur (`kolla-ansible -vvv`)

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-05-deploiement-premiere-fois|Premier déploiement OpenStack]]
