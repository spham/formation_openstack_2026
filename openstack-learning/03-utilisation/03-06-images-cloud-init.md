# Images Cloud et Cloud-Init

## Introduction

Les images cloud sont des images de systèmes d'exploitation spécialement préparées pour fonctionner dans un environnement cloud. Contrairement aux images d'installation traditionnelles, elles sont pré-configurées, compressées, et incluent cloud-init pour la configuration automatique au premier boot. C'est le standard de facto pour le provisioning d'instances dans OpenStack et autres clouds.

Cloud-init est l'outil de configuration automatique qui s'exécute au premier démarrage d'une instance. Il récupère les métadonnées depuis le service Nova Metadata et applique la configuration : hostname, clés SSH, utilisateurs, packages, scripts, etc. La configuration se fait via un fichier user-data au format YAML (cloud-config) ou un script shell.

Utiliser des images cloud officielles avec cloud-init est essentiel pour l'automatisation. Cela permet de créer des instances configurées et prêtes à l'emploi en quelques minutes, sans intervention manuelle.

## Prérequis

Avant de commencer ce module, vous devez avoir :
- [[openstack-learning/03-utilisation/03-02-commandes-essentielles|Maîtrise des commandes OpenStack de base]]
- [[openstack-learning/01-concepts/01-04-glance-images|Compréhension du service Glance]]
- Connaissance de base de YAML
- Expérience avec le provisioning d'instances OpenStack

## Points à Apprendre

### [[Images cloud officielles]]
- Sources et téléchargement
- Formats (qcow2, raw)
- Upload vers Glance

### [[Cloud-init basics]]
- Fonctionnement
- Sources de données
- Modules disponibles

### [[Configuration cloud-config]]
- Syntaxe YAML
- Directives courantes
- Exemples pratiques

### [[Debugging cloud-init]]
- Logs
- Troubleshooting
- Validation

## Images Cloud Officielles

### Sources

| Distribution | URL | User par défaut |
|-------------|-----|-----------------|
| Ubuntu | cloud-images.ubuntu.com | ubuntu |
| Debian | cloud.debian.org/images/cloud | debian |
| CentOS Stream | cloud.centos.org | cloud-user |
| Rocky Linux | rockylinux.org/download | rocky |
| Fedora | fedoraproject.org/cloud | fedora |
| CirrOS (test) | download.cirros-cloud.net | cirros |

### Téléchargement et Upload

```bash
# Ubuntu 22.04 LTS
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img

# Ubuntu 24.04 LTS
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

# Debian 12
wget https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-generic-amd64.qcow2

# Upload vers Glance
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --property hw_disk_bus=virtio \
  --property hw_vif_model=virtio \
  --property os_distro=ubuntu \
  --property os_version=22.04 \
  --file jammy-server-cloudimg-amd64.img \
  ubuntu-22.04
```

## Architecture Cloud-Init

```mermaid
sequenceDiagram
    participant Nova
    participant Metadata as Metadata Service
    participant Instance
    participant CloudInit as Cloud-Init

    Nova->>Instance: Start instance
    Instance->>Instance: Boot kernel

    Instance->>CloudInit: Start cloud-init

    CloudInit->>Metadata: GET /openstack/latest/meta_data.json
    Metadata-->>CloudInit: hostname, ssh-keys, etc.

    CloudInit->>Metadata: GET /openstack/latest/user_data
    Metadata-->>CloudInit: cloud-config YAML

    CloudInit->>Instance: Apply configuration
    Note over CloudInit,Instance: Set hostname, users, SSH keys

    CloudInit->>Instance: Run runcmd scripts
    CloudInit->>Instance: Install packages

    CloudInit-->>Nova: Configuration complete
```

## Syntaxe Cloud-Config

### Structure de Base

```yaml
#cloud-config
# Ce commentaire indique que c'est un fichier cloud-config

# Configuration de base
hostname: my-instance
manage_etc_hosts: true
timezone: Europe/Paris

# Utilisateurs
users:
  - default  # Garde l'utilisateur par défaut (ubuntu, debian...)
  - name: devops
    groups: sudo, docker
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh_authorized_keys:
      - ssh-rsa AAAA... key1
      - ssh-ed25519 AAAA... key2

# Packages
package_update: true
package_upgrade: true
packages:
  - vim
  - htop
  - curl
  - git
  - docker.io

# Commandes à exécuter
runcmd:
  - systemctl enable docker
  - systemctl start docker
  - echo "Setup complete" > /var/log/cloud-init-done

# Message final
final_message: "Instance ready in $UPTIME seconds"
```

### Directives Courantes

#### Gestion des Utilisateurs

```yaml
#cloud-config
users:
  - default
  - name: admin
    gecos: Administrator
    groups: [sudo, adm, docker]
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
    lock_passwd: true
    ssh_authorized_keys:
      - ssh-rsa AAAA... admin-key

  - name: appuser
    gecos: Application User
    groups: [docker]
    shell: /bin/bash
    lock_passwd: true
    no_create_home: false
```

#### Écriture de Fichiers

```yaml
#cloud-config
write_files:
  - path: /etc/nginx/sites-available/myapp
    content: |
      server {
          listen 80;
          server_name _;
          root /var/www/html;
      }
    owner: root:root
    permissions: '0644'

  - path: /opt/scripts/startup.sh
    content: |
      #!/bin/bash
      echo "Starting application..."
      /opt/myapp/start.sh
    owner: root:root
    permissions: '0755'

  - path: /etc/environment
    content: |
      ENVIRONMENT=production
      API_URL=https://api.example.com
    append: true
```

#### Installation de Packages

```yaml
#cloud-config
# Mise à jour et upgrade
package_update: true
package_upgrade: true

# Packages via apt
packages:
  - nginx
  - postgresql-client
  - python3-pip
  - docker.io
  - docker-compose

# Via snap
snap:
  commands:
    - snap install kubectl --classic
    - snap install helm --classic
```

#### Commandes Post-Boot

```yaml
#cloud-config
# Commandes exécutées une seule fois
runcmd:
  - mkdir -p /opt/myapp
  - git clone https://github.com/example/app.git /opt/myapp
  - cd /opt/myapp && ./install.sh
  - systemctl enable myapp
  - systemctl start myapp

# Commandes à chaque boot
bootcmd:
  - echo "Boot at $(date)" >> /var/log/boots.log
```

#### Montage de Volumes

```yaml
#cloud-config
mounts:
  - [ /dev/vdb, /data, "ext4", "defaults,nofail", "0", "2" ]

# Créer le filesystem si nécessaire
disk_setup:
  /dev/vdb:
    table_type: gpt
    layout: true
    overwrite: false

fs_setup:
  - label: data
    filesystem: ext4
    device: /dev/vdb
    partition: auto
```

## Exemples Pratiques

### Serveur Web Nginx

```yaml
#cloud-config
package_update: true
packages:
  - nginx

write_files:
  - path: /var/www/html/index.html
    content: |
      <!DOCTYPE html>
      <html>
      <head><title>OpenStack Instance</title></head>
      <body>
      <h1>Hello from OpenStack!</h1>
      <p>Hostname: $(hostname)</p>
      <p>Instance ID: $(curl -s http://169.254.169.254/latest/meta-data/instance-id)</p>
      </body>
      </html>

runcmd:
  - systemctl enable nginx
  - systemctl start nginx

final_message: "Web server ready at http://$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)/"
```

### Noeud Docker

```yaml
#cloud-config
package_update: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release

runcmd:
  # Installer Docker officiel
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
  - echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list
  - apt-get update
  - apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
  - systemctl enable docker
  - usermod -aG docker ubuntu
  # Test
  - docker run hello-world

final_message: "Docker ready!"
```

### Worker Kubernetes (préparation)

```yaml
#cloud-config
package_update: true
package_upgrade: true

write_files:
  - path: /etc/modules-load.d/k8s.conf
    content: |
      overlay
      br_netfilter

  - path: /etc/sysctl.d/k8s.conf
    content: |
      net.bridge.bridge-nf-call-iptables  = 1
      net.bridge.bridge-nf-call-ip6tables = 1
      net.ipv4.ip_forward                 = 1

runcmd:
  - modprobe overlay
  - modprobe br_netfilter
  - sysctl --system
  - swapoff -a
  - sed -i '/ swap / s/^/#/' /etc/fstab
  # Installation containerd, kubeadm, etc. à suivre

final_message: "K8s worker node prepared"
```

## Debugging Cloud-Init

### Logs

```bash
# Logs principaux
cat /var/log/cloud-init.log
cat /var/log/cloud-init-output.log

# Statut
cloud-init status
cloud-init status --long

# Analyser les étapes
cloud-init analyze show
cloud-init analyze blame

# Données reçues
cat /var/lib/cloud/instance/user-data.txt
```

### Validation Locale

```bash
# Valider la syntaxe YAML
python3 -c "import yaml; yaml.safe_load(open('cloud-init.yaml'))"

# Valider avec cloud-init (si installé)
cloud-init schema --config-file cloud-init.yaml

# Tester en dry-run
cloud-init single --name cc_runcmd --frequency once
```

### Re-exécuter Cloud-Init

```bash
# Nettoyer et re-exécuter (pour tests)
sudo cloud-init clean
sudo cloud-init init
sudo cloud-init modules --mode config
sudo cloud-init modules --mode final
```

## Utilisation avec OpenStack

```bash
# Créer une instance avec user-data
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --key-name mykey \
  --user-data cloud-init.yaml \
  my-instance

# Voir le user-data d'une instance
openstack server show my-instance -c user_data

# Depuis l'instance, accéder aux métadonnées
curl http://169.254.169.254/openstack/latest/meta_data.json
curl http://169.254.169.254/openstack/latest/user_data
```

## Erreurs Courantes à Éviter

| Erreur | Cause | Solution |
|--------|-------|----------|
| `#cloud-config` manquant | Première ligne requise | Ajouter en première ligne |
| Indentation YAML | Espaces vs tabs | Utiliser uniquement des espaces |
| runcmd échoue silencieusement | Pas de vérification d'erreur | Ajouter `set -e` ou vérifier les logs |
| Package introuvable | package_update: false | Mettre `package_update: true` |
| Permission denied | Mauvais owner/permissions | Vérifier write_files |
| Script non exécuté | Pas de shebang | Ajouter `#!/bin/bash` |

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Savez télécharger et uploader des images cloud officielles vers Glance
- [ ] Comprenez l'architecture et le fonctionnement de cloud-init
- [ ] Maîtrisez la syntaxe cloud-config YAML et les directives courantes (users, packages, write_files, runcmd)
- [ ] Avez créé et testé au moins 3 configurations cloud-init différentes
- [ ] Savez debugger cloud-init en consultant les logs et analyser les erreurs

## Ressources

- [Cloud-Init Documentation](https://cloudinit.readthedocs.io/)
- [Cloud-Init Modules Reference](https://cloudinit.readthedocs.io/en/latest/reference/modules.html)
- [Ubuntu Cloud Images](https://cloud-images.ubuntu.com/)
- [OpenStack Metadata Service](https://docs.openstack.org/nova/latest/user/metadata.html)

## Automatisation

### Script bash : Téléchargement et upload d'images cloud

```bash
#!/bin/bash
set -euo pipefail

# Script de téléchargement et upload d'images cloud vers Glance
# Usage: ./upload-cloud-images.sh

source "${OPENRC_FILE:-/etc/kolla/admin-openrc.sh}"

IMAGES_DIR="${IMAGES_DIR:-/tmp/cloud-images}"
mkdir -p "$IMAGES_DIR"

# Définition des images à télécharger
declare -A IMAGES=(
    ["ubuntu-22.04"]="https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img"
    ["ubuntu-24.04"]="https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"
    ["debian-12"]="https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-generic-amd64.qcow2"
    ["rocky-9"]="https://download.rockylinux.org/pub/rocky/9/images/x86_64/Rocky-9-GenericCloud-Base.latest.x86_64.qcow2"
)

# Télécharger une image
download_image() {
    local name=$1
    local url=$2
    local filename=$(basename "$url")
    local filepath="${IMAGES_DIR}/${filename}"

    if [ -f "$filepath" ]; then
        echo "Image already downloaded: $filepath"
        return 0
    fi

    echo "Downloading $name from $url..."
    wget -q --show-progress -O "$filepath" "$url"
    echo "✅ Downloaded: $filepath"
}

# Uploader vers Glance
upload_to_glance() {
    local name=$1
    local url=$2
    local filename=$(basename "$url")
    local filepath="${IMAGES_DIR}/${filename}"

    # Vérifier si l'image existe déjà
    if openstack image show "$name" &>/dev/null; then
        echo "Image $name already exists in Glance"
        read -p "Replace? (yes/no): " replace
        if [ "$replace" != "yes" ]; then
            return 0
        fi
        openstack image delete "$name"
    fi

    echo "Uploading $name to Glance..."

    # Déterminer le format
    local disk_format="qcow2"
    if [[ "$filename" == *.img ]]; then
        disk_format="qcow2"
    fi

    # Upload
    openstack image create \
        --disk-format "$disk_format" \
        --container-format bare \
        --public \
        --property hw_disk_bus=virtio \
        --property hw_vif_model=virtio \
        --property hw_qemu_guest_agent=yes \
        --file "$filepath" \
        "$name"

    echo "✅ Uploaded: $name"
}

# Upload toutes les images
upload_all() {
    for name in "${!IMAGES[@]}"; do
        url="${IMAGES[$name]}"
        echo ""
        echo "=== Processing $name ==="
        download_image "$name" "$url"
        upload_to_glance "$name" "$url"
    done

    echo ""
    echo "=== Upload Complete ==="
    openstack image list
}

# Nettoyer les fichiers téléchargés
cleanup() {
    echo "Cleaning up downloaded files..."
    rm -rf "$IMAGES_DIR"
    echo "✅ Cleaned up"
}

# Menu
show_menu() {
    echo "=== Cloud Image Management ==="
    echo "1. Upload all images"
    echo "2. Upload specific image"
    echo "3. List Glance images"
    echo "4. Cleanup downloaded files"
    echo "0. Exit"
    echo ""
    read -p "Choose option: " choice

    case $choice in
        1) upload_all ;;
        2)
            echo "Available images:"
            for name in "${!IMAGES[@]}"; do
                echo "  - $name"
            done
            read -p "Image name: " name
            if [ -n "${IMAGES[$name]}" ]; then
                download_image "$name" "${IMAGES[$name]}"
                upload_to_glance "$name" "${IMAGES[$name]}"
            else
                echo "Unknown image: $name"
            fi
            ;;
        3) openstack image list ;;
        4) cleanup ;;
        0) exit 0 ;;
        *) echo "Invalid option" ;;
    esac
}

# Exécution
if [ $# -eq 0 ]; then
    show_menu
else
    case "$1" in
        upload-all) upload_all ;;
        cleanup) cleanup ;;
        *) echo "Usage: $0 {upload-all|cleanup}"; exit 1 ;;
    esac
fi
```

### Script Python : Génération et test de cloud-config

```python
#!/usr/bin/env python3
"""
Génération et validation de fichiers cloud-config
"""
import yaml
import sys
import subprocess
from pathlib import Path
from typing import Dict, List

class CloudConfigGenerator:
    """Générateur de fichiers cloud-config"""

    @staticmethod
    def generate_web_server(hostname: str = 'web-server') -> Dict:
        """Génère un cloud-config pour serveur web"""
        return {
            '#cloud-config': None,
            'hostname': hostname,
            'manage_etc_hosts': True,
            'package_update': True,
            'packages': [
                'nginx',
                'curl',
                'vim'
            ],
            'write_files': [
                {
                    'path': '/var/www/html/index.html',
                    'content': f'''<!DOCTYPE html>
<html>
<head><title>{hostname}</title></head>
<body>
<h1>Hello from {hostname}!</h1>
<p>Provisioned with cloud-init</p>
</body>
</html>
'''
                }
            ],
            'runcmd': [
                'systemctl enable nginx',
                'systemctl start nginx'
            ],
            'final_message': 'Web server ready!'
        }

    @staticmethod
    def generate_docker_host(users: List[str] = None) -> Dict:
        """Génère un cloud-config pour hôte Docker"""
        if users is None:
            users = ['ubuntu']

        return {
            '#cloud-config': None,
            'package_update': True,
            'packages': [
                'apt-transport-https',
                'ca-certificates',
                'curl',
                'gnupg',
                'lsb-release'
            ],
            'runcmd': [
                'curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg',
                'echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list',
                'apt-get update',
                'apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin',
                'systemctl enable docker',
                *[f'usermod -aG docker {user}' for user in users]
            ],
            'final_message': 'Docker host ready!'
        }

    @staticmethod
    def generate_k8s_node() -> Dict:
        """Génère un cloud-config pour nœud Kubernetes"""
        return {
            '#cloud-config': None,
            'package_update': True,
            'write_files': [
                {
                    'path': '/etc/modules-load.d/k8s.conf',
                    'content': 'overlay\nbr_netfilter\n'
                },
                {
                    'path': '/etc/sysctl.d/k8s.conf',
                    'content': '''net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
'''
                }
            ],
            'runcmd': [
                'modprobe overlay',
                'modprobe br_netfilter',
                'sysctl --system',
                'swapoff -a',
                "sed -i '/ swap / s/^/#/' /etc/fstab"
            ],
            'final_message': 'Kubernetes node prepared'
        }

    def save(self, config: Dict, output_path: str):
        """Sauvegarde le cloud-config dans un fichier"""
        # Retirer la clé #cloud-config du dict pour l'écrire manuellement
        config_copy = {k: v for k, v in config.items() if k != '#cloud-config'}

        with open(output_path, 'w') as f:
            f.write('#cloud-config\n')
            yaml.dump(config_copy, f, default_flow_style=False, sort_keys=False)

        print(f"✅ Cloud-config saved to: {output_path}")

    def validate(self, config_path: str) -> bool:
        """Valide la syntaxe YAML du cloud-config"""
        try:
            with open(config_path, 'r') as f:
                content = f.read()

            # Vérifier la première ligne
            if not content.startswith('#cloud-config'):
                print("❌ Missing #cloud-config header")
                return False

            # Valider le YAML
            yaml.safe_load(content)
            print("✅ YAML syntax valid")

            # Valider avec cloud-init si disponible
            try:
                result = subprocess.run(
                    ['cloud-init', 'schema', '--config-file', config_path],
                    capture_output=True,
                    text=True
                )
                if result.returncode == 0:
                    print("✅ Cloud-init schema valid")
                    return True
                else:
                    print(f"❌ Cloud-init validation errors:\n{result.stderr}")
                    return False
            except FileNotFoundError:
                print("⚠️  cloud-init not installed, skipping schema validation")
                return True

        except yaml.YAMLError as e:
            print(f"❌ YAML syntax error: {e}")
            return False

def main():
    import argparse

    parser = argparse.ArgumentParser(description='Cloud-config generator and validator')
    parser.add_argument('action', choices=['generate', 'validate'])
    parser.add_argument('--type', choices=['web', 'docker', 'k8s'], help='Template type (for generate)')
    parser.add_argument('--output', '-o', help='Output file')
    parser.add_argument('--file', '-f', help='File to validate')
    args = parser.parse_args()

    generator = CloudConfigGenerator()

    if args.action == 'generate':
        if not args.type or not args.output:
            parser.error('--type and --output required for generate')

        if args.type == 'web':
            config = generator.generate_web_server()
        elif args.type == 'docker':
            config = generator.generate_docker_host()
        elif args.type == 'k8s':
            config = generator.generate_k8s_node()

        generator.save(config, args.output)

    elif args.action == 'validate':
        if not args.file:
            parser.error('--file required for validate')

        if generator.validate(args.file):
            sys.exit(0)
        else:
            sys.exit(1)

if __name__ == '__main__':
    main()
```

### Exemples d'utilisation

```bash
# Télécharger et uploader toutes les images
./upload-cloud-images.sh upload-all

# Générer cloud-config pour serveur web
./cloud-config-generator.py generate --type web --output web-server.yaml

# Générer cloud-config pour Docker host
./cloud-config-generator.py generate --type docker --output docker-host.yaml

# Valider un cloud-config
./cloud-config-generator.py validate --file web-server.yaml

# Créer une instance avec cloud-config
openstack server create \
    --image ubuntu-22.04 \
    --flavor m1.small \
    --network private-net \
    --key-name default-key \
    --user-data web-server.yaml \
    my-web-server
```

> **PRA** : Ces scripts permettent de télécharger automatiquement les images cloud officielles et de générer des fichiers cloud-config standardisés pour différents cas d'usage (web, docker, k8s).

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Savez télécharger et uploader des images cloud officielles vers Glance
- [ ] Comprenez l'architecture et le fonctionnement de cloud-init
- [ ] Maîtrisez la syntaxe cloud-config YAML et les directives courantes (users, packages, write_files, runcmd)
- [ ] Avez créé et testé au moins 3 configurations cloud-init différentes
- [ ] Savez debugger cloud-init en consultant les logs et analyser les erreurs

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-07-creation-images-custom]]
