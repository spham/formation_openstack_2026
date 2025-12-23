# Création d'Images Personnalisées

## Introduction

Les images cloud officielles couvrent la plupart des besoins, mais certains cas nécessitent des images personnalisées : applications pré-installées, configurations de sécurité spécifiques, drivers propriétaires, ou golden images pour assurer la conformité. Créer ses propres images permet de réduire le temps de provisioning et de garantir la cohérence des déploiements.

Plusieurs méthodes existent pour créer des images : modifier une image existante (moins propre mais rapide), utiliser virt-builder/virt-customize (modification d'images existantes), ou Packer (Infrastructure as Code pour les images). Packer est la méthode recommandée car elle est reproductible, versionnable, et s'intègre dans les pipelines CI/CD.

Cette documentation couvre les différentes approches, avec un focus sur Packer qui est l'outil standard pour les équipes DevOps.

## Prérequis

Avant de commencer ce module, vous devez avoir :
- [[openstack-learning/03-utilisation/03-06-images-cloud-init|Maîtrise des images cloud et cloud-init]]
- Connaissance de base de la virtualisation et des formats d'images (qcow2, raw)
- Expérience avec les outils d'automatisation (Ansible, scripts bash)
- Environnement de développement avec accès à OpenStack

## Points à Apprendre

### [[Méthodes de création]]
- Snapshot d'instance
- Virt-builder/virt-customize
- Packer

### [[Packer pour OpenStack]]
- Installation et configuration
- Templates HCL
- Provisioners

### [[Bonnes pratiques]]
- Sécurisation
- Optimisation taille
- Versioning

### [[Pipeline CI/CD]]
- Automatisation
- Tests d'images
- Distribution

## Méthodes de Création

```mermaid
graph TB
    subgraph "Méthode 1: Snapshot"
        M1A[Instance existante] --> M1B[Configurer manuellement]
        M1B --> M1C[openstack server image create]
        M1C --> M1D[Image snapshot]
    end

    subgraph "Méthode 2: Virt-customize"
        M2A[Image cloud de base] --> M2B[virt-customize]
        M2B --> M2C[Image modifiée]
    end

    subgraph "Méthode 3: Packer"
        M3A[Template HCL] --> M3B[packer build]
        M3B --> M3C[Instance temporaire]
        M3C --> M3D[Provisioning]
        M3D --> M3E[Snapshot automatique]
        M3E --> M3F[Image finale]
    end

    style M3A fill:#9f9,stroke:#333
    style M3F fill:#9f9,stroke:#333
```

## Méthode 1 : Snapshot d'Instance

```bash
# Créer une instance
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --key-name mykey \
  image-builder

# Attendre qu'elle soit ACTIVE et s'y connecter
FIP=$(openstack floating ip create external-net -f value -c floating_ip_address)
openstack server add floating ip image-builder $FIP
ssh ubuntu@$FIP

# Sur l'instance: installer et configurer ce dont vous avez besoin
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx docker.io
# ... autres configurations

# Nettoyer avant snapshot
sudo apt clean
sudo rm -rf /var/lib/apt/lists/*
sudo rm -rf /tmp/*
sudo rm -f /etc/ssh/ssh_host_*  # Régénérés au boot
history -c

# Arrêter proprement
sudo shutdown -h now

# Créer le snapshot
openstack server stop image-builder
openstack server image create --name my-custom-image image-builder

# Vérifier
openstack image list | grep my-custom-image

# Nettoyer
openstack server delete image-builder
openstack floating ip delete $FIP
```

## Méthode 2 : Virt-customize

```bash
# Installer les outils
apt install -y libguestfs-tools

# Télécharger l'image de base
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img

# Copier pour modification
cp jammy-server-cloudimg-amd64.img my-custom-image.img

# Personnaliser
virt-customize -a my-custom-image.img \
  --update \
  --install nginx,docker.io,curl,vim \
  --run-command 'systemctl enable nginx' \
  --run-command 'systemctl enable docker' \
  --write /etc/motd:"Welcome to Custom Image\n" \
  --firstboot-command 'dpkg-reconfigure openssh-server'

# Compresser (optionnel)
virt-sparsify --compress my-custom-image.img my-custom-image-compressed.img

# Upload vers Glance
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --file my-custom-image-compressed.img \
  my-custom-ubuntu
```

## Méthode 3 : Packer (Recommandé)

### Installation de Packer

```bash
# Ubuntu/Debian
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install packer

# Vérifier
packer version
```

### Template Packer HCL

```hcl
# ubuntu-web.pkr.hcl
packer {
  required_plugins {
    openstack = {
      version = ">= 1.0.0"
      source  = "github.com/hashicorp/openstack"
    }
  }
}

# Variables
variable "openstack_auth_url" {
  type    = string
  default = env("OS_AUTH_URL")
}

variable "openstack_username" {
  type    = string
  default = env("OS_USERNAME")
}

variable "openstack_password" {
  type      = string
  sensitive = true
  default   = env("OS_PASSWORD")
}

variable "openstack_project" {
  type    = string
  default = env("OS_PROJECT_NAME")
}

variable "openstack_domain" {
  type    = string
  default = env("OS_USER_DOMAIN_NAME")
}

variable "image_version" {
  type    = string
  default = "1.0.0"
}

# Source: OpenStack
source "openstack" "ubuntu-web" {
  # Authentification
  identity_endpoint = var.openstack_auth_url
  username          = var.openstack_username
  password          = var.openstack_password
  tenant_name       = var.openstack_project
  domain_name       = var.openstack_domain
  region            = "RegionOne"

  # Image source
  source_image_name = "ubuntu-22.04"
  flavor            = "m1.small"

  # Réseau
  networks          = ["private-net"]
  floating_ip_pool  = "external-net"
  security_groups   = ["default"]

  # SSH
  ssh_username      = "ubuntu"
  ssh_timeout       = "10m"

  # Image de sortie
  image_name        = "ubuntu-web-${var.image_version}"
  image_visibility  = "private"
  image_tags        = ["web", "nginx", "ubuntu"]
}

# Build
build {
  sources = ["source.openstack.ubuntu-web"]

  # Provisioner: Shell
  provisioner "shell" {
    inline = [
      "echo 'Waiting for cloud-init...'",
      "cloud-init status --wait",
      "sudo apt-get update",
      "sudo apt-get upgrade -y",
      "sudo apt-get install -y nginx curl vim htop",
      "sudo systemctl enable nginx"
    ]
  }

  # Provisioner: Fichier de configuration
  provisioner "file" {
    source      = "files/nginx.conf"
    destination = "/tmp/nginx.conf"
  }

  provisioner "shell" {
    inline = [
      "sudo mv /tmp/nginx.conf /etc/nginx/nginx.conf",
      "sudo nginx -t"
    ]
  }

  # Provisioner: Ansible (optionnel)
  # provisioner "ansible" {
  #   playbook_file = "ansible/playbook.yml"
  # }

  # Nettoyage final
  provisioner "shell" {
    inline = [
      "sudo apt-get clean",
      "sudo rm -rf /var/lib/apt/lists/*",
      "sudo rm -rf /tmp/*",
      "sudo rm -rf /var/tmp/*",
      "sudo rm -f /etc/ssh/ssh_host_*",
      "sudo truncate -s 0 /etc/machine-id",
      "history -c"
    ]
  }

  # Post-processor (optionnel): manifeste
  post-processor "manifest" {
    output     = "manifest.json"
    strip_path = true
  }
}
```

### Structure du Projet

```
packer-images/
├── ubuntu-web.pkr.hcl
├── ubuntu-k8s.pkr.hcl
├── variables.pkrvars.hcl
├── files/
│   ├── nginx.conf
│   └── scripts/
│       └── setup.sh
├── ansible/
│   └── playbook.yml
└── Makefile
```

### Variables

```hcl
# variables.pkrvars.hcl
image_version = "1.2.0"
```

### Exécution

```bash
# Charger les credentials OpenStack
source /etc/kolla/admin-openrc.sh

# Initialiser Packer
packer init ubuntu-web.pkr.hcl

# Valider le template
packer validate ubuntu-web.pkr.hcl

# Build
packer build ubuntu-web.pkr.hcl

# Build avec variables
packer build -var 'image_version=2.0.0' ubuntu-web.pkr.hcl

# Build avec fichier de variables
packer build -var-file=variables.pkrvars.hcl ubuntu-web.pkr.hcl
```

### Template K8s Worker

```hcl
# ubuntu-k8s-worker.pkr.hcl
source "openstack" "k8s-worker" {
  source_image_name = "ubuntu-22.04"
  flavor            = "m1.medium"
  networks          = ["private-net"]
  floating_ip_pool  = "external-net"
  ssh_username      = "ubuntu"
  image_name        = "k8s-worker-${var.k8s_version}"
}

build {
  sources = ["source.openstack.k8s-worker"]

  provisioner "shell" {
    inline = [
      "cloud-init status --wait",
      "sudo apt-get update && sudo apt-get upgrade -y",

      # Prérequis Kubernetes
      "sudo modprobe overlay",
      "sudo modprobe br_netfilter",

      "cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf",
      "overlay",
      "br_netfilter",
      "EOF",

      "cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf",
      "net.bridge.bridge-nf-call-iptables  = 1",
      "net.bridge.bridge-nf-call-ip6tables = 1",
      "net.ipv4.ip_forward                 = 1",
      "EOF",
      "sudo sysctl --system",

      # Désactiver swap
      "sudo swapoff -a",
      "sudo sed -i '/ swap / s/^/#/' /etc/fstab",

      # Installer containerd
      "sudo apt-get install -y containerd",
      "sudo mkdir -p /etc/containerd",
      "containerd config default | sudo tee /etc/containerd/config.toml",
      "sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml",
      "sudo systemctl enable containerd",

      # Installer kubeadm, kubelet, kubectl
      "curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg",
      "echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list",
      "sudo apt-get update",
      "sudo apt-get install -y kubelet kubeadm kubectl",
      "sudo apt-mark hold kubelet kubeadm kubectl",
      "sudo systemctl enable kubelet"
    ]
  }

  # Nettoyage
  provisioner "shell" {
    inline = [
      "sudo apt-get clean",
      "sudo rm -rf /var/lib/apt/lists/*",
      "sudo rm -f /etc/ssh/ssh_host_*",
      "sudo truncate -s 0 /etc/machine-id"
    ]
  }
}
```

## Pipeline CI/CD

### GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - validate
  - build
  - test
  - cleanup

variables:
  PACKER_VERSION: "1.10.0"

validate:
  stage: validate
  script:
    - packer init ubuntu-web.pkr.hcl
    - packer validate ubuntu-web.pkr.hcl

build:
  stage: build
  script:
    - packer build -var "image_version=${CI_COMMIT_TAG}" ubuntu-web.pkr.hcl
  artifacts:
    paths:
      - manifest.json
  only:
    - tags

test:
  stage: test
  script:
    - IMAGE_ID=$(jq -r '.builds[0].artifact_id' manifest.json)
    - |
      openstack server create \
        --image $IMAGE_ID \
        --flavor m1.small \
        --network private-net \
        --wait \
        test-instance
    - sleep 30
    - openstack server show test-instance -f value -c status | grep ACTIVE
  after_script:
    - openstack server delete test-instance || true
```

## Bonnes Pratiques

### Sécurisation

```bash
# Dans le script de nettoyage Packer:
# - Supprimer les clés SSH host (régénérées au boot)
sudo rm -f /etc/ssh/ssh_host_*

# - Vider machine-id (régénéré au boot)
sudo truncate -s 0 /etc/machine-id

# - Supprimer l'historique
history -c
cat /dev/null > ~/.bash_history

# - Supprimer les logs sensibles
sudo rm -rf /var/log/*

# - Supprimer les credentials cloud-init
sudo rm -rf /var/lib/cloud/*
```

### Optimisation de Taille

```bash
# Nettoyer le cache apt
sudo apt-get clean
sudo rm -rf /var/lib/apt/lists/*

# Supprimer les fichiers temporaires
sudo rm -rf /tmp/* /var/tmp/*

# Sparsifier l'image (réduit la taille)
virt-sparsify --compress image.qcow2 image-sparse.qcow2
```

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Comprenez les différentes méthodes de création d'images (snapshot, virt-customize, Packer)
- [ ] Avez installé Packer et créé au moins un template HCL pour OpenStack
- [ ] Savez utiliser les provisioners Packer (shell, file, ansible)
- [ ] Avez créé une image personnalisée complète avec Packer
- [ ] Comprenez les bonnes pratiques de sécurisation et d'optimisation des images

## Ressources

- [Packer Documentation](https://developer.hashicorp.com/packer/docs)
- [Packer OpenStack Builder](https://developer.hashicorp.com/packer/plugins/builders/openstack)
- [Virt-customize Manual](https://libguestfs.org/virt-customize.1.html)
- [OpenStack Image Guide](https://docs.openstack.org/image-guide/)

## Automatisation

### Script bash : Build automatisé avec Packer

```bash
#!/bin/bash
set -euo pipefail

# Script de build automatisé d'images avec Packer
# Usage: ./packer-build.sh <template> [version]

PACKER_DIR="${PACKER_DIR:-$(pwd)/packer-templates}"
OPENRC_FILE="${OPENRC_FILE:-/etc/kolla/admin-openrc.sh}"

# Charger les credentials OpenStack
if [ -f "$OPENRC_FILE" ]; then
    source "$OPENRC_FILE"
else
    echo "Error: OpenRC file not found: $OPENRC_FILE"
    exit 1
fi

# Templates disponibles
declare -A TEMPLATES=(
    ["ubuntu-web"]="ubuntu-web.pkr.hcl"
    ["ubuntu-docker"]="ubuntu-docker.pkr.hcl"
    ["ubuntu-k8s"]="ubuntu-k8s-worker.pkr.hcl"
    ["debian-base"]="debian-base.pkr.hcl"
)

# Build une image
build_image() {
    local template=$1
    local version=${2:-$(date +%Y%m%d)}

    if [ -z "${TEMPLATES[$template]}" ]; then
        echo "Error: Unknown template: $template"
        echo "Available templates:"
        for t in "${!TEMPLATES[@]}"; do
            echo "  - $t"
        done
        exit 1
    fi

    local template_file="${PACKER_DIR}/${TEMPLATES[$template]}"

    if [ ! -f "$template_file" ]; then
        echo "Error: Template file not found: $template_file"
        exit 1
    fi

    echo "=== Building image: $template (version: $version) ==="

    # Initialiser Packer
    echo "Initializing Packer..."
    packer init "$template_file"

    # Valider le template
    echo "Validating template..."
    packer validate -var "image_version=$version" "$template_file"

    # Build
    echo "Building image..."
    packer build \
        -var "image_version=$version" \
        -color=true \
        "$template_file"

    echo "✅ Build complete!"

    # Vérifier l'image dans Glance
    local image_name="${template}-${version}"
    if openstack image show "$image_name" &>/dev/null; then
        echo "✅ Image available in Glance: $image_name"
        openstack image show "$image_name" -c id -c name -c status -c size
    fi
}

# Build toutes les images
build_all() {
    local version=${1:-$(date +%Y%m%d)}

    echo "=== Building all images (version: $version) ==="

    for template in "${!TEMPLATES[@]}"; do
        echo ""
        build_image "$template" "$version"
    done

    echo ""
    echo "=== All builds complete ==="
    openstack image list
}

# Nettoyer les anciennes images
cleanup_old_images() {
    local keep_count=${1:-3}

    echo "=== Cleaning up old images (keeping $keep_count most recent) ==="

    # Pour chaque template
    for template in "${!TEMPLATES[@]}"; do
        echo ""
        echo "Processing: $template"

        # Lister les images de ce template (triées par date)
        local images=$(openstack image list -f value -c ID -c Name | \
            grep "^[^ ]* ${template}-" | \
            sort -k2 -r | \
            tail -n +$((keep_count + 1)) | \
            awk '{print $1}')

        if [ -z "$images" ]; then
            echo "  No old images to delete"
            continue
        fi

        # Supprimer les anciennes
        for image_id in $images; do
            local image_name=$(openstack image show "$image_id" -f value -c name)
            echo "  Deleting: $image_name ($image_id)"
            openstack image delete "$image_id"
        done
    done

    echo ""
    echo "✅ Cleanup complete"
}

# Test d'image
test_image() {
    local image_name=$1
    local flavor=${2:-m1.small}
    local network=${3:-private-net}

    echo "=== Testing image: $image_name ==="

    # Créer instance de test
    local test_name="test-${image_name}-$(date +%s)"

    echo "Creating test instance: $test_name"
    openstack server create \
        --image "$image_name" \
        --flavor "$flavor" \
        --network "$network" \
        --key-name default-key \
        --wait \
        "$test_name"

    # Attendre boot
    echo "Waiting for instance to boot..."
    sleep 30

    # Vérifier statut
    local status=$(openstack server show "$test_name" -f value -c status)
    echo "Instance status: $status"

    if [ "$status" = "ACTIVE" ]; then
        echo "✅ Image test passed"
    else
        echo "❌ Image test failed"
    fi

    # Nettoyer
    read -p "Delete test instance? (yes/no): " delete
    if [ "$delete" = "yes" ]; then
        openstack server delete "$test_name"
        echo "✅ Test instance deleted"
    fi
}

# Menu
show_menu() {
    echo "=== Packer Image Builder ==="
    echo "1. Build single image"
    echo "2. Build all images"
    echo "3. Test image"
    echo "4. Cleanup old images"
    echo "5. List images"
    echo "0. Exit"
    echo ""
    read -p "Choose option: " choice

    case $choice in
        1)
            echo "Available templates:"
            for t in "${!TEMPLATES[@]}"; do
                echo "  - $t"
            done
            read -p "Template name: " template
            read -p "Version (YYYYMMDD or leave empty for today): " version
            build_image "$template" "${version:-$(date +%Y%m%d)}"
            ;;
        2)
            read -p "Version (YYYYMMDD or leave empty for today): " version
            build_all "${version:-$(date +%Y%m%d)}"
            ;;
        3)
            read -p "Image name: " image_name
            test_image "$image_name"
            ;;
        4)
            read -p "Keep how many recent images? (default: 3): " keep
            cleanup_old_images "${keep:-3}"
            ;;
        5)
            openstack image list
            ;;
        0) exit 0 ;;
        *) echo "Invalid option" ;;
    esac
}

# Exécution
if [ $# -eq 0 ]; then
    show_menu
else
    case "$1" in
        build)
            build_image "${2:-ubuntu-web}" "${3:-$(date +%Y%m%d)}"
            ;;
        build-all)
            build_all "${2:-$(date +%Y%m%d)}"
            ;;
        test)
            test_image "${2}"
            ;;
        cleanup)
            cleanup_old_images "${2:-3}"
            ;;
        *)
            echo "Usage: $0 {build|build-all|test|cleanup} [args...]"
            exit 1
            ;;
    esac
fi
```

### Script Python : Modification d'image avec virt-customize

```python
#!/usr/bin/env python3
"""
Modification d'images avec virt-customize
Usage: ./customize-image.py --base ubuntu-22.04.img --output custom.img --preset web
"""
import subprocess
import argparse
import sys
from pathlib import Path
from typing import List, Dict

class ImageCustomizer:
    """Customisation d'images avec virt-customize"""

    def __init__(self, base_image: str, output_image: str):
        self.base_image = base_image
        self.output_image = output_image
        self.commands: List[str] = []

    def add_packages(self, packages: List[str]):
        """Ajouter des packages à installer"""
        self.commands.extend(['--install', ','.join(packages)])
        return self

    def run_command(self, command: str):
        """Ajouter une commande à exécuter"""
        self.commands.extend(['--run-command', command])
        return self

    def write_file(self, path: str, content: str):
        """Écrire un fichier"""
        self.commands.extend(['--write', f'{path}:{content}'])
        return self

    def firstboot_command(self, command: str):
        """Commande à exécuter au premier boot"""
        self.commands.extend(['--firstboot-command', command])
        return self

    def apply_preset(self, preset: str):
        """Appliquer un preset de configuration"""
        presets = {
            'web': self._preset_web,
            'docker': self._preset_docker,
            'k8s': self._preset_k8s,
            'minimal': self._preset_minimal
        }

        if preset not in presets:
            raise ValueError(f"Unknown preset: {preset}")

        presets[preset]()
        return self

    def _preset_web(self):
        """Preset pour serveur web"""
        self.add_packages(['nginx', 'curl', 'vim'])
        self.run_command('systemctl enable nginx')
        self.write_file('/var/www/html/index.html',
                       '<h1>Custom Image</h1>')

    def _preset_docker(self):
        """Preset pour hôte Docker"""
        self.add_packages(['docker.io', 'docker-compose'])
        self.run_command('systemctl enable docker')
        self.run_command('usermod -aG docker ubuntu')

    def _preset_k8s(self):
        """Preset pour nœud Kubernetes"""
        self.write_file('/etc/modules-load.d/k8s.conf', 'overlay\\nbr_netfilter')
        self.write_file('/etc/sysctl.d/k8s.conf',
                       'net.ipv4.ip_forward=1\\nnet.bridge.bridge-nf-call-iptables=1')
        self.run_command('swapoff -a')
        self.run_command("sed -i '/ swap / s/^/#/' /etc/fstab")

    def _preset_minimal(self):
        """Preset minimal (nettoyage uniquement)"""
        self.run_command('apt-get clean')
        self.run_command('rm -rf /var/lib/apt/lists/*')

    def build(self, update: bool = True, sparsify: bool = True):
        """Exécuter la customisation"""
        print(f"Customizing image: {self.base_image} -> {self.output_image}")

        # Copier l'image de base
        subprocess.run(['cp', self.base_image, self.output_image], check=True)

        # Construire la commande virt-customize
        cmd = ['virt-customize', '-a', self.output_image]

        # Update optionnel
        if update:
            cmd.append('--update')

        # Ajouter les commandes de customisation
        cmd.extend(self.commands)

        # Nettoyage final
        cmd.extend(['--run-command', 'apt-get clean'])
        cmd.extend(['--run-command', 'rm -rf /var/lib/apt/lists/*'])
        cmd.extend(['--run-command', 'rm -f /etc/ssh/ssh_host_*'])

        print(f"Running: {' '.join(cmd)}")
        subprocess.run(cmd, check=True)

        # Sparsify optionnel
        if sparsify:
            print("Sparsifying image...")
            sparse_output = f"{self.output_image}.sparse"
            subprocess.run([
                'virt-sparsify', '--compress',
                self.output_image, sparse_output
            ], check=True)
            subprocess.run(['mv', sparse_output, self.output_image], check=True)

        print(f"✅ Image created: {self.output_image}")

        # Afficher la taille
        size = Path(self.output_image).stat().st_size / (1024**3)
        print(f"   Size: {size:.2f} GB")

def main():
    parser = argparse.ArgumentParser(description='Customize cloud images with virt-customize')
    parser.add_argument('--base', required=True, help='Base image file')
    parser.add_argument('--output', required=True, help='Output image file')
    parser.add_argument('--preset', choices=['web', 'docker', 'k8s', 'minimal'],
                       help='Apply preset configuration')
    parser.add_argument('--packages', nargs='+', help='Additional packages to install')
    parser.add_argument('--no-update', action='store_true', help='Skip system update')
    parser.add_argument('--no-sparsify', action='store_true', help='Skip sparsify')
    args = parser.parse_args()

    try:
        customizer = ImageCustomizer(args.base, args.output)

        # Appliquer preset
        if args.preset:
            customizer.apply_preset(args.preset)

        # Packages additionnels
        if args.packages:
            customizer.add_packages(args.packages)

        # Build
        customizer.build(
            update=not args.no_update,
            sparsify=not args.no_sparsify
        )

    except Exception as e:
        print(f"❌ Error: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == '__main__':
    main()
```

### Exemples d'utilisation

```bash
# Build avec Packer
./packer-build.sh build ubuntu-web 20250115

# Build toutes les images
./packer-build.sh build-all

# Customiser une image existante
./customize-image.py \
    --base jammy-server-cloudimg-amd64.img \
    --output ubuntu-web-custom.img \
    --preset web

# Customisation avancée
./customize-image.py \
    --base jammy-server-cloudimg-amd64.img \
    --output ubuntu-custom.img \
    --preset docker \
    --packages vim htop curl

# Tester une image
./packer-build.sh test ubuntu-web-20250115

# Nettoyer les anciennes images (garder 3 plus récentes)
./packer-build.sh cleanup 3
```

> **PRA** : Ces scripts permettent d'automatiser la création d'images personnalisées avec Packer ou virt-customize, incluant des presets pour différents cas d'usage et la gestion du cycle de vie des images.

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Comprenez les différentes méthodes de création d'images (snapshot, virt-customize, Packer)
- [ ] Avez installé Packer et créé au moins un template HCL pour OpenStack
- [ ] Savez utiliser les provisioners Packer (shell, file, ansible)
- [ ] Avez créé une image personnalisée complète avec Packer
- [ ] Comprenez les bonnes pratiques de sécurisation et d'optimisation des images

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-01-terraform-provider-config]]
