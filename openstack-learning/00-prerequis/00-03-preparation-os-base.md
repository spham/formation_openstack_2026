# Préparation du Système d'Exploitation de Base

## Introduction

La préparation du système d'exploitation est une étape fondamentale qui déterminera la stabilité et les performances de votre infrastructure OpenStack. Un OS mal configuré entraînera des problèmes difficiles à diagnostiquer plus tard : timeouts réseau, erreurs de stockage, ou services qui crashent de manière aléatoire.

Kolla-Ansible recommande Ubuntu 22.04 LTS ou 24.04 LTS comme système de base. Ces versions offrent un bon équilibre entre stabilité, support long terme, et compatibilité avec les versions récentes de Docker et des kernels Linux. Le choix d'une LTS garantit 5 ans de mises à jour de sécurité, crucial pour une infrastructure de production.

Le partitionnement et la configuration LVM méritent une attention particulière. OpenStack (via Cinder) peut utiliser LVM comme backend de stockage pour les volumes. Vous devez donc réserver de l'espace non alloué ou créer un volume group dédié pour Cinder, en plus de l'espace système et Docker.

## Prérequis

- [[openstack-learning/00-prerequis/00-01-choix-serveur-hetzner]] - Serveur Hetzner sélectionné
- [[openstack-learning/00-prerequis/00-02-configuration-reseau-hetzner]] - Réseau de base configuré

## Points à Apprendre

### [[Installation Ubuntu Server]]
- Choix entre 22.04 et 24.04 LTS
- Installation minimale vs standard
- Configuration clavier et locale

### [[Stratégie de partitionnement]]
- Partition boot (EFI si nécessaire)
- Volume group système
- Espace réservé pour Cinder LVM

### [[Configuration LVM avancée]]
- Création de volume groups dédiés
- Thin provisioning pour optimiser l'espace
- Snapshots et leur impact sur les performances

### [[Sécurisation SSH]]
- Clés SSH et désactivation password
- Fail2ban configuration
- Port personnalisé (optionnel)

### [[Configuration système]]
- Hostname et /etc/hosts
- Timezone et NTP
- Limites système (ulimits, sysctl)

## Schéma de Partitionnement Recommandé

```mermaid
graph TB
    subgraph "Disque 1 - NVMe 512GB"
        BOOT[/boot/efi<br>512 MB<br>EFI System]
        VG_SYS[Volume Group: vg_system]

        subgraph "vg_system"
            LV_ROOT[lv_root<br>100 GB<br>ext4 /]
            LV_VAR[lv_var<br>50 GB<br>ext4 /var]
            LV_DOCKER[lv_docker<br>100 GB<br>ext4 /var/lib/docker]
            FREE1[Espace libre<br>~250 GB]
        end
    end

    subgraph "Disque 2 - NVMe 512GB"
        VG_CINDER[Volume Group: cinder-volumes]

        subgraph "cinder-volumes"
            FREE2[Espace non alloué<br>512 GB<br>Pour volumes Cinder]
        end
    end

    BOOT --> VG_SYS
    LV_ROOT --> LV_VAR --> LV_DOCKER --> FREE1
    VG_CINDER --> FREE2
```

## Commandes d'Installation

### Installation initiale (Hetzner Rescue)

```bash
# Depuis le mode Rescue Hetzner, utiliser installimage
installimage

# Sélectionner Ubuntu 22.04 ou 24.04
# Configuration dans l'éditeur :
```

### Configuration installimage Hetzner

```bash
# Exemple de configuration /autosetup
DRIVE1 /dev/nvme0n1
DRIVE2 /dev/nvme1n1

SWRAID 0
SWRAIDLEVEL 1

BOOTLOADER grub

HOSTNAME openstack-node

PART /boot/efi esp 512M
PART /boot ext4 1G
PART lvm vg_system all

LV vg_system lv_root / ext4 100G
LV vg_system lv_var /var ext4 50G
LV vg_system lv_docker /var/lib/docker ext4 100G

# Laisser le reste non alloué pour Cinder
```

### Configuration post-installation

```bash
# Mettre à jour le système
apt update && apt upgrade -y

# Installer les outils essentiels
apt install -y \
    vim \
    htop \
    iotop \
    net-tools \
    curl \
    wget \
    git \
    python3-pip \
    python3-venv \
    lvm2 \
    thin-provisioning-tools

# Configurer le hostname
hostnamectl set-hostname openstack-node
echo "127.0.1.1 openstack-node" >> /etc/hosts
```

### Configuration LVM pour Cinder

```bash
# Créer le volume group pour Cinder sur le second disque
pvcreate /dev/nvme1n1
vgcreate cinder-volumes /dev/nvme1n1

# Vérifier
vgdisplay cinder-volumes

# Ou utiliser l'espace libre sur vg_system
# lvcreate -n cinder-pool -l 80%FREE vg_system
```

### Sécurisation SSH

```bash
# Générer une clé SSH (sur votre machine locale)
ssh-keygen -t ed25519 -C "openstack-admin"

# Copier la clé publique sur le serveur
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@xxx.xxx.xxx.xxx

# Sur le serveur - Durcir la config SSH
cat >> /etc/ssh/sshd_config.d/hardening.conf << 'EOF'
PermitRootLogin prohibit-password
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

# Redémarrer SSH
systemctl restart sshd
```

### Configuration système

```bash
# Timezone
timedatectl set-timezone Europe/Paris

# NTP
apt install -y chrony
systemctl enable --now chrony

# Vérifier la synchronisation
chronyc tracking

# Limites système pour OpenStack
cat >> /etc/sysctl.d/99-openstack.conf << 'EOF'
# Augmenter les limites réseau
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.ip_local_port_range = 1024 65535

# Mémoire partagée
kernel.shmmax = 68719476736
kernel.shmall = 4294967296

# File descriptors
fs.file-max = 1048576

# Activer le forwarding IP (nécessaire pour Neutron)
net.ipv4.ip_forward = 1
net.ipv4.conf.all.rp_filter = 0
net.ipv4.conf.default.rp_filter = 0
EOF

sysctl -p /etc/sysctl.d/99-openstack.conf

# Limites utilisateur
cat >> /etc/security/limits.d/openstack.conf << 'EOF'
*         soft    nofile      1048576
*         hard    nofile      1048576
root      soft    nofile      1048576
root      hard    nofile      1048576
EOF
```

## Installation Docker

```bash
# Installer Docker (prérequis Kolla-Ansible)
curl -fsSL https://get.docker.com | sh

# Configurer Docker
mkdir -p /etc/docker
cat > /etc/docker/daemon.json << 'EOF'
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 1048576,
      "Soft": 1048576
    }
  }
}
EOF

# Redémarrer Docker
systemctl restart docker
systemctl enable docker

# Vérifier
docker info
```

## Vérification Finale

```mermaid
flowchart TD
    A[Démarrer vérification] --> B{OS installé ?}
    B -->|Oui| C{SSH sécurisé ?}
    B -->|Non| Z[Installer Ubuntu]

    C -->|Oui| D{Docker installé ?}
    C -->|Non| Y[Configurer SSH]

    D -->|Oui| E{LVM prêt ?}
    D -->|Non| X[Installer Docker]

    E -->|Oui| F{Réseau configuré ?}
    E -->|Non| W[Configurer LVM]

    F -->|Oui| G{Sysctl appliqué ?}
    F -->|Non| V[Configurer réseau]

    G -->|Oui| H[✅ Prêt pour Kolla-Ansible]
    G -->|Non| U[Appliquer sysctl]
```

### Script de vérification

```bash
#!/bin/bash
# verify-prerequisites.sh

echo "=== Vérification des prérequis OpenStack ==="

# OS Version
echo -n "OS: "
lsb_release -d | cut -f2

# Kernel
echo -n "Kernel: "
uname -r

# RAM
echo -n "RAM totale: "
free -h | awk '/Mem:/ {print $2}'

# CPU
echo -n "CPU cores: "
nproc

# Docker
echo -n "Docker: "
docker --version 2>/dev/null || echo "NON INSTALLÉ"

# LVM
echo -n "Volume Groups: "
vgs --noheadings -o vg_name | tr '\n' ' '
echo

# IP Forward
echo -n "IP Forward: "
cat /proc/sys/net/ipv4/ip_forward

# Espace disque
echo "Espace disque:"
df -h / /var /var/lib/docker 2>/dev/null

echo "=== Fin de vérification ==="
```

## Erreurs Courantes à Éviter

| Erreur | Conséquence | Solution |
|--------|-------------|----------|
| Pas de VG dédié pour Cinder | Impossible de créer des volumes | Réserver un VG ou espace libre |
| /var trop petit | Logs et images Docker saturent | Minimum 50 GB pour /var |
| Docker sur filesystem root | Performance dégradée | Monter /var/lib/docker séparément |
| ip_forward désactivé | VMs sans réseau | Activer dans sysctl |
| Pas de NTP | Problèmes d'authentification tokens | Installer et configurer chrony |
| swap actif | Performances imprévisibles | Désactiver swap pour K8s nodes |

## Ressources

- [Ubuntu Server Guide](https://ubuntu.com/server/docs)
- [Hetzner Installimage](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/)
- [Docker Post-installation](https://docs.docker.com/engine/install/linux-postinstall/)
- [LVM Administrator Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_logical_volumes/)
- [Kolla-Ansible Quick Start](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)

## Automatisation

### Playbook Ansible de bootstrap serveur

```yaml
---
# bootstrap-openstack-server.yml
# Usage: ansible-playbook -i inventory.ini bootstrap-openstack-server.yml

- name: Bootstrap serveur pour OpenStack
  hosts: openstack_nodes
  become: yes
  vars:
    hostname: "{{ lookup('env', 'HOSTNAME') | default('openstack-node', true) }}"
    timezone: "{{ lookup('env', 'TIMEZONE') | default('Europe/Paris', true) }}"
    cinder_device: "{{ lookup('env', 'CINDER_DEVICE') | default('/dev/nvme1n1', true) }}"

  tasks:
    - name: Mettre à jour le cache APT
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Installer les packages essentiels
      apt:
        name:
          - vim
          - htop
          - iotop
          - net-tools
          - curl
          - wget
          - git
          - python3-pip
          - python3-venv
          - lvm2
          - thin-provisioning-tools
          - chrony
        state: present

    - name: Configurer le hostname
      hostname:
        name: "{{ hostname }}"

    - name: Ajouter hostname dans /etc/hosts
      lineinfile:
        path: /etc/hosts
        line: "127.0.1.1 {{ hostname }}"
        state: present

    - name: Configurer timezone
      timezone:
        name: "{{ timezone }}"

    - name: Activer et démarrer chrony
      systemd:
        name: chrony
        enabled: yes
        state: started

    - name: Créer volume group cinder-volumes
      block:
        - name: Vérifier si le device existe
          stat:
            path: "{{ cinder_device }}"
          register: cinder_dev

        - name: Créer PV pour Cinder
          command: "pvcreate {{ cinder_device }}"
          when: cinder_dev.stat.exists
          args:
            creates: "/dev/{{ cinder_device | basename }}"

        - name: Créer VG cinder-volumes
          lvg:
            vg: cinder-volumes
            pvs: "{{ cinder_device }}"
          when: cinder_dev.stat.exists

    - name: Configurer sysctl pour OpenStack
      sysctl:
        name: "{{ item.key }}"
        value: "{{ item.value }}"
        state: present
        sysctl_file: /etc/sysctl.d/99-openstack.conf
        reload: yes
      loop:
        - { key: 'net.core.somaxconn', value: '65535' }
        - { key: 'net.core.netdev_max_backlog', value: '65535' }
        - { key: 'net.ipv4.tcp_max_syn_backlog', value: '65535' }
        - { key: 'net.ipv4.ip_local_port_range', value: '1024 65535' }
        - { key: 'kernel.shmmax', value: '68719476736' }
        - { key: 'kernel.shmall', value: '4294967296' }
        - { key: 'fs.file-max', value: '1048576' }
        - { key: 'net.ipv4.ip_forward', value: '1' }
        - { key: 'net.ipv4.conf.all.rp_filter', value: '0' }
        - { key: 'net.ipv4.conf.default.rp_filter', value: '0' }

    - name: Configurer limites système
      pam_limits:
        domain: "{{ item.domain }}"
        limit_type: "{{ item.type }}"
        limit_item: nofile
        value: "1048576"
      loop:
        - { domain: '*', type: 'soft' }
        - { domain: '*', type: 'hard' }
        - { domain: 'root', type: 'soft' }
        - { domain: 'root', type: 'hard' }

    - name: Installer Docker
      shell: curl -fsSL https://get.docker.com | sh
      args:
        creates: /usr/bin/docker

    - name: Configurer Docker daemon
      copy:
        content: |
          {
            "storage-driver": "overlay2",
            "log-driver": "json-file",
            "log-opts": {
              "max-size": "100m",
              "max-file": "3"
            },
            "default-ulimits": {
              "nofile": {
                "Name": "nofile",
                "Hard": 1048576,
                "Soft": 1048576
              }
            }
          }
        dest: /etc/docker/daemon.json
        mode: '0644'
      notify: restart docker

    - name: Activer et démarrer Docker
      systemd:
        name: docker
        enabled: yes
        state: started

  handlers:
    - name: restart docker
      systemd:
        name: docker
        state: restarted
```

> **PRA** : Ce playbook peut être exécuté pour reconstruire automatiquement la configuration de base d'un serveur OpenStack (packages, LVM, Docker, sysctl). Idempotent et reproductible.

## Checkpoint

- [ ] Je sais installer Ubuntu Server via Hetzner installimage
- [ ] Je comprends le schéma de partitionnement LVM pour OpenStack
- [ ] J'ai créé un volume group `cinder-volumes` pour les volumes Cinder
- [ ] J'ai sécurisé SSH avec clés et désactivé l'authentification par mot de passe
- [ ] J'ai vérifié les prérequis avec le script `verify-prerequisites.sh`

---

**Prochaine étape** : [[openstack-learning/00-prerequis/00-04-virtualisation-nested]]
