# Création de la Première Instance

## Introduction

La création de votre première instance est le moment où tout se concrétise. C'est le test ultime qui valide que tous les composants OpenStack fonctionnent ensemble : Keystone pour l'authentification, Glance pour l'image, Nova pour le compute, Neutron pour le réseau, et potentiellement Cinder pour le stockage.

Nous allons procéder étape par étape, d'abord via Horizon (interface web) pour visualiser le processus, puis via CLI pour l'automatisation. Chaque méthode a ses avantages : Horizon est plus intuitif et offre une meilleure visibilité sur les erreurs, tandis que le CLI est scriptable et plus rapide pour les opérations répétitives.

Cette documentation couvre les deux approches et fournit des commandes de diagnostic pour résoudre les problèmes courants rencontrés lors de la création de la première instance.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-09-verification-services|Vérification des services]]
- Tous les services OpenStack fonctionnels et vérifiés
- Au moins une image, un flavor, et un réseau créés (voir [[openstack-learning/02-deploiement/02-06-post-deploy-init|Initialisation post-déploiement]])
- Une keypair SSH configurée ou prête à être créée

## Points à Apprendre

### [[Création via Horizon]]
- Wizard de création
- Options et paramètres
- Console VNC

### [[Création via CLI]]
- Commande openstack server create
- Paramètres et options
- User-data et cloud-init

### [[Validation et accès]]
- Vérification du statut
- Logs console
- Connexion SSH

### [[Troubleshooting]]
- Erreurs courantes
- Debugging
- Récupération

## Prérequis

```bash
# Vérifier que les ressources de base existent
source /etc/kolla/admin-openrc.sh

# Images disponibles
openstack image list
# Attendu: au moins une image (cirros ou ubuntu)

# Flavors disponibles
openstack flavor list
# Attendu: au moins un flavor (m1.tiny ou m1.small)

# Réseaux disponibles
openstack network list
# Attendu: au moins un réseau (private-net)

# Keypair (optionnel mais recommandé)
openstack keypair list
# Si vide, créer une keypair

# Security groups
openstack security group list
# Attendu: default (avec SSH et ICMP autorisés)
```

## Création via Horizon

### Étapes dans l'Interface Web

```mermaid
graph TB
    subgraph "Étape 1: Details"
        D1[Nom de l'instance]
        D2[Description]
        D3[Zone de disponibilité]
        D4[Nombre d'instances]
    end

    subgraph "Étape 2: Source"
        S1[Type de source<br>Image]
        S2[Sélection image<br>ubuntu-22.04]
        S3[Taille du volume<br>si boot from volume]
    end

    subgraph "Étape 3: Flavor"
        F1[Sélection flavor<br>m1.small]
    end

    subgraph "Étape 4: Networks"
        N1[Sélection réseau<br>private-net]
    end

    subgraph "Étape 5: Security Groups"
        SG1[default<br>SSH + ICMP]
    end

    subgraph "Étape 6: Key Pair"
        K1[Sélection clé<br>default-key]
    end

    D1 --> S1 --> F1 --> N1 --> SG1 --> K1 --> LAUNCH[Launch Instance]
```

### Accès à Horizon

```bash
# Récupérer l'URL et credentials
VIP=$(grep kolla_internal_vip_address /etc/kolla/globals.yml | awk '{print $2}' | tr -d '"')
ADMIN_PASS=$(grep keystone_admin_password /etc/kolla/passwords.yml | awk '{print $2}')

echo "URL: http://${VIP}/"
echo "Domain: Default"
echo "User: admin"
echo "Password: ${ADMIN_PASS}"
```

### Navigation

1. Se connecter à Horizon
2. **Project > Compute > Instances**
3. Cliquer **Launch Instance**
4. Remplir chaque onglet
5. Cliquer **Launch**

## Création via CLI

### Instance de Test Simple (CirrOS)

```bash
source /etc/kolla/admin-openrc.sh

# Créer l'instance
openstack server create \
  --image cirros-0.6.2 \
  --flavor m1.tiny \
  --network private-net \
  --security-group default \
  test-cirros

# Attendre que l'instance soit ACTIVE
openstack server list

# Voir le statut détaillé
openstack server show test-cirros
```

### Instance Production (Ubuntu avec cloud-init)

```bash
# Préparer le user-data cloud-init
cat > /tmp/cloud-init.yaml << 'EOF'
#cloud-config
hostname: my-ubuntu-server
manage_etc_hosts: true

# Mise à jour des paquets
package_update: true
package_upgrade: true

# Installation de paquets
packages:
  - vim
  - htop
  - curl
  - wget
  - git

# Création d'un utilisateur (en plus de ubuntu)
users:
  - name: devops
    groups: sudo, docker
    shell: /bin/bash
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh_authorized_keys:
      - ssh-rsa AAAA... your-public-key

# Commandes à exécuter
runcmd:
  - echo "Instance provisioned at $(date)" > /var/log/cloud-init-complete.log
  - systemctl enable --now docker || true

# Message final
final_message: "Instance ready after $UPTIME seconds"
EOF

# Créer l'instance
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --security-group default \
  --key-name default-key \
  --user-data /tmp/cloud-init.yaml \
  --wait \
  my-ubuntu-server

# Vérifier le statut
openstack server show my-ubuntu-server
```

### Instance avec Volume Boot

```bash
# Créer une instance qui boot depuis un volume persistant
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --boot-from-volume 40 \
  --network private-net \
  --security-group default \
  --key-name default-key \
  --wait \
  ubuntu-persistent

# Vérifier le volume créé
openstack volume list
```

## Flux de Création

```mermaid
sequenceDiagram
    participant CLI
    participant Nova_API as Nova API
    participant Scheduler
    participant Placement
    participant Compute
    participant Neutron
    participant Glance
    participant Libvirt

    CLI->>Nova_API: POST /servers
    Nova_API->>Nova_API: Validate request

    Nova_API->>Scheduler: schedule_instance
    Scheduler->>Placement: GET /allocation_candidates

    Placement-->>Scheduler: Available hosts

    Scheduler->>Compute: build_instance

    Compute->>Glance: GET image
    Glance-->>Compute: Image data

    Compute->>Neutron: Create port
    Neutron-->>Compute: Port info

    Compute->>Libvirt: Define & start VM
    Libvirt-->>Compute: VM running

    Compute-->>Nova_API: Instance ACTIVE
    Nova_API-->>CLI: 201 Created
```

## Accès à l'Instance

### Via Floating IP

```bash
# Créer une floating IP
openstack floating ip create external-net
FLOAT_IP=$(openstack floating ip list --status DOWN -f value -c "Floating IP Address" | head -1)

# Associer à l'instance
openstack server add floating ip my-ubuntu-server $FLOAT_IP

# Attendre la propagation
sleep 10

# Tester la connectivité
ping -c 3 $FLOAT_IP

# Se connecter
ssh -i ~/.ssh/id_rsa ubuntu@$FLOAT_IP

# Ou pour CirrOS (mot de passe: gocubsgo)
ssh cirros@$FLOAT_IP
```

### Via Console VNC

```bash
# Obtenir l'URL de la console
openstack console url show my-ubuntu-server

# Ouvrir l'URL dans un navigateur
# Ou via Horizon: Instances > Instance > Console
```

### Via Console Log

```bash
# Voir les logs de boot (utile pour debug)
openstack console log show my-ubuntu-server

# Logs avec plus de lignes
openstack console log show --lines 100 my-ubuntu-server
```

## États de l'Instance

```mermaid
stateDiagram-v2
    [*] --> BUILD: create
    BUILD --> ACTIVE: success
    BUILD --> ERROR: failure

    ACTIVE --> SHUTOFF: stop
    ACTIVE --> PAUSED: pause
    ACTIVE --> SUSPENDED: suspend

    SHUTOFF --> ACTIVE: start
    PAUSED --> ACTIVE: unpause
    SUSPENDED --> ACTIVE: resume

    ACTIVE --> DELETED: delete
    ERROR --> DELETED: delete

    ERROR --> ACTIVE: rebuild
```

### Commandes d'État

```bash
# Arrêter
openstack server stop my-ubuntu-server

# Démarrer
openstack server start my-ubuntu-server

# Redémarrer (soft)
openstack server reboot my-ubuntu-server

# Redémarrer (hard)
openstack server reboot --hard my-ubuntu-server

# Supprimer
openstack server delete my-ubuntu-server
```

## Troubleshooting

### Instance en ERROR

```bash
# Voir la raison de l'erreur
openstack server show my-instance -c fault

# Logs Nova Compute
docker logs nova_compute 2>&1 | grep -i error

# Logs Nova Scheduler
docker logs nova_scheduler 2>&1 | tail -50
```

### "No Valid Host Found"

```bash
# Vérifier les resource providers
openstack resource provider list

# Vérifier les ressources disponibles
PROVIDER=$(openstack resource provider list -f value -c uuid)
openstack resource provider inventory list $PROVIDER

# Vérifier les services compute
openstack compute service list

# Heal allocations si nécessaire
nova-manage placement heal_allocations
```

### Instance BUILD puis ERROR

```bash
# Console log peut révéler des problèmes kernel/boot
openstack console log show my-instance

# Vérifier l'image
openstack image show <image-id>

# Essayer avec une image de test (CirrOS)
openstack server create --image cirros-0.6.2 --flavor m1.tiny --network private-net test
```

### Pas de Réseau

```bash
# Vérifier le port de l'instance
openstack port list --server my-instance

# Vérifier l'agent DHCP
openstack network agent list --agent-type dhcp

# Logs DHCP agent
docker logs neutron_dhcp_agent

# Namespace DHCP
ip netns list | grep qdhcp
```

## Script de Création Rapide

```bash
#!/bin/bash
# quick-instance.sh

source /etc/kolla/admin-openrc.sh

NAME=${1:-"quick-vm"}
IMAGE=${2:-"ubuntu-22.04"}
FLAVOR=${3:-"m1.small"}
NETWORK=${4:-"private-net"}

echo "Création de l'instance: $NAME"

# Créer
openstack server create \
  --image $IMAGE \
  --flavor $FLAVOR \
  --network $NETWORK \
  --security-group default \
  --key-name default-key \
  --wait \
  $NAME

# Vérifier
STATUS=$(openstack server show $NAME -f value -c status)
if [ "$STATUS" != "ACTIVE" ]; then
    echo "ERREUR: Instance en état $STATUS"
    openstack server show $NAME -c fault
    exit 1
fi

# Floating IP
FLOAT=$(openstack floating ip create external-net -f value -c floating_ip_address)
openstack server add floating ip $NAME $FLOAT

echo ""
echo "Instance créée avec succès!"
echo "Nom: $NAME"
echo "Status: $STATUS"
echo "Floating IP: $FLOAT"
echo ""
echo "Connexion: ssh ubuntu@$FLOAT"
```

## Ressources

- [Nova User Guide](https://docs.openstack.org/nova/latest/user/index.html)
- [Cloud-init Documentation](https://cloudinit.readthedocs.io/)
- [OpenStack Server Create API](https://docs.openstack.org/api-ref/compute/#create-server)

## Automatisation

### Script Création VM de Test Complète

```bash
#!/bin/bash
# create-test-vm.sh
set -euo pipefail

# Variables
INSTANCE_NAME="${1:-test-vm-$(date +%s)}"
IMAGE="${2:-ubuntu-22.04}"
FLAVOR="${3:-m1.small}"
NETWORK="${4:-private-net}"
KEY_NAME="${5:-default-key}"

source /etc/kolla/admin-openrc.sh

echo "=== Création d'une VM de Test Complète ==="
echo "Nom: $INSTANCE_NAME"
echo "Image: $IMAGE"
echo "Flavor: $FLAVOR"
echo ""

# Vérifications préalables
echo "[Vérifications]"
if ! openstack image show "$IMAGE" &>/dev/null; then
    echo "❌ Image $IMAGE non trouvée"
    exit 1
fi

if ! openstack flavor show "$FLAVOR" &>/dev/null; then
    echo "❌ Flavor $FLAVOR non trouvé"
    exit 1
fi

if ! openstack network show "$NETWORK" &>/dev/null; then
    echo "❌ Réseau $NETWORK non trouvé"
    exit 1
fi

if ! openstack keypair show "$KEY_NAME" &>/dev/null; then
    echo "⚠️  Keypair $KEY_NAME non trouvée, création..."
    if [ -f ~/.ssh/id_rsa.pub ]; then
        openstack keypair create --public-key ~/.ssh/id_rsa.pub "$KEY_NAME"
    else
        echo "❌ Aucune clé SSH trouvée, créez-en une avec: ssh-keygen"
        exit 1
    fi
fi

# Cloud-init user-data
USER_DATA="/tmp/cloud-init-${INSTANCE_NAME}.yaml"
cat > "$USER_DATA" << 'EOF'
#cloud-config
hostname: ${INSTANCE_NAME}
manage_etc_hosts: true

package_update: true
packages:
  - curl
  - vim
  - htop
  - net-tools

runcmd:
  - echo "VM provisioned at $(date)" > /var/log/provision-complete.log
  - curl -s http://169.254.169.254/latest/meta-data/instance-id > /tmp/instance-id

final_message: "VM ready after $UPTIME seconds"
EOF

# Créer l'instance
echo ""
echo "[1/4] Création de l'instance..."
openstack server create \
    --image "$IMAGE" \
    --flavor "$FLAVOR" \
    --network "$NETWORK" \
    --security-group default \
    --key-name "$KEY_NAME" \
    --user-data "$USER_DATA" \
    --wait \
    "$INSTANCE_NAME"

# Vérifier le statut
STATUS=$(openstack server show "$INSTANCE_NAME" -f value -c status)
if [ "$STATUS" != "ACTIVE" ]; then
    echo "❌ Instance en état $STATUS"
    openstack server show "$INSTANCE_NAME" -c fault
    exit 1
fi

FIXED_IP=$(openstack server show "$INSTANCE_NAME" -f value -c addresses | cut -d= -f2)
echo "✅ Instance ACTIVE avec IP: $FIXED_IP"

# Créer et associer floating IP
echo ""
echo "[2/4] Création de la floating IP..."
FLOAT_IP=$(openstack floating ip create external-net -f value -c floating_ip_address)
openstack server add floating ip "$INSTANCE_NAME" "$FLOAT_IP"
echo "✅ Floating IP associée: $FLOAT_IP"

# Attendre que l'instance soit prête
echo ""
echo "[3/4] Attente de la disponibilité SSH..."
MAX_WAIT=60
WAITED=0
while [ $WAITED -lt $MAX_WAIT ]; do
    if ping -c 1 -W 2 "$FLOAT_IP" &>/dev/null; then
        echo "✅ Instance pingable"
        break
    fi
    sleep 2
    ((WAITED+=2))
    echo -n "."
done

if [ $WAITED -ge $MAX_WAIT ]; then
    echo ""
    echo "⚠️  Timeout waiting for ping"
fi

# Test SSH
echo ""
echo "[4/4] Test SSH..."
sleep 10  # Attendre SSH daemon

SSH_USER="ubuntu"
if [[ "$IMAGE" == *"cirros"* ]]; then
    SSH_USER="cirros"
fi

if ssh -o StrictHostKeyChecking=no -o ConnectTimeout=5 "${SSH_USER}@${FLOAT_IP}" "echo 'SSH OK'" &>/dev/null; then
    echo "✅ SSH accessible"
else
    echo "⚠️  SSH non accessible (peut être normal, vérifier security groups)"
fi

# Résumé
echo ""
echo "╔════════════════════════════════════════╗"
echo "║         VM Créée avec Succès            ║"
echo "╚════════════════════════════════════════╝"
echo ""
echo "Instance: $INSTANCE_NAME"
echo "Status: $STATUS"
echo "IP Fixe: $FIXED_IP"
echo "Floating IP: $FLOAT_IP"
echo ""
echo "Connexion SSH:"
echo "  ssh ${SSH_USER}@${FLOAT_IP}"
echo ""
echo "Console VNC:"
echo "  openstack console url show $INSTANCE_NAME"
echo ""
echo "Logs:"
echo "  openstack console log show $INSTANCE_NAME"
echo ""
echo "Suppression:"
echo "  openstack server delete $INSTANCE_NAME"
echo "  openstack floating ip delete $FLOAT_IP"

# Cleanup user-data
rm -f "$USER_DATA"
```

> **PRA** : Ce script crée une VM de test complète avec vérifications, cloud-init, floating IP et tests de connectivité.

### Test Rapide de Création

```bash
#!/bin/bash
# quick-vm-test.sh
# Test rapide de création/suppression d'instance

set -euo pipefail

source /etc/kolla/admin-openrc.sh

echo "=== Test Rapide Création/Suppression VM ==="

TEST_NAME="quick-test-$(date +%s)"

# Créer
echo "[1/3] Création..."
openstack server create \
    --image cirros-0.6.2 \
    --flavor m1.tiny \
    --network private-net \
    --wait \
    "$TEST_NAME" &>/dev/null

STATUS=$(openstack server show "$TEST_NAME" -f value -c status)

if [ "$STATUS" == "ACTIVE" ]; then
    echo "✅ Création réussie (état: $STATUS)"
else
    echo "❌ Création échouée (état: $STATUS)"
    openstack server delete "$TEST_NAME" --wait
    exit 1
fi

# Attendre quelques secondes
echo "[2/3] Attente..."
sleep 5

# Supprimer
echo "[3/3] Suppression..."
openstack server delete "$TEST_NAME" --wait

echo "✅ Test réussi - Création/Suppression OK"
```

## Checkpoint

Avant de passer à la Phase 3 (Utilisation), assurez-vous que vous :

- [ ] Avez créé avec succès une instance via CLI et/ou Horizon
- [ ] L'instance est en état ACTIVE et accessible via console VNC
- [ ] Savez créer et associer une floating IP à une instance
- [ ] Pouvez vous connecter en SSH à une instance via sa floating IP
- [ ] Comprenez les différents états d'une instance (BUILD, ACTIVE, ERROR, etc.)

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-01-openstackclient-installation|Installation du client OpenStack]] (Phase 3 - Utilisation)
