# Configuration Neutron avec Open vSwitch

## Introduction

Open vSwitch (OVS) est le backend réseau recommandé pour Neutron dans les déploiements Kolla-Ansible. C'est un switch virtuel multicouche qui offre des fonctionnalités avancées comme les VLANs, VXLAN, le QoS, et l'intégration avec des contrôleurs SDN. OVS est mature, performant, et bien documenté.

La configuration réseau est souvent la partie la plus délicate d'un déploiement OpenStack, surtout sur serveur dédié où le réseau physique est moins flexible qu'en datacenter. Sur Hetzner, vous devez comprendre comment configurer OVS pour que vos VMs puissent accéder à Internet via les IPs failover, tout en maintenant l'accès SSH à votre serveur hôte.

Cette documentation explique l'architecture réseau OVS dans Kolla, les bridges à configurer, et comment mapper votre réseau Hetzner sur les concepts OpenStack (provider networks, external networks).

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-05-deploiement-premiere-fois|Premier déploiement]]
- Un déploiement OpenStack avec Neutron openvswitch-agent actif
- Une compréhension des concepts réseau de base (bridges, VLANs, tunnels)
- Des connaissances sur le réseau Hetzner et vos IPs failover

## Points à Apprendre

### [[Architecture OVS]]
- Bridges br-int, br-ex, br-tun
- Flow tables
- Ports et interfaces

### [[Provider Networks]]
- Flat vs VLAN
- Mapping physnet
- Configuration Hetzner

### [[Tenant Networks]]
- VXLAN tunnels
- Segmentation
- Isolation

### [[Troubleshooting OVS]]
- Commandes diagnostic
- Flows analysis
- Connectivité

## Architecture OVS dans Kolla

```mermaid
graph TB
    subgraph "Serveur Hetzner"
        subgraph "Interface Physique"
            ETH0[enp0s31f6<br>IP Hetzner]
        end

        subgraph "Open vSwitch"
            BR_EX[br-ex<br>External Bridge]
            BR_INT[br-int<br>Integration Bridge]
            BR_TUN[br-tun<br>Tunnel Bridge]
        end

        subgraph "Neutron Agents"
            OVS_AGENT[neutron-openvswitch-agent]
            L3_AGENT[neutron-l3-agent]
            DHCP_AGENT[neutron-dhcp-agent]
        end

        subgraph "Instances"
            VM1[Instance 1<br>tap-xxx]
            VM2[Instance 2<br>tap-yyy]
        end
    end

    ETH0 --> BR_EX
    BR_EX <--> BR_INT
    BR_INT <--> BR_TUN
    BR_INT --> VM1
    BR_INT --> VM2

    OVS_AGENT --> BR_INT
    L3_AGENT --> BR_EX
    DHCP_AGENT --> BR_INT
```

## Configuration Kolla pour OVS

```yaml
# /etc/kolla/globals.yml

# Utiliser OVS comme plugin agent
neutron_plugin_agent: "openvswitch"

# Interface pour le trafic externe
neutron_external_interface: "enp0s31f6"

# Type de réseau tenant
neutron_tenant_network_types: "vxlan"

# Mapping réseau externe
# Format: <nom_physnet>:<interface>
# Le nom "physnet1" est utilisé lors de la création du provider network
neutron_bridge_mappings: "physnet1:br-ex"
```

### Configuration Avancée OVS

```yaml
# /etc/kolla/config/neutron/ml2_conf.ini
[ml2]
type_drivers = flat,vlan,vxlan
tenant_network_types = vxlan
mechanism_drivers = openvswitch,l2population

[ml2_type_flat]
flat_networks = physnet1

[ml2_type_vxlan]
vni_ranges = 1:1000

[ovs]
bridge_mappings = physnet1:br-ex
```

```yaml
# /etc/kolla/config/neutron/openvswitch_agent.ini
[ovs]
bridge_mappings = physnet1:br-ex
local_ip = 10.0.0.1  # IP pour les tunnels VXLAN (si multi-node)

[agent]
tunnel_types = vxlan
l2_population = True

[securitygroup]
firewall_driver = openvswitch
enable_security_group = True
```

## Configuration des Bridges OVS

### Vérification après Déploiement

```bash
# Lister les bridges OVS
ovs-vsctl show

# Résultat attendu:
# Bridge br-ex
#     Port br-ex
#         Interface br-ex
#             type: internal
#     Port phy-br-ex
#         Interface phy-br-ex
#             type: patch
#             options: {peer=int-br-ex}
# Bridge br-int
#     Port int-br-ex
#         Interface int-br-ex
#             type: patch
#             options: {peer=phy-br-ex}
#     Port br-int
#         Interface br-int
#             type: internal
#     ...

# Lister les ports d'un bridge
ovs-vsctl list-ports br-int
ovs-vsctl list-ports br-ex
```

### Ajouter l'Interface Physique à br-ex

```bash
# ATTENTION: Peut couper votre connexion SSH !
# Avoir une console KVM de secours

# Sur Hetzner, l'interface physique doit être ajoutée à br-ex
# Kolla le fait normalement, mais vérifier:

ovs-vsctl show | grep -A5 "Bridge br-ex"

# Si l'interface physique n'est pas présente:
# (Normalement géré par Kolla via neutron_external_interface)
# ovs-vsctl add-port br-ex enp0s31f6
```

## Flux Réseau Détaillé

```mermaid
sequenceDiagram
    participant Internet
    participant br_ex as br-ex
    participant Router as qrouter Namespace
    participant br_int as br-int
    participant VM

    Note over Internet,VM: Trafic entrant (Floating IP)
    Internet->>br_ex: Paquet vers Floating IP
    br_ex->>Router: DNAT (iptables)
    Router->>br_int: Paquet vers IP privée
    br_int->>VM: Livré

    Note over VM,Internet: Trafic sortant
    VM->>br_int: Paquet depuis IP privée
    br_int->>Router: Via gateway subnet
    Router->>br_ex: SNAT vers Floating IP
    br_ex->>Internet: Envoyé
```

## Commandes de Diagnostic OVS

```bash
# État général
ovs-vsctl show

# Tables de flows
ovs-ofctl dump-flows br-int
ovs-ofctl dump-flows br-ex

# Ports et interfaces
ovs-vsctl list-ports br-int
ovs-vsctl list interface

# Statistiques
ovs-ofctl dump-ports br-int

# Trace d'un paquet (debug avancé)
ovs-appctl ofproto/trace br-int in_port=1,ip,nw_src=192.168.100.10,nw_dst=8.8.8.8

# VXLAN tunnels (si multi-node)
ovs-vsctl show | grep -A3 vxlan
```

## Namespaces Réseau

```bash
# Lister les namespaces
ip netns list

# Format:
# qrouter-<router-id>   (routeur virtuel)
# qdhcp-<network-id>    (serveur DHCP)

# Exécuter une commande dans un namespace
ip netns exec qrouter-xxx ip addr
ip netns exec qrouter-xxx ip route
ip netns exec qrouter-xxx iptables -t nat -L

# Tester la connectivité depuis le routeur
ip netns exec qrouter-xxx ping 8.8.8.8
```

## Configuration Spécifique Hetzner

```mermaid
graph TB
    subgraph "Réseau Hetzner"
        GW[Gateway Hetzner<br>xxx.xxx.xxx.1]
        MAIN_IP[IP Principale<br>xxx.xxx.xxx.100]
        FLOAT1[Failover IP 1]
        FLOAT2[Failover IP 2]
    end

    subgraph "Serveur OpenStack"
        subgraph "OVS"
            BR_EX[br-ex]
        end

        subgraph "Neutron"
            EXT_NET[external-net<br>Provider Network]
            ROUTER[Router]
        end

        subgraph "VMs"
            VM1[VM1 + Float1]
            VM2[VM2 + Float2]
        end
    end

    GW --> MAIN_IP
    GW --> FLOAT1
    GW --> FLOAT2

    MAIN_IP --> BR_EX
    BR_EX --> EXT_NET
    EXT_NET --> ROUTER

    FLOAT1 -.->|NAT| VM1
    FLOAT2 -.->|NAT| VM2
```

### Configuration Provider Network Hetzner

```bash
# Provider network avec IPs failover Hetzner
# Les IPs failover sont dans un /32 ou petit subnet

# Option 1: Flat network avec subnet des failover IPs
openstack network create \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --external \
  external-net

# Le CIDR doit inclure vos IPs failover
# Si vous avez des IPs individuelles (xxx.yyy.zzz.100, xxx.yyy.zzz.101, etc.)
# Créer un subnet qui les englobe
openstack subnet create \
  --network external-net \
  --subnet-range xxx.yyy.zzz.0/24 \
  --gateway xxx.yyy.zzz.1 \
  --allocation-pool start=xxx.yyy.zzz.100,end=xxx.yyy.zzz.110 \
  --no-dhcp \
  external-subnet
```

## Troubleshooting Réseau

```mermaid
flowchart TD
    A[Problème réseau VM] --> B{VM a une IP ?}

    B -->|Non| C[DHCP Agent]
    B -->|Oui| D{Ping gateway ?}

    C --> C1[docker logs neutron_dhcp_agent]
    C --> C2[Vérifier namespace qdhcp-*]

    D -->|Non| E[OVS ports]
    D -->|Oui| F{Ping externe ?}

    E --> E1[ovs-vsctl show]
    E --> E2[Vérifier tap-* dans br-int]

    F -->|Non| G[Routeur/NAT]
    F -->|Oui| H[✅ Réseau OK]

    G --> G1[Vérifier namespace qrouter-*]
    G --> G2[iptables NAT rules]
    G --> G3[Floating IP association]
```

### Script de Diagnostic

```bash
#!/bin/bash
# diagnose-network.sh

echo "=== Diagnostic Réseau OpenStack ==="

# 1. OVS
echo -e "\n[OVS Bridges]"
ovs-vsctl show

# 2. Neutron Agents
echo -e "\n[Neutron Agents]"
source /etc/kolla/admin-openrc.sh
openstack network agent list

# 3. Namespaces
echo -e "\n[Network Namespaces]"
ip netns list

# 4. Routeur namespace
ROUTER_NS=$(ip netns list | grep qrouter | head -1 | awk '{print $1}')
if [ -n "$ROUTER_NS" ]; then
    echo -e "\n[Router Namespace: $ROUTER_NS]"
    echo "Interfaces:"
    ip netns exec $ROUTER_NS ip addr
    echo "Routes:"
    ip netns exec $ROUTER_NS ip route
    echo "NAT rules:"
    ip netns exec $ROUTER_NS iptables -t nat -L -n | head -20
fi

# 5. Test connectivité externe
echo -e "\n[Test connectivité depuis router]"
if [ -n "$ROUTER_NS" ]; then
    ip netns exec $ROUTER_NS ping -c 2 8.8.8.8
fi

echo -e "\n=== Fin diagnostic ==="
```

## Erreurs Courantes à Éviter

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| br-ex sans interface | Floating IP timeout | Vérifier neutron_external_interface |
| physnet1 non mappé | Network create fail | Vérifier bridge_mappings |
| L3 agent down | Pas de routage | docker restart neutron_l3_agent |
| Module OVS manquant | Container crash | modprobe openvswitch |
| MTU incorrect | Packets drops | Configurer MTU 1450 pour VXLAN |

## Ressources

- [Neutron OVS Configuration](https://docs.openstack.org/neutron/latest/admin/config-ovs-dpdk.html)
- [Open vSwitch Documentation](https://docs.openvswitch.org/)
- [Kolla Neutron Configuration](https://docs.openstack.org/kolla-ansible/latest/reference/networking/neutron.html)

## Automatisation

### Script de Vérification OVS Bridges

```bash
#!/bin/bash
# verify-ovs-bridges.sh
set -euo pipefail

echo "=== Vérification des Bridges OVS ==="

PASS=0
FAIL=0

check() {
    if eval "$2" &>/dev/null; then
        echo "✅ $1"
        ((PASS++))
        return 0
    else
        echo "❌ $1"
        ((FAIL++))
        return 1
    fi
}

# 1. OVS installé et actif
echo -e "\n[1/5] Service OVS"
check "ovs-vswitchd actif" "systemctl is-active openvswitch-vswitchd"
check "ovsdb-server actif" "systemctl is-active ovsdb-server"

# 2. Bridges
echo -e "\n[2/5] Bridges OVS"
check "Bridge br-int existe" "ovs-vsctl br-exists br-int"
check "Bridge br-ex existe" "ovs-vsctl br-exists br-ex"

# 3. Ports patch
echo -e "\n[3/5] Ports patch"
if ovs-vsctl show | grep -q "int-br-ex"; then
    echo "✅ Port patch int-br-ex existe"
    ((PASS++))
else
    echo "❌ Port patch int-br-ex manquant"
    ((FAIL++))
fi

if ovs-vsctl show | grep -q "phy-br-ex"; then
    echo "✅ Port patch phy-br-ex existe"
    ((PASS++))
else
    echo "❌ Port patch phy-br-ex manquant"
    ((FAIL++))
fi

# 4. Neutron agents
echo -e "\n[4/5] Neutron Agents"
source /etc/kolla/admin-openrc.sh 2>/dev/null || true

if command -v openstack &>/dev/null; then
    AGENTS_UP=$(openstack network agent list -f value -c Alive 2>/dev/null | grep -c ":-)" || echo 0)
    AGENTS_TOTAL=$(openstack network agent list -f value 2>/dev/null | wc -l)

    if [ "$AGENTS_TOTAL" -gt 0 ]; then
        echo "Agents up: $AGENTS_UP/$AGENTS_TOTAL"
        if [ "$AGENTS_UP" -eq "$AGENTS_TOTAL" ]; then
            ((PASS++))
        else
            ((FAIL++))
        fi
    fi
fi

# 5. Namespaces réseau
echo -e "\n[5/5] Namespaces réseau"
ROUTER_NS=$(ip netns list | grep -c qrouter || echo 0)
DHCP_NS=$(ip netns list | grep -c qdhcp || echo 0)

echo "Namespaces qrouter: $ROUTER_NS"
echo "Namespaces qdhcp: $DHCP_NS"

# Détails OVS
echo -e "\n=== Détails OVS ==="
echo ""
echo "[Bridges]"
ovs-vsctl list-br

echo ""
echo "[Ports br-int]"
ovs-vsctl list-ports br-int | head -5

echo ""
echo "[Ports br-ex]"
ovs-vsctl list-ports br-ex

# Résumé
echo -e "\n=== Résumé ==="
echo "Réussis: $PASS"
echo "Échoués: $FAIL"

if [ $FAIL -eq 0 ]; then
    echo -e "\n✅ Configuration OVS OK"
    exit 0
else
    echo -e "\n⚠️  Problèmes détectés"
    exit 1
fi
```

> **PRA** : Ce script vérifie la configuration complète d'Open vSwitch et des agents Neutron.

### Diagnostic Réseau Automatisé

```bash
#!/bin/bash
# diagnose-ovs-network.sh
set -euo pipefail

echo "=== Diagnostic Réseau OVS ==="

# 1. Topologie OVS
echo -e "\n[1/4] Topologie OVS"
ovs-vsctl show

# 2. Flows br-int (premiers 20)
echo -e "\n[2/4] Flows br-int (sample)"
ovs-ofctl dump-flows br-int | head -20

# 3. Namespaces et routeurs
echo -e "\n[3/4] Namespaces réseau"
ip netns list

ROUTER_NS=$(ip netns list | grep qrouter | head -1 | awk '{print $1}')
if [ -n "$ROUTER_NS" ]; then
    echo ""
    echo "Routeur namespace: $ROUTER_NS"
    echo ""
    echo "Interfaces:"
    ip netns exec "$ROUTER_NS" ip addr | grep -E "^\d+:|inet "
    echo ""
    echo "Routes:"
    ip netns exec "$ROUTER_NS" ip route
    echo ""
    echo "NAT rules (sample):"
    ip netns exec "$ROUTER_NS" iptables -t nat -L -n | head -30
    echo ""
    echo "Test connectivité externe:"
    if ip netns exec "$ROUTER_NS" ping -c 2 8.8.8.8 &>/dev/null; then
        echo "✅ Ping 8.8.8.8 réussi depuis le routeur"
    else
        echo "❌ Ping 8.8.8.8 échoué depuis le routeur"
    fi
fi

# 4. Neutron agents
echo -e "\n[4/4] Neutron Agents"
source /etc/kolla/admin-openrc.sh 2>/dev/null || true

if command -v openstack &>/dev/null; then
    openstack network agent list 2>/dev/null || echo "Erreur: impossible de lister les agents"
fi

echo -e "\n=== Fin du diagnostic ==="
```

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Comprenez l'architecture OVS avec les bridges br-int, br-ex et br-tun
- [ ] Savez lister les bridges OVS avec `ovs-vsctl show`
- [ ] Comprenez le mapping physnet1 vers br-ex dans globals.yml
- [ ] Savez inspecter les namespaces réseau avec `ip netns list`
- [ ] Pouvez diagnostiquer la connectivité dans un namespace routeur

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-08-floating-ip-setup|Configuration des Floating IPs]]
