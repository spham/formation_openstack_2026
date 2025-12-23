# Configuration des Floating IPs

## Introduction

Les Floating IPs permettent d'accéder aux instances OpenStack depuis l'extérieur en leur attribuant une adresse IP publique. Contrairement aux IPs fixes (attribuées automatiquement lors de la création), les Floating IPs sont des ressources séparées qui peuvent être associées et dissociées dynamiquement de n'importe quelle instance.

Sur Hetzner, les Floating IPs OpenStack correspondent aux "IP failover" que vous commandez via le Robot Panel. Ces IPs peuvent être routées vers votre serveur dédié et utilisées comme pool de Floating IPs dans Neutron. La configuration correcte de ce pool est essentielle pour que vos VMs soient accessibles depuis Internet.

Le mécanisme repose sur le NAT 1:1 : Neutron configure des règles iptables dans le namespace du routeur virtuel pour traduire l'adresse publique (Floating IP) en adresse privée (IP fixe de l'instance) et vice-versa.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-07-neutron-openvswitch|Configuration Neutron avec OVS]]
- Un réseau externe (external-net) configuré
- Un routeur avec une gateway externe configurée
- Des IPs failover commandées chez Hetzner (si applicable)

## Points à Apprendre

### [[Pool de Floating IPs]]
- Allocation pool
- Quota par projet
- Gestion des IPs

### [[Association aux instances]]
- Via port ou instance
- DNS et reverse DNS
- Scripts d'automatisation

### [[Configuration Hetzner]]
- IPs failover
- Routage MAC
- Limitations

### [[NAT et routage]]
- DNAT/SNAT
- iptables rules
- Troubleshooting

## Architecture Floating IP

```mermaid
graph TB
    subgraph "Internet"
        CLIENT[Client externe]
    end

    subgraph "Hetzner"
        GW[Gateway<br>xxx.xxx.xxx.1]
        FLOAT[Floating IP<br>yyy.yyy.yyy.100]
    end

    subgraph "OpenStack"
        subgraph "Neutron Router (qrouter namespace)"
            EXT_IF[qg-xxx<br>Floating IPs]
            INT_IF[qr-yyy<br>Private subnet]
            NAT[iptables NAT<br>DNAT/SNAT]
        end

        subgraph "Private Network"
            VM[Instance<br>192.168.100.10]
        end
    end

    CLIENT --> GW
    GW --> FLOAT
    FLOAT --> EXT_IF
    EXT_IF --> NAT
    NAT --> INT_IF
    INT_IF --> VM

    style NAT fill:#ff9,stroke:#333
```

## Création du Pool de Floating IPs

### Sur Hetzner : Commander des IPs Failover

1. Connectez-vous au [Robot Panel](https://robot.your-server.de)
2. Sélectionnez votre serveur
3. IPs > Order additional IPs > Failover IP
4. Notez les IPs attribuées

### Dans OpenStack : Configurer le Subnet Externe

```bash
# Le subnet externe doit inclure vos IPs failover Hetzner
# dans son allocation pool

source /etc/kolla/admin-openrc.sh

# Si le réseau externe n'existe pas encore
openstack network create \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --external \
  external-net

# Créer le subnet avec le pool de floating IPs
# Adapter les IPs selon celles commandées chez Hetzner
openstack subnet create \
  --network external-net \
  --subnet-range 203.0.113.0/24 \
  --gateway 203.0.113.1 \
  --allocation-pool start=203.0.113.100,end=203.0.113.110 \
  --no-dhcp \
  external-subnet

# Vérifier
openstack subnet show external-subnet
```

### Configuration Alternative pour IPs Failover Individuelles

```bash
# Si vos IPs failover ne sont pas dans un bloc contigu
# Par exemple: 185.x.y.10, 185.x.y.20, 185.x.y.30

# Option 1: Subnet /24 avec les IPs spécifiques
openstack subnet create \
  --network external-net \
  --subnet-range 185.x.y.0/24 \
  --gateway 185.x.y.1 \
  --allocation-pool start=185.x.y.10,end=185.x.y.10 \
  --allocation-pool start=185.x.y.20,end=185.x.y.20 \
  --allocation-pool start=185.x.y.30,end=185.x.y.30 \
  --no-dhcp \
  external-subnet

# Option 2: Plusieurs pools dans le même subnet
# (même commande mais plus de --allocation-pool)
```

## Gestion des Floating IPs

### Opérations de Base

```bash
# Créer une floating IP depuis le pool
openstack floating ip create external-net

# Lister les floating IPs
openstack floating ip list

# Voir les détails
openstack floating ip show <float-ip-id>

# Associer à une instance
openstack server add floating ip my-instance 203.0.113.100

# Dissocier
openstack server remove floating ip my-instance 203.0.113.100

# Supprimer (libérer dans le pool)
openstack floating ip delete 203.0.113.100
```

### Association via Port

```bash
# Méthode alternative: associer via le port
# Utile pour les instances avec plusieurs interfaces

# Trouver le port de l'instance
openstack port list --server my-instance

# Associer la floating IP au port
openstack floating ip set --port <port-id> <float-ip>
```

## Flux NAT Détaillé

```mermaid
sequenceDiagram
    participant Client as Client (Internet)
    participant FIP as Floating IP<br>203.0.113.100
    participant Router as Neutron Router
    participant VM as Instance<br>192.168.100.10

    Note over Client,VM: Trafic ENTRANT

    Client->>FIP: Paquet vers 203.0.113.100:22
    FIP->>Router: Reçu sur qg-xxx

    Router->>Router: DNAT: 203.0.113.100 → 192.168.100.10

    Router->>VM: Paquet vers 192.168.100.10:22
    VM-->>Router: Réponse depuis 192.168.100.10

    Note over Client,VM: Trafic SORTANT

    Router->>Router: SNAT: 192.168.100.10 → 203.0.113.100
    Router-->>FIP: Paquet depuis 203.0.113.100
    FIP-->>Client: Réponse au client
```

### Règles iptables dans le Routeur

```bash
# Voir les règles NAT dans le namespace du routeur
ROUTER_ID=$(openstack router show main-router -f value -c id)
sudo ip netns exec qrouter-$ROUTER_ID iptables -t nat -L -n -v

# Règles typiques:
# Chain neutron-l3-agent-PREROUTING
#   DNAT  tcp  --  *  *  0.0.0.0/0  203.0.113.100  tcp dpt:22 to:192.168.100.10:22
#
# Chain neutron-l3-agent-float-snat
#   SNAT  all  --  *  *  192.168.100.10  0.0.0.0/0  to:203.0.113.100
```

## Configuration Spécifique Hetzner

### Routage des IPs Failover

```bash
# Les IPs failover Hetzner nécessitent un routage spécial
# Elles sont routées vers la MAC address de votre serveur

# Vérifier que l'IP est bien routée vers votre serveur
# Dans Robot Panel > Server > IPs > Failover

# La MAC virtuelle doit correspondre ou être configurée
# Hetzner peut nécessiter que vous demandiez une MAC virtuelle
```

### Script de Test Connectivité

```bash
#!/bin/bash
# test-floating-ip.sh

FLOAT_IP=$1

if [ -z "$FLOAT_IP" ]; then
    echo "Usage: $0 <floating-ip>"
    exit 1
fi

echo "=== Test Floating IP: $FLOAT_IP ==="

# 1. Ping depuis l'extérieur (si possible)
echo -e "\n[1] Ping depuis hôte"
ping -c 3 $FLOAT_IP

# 2. Vérifier l'association
echo -e "\n[2] Association"
openstack floating ip show $FLOAT_IP -c floating_ip_address -c fixed_ip_address -c port_id

# 3. Vérifier le port associé
PORT_ID=$(openstack floating ip show $FLOAT_IP -f value -c port_id)
if [ "$PORT_ID" != "None" ]; then
    echo -e "\n[3] Port associé"
    openstack port show $PORT_ID -c fixed_ips -c device_owner
fi

# 4. Vérifier le routeur
ROUTER_ID=$(openstack router list -f value -c ID | head -1)
echo -e "\n[4] Namespace routeur"
sudo ip netns exec qrouter-$ROUTER_ID ip addr | grep -A2 qg-

# 5. Test depuis le routeur
echo -e "\n[5] ARP depuis routeur"
sudo ip netns exec qrouter-$ROUTER_ID ip neigh

echo -e "\n=== Fin du test ==="
```

## Quotas Floating IPs

```bash
# Voir les quotas actuels
openstack quota show -c floating-ips

# Modifier le quota pour un projet
openstack quota set --floating-ips 20 <project>

# Voir l'utilisation
openstack floating ip list --project <project> -f value | wc -l
```

## Automatisation

### Associer Automatiquement lors de la Création

```bash
# Script pour créer une instance avec floating IP automatique
create_instance_with_fip() {
    local name=$1
    local image=$2
    local flavor=$3
    local network=$4
    local key=$5

    # Créer l'instance
    openstack server create \
        --image $image \
        --flavor $flavor \
        --network $network \
        --key-name $key \
        --wait \
        $name

    # Attendre qu'elle soit ACTIVE
    sleep 5

    # Créer et associer une floating IP
    FIP=$(openstack floating ip create external-net -f value -c floating_ip_address)
    openstack server add floating ip $name $FIP

    echo "Instance: $name"
    echo "Floating IP: $FIP"
    echo "SSH: ssh -i ~/.ssh/$key ubuntu@$FIP"
}

# Usage
create_instance_with_fip "web-server" "ubuntu-22.04" "m1.small" "private-net" "default-key"
```

## Erreurs Courantes à Éviter

| Erreur | Cause | Solution |
|--------|-------|----------|
| "External network not found" | Pas de réseau externe | Créer external-net avec --external |
| "No more IP addresses available" | Pool épuisé | Commander plus d'IPs ou libérer |
| Floating IP non pingable | Security group, routage | Vérifier SG, namespace routeur |
| "Router has no gateway set" | Routeur sans external-gateway | openstack router set --external-gateway |
| Association échoue | Port déjà utilisé | Vérifier port_id existant |

## Troubleshooting

```bash
# 1. Vérifier le réseau externe
openstack network show external-net

# 2. Vérifier le subnet et son pool
openstack subnet show external-subnet

# 3. Vérifier le routeur
openstack router show main-router

# 4. Vérifier l'agent L3
openstack network agent list --agent-type l3

# 5. Logs de l'agent L3
docker logs neutron_l3_agent

# 6. Dans le namespace routeur
ROUTER_NS=$(ip netns list | grep qrouter | head -1 | awk '{print $1}')
sudo ip netns exec $ROUTER_NS ip route
sudo ip netns exec $ROUTER_NS ping <floating-ip>
```

## Ressources

- [Neutron Floating IPs](https://docs.openstack.org/neutron/latest/admin/intro-os-networking.html#floating-ips)
- [Hetzner Failover IPs](https://docs.hetzner.com/robot/dedicated-server/ip/failover/)
- [OpenStack Networking Debug](https://docs.openstack.org/neutron/latest/admin/intro-network-troubleshoot.html)

## Automatisation

### Script de Création Pool Floating IPs

```bash
#!/bin/bash
# setup-floating-ip-pool.sh
set -euo pipefail

# Variables - À ADAPTER selon vos IPs Hetzner
EXT_NET_CIDR="${EXT_NET_CIDR:-203.0.113.0/24}"
EXT_NET_GATEWAY="${EXT_NET_GATEWAY:-203.0.113.1}"
FLOAT_IP_START="${FLOAT_IP_START:-203.0.113.100}"
FLOAT_IP_END="${FLOAT_IP_END:-203.0.113.110}"

source /etc/kolla/admin-openrc.sh

echo "=== Configuration du Pool de Floating IPs ==="
echo "CIDR: $EXT_NET_CIDR"
echo "Gateway: $EXT_NET_GATEWAY"
echo "Pool: $FLOAT_IP_START - $FLOAT_IP_END"
echo ""

# Vérifier si le réseau externe existe
if openstack network show external-net &>/dev/null; then
    echo "✅ Réseau externe existe déjà"

    # Mettre à jour le pool si nécessaire
    SUBNET_ID=$(openstack subnet show external-subnet -f value -c id 2>/dev/null || echo "")

    if [ -n "$SUBNET_ID" ]; then
        echo "⚠️  Subnet externe existe, mise à jour du pool..."
        openstack subnet set external-subnet \
            --allocation-pool "start=$FLOAT_IP_START,end=$FLOAT_IP_END"
    else
        echo "❌ Subnet externe manquant, création..."
        openstack subnet create \
            --network external-net \
            --subnet-range "$EXT_NET_CIDR" \
            --gateway "$EXT_NET_GATEWAY" \
            --allocation-pool "start=$FLOAT_IP_START,end=$FLOAT_IP_END" \
            --no-dhcp \
            external-subnet
    fi
else
    echo "[1/2] Création du réseau externe..."
    openstack network create \
        --provider-network-type flat \
        --provider-physical-network physnet1 \
        --external \
        --share \
        external-net

    echo "[2/2] Création du subnet avec pool..."
    openstack subnet create \
        --network external-net \
        --subnet-range "$EXT_NET_CIDR" \
        --gateway "$EXT_NET_GATEWAY" \
        --allocation-pool "start=$FLOAT_IP_START,end=$FLOAT_IP_END" \
        --no-dhcp \
        external-subnet
fi

# Vérifier le pool
echo ""
echo "=== Pool configuré ==="
openstack subnet show external-subnet -c allocation_pools -c gateway_ip -c cidr

# Vérifier le routeur
ROUTER_ID=$(openstack router list -f value -c ID | head -1)
if [ -n "$ROUTER_ID" ]; then
    echo ""
    echo "=== Configuration du routeur ==="
    ROUTER_NAME=$(openstack router show "$ROUTER_ID" -f value -c name)

    # S'assurer que le routeur a une gateway externe
    openstack router set --external-gateway external-net "$ROUTER_NAME" 2>/dev/null || \
        echo "⚠️  Gateway externe déjà configurée"

    openstack router show "$ROUTER_NAME" -c external_gateway_info
fi

# Stats
TOTAL_IPS=$(( $(echo "$FLOAT_IP_END" | awk -F. '{print $4}') - $(echo "$FLOAT_IP_START" | awk -F. '{print $4}') + 1 ))
USED_IPS=$(openstack floating ip list -f value | wc -l)
AVAILABLE=$((TOTAL_IPS - USED_IPS))

echo ""
echo "=== Statistiques Floating IPs ==="
echo "Total IPs dans le pool: $TOTAL_IPS"
echo "IPs utilisées: $USED_IPS"
echo "IPs disponibles: $AVAILABLE"
```

> **PRA** : Ce script configure ou met à jour automatiquement le pool de floating IPs.

### Test de Floating IP

```bash
#!/bin/bash
# test-floating-ip.sh
set -euo pipefail

INSTANCE_NAME="${1:-test-float}"
IMAGE="${2:-cirros-0.6.2}"
FLAVOR="${3:-m1.tiny}"

source /etc/kolla/admin-openrc.sh

echo "=== Test Floating IP ==="

# Cleanup fonction
cleanup() {
    echo "[Cleanup]"
    openstack server delete "$INSTANCE_NAME" --wait 2>/dev/null || true
    if [ -n "${FLOAT_IP:-}" ]; then
        openstack floating ip delete "$FLOAT_IP" 2>/dev/null || true
    fi
}
trap cleanup EXIT

# 1. Créer instance
echo "[1/4] Création de l'instance $INSTANCE_NAME..."
openstack server create \
    --image "$IMAGE" \
    --flavor "$FLAVOR" \
    --network private-net \
    --security-group default \
    --wait \
    "$INSTANCE_NAME"

STATUS=$(openstack server show "$INSTANCE_NAME" -f value -c status)
if [ "$STATUS" != "ACTIVE" ]; then
    echo "❌ Instance en état $STATUS"
    exit 1
fi

FIXED_IP=$(openstack server show "$INSTANCE_NAME" -f value -c addresses | cut -d= -f2)
echo "Instance ACTIVE avec IP fixe: $FIXED_IP"

# 2. Créer floating IP
echo "[2/4] Création de la floating IP..."
FLOAT_IP=$(openstack floating ip create external-net -f value -c floating_ip_address)
echo "Floating IP créée: $FLOAT_IP"

# 3. Associer
echo "[3/4] Association à l'instance..."
openstack server add floating ip "$INSTANCE_NAME" "$FLOAT_IP"
sleep 5

# 4. Tests
echo "[4/4] Tests de connectivité..."

# Ping
echo -n "Test ping: "
if ping -c 3 -W 5 "$FLOAT_IP" &>/dev/null; then
    echo "✅ Réussi"
else
    echo "❌ Échoué"
fi

# Vérifier NAT dans routeur
ROUTER_NS=$(ip netns list | grep qrouter | head -1 | awk '{print $1}')
if [ -n "$ROUTER_NS" ]; then
    echo ""
    echo "Règles NAT pour $FLOAT_IP:"
    ip netns exec "$ROUTER_NS" iptables -t nat -L -n | grep "$FLOAT_IP" || echo "Aucune règle trouvée"
fi

echo ""
echo "=== Test terminé ==="
echo "Instance: $INSTANCE_NAME"
echo "IP Fixe: $FIXED_IP"
echo "Floating IP: $FLOAT_IP"
echo ""
echo "Pour nettoyer manuellement:"
echo "  openstack server delete $INSTANCE_NAME"
echo "  openstack floating ip delete $FLOAT_IP"
```

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Comprenez le mécanisme NAT 1:1 entre floating IP et fixed IP
- [ ] Avez configuré un pool de floating IPs dans le subnet externe
- [ ] Savez créer et associer une floating IP à une instance
- [ ] Comprenez les règles iptables NAT dans le namespace du routeur
- [ ] Pouvez diagnostiquer les problèmes de floating IP avec `ip netns exec`

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-09-verification-services|Vérification des services OpenStack]]
