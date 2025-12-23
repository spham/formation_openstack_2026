# Initialisation Post-Déploiement

## Introduction

Après un déploiement Kolla-Ansible réussi, votre OpenStack est techniquement fonctionnel mais vide : pas de réseaux, pas d'images, pas de flavors personnalisés. L'étape d'initialisation crée les ressources de base nécessaires pour commencer à utiliser le cloud.

Kolla-Ansible fournit un script `init-runonce` qui automatise cette initialisation en créant un réseau externe, un réseau privé, un routeur, et en téléchargeant une image CirrOS de test. C'est un bon point de départ, mais vous voudrez probablement personnaliser ces ressources selon vos besoins.

Cette documentation couvre l'initialisation standard avec init-runonce, puis la personnalisation pour créer une infrastructure de base adaptée à votre contexte : images Ubuntu/Debian, flavors pratiques, et configuration réseau pour accès externe.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-05-deploiement-premiere-fois|Premier déploiement]]
- Un déploiement OpenStack fonctionnel avec tous les services actifs
- Les fichiers credentials (`/etc/kolla/admin-openrc.sh` et `clouds.yaml`)
- Une compréhension des concepts réseau Neutron (voir [[openstack-learning/01-concepts/01-05-neutron-reseau|Neutron réseau]])

## Points à Apprendre

### [[Script init-runonce]]
- Fonctionnement
- Ressources créées
- Personnalisation

### [[Configuration réseau initiale]]
- Provider network
- Tenant network
- Routeur et NAT

### [[Images et flavors]]
- Upload d'images cloud
- Création de flavors
- Bonnes pratiques

### [[Premier test]]
- Création d'instance test
- Validation connectivité
- Troubleshooting

## Script init-runonce

```bash
# Localisation du script
ls /opt/kolla-venv/share/kolla-ansible/init-runonce

# Activer l'environnement et le sourcer
source /opt/kolla-venv/bin/activate
source /etc/kolla/admin-openrc.sh

# Exécuter (après avoir configuré les variables)
/opt/kolla-venv/share/kolla-ansible/init-runonce
```

### Variables à Configurer

```bash
# Avant d'exécuter init-runonce, définir les variables réseau
export EXT_NET_CIDR='203.0.113.0/24'      # Votre plage d'IPs publiques
export EXT_NET_RANGE='start=203.0.113.100,end=203.0.113.200'
export EXT_NET_GATEWAY='203.0.113.1'

# Pour Hetzner avec IP failover
# EXT_NET_CIDR = subnet de vos IPs failover
# EXT_NET_GATEWAY = gateway Hetzner
```

### Ce que Crée init-runonce

```mermaid
graph TB
    subgraph "Ressources Créées"
        subgraph "Réseau"
            EXT[public1<br>External Network]
            PRIV[demo-net<br>Private Network]
            SUBNET[demo-subnet<br>10.0.0.0/24]
            ROUTER[demo-router]
        end

        subgraph "Compute"
            IMG[cirros<br>Test Image]
            FLAVOR1[m1.tiny]
            FLAVOR2[m1.small]
            KEY[mykey<br>SSH Keypair]
        end
    end

    EXT --> ROUTER
    ROUTER --> SUBNET
    SUBNET --> PRIV
```

## Initialisation Personnalisée

### Script d'Initialisation Complet

```bash
#!/bin/bash
# init-openstack.sh
# Initialisation personnalisée pour environnement de production

set -e

# Charger les credentials
source /etc/kolla/admin-openrc.sh

echo "=== Initialisation OpenStack ==="

#######################################
# Configuration - À ADAPTER
#######################################
# IPs externes (Hetzner failover IPs)
EXT_NET_CIDR="xxx.xxx.xxx.0/24"
EXT_NET_GATEWAY="xxx.xxx.xxx.1"
EXT_NET_RANGE_START="xxx.xxx.xxx.100"
EXT_NET_RANGE_END="xxx.xxx.xxx.110"

# Réseau privé par défaut
PRIVATE_NET_CIDR="192.168.100.0/24"
PRIVATE_NET_GATEWAY="192.168.100.1"
PRIVATE_NET_POOL_START="192.168.100.10"
PRIVATE_NET_POOL_END="192.168.100.200"

#######################################
# 1. Créer le réseau externe (provider)
#######################################
echo "[1/6] Création du réseau externe..."

openstack network create \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --external \
  --share \
  external-net

openstack subnet create \
  --network external-net \
  --subnet-range $EXT_NET_CIDR \
  --gateway $EXT_NET_GATEWAY \
  --allocation-pool start=$EXT_NET_RANGE_START,end=$EXT_NET_RANGE_END \
  --no-dhcp \
  external-subnet

#######################################
# 2. Créer le réseau privé par défaut
#######################################
echo "[2/6] Création du réseau privé..."

openstack network create private-net

openstack subnet create \
  --network private-net \
  --subnet-range $PRIVATE_NET_CIDR \
  --gateway $PRIVATE_NET_GATEWAY \
  --allocation-pool start=$PRIVATE_NET_POOL_START,end=$PRIVATE_NET_POOL_END \
  --dns-nameserver 8.8.8.8 \
  --dns-nameserver 8.8.4.4 \
  private-subnet

#######################################
# 3. Créer le routeur
#######################################
echo "[3/6] Création du routeur..."

openstack router create main-router
openstack router set --external-gateway external-net main-router
openstack router add subnet main-router private-subnet

#######################################
# 4. Créer les flavors
#######################################
echo "[4/6] Création des flavors..."

# Flavors standards
openstack flavor create --vcpus 1 --ram 512 --disk 5 m1.tiny
openstack flavor create --vcpus 1 --ram 1024 --disk 10 m1.small
openstack flavor create --vcpus 2 --ram 2048 --disk 20 m1.medium
openstack flavor create --vcpus 4 --ram 4096 --disk 40 m1.large
openstack flavor create --vcpus 8 --ram 8192 --disk 80 m1.xlarge

# Flavors pour Kubernetes
openstack flavor create --vcpus 2 --ram 4096 --disk 50 k8s.worker
openstack flavor create --vcpus 4 --ram 8192 --disk 50 k8s.master

#######################################
# 5. Télécharger les images
#######################################
echo "[5/6] Téléchargement des images..."

# CirrOS (test)
wget -q -O /tmp/cirros.img https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --file /tmp/cirros.img \
  cirros-0.6.2

# Ubuntu 22.04 LTS
wget -q -O /tmp/ubuntu-22.04.img https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --property hw_disk_bus=virtio \
  --property hw_vif_model=virtio \
  --property os_distro=ubuntu \
  --file /tmp/ubuntu-22.04.img \
  ubuntu-22.04

# Ubuntu 24.04 LTS
wget -q -O /tmp/ubuntu-24.04.img https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --property hw_disk_bus=virtio \
  --property hw_vif_model=virtio \
  --property os_distro=ubuntu \
  --file /tmp/ubuntu-24.04.img \
  ubuntu-24.04

# Nettoyage
rm -f /tmp/*.img

#######################################
# 6. Créer une keypair par défaut
#######################################
echo "[6/6] Création de la keypair..."

# Générer si n'existe pas
if [ ! -f ~/.ssh/id_rsa ]; then
  ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
fi

openstack keypair create --public-key ~/.ssh/id_rsa.pub default-key

#######################################
# Résumé
#######################################
echo ""
echo "=== Initialisation terminée ==="
echo ""
echo "Réseaux:"
openstack network list

echo ""
echo "Flavors:"
openstack flavor list

echo ""
echo "Images:"
openstack image list

echo ""
echo "Keypairs:"
openstack keypair list
```

## Security Groups par Défaut

```bash
# Modifier le security group par défaut pour autoriser SSH et ICMP
openstack security group rule create \
  --protocol icmp \
  default

openstack security group rule create \
  --protocol tcp \
  --dst-port 22 \
  default

# Créer un security group pour serveurs web
openstack security group create web-servers --description "Web servers"

openstack security group rule create \
  --protocol tcp --dst-port 22 \
  web-servers

openstack security group rule create \
  --protocol tcp --dst-port 80 \
  web-servers

openstack security group rule create \
  --protocol tcp --dst-port 443 \
  web-servers

openstack security group rule create \
  --protocol icmp \
  web-servers
```

## Premier Test - Instance CirrOS

```mermaid
sequenceDiagram
    participant Admin
    participant Nova
    participant Neutron
    participant Instance

    Admin->>Nova: openstack server create

    Nova->>Neutron: Créer port
    Neutron-->>Nova: Port 192.168.100.x

    Nova->>Nova: Scheduler -> Compute node
    Nova->>Instance: Boot instance

    Admin->>Neutron: Créer floating IP
    Admin->>Neutron: Associer à instance

    Admin->>Instance: SSH via floating IP
    Instance-->>Admin: Connexion établie
```

### Commandes de Test

```bash
# Créer une instance de test
openstack server create \
  --image cirros-0.6.2 \
  --flavor m1.tiny \
  --network private-net \
  --security-group default \
  --key-name default-key \
  test-instance

# Vérifier le statut
openstack server list
openstack server show test-instance

# Attendre que l'instance soit ACTIVE
watch -n 5 'openstack server list'

# Créer et associer une floating IP
openstack floating ip create external-net
FLOAT_IP=$(openstack floating ip list -f value -c "Floating IP Address" | head -1)
openstack server add floating ip test-instance $FLOAT_IP

# Tester la connectivité
ping -c 3 $FLOAT_IP

# Se connecter (CirrOS: user=cirros, password=gocubsgo)
ssh cirros@$FLOAT_IP

# Depuis l'instance, tester l'accès Internet
# $ ping -c 3 8.8.8.8

# Nettoyer après test
openstack server delete test-instance
openstack floating ip delete $FLOAT_IP
```

## Test avec Ubuntu

```bash
# Instance Ubuntu avec cloud-init
cat > /tmp/cloud-init.yaml << 'EOF'
#cloud-config
package_update: true
packages:
  - nginx
  - curl

runcmd:
  - systemctl enable nginx
  - systemctl start nginx
  - echo "Hello from OpenStack!" > /var/www/html/index.html
EOF

# Créer l'instance
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --security-group web-servers \
  --key-name default-key \
  --user-data /tmp/cloud-init.yaml \
  ubuntu-web

# Attendre ACTIVE et associer floating IP
openstack floating ip create external-net
FLOAT_IP=$(openstack floating ip list --status DOWN -f value -c "Floating IP Address" | head -1)
openstack server add floating ip ubuntu-web $FLOAT_IP

# Tester
curl http://$FLOAT_IP
# Hello from OpenStack!

ssh ubuntu@$FLOAT_IP
```

## Vérification de l'Architecture Réseau

```bash
# Voir la topologie
openstack network list
openstack subnet list
openstack router list
openstack port list --router main-router

# Vérifier le routage dans le namespace
ROUTER_ID=$(openstack router show main-router -f value -c id)
sudo ip netns exec qrouter-$ROUTER_ID ip route
sudo ip netns exec qrouter-$ROUTER_ID ping -c 1 8.8.8.8
```

## Erreurs Courantes à Éviter

| Erreur | Cause | Solution |
|--------|-------|----------|
| Floating IP non accessible | Gateway externe mal configuré | Vérifier physnet1, OVS bridge |
| Instance sans réseau | DHCP agent down | docker restart neutron_dhcp_agent |
| "No valid host found" | Placement/ressources | Vérifier nova compute service |
| Image boot failed | Format incorrect | Vérifier disk-format qcow2 |
| SSH timeout | Security group | Ajouter règle port 22 |

## Ressources

- [OpenStack Networking Guide](https://docs.openstack.org/neutron/latest/admin/intro-os-networking.html)
- [Cloud Images](https://docs.openstack.org/image-guide/)
- [Flavors Best Practices](https://docs.openstack.org/nova/latest/admin/flavors.html)

## Automatisation

### Script init-runonce Amélioré

```bash
#!/bin/bash
# init-openstack-enhanced.sh
set -euo pipefail

# Variables à configurer
EXT_NET_CIDR="${EXT_NET_CIDR:-203.0.113.0/24}"
EXT_NET_GATEWAY="${EXT_NET_GATEWAY:-203.0.113.1}"
EXT_NET_POOL_START="${EXT_NET_POOL_START:-203.0.113.100}"
EXT_NET_POOL_END="${EXT_NET_POOL_END:-203.0.113.110}"

PRIVATE_NET_CIDR="${PRIVATE_NET_CIDR:-192.168.100.0/24}"
PRIVATE_NET_GATEWAY="${PRIVATE_NET_GATEWAY:-192.168.100.1}"
PRIVATE_NET_POOL_START="${PRIVATE_NET_POOL_START:-192.168.100.10}"
PRIVATE_NET_POOL_END="${PRIVATE_NET_POOL_END:-192.168.100.200}"
PRIVATE_DNS="${PRIVATE_DNS:-8.8.8.8,8.8.4.4}"

# Charger les credentials
source /etc/kolla/admin-openrc.sh

echo "=== Initialisation OpenStack ==="

# 1. Réseau externe
echo "[1/6] Création du réseau externe..."
openstack network create \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --external \
  --share \
  external-net || echo "Réseau externe déjà existant"

openstack subnet create \
  --network external-net \
  --subnet-range "$EXT_NET_CIDR" \
  --gateway "$EXT_NET_GATEWAY" \
  --allocation-pool "start=$EXT_NET_POOL_START,end=$EXT_NET_POOL_END" \
  --no-dhcp \
  external-subnet || echo "Subnet externe déjà existant"

# 2. Réseau privé
echo "[2/6] Création du réseau privé..."
openstack network create private-net || echo "Réseau privé déjà existant"

openstack subnet create \
  --network private-net \
  --subnet-range "$PRIVATE_NET_CIDR" \
  --gateway "$PRIVATE_NET_GATEWAY" \
  --allocation-pool "start=$PRIVATE_NET_POOL_START,end=$PRIVATE_NET_POOL_END" \
  --dns-nameserver ${PRIVATE_DNS%%,*} \
  --dns-nameserver ${PRIVATE_DNS##*,} \
  private-subnet || echo "Subnet privé déjà existant"

# 3. Routeur
echo "[3/6] Création du routeur..."
openstack router create main-router || echo "Routeur déjà existant"
openstack router set --external-gateway external-net main-router 2>/dev/null || true
openstack router add subnet main-router private-subnet 2>/dev/null || true

# 4. Flavors
echo "[4/6] Création des flavors..."
declare -A FLAVORS=(
    ["m1.tiny"]="1 512 5"
    ["m1.small"]="1 2048 20"
    ["m1.medium"]="2 4096 40"
    ["m1.large"]="4 8192 80"
    ["m1.xlarge"]="8 16384 160"
    ["k8s.worker"]="2 4096 50"
    ["k8s.master"]="4 8192 50"
)

for flavor in "${!FLAVORS[@]}"; do
    read vcpus ram disk <<< "${FLAVORS[$flavor]}"
    openstack flavor create --vcpus "$vcpus" --ram "$ram" --disk "$disk" "$flavor" 2>/dev/null || \
        echo "Flavor $flavor déjà existant"
done

# 5. Images
echo "[5/6] Téléchargement des images..."
IMG_DIR="/tmp/openstack-images"
mkdir -p "$IMG_DIR"

# CirrOS
if ! openstack image show cirros-0.6.2 &>/dev/null; then
    wget -q -O "$IMG_DIR/cirros.img" \
        https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img
    openstack image create \
        --disk-format qcow2 \
        --container-format bare \
        --public \
        --file "$IMG_DIR/cirros.img" \
        cirros-0.6.2
fi

# Ubuntu 22.04
if ! openstack image show ubuntu-22.04 &>/dev/null; then
    wget -q -O "$IMG_DIR/ubuntu-22.04.img" \
        https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img
    openstack image create \
        --disk-format qcow2 \
        --container-format bare \
        --public \
        --property hw_disk_bus=virtio \
        --property hw_vif_model=virtio \
        --property os_distro=ubuntu \
        --file "$IMG_DIR/ubuntu-22.04.img" \
        ubuntu-22.04
fi

# Ubuntu 24.04
if ! openstack image show ubuntu-24.04 &>/dev/null; then
    wget -q -O "$IMG_DIR/ubuntu-24.04.img" \
        https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
    openstack image create \
        --disk-format qcow2 \
        --container-format bare \
        --public \
        --property hw_disk_bus=virtio \
        --property hw_vif_model=virtio \
        --property os_distro=ubuntu \
        --file "$IMG_DIR/ubuntu-24.04.img" \
        ubuntu-24.04
fi

rm -rf "$IMG_DIR"

# 6. Security Groups
echo "[6/6] Configuration des security groups..."
openstack security group rule create --protocol icmp default 2>/dev/null || true
openstack security group rule create --protocol tcp --dst-port 22 default 2>/dev/null || true

# Keypair
if [ -f ~/.ssh/id_rsa.pub ]; then
    openstack keypair create --public-key ~/.ssh/id_rsa.pub default-key 2>/dev/null || \
        echo "Keypair déjà existante"
fi

# Résumé
echo ""
echo "=== Initialisation terminée ==="
echo ""
openstack network list
echo ""
openstack flavor list --sort-column VCPUs
echo ""
openstack image list --sort-column Name
```

> **PRA** : Ce script init-runonce amélioré est idempotent et permet de reconstruire rapidement l'infrastructure de base.

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Avez créé un réseau externe (external-net) avec le bon subnet
- [ ] Avez créé un réseau privé et un routeur connecté aux deux réseaux
- [ ] Avez téléchargé et enregistré au moins une image cloud (Ubuntu ou CirrOS)
- [ ] Avez créé des flavors adaptés à vos besoins
- [ ] Avez testé la création d'une instance simple et sa connectivité

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-07-neutron-openvswitch|Configuration Neutron avec Open vSwitch]]
