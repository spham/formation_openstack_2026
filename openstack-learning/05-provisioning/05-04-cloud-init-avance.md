# Cloud-Init Avancé

## Introduction

Cloud-init est l'outil standard pour l'initialisation des instances cloud au premier boot. Il configure le hostname, les clés SSH, les utilisateurs, installe des packages, exécute des scripts, et bien plus. Maîtriser cloud-init permet d'automatiser complètement le bootstrapping des instances sans intervention manuelle.

Au-delà des usages basiques (packages, fichiers), cloud-init supporte des fonctionnalités avancées : multi-part user-data, templating avec Jinja2, gestion de disques, configuration réseau, intégration avec des outils de configuration management. Comprendre l'ordre d'exécution et les différentes phases est crucial pour des configurations complexes.

Cette documentation couvre les formats user-data, les modules cloud-init avancés, les patterns de configuration, et le debugging.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir des connaissances de base sur cloud-init (voir [[openstack-learning/03-utilisation/03-03-instances-cli|Phase 3 : Utilisation basique]])
- Comprendre la syntaxe YAML et les scripts bash
- Connaître le templating Jinja2 (pour intégration Terraform)
- Avoir déjà créé des instances avec user-data simple

## Points à Apprendre

### [[Formats user-data]]
### [[Modules cloud-init]]
### [[Templating]]
### [[Gestion des disques]]
### [[Multi-part MIME]]

## Formats User-Data

### Cloud-Config (YAML)

```yaml
#cloud-config

# Hostname
hostname: web-server-01
fqdn: web-server-01.example.com
manage_etc_hosts: true

# Timezone
timezone: Europe/Paris

# Locale
locale: fr_FR.UTF-8

# Users
users:
  - default  # Garder l'utilisateur par défaut (ubuntu)
  - name: deploy
    groups: [sudo, docker]
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh_authorized_keys:
      - ssh-rsa AAAAB3... deploy@example.com
  - name: monitoring
    system: true
    shell: /usr/sbin/nologin

# SSH configuration
ssh_pwauth: false
disable_root: true

# Packages
package_update: true
package_upgrade: true
packages:
  - nginx
  - docker.io
  - docker-compose
  - htop
  - vim
  - curl
  - jq

# Write files
write_files:
  - path: /etc/nginx/sites-available/default
    content: |
      server {
          listen 80 default_server;
          root /var/www/html;
          index index.html;
          server_name _;
          location / {
              try_files $uri $uri/ =404;
          }
      }
    owner: root:root
    permissions: '0644'

  - path: /opt/app/config.json
    content: |
      {
        "environment": "production",
        "log_level": "info"
      }
    owner: www-data:www-data
    permissions: '0600'

# Run commands (early)
bootcmd:
  - echo "Boot started at $(date)" >> /var/log/cloud-init-boot.log
  - modprobe br_netfilter

# Run commands (late)
runcmd:
  - systemctl enable nginx
  - systemctl start nginx
  - systemctl enable docker
  - usermod -aG docker ubuntu
  - echo "Setup complete at $(date)" >> /var/log/cloud-init-setup.log

# Final message
final_message: "Cloud-init completed after $UPTIME seconds"
```

### Shell Script

```bash
#!/bin/bash
# Script format - exécuté directement

set -e

# Variables
HOSTNAME="web-server-01"
APP_USER="deploy"

# Configuration système
hostnamectl set-hostname "$HOSTNAME"

# Installation packages
apt-get update
apt-get install -y nginx docker.io

# Créer utilisateur
useradd -m -s /bin/bash "$APP_USER"
usermod -aG docker "$APP_USER"

# Configuration SSH
mkdir -p /home/$APP_USER/.ssh
echo "ssh-rsa AAAAB3... deploy@example.com" > /home/$APP_USER/.ssh/authorized_keys
chmod 700 /home/$APP_USER/.ssh
chmod 600 /home/$APP_USER/.ssh/authorized_keys
chown -R $APP_USER:$APP_USER /home/$APP_USER/.ssh

# Démarrer services
systemctl enable --now nginx docker

echo "Setup complete"
```

## Configuration Avancée

### Gestion des Disques

```yaml
#cloud-config

# Partitionner et monter des volumes
disk_setup:
  /dev/vdb:
    table_type: gpt
    layout:
      - [100, 83]  # 100% du disque, type 83 (Linux)
    overwrite: false

fs_setup:
  - label: data
    filesystem: ext4
    device: /dev/vdb1
    partition: auto
    overwrite: false

mounts:
  - [/dev/vdb1, /data, ext4, "defaults,nofail", "0", "2"]
  - [swap, none, swap, sw, "0", "0"]

# Créer un swap file
swap:
  filename: /swapfile
  size: 2G

# Croissance automatique des partitions
growpart:
  mode: auto
  devices: ['/']
  ignore_growroot_disabled: false

resize_rootfs: true
```

### Configuration Réseau Avancée

```yaml
#cloud-config

# Configuration réseau (Netplan)
write_files:
  - path: /etc/netplan/60-custom.yaml
    content: |
      network:
        version: 2
        ethernets:
          eth1:
            dhcp4: false
            addresses:
              - 10.0.1.100/24
            routes:
              - to: 10.0.0.0/8
                via: 10.0.1.1
            nameservers:
              addresses: [8.8.8.8, 8.8.4.4]

runcmd:
  - netplan apply

# Ou via module network
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
    eth1:
      addresses:
        - 192.168.1.100/24
```

### Docker et Containers

```yaml
#cloud-config

packages:
  - docker.io
  - docker-compose

write_files:
  - path: /opt/docker/docker-compose.yml
    content: |
      version: '3.8'
      services:
        app:
          image: nginx:alpine
          ports:
            - "80:80"
          volumes:
            - ./html:/usr/share/nginx/html:ro
          restart: unless-stopped

        redis:
          image: redis:alpine
          restart: unless-stopped

  - path: /opt/docker/html/index.html
    content: |
      <html>
        <body>
          <h1>Hello from Cloud-Init!</h1>
        </body>
      </html>

  - path: /etc/docker/daemon.json
    content: |
      {
        "log-driver": "json-file",
        "log-opts": {
          "max-size": "10m",
          "max-file": "3"
        },
        "storage-driver": "overlay2"
      }

runcmd:
  - systemctl enable docker
  - systemctl start docker
  - cd /opt/docker && docker-compose up -d
```

## Multi-Part MIME

```python
#!/usr/bin/env python3
# generate-userdata.py

from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
import base64

# Créer le message multipart
combined = MIMEMultipart()

# Part 1: Cloud-config
cloud_config = """#cloud-config
packages:
  - nginx
  - htop
"""
part1 = MIMEText(cloud_config, 'cloud-config', 'utf-8')
part1.add_header('Content-Disposition', 'attachment', filename='cloud-config.yaml')
combined.attach(part1)

# Part 2: Shell script
shell_script = """#!/bin/bash
echo "Custom script executed at $(date)" >> /var/log/custom-setup.log
systemctl enable nginx
"""
part2 = MIMEText(shell_script, 'x-shellscript', 'utf-8')
part2.add_header('Content-Disposition', 'attachment', filename='setup.sh')
combined.attach(part2)

# Part 3: Include file (URLs)
include = """#include
https://example.com/scripts/common-setup.sh
https://example.com/configs/app-config.yaml
"""
part3 = MIMEText(include, 'x-include-url', 'utf-8')
part3.add_header('Content-Disposition', 'attachment', filename='includes.txt')
combined.attach(part3)

# Output
print(combined.as_string())

# Ou encodé en base64 pour OpenStack
# print(base64.b64encode(combined.as_string().encode()).decode())
```

## Templating avec Terraform

```hcl
# cloud-init.yaml.tpl

#cloud-config
hostname: ${hostname}
fqdn: ${hostname}.${domain}

users:
  - default
  - name: ${admin_user}
    groups: [sudo, docker]
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh_authorized_keys:
%{ for key in ssh_keys ~}
      - ${key}
%{ endfor ~}

packages:
%{ for pkg in packages ~}
  - ${pkg}
%{ endfor ~}

write_files:
  - path: /etc/environment
    content: |
      ENVIRONMENT=${environment}
      APP_NAME=${app_name}
      DATABASE_HOST=${db_host}
      REDIS_HOST=${redis_host}

  - path: /opt/app/.env
    content: |
%{ for key, value in env_vars ~}
      ${key}=${value}
%{ endfor ~}
    owner: ${admin_user}:${admin_user}
    permissions: '0600'

runcmd:
  - systemctl enable docker
  - systemctl start docker
%{ for cmd in additional_commands ~}
  - ${cmd}
%{ endfor ~}
```

```hcl
# main.tf

resource "openstack_compute_instance_v2" "app" {
  name      = "app-server"
  image_id  = data.openstack_images_image_v2.ubuntu.id
  flavor_id = data.openstack_compute_flavor_v2.medium.id
  key_pair  = "default-key"

  network {
    uuid = var.network_id
  }

  user_data = templatefile("${path.module}/cloud-init.yaml.tpl", {
    hostname     = "app-server-01"
    domain       = "example.com"
    admin_user   = "deploy"
    environment  = var.environment
    app_name     = var.app_name
    db_host      = var.db_host
    redis_host   = var.redis_host
    ssh_keys     = var.ssh_keys
    packages     = ["docker.io", "docker-compose", "curl", "jq"]
    env_vars     = {
      API_KEY    = var.api_key
      SECRET_KEY = var.secret_key
    }
    additional_commands = [
      "docker pull ${var.docker_image}",
      "docker run -d --name app ${var.docker_image}"
    ]
  })
}
```

## Intégration Ansible

```yaml
#cloud-config

# Installer Ansible
packages:
  - python3-pip
  - git

runcmd:
  # Installer Ansible
  - pip3 install ansible

  # Cloner le repo de configuration
  - git clone https://github.com/example/ansible-configs.git /opt/ansible

  # Exécuter le playbook local
  - cd /opt/ansible && ansible-playbook -i localhost, -c local playbooks/configure.yml

# Ou pull-mode avec ansible-pull
runcmd:
  - pip3 install ansible
  - ansible-pull -U https://github.com/example/ansible-configs.git playbooks/configure.yml
```

## Debugging Cloud-Init

```bash
# Logs principaux
/var/log/cloud-init.log          # Log principal
/var/log/cloud-init-output.log   # Output des commandes

# Status
cloud-init status                 # État actuel
cloud-init status --wait          # Attendre la fin
cloud-init status --long          # Détails

# Analyser les erreurs
cloud-init analyze show           # Temps par étape
cloud-init analyze blame          # Étapes les plus lentes

# Réexécuter (debugging)
cloud-init clean                  # Nettoyer l'état
cloud-init init                   # Réexécuter init
cloud-init modules --mode=config  # Réexécuter modules config
cloud-init modules --mode=final   # Réexécuter modules final

# Voir la configuration utilisée
cloud-init query userdata         # User-data original
cloud-init query instance-id      # ID instance
cloud-init query ds               # Data source

# Fichiers de travail
/var/lib/cloud/                   # Répertoire de travail
/var/lib/cloud/instance/          # Instance actuelle
/var/lib/cloud/scripts/           # Scripts user-data
```

## Diagramme Phases Cloud-Init

```mermaid
sequenceDiagram
    participant BOOT as Boot System
    participant GEN as Generator
    participant LOCAL as Local
    participant NETWORK as Network
    participant CONFIG as Config
    participant FINAL as Final

    BOOT->>GEN: cloud-init-generator
    Note over GEN: Détecte data source

    GEN->>LOCAL: cloud-init-local.service
    Note over LOCAL: disk_setup<br>mounts<br>bootcmd

    LOCAL->>NETWORK: cloud-init.service
    Note over NETWORK: Attend réseau<br>users/groups<br>ssh keys<br>write_files

    NETWORK->>CONFIG: cloud-config.service
    Note over CONFIG: packages<br>package_update<br>timezone<br>ntp

    CONFIG->>FINAL: cloud-final.service
    Note over FINAL: runcmd<br>scripts<br>final_message
```

## Patterns Courants

### Wait for Cloud-Init (Ansible)

```yaml
- name: Wait for cloud-init to complete
  hosts: all
  gather_facts: false
  tasks:
    - name: Wait for cloud-init
      wait_for:
        path: /var/lib/cloud/instance/boot-finished
        timeout: 600

    - name: Check cloud-init status
      command: cloud-init status
      register: result
      until: result.stdout.find('done') != -1
      retries: 30
      delay: 10
```

### Terraform Wait

```hcl
resource "null_resource" "wait_cloud_init" {
  depends_on = [openstack_compute_instance_v2.app]

  provisioner "remote-exec" {
    inline = [
      "cloud-init status --wait"
    ]

    connection {
      type        = "ssh"
      user        = "ubuntu"
      host        = openstack_compute_floatingip_v2.fip.address
      private_key = file("~/.ssh/id_rsa")
    }
  }
}
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Invalid YAML" | Syntaxe incorrecte | Valider avec `cloud-init schema` |
| Script non exécuté | Shebang manquant | Ajouter `#!/bin/bash` |
| Packages non installés | Réseau pas prêt | Vérifier bootcmd vs runcmd |
| Fichiers mal créés | Permissions invalides | Format octal: '0644' |
| User-data ignoré | Taille > 16KB | Utiliser include ou gzip |

## Ressources

- [Cloud-Init Documentation](https://cloudinit.readthedocs.io/)
- [Cloud-Config Examples](https://cloudinit.readthedocs.io/en/latest/reference/examples.html)
- [Module Reference](https://cloudinit.readthedocs.io/en/latest/reference/modules.html)

## Automatisation

### Template Cloud-Init Avancé (Multi-Part MIME)

```python
#!/usr/bin/env python3
# generate-advanced-userdata.py
"""
Génère un user-data multi-part MIME avancé pour cloud-init
Combine cloud-config, scripts shell, et includes externes
"""

from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
import sys

def create_multipart_userdata():
    """Crée un user-data multi-part complet"""

    combined = MIMEMultipart()

    # Part 1: Cloud-Config principal
    cloud_config = """#cloud-config

# Système de base
hostname: production-web-01
fqdn: production-web-01.example.com
manage_etc_hosts: true
timezone: Europe/Paris
locale: fr_FR.UTF-8

# Utilisateurs
users:
  - default
  - name: deploy
    groups: [sudo, docker, www-data]
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh_authorized_keys:
      - ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQ... deploy@ci-server
  - name: monitoring
    system: true
    shell: /usr/sbin/nologin

# SSH hardening
ssh_pwauth: false
disable_root: true
ssh_deletekeys: true
ssh_genkeytypes: ['rsa', 'ecdsa', 'ed25519']

# Packages
package_update: true
package_upgrade: true
package_reboot_if_required: true

packages:
  - docker.io
  - docker-compose
  - nginx
  - certbot
  - python3-certbot-nginx
  - postgresql-client
  - redis-tools
  - htop
  - iotop
  - nethogs
  - vim
  - curl
  - jq
  - git

# Gestion des disques
disk_setup:
  /dev/vdb:
    table_type: gpt
    layout:
      - [100, 83]
    overwrite: false

fs_setup:
  - label: docker-data
    filesystem: ext4
    device: /dev/vdb1
    partition: auto
    overwrite: false

mounts:
  - [/dev/vdb1, /var/lib/docker, ext4, "defaults,noatime", "0", "2"]

# Swap file
swap:
  filename: /swapfile
  size: 4G
  maxsize: 4G

# Fichiers de configuration
write_files:
  # Docker daemon config
  - path: /etc/docker/daemon.json
    content: |
      {
        "log-driver": "json-file",
        "log-opts": {
          "max-size": "10m",
          "max-file": "5"
        },
        "storage-driver": "overlay2",
        "metrics-addr": "0.0.0.0:9323",
        "experimental": true
      }
    owner: root:root
    permissions: '0644'

  # Nginx optimized config
  - path: /etc/nginx/nginx.conf
    content: |
      user www-data;
      worker_processes auto;
      worker_rlimit_nofile 65535;
      pid /run/nginx.pid;

      events {
        worker_connections 4096;
        use epoll;
        multi_accept on;
      }

      http {
        sendfile on;
        tcp_nopush on;
        tcp_nodelay on;
        keepalive_timeout 65;
        types_hash_max_size 2048;
        server_tokens off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;

        gzip on;
        gzip_vary on;
        gzip_proxied any;
        gzip_comp_level 6;
        gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
      }
    owner: root:root
    permissions: '0644'

  # Application environment
  - path: /opt/app/.env
    content: |
      NODE_ENV=production
      LOG_LEVEL=info
      DATABASE_HOST=db.internal
      REDIS_HOST=cache.internal
      API_PORT=3000
    owner: deploy:deploy
    permissions: '0600'

  # Systemd service
  - path: /etc/systemd/system/myapp.service
    content: |
      [Unit]
      Description=My Application
      After=network.target docker.service
      Requires=docker.service

      [Service]
      Type=simple
      User=deploy
      WorkingDirectory=/opt/app
      ExecStart=/usr/bin/docker-compose up
      ExecStop=/usr/bin/docker-compose down
      Restart=always
      RestartSec=10

      [Install]
      WantedBy=multi-user.target
    owner: root:root
    permissions: '0644'

  # Sysctl tuning
  - path: /etc/sysctl.d/99-custom.conf
    content: |
      # Network tuning
      net.core.somaxconn = 65535
      net.core.netdev_max_backlog = 65535
      net.ipv4.tcp_max_syn_backlog = 65535
      net.ipv4.ip_local_port_range = 1024 65535
      net.ipv4.tcp_tw_reuse = 1
      net.ipv4.tcp_fin_timeout = 15

      # File descriptors
      fs.file-max = 2097152

      # VM settings
      vm.swappiness = 10
      vm.dirty_ratio = 60
      vm.dirty_background_ratio = 2
    owner: root:root
    permissions: '0644'

# Bootcmd (très tôt dans le boot)
bootcmd:
  - echo "Boot started at $(date)" >> /var/log/cloud-init-custom.log
  - modprobe br_netfilter
  - modprobe overlay

# Runcmd (après network et packages)
runcmd:
  # Appliquer sysctl
  - sysctl -p /etc/sysctl.d/99-custom.conf

  # Monter le volume Docker
  - systemctl daemon-reload
  - mkdir -p /var/lib/docker
  - mount -a

  # Configurer Docker
  - systemctl enable docker
  - systemctl start docker
  - usermod -aG docker deploy

  # Configurer Nginx
  - nginx -t
  - systemctl enable nginx
  - systemctl start nginx

  # Déployer l'application
  - mkdir -p /opt/app
  - chown -R deploy:deploy /opt/app

  # Activer le service applicatif
  - systemctl daemon-reload
  - systemctl enable myapp

  # Installer monitoring agent (Prometheus Node Exporter)
  - |
    wget -q https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
    tar xzf node_exporter-1.7.0.linux-amd64.tar.gz
    mv node_exporter-1.7.0.linux-amd64/node_exporter /usr/local/bin/
    rm -rf node_exporter-1.7.0.linux-amd64*

  - |
    cat > /etc/systemd/system/node_exporter.service <<EOF
    [Unit]
    Description=Prometheus Node Exporter
    After=network.target

    [Service]
    Type=simple
    ExecStart=/usr/local/bin/node_exporter

    [Install]
    WantedBy=multi-user.target
    EOF

  - systemctl daemon-reload
  - systemctl enable node_exporter
  - systemctl start node_exporter

  # Log completion
  - echo "Cloud-init configuration completed at $(date)" >> /var/log/cloud-init-custom.log

# Message final
final_message: |
  ===================================
  Cloud-init finished successfully!
  System ready after $UPTIME seconds
  ===================================
"""

    part1 = MIMEText(cloud_config, 'cloud-config', 'utf-8')
    part1.add_header('Content-Disposition', 'attachment', filename='cloud-config.yaml')
    combined.attach(part1)

    # Part 2: Script de post-configuration
    post_config_script = """#!/bin/bash
# Post-configuration script

set -ex

echo "Running post-configuration at $(date)" >> /var/log/cloud-init-custom.log

# Attendre que Docker soit vraiment prêt
timeout 60 bash -c 'until docker ps; do sleep 2; done'

# Pull images Docker nécessaires
docker pull nginx:alpine
docker pull postgres:15-alpine
docker pull redis:alpine

# Setup fail2ban pour SSH protection
apt-get install -y fail2ban
systemctl enable fail2ban
systemctl start fail2ban

# Configuration firewall basique (si ufw)
if command -v ufw &> /dev/null; then
    ufw --force enable
    ufw default deny incoming
    ufw default allow outgoing
    ufw allow 22/tcp
    ufw allow 80/tcp
    ufw allow 443/tcp
    ufw allow 9100/tcp  # Node Exporter
fi

# Optimiser limites pour l'utilisateur deploy
cat >> /etc/security/limits.conf <<EOF
deploy soft nofile 65535
deploy hard nofile 65535
EOF

echo "Post-configuration completed at $(date)" >> /var/log/cloud-init-custom.log
"""

    part2 = MIMEText(post_config_script, 'x-shellscript', 'utf-8')
    part2.add_header('Content-Disposition', 'attachment', filename='post-config.sh')
    combined.attach(part2)

    # Part 3: Include URLs (scripts externes)
    includes = """#include
https://raw.githubusercontent.com/example/bootstrap-scripts/main/common-setup.sh
https://raw.githubusercontent.com/example/monitoring-configs/main/setup-monitoring.sh
"""

    part3 = MIMEText(includes, 'x-include-url', 'utf-8')
    part3.add_header('Content-Disposition', 'attachment', filename='includes.txt')
    combined.attach(part3)

    return combined.as_string()

if __name__ == '__main__':
    userdata = create_multipart_userdata()

    # Option 1: Afficher le user-data
    print(userdata)

    # Option 2: Sauvegarder dans un fichier
    # with open('advanced-userdata.txt', 'w') as f:
    #     f.write(userdata)

    # Option 3: Encoder en base64 pour certains outils
    # import base64
    # print(base64.b64encode(userdata.encode()).decode())
```

> **PRA** : Ce template cloud-init avancé multi-part MIME permet de configurer complètement une instance production (système, Docker, Nginx, monitoring, sécurité) au premier boot de manière déclarative et reproductible, combinant cloud-config YAML, scripts shell personnalisés et includes externes.

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai créé un cloud-config avancé avec write_files, users, et packages
- [ ] Je sais gérer les disques avec disk_setup, fs_setup, et mounts
- [ ] J'ai utilisé le format multi-part MIME pour combiner plusieurs configurations
- [ ] Je comprends les phases cloud-init (local, network, config, final)
- [ ] Je sais débugger cloud-init avec les logs et les commandes de diagnostic

---

**Prochaine étape** : [[openstack-learning/05-provisioning/05-05-packer-images-openstack|Packer pour Images OpenStack]]
