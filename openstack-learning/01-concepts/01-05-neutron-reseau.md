# Neutron - Service Réseau

## Introduction

Neutron est le service réseau d'OpenStack, fournissant "Network as a Service" entre les instances. C'est probablement le service le plus complexe à comprendre et à dépanner, car il implique des concepts de virtualisation réseau avancés : VLANs, VXLAN, Open vSwitch, Linux bridges, namespaces, et NAT.

Neutron permet de créer des réseaux virtuels isolés par projet (tenant networks), de les connecter entre eux via des routeurs virtuels, et de les exposer à l'extérieur via des adresses IP flottantes (floating IPs). Les security groups agissent comme des firewalls distribués pour contrôler le trafic vers les instances.

L'architecture de Neutron repose sur un serveur central (neutron-server) et des agents distribués sur les nœuds : l'agent ML2 (OVS ou Linux Bridge) pour la connectivité L2, l'agent L3 pour le routage, l'agent DHCP pour l'attribution d'adresses, et l'agent metadata pour les informations cloud-init. Comprendre le rôle de chaque agent est essentiel pour le troubleshooting réseau.

## Prérequis

- [[01-concepts/01-03-keystone-identite|Keystone]] - Gestion des projets et isolation multi-tenant

## Points à Apprendre

### [[Concepts réseau Neutron]]
- Provider networks vs Tenant networks
- Flat, VLAN, VXLAN, GRE
- Segmentation et isolation

### [[Réseaux et sous-réseaux]]
- Création et configuration
- DHCP et allocation d'IPs
- DNS et metadata

### [[Routeurs virtuels]]
- Gateway externe
- SNAT et floating IPs
- Distributed Virtual Router (DVR)

### [[Security Groups]]
- Règles entrantes/sortantes
- Stateful firewall
- Bonnes pratiques

### [[Floating IPs]]
- Attribution et association
- NAT 1:1
- Accès externe

## Architecture Neutron

```mermaid
graph TB
    subgraph "Control Plane"
        API[Neutron Server<br>:9696]
    end

    subgraph "Network Node"
        L3[L3 Agent<br>Routage, NAT]
        DHCP[DHCP Agent]
        META[Metadata Agent]
        OVS_NET[OVS Agent]
    end

    subgraph "Compute Node"
        OVS_COMP[OVS Agent]
        VM1[VM 1]
        VM2[VM 2]
    end

    subgraph "Physical Network"
        EXT[External Network<br>Internet]
        PROVIDER[Provider Network]
    end

    API --> L3
    API --> DHCP
    API --> OVS_NET
    API --> OVS_COMP

    L3 --> EXT
    L3 --> PROVIDER
    OVS_NET --> PROVIDER
    OVS_COMP --> PROVIDER

    OVS_COMP --> VM1
    OVS_COMP --> VM2
    DHCP --> VM1
    DHCP --> VM2
```

## Types de Réseaux

```mermaid
graph LR
    subgraph "Provider Networks"
        FLAT[Flat<br>Pas de segmentation]
        VLAN[VLAN<br>Tags 802.1Q]
    end

    subgraph "Tenant Networks"
        VXLAN[VXLAN<br>Overlay L2/L3]
        GRE[GRE<br>Tunneling]
    end

    subgraph "Cas d'usage"
        FLAT --> U1[Accès externe direct]
        VLAN --> U2[Isolation physique]
        VXLAN --> U3[Multi-tenant scalable]
        GRE --> U4[Legacy tunneling]
    end
```

## Commandes Essentielles

### Réseaux

```bash
# Lister les réseaux
openstack network list

# Créer un réseau tenant
openstack network create \
  --project production \
  private-network

# Créer un provider network (admin)
openstack network create \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --external \
  external-network

# Créer un réseau VLAN
openstack network create \
  --provider-network-type vlan \
  --provider-physical-network physnet1 \
  --provider-segment 100 \
  vlan100-network
```

### Sous-réseaux

```bash
# Créer un sous-réseau
openstack subnet create \
  --network private-network \
  --subnet-range 192.168.100.0/24 \
  --gateway 192.168.100.1 \
  --dns-nameserver 8.8.8.8 \
  --dns-nameserver 8.8.4.4 \
  --allocation-pool start=192.168.100.10,end=192.168.100.200 \
  private-subnet

# Sous-réseau externe (floating IPs)
openstack subnet create \
  --network external-network \
  --subnet-range 203.0.113.0/24 \
  --gateway 203.0.113.1 \
  --allocation-pool start=203.0.113.100,end=203.0.113.200 \
  --no-dhcp \
  external-subnet

# IPv6
openstack subnet create \
  --network private-network \
  --subnet-range 2001:db8::/64 \
  --ip-version 6 \
  --ipv6-ra-mode slaac \
  --ipv6-address-mode slaac \
  private-subnet-v6
```

### Routeurs

```bash
# Créer un routeur
openstack router create main-router

# Connecter au réseau externe
openstack router set --external-gateway external-network main-router

# Ajouter une interface vers le réseau privé
openstack router add subnet main-router private-subnet

# Voir les détails
openstack router show main-router

# Voir les ports du routeur
openstack port list --router main-router
```

### Floating IPs

```bash
# Créer une floating IP
openstack floating ip create external-network

# Lister les floating IPs
openstack floating ip list

# Associer à une instance
openstack server add floating ip my-instance 203.0.113.105

# Ou associer à un port spécifique
openstack floating ip set --port <port-id> 203.0.113.105

# Dissocier
openstack server remove floating ip my-instance 203.0.113.105

# Supprimer
openstack floating ip delete 203.0.113.105
```

### Security Groups

```bash
# Créer un security group
openstack security group create \
  --description "Web servers" \
  web-servers

# Autoriser SSH
openstack security group rule create \
  --protocol tcp \
  --dst-port 22 \
  --remote-ip 0.0.0.0/0 \
  web-servers

# Autoriser HTTP/HTTPS
openstack security group rule create \
  --protocol tcp \
  --dst-port 80 \
  web-servers

openstack security group rule create \
  --protocol tcp \
  --dst-port 443 \
  web-servers

# Autoriser ICMP (ping)
openstack security group rule create \
  --protocol icmp \
  web-servers

# Autoriser tout depuis un autre SG
openstack security group rule create \
  --protocol any \
  --remote-group backend-servers \
  web-servers

# Lister les règles
openstack security group rule list web-servers
```

## Topologie Réseau Typique

```mermaid
graph TB
    subgraph "Internet"
        INET[Internet]
    end

    subgraph "External Network (203.0.113.0/24)"
        GW_EXT[Gateway<br>203.0.113.1]
        FLOAT1[Floating IP<br>203.0.113.105]
        FLOAT2[Floating IP<br>203.0.113.106]
    end

    subgraph "Router"
        ROUTER[Virtual Router<br>SNAT/DNAT]
    end

    subgraph "Private Network (192.168.100.0/24)"
        GW_PRIV[Gateway<br>192.168.100.1]

        subgraph "Instances"
            VM1[Web Server<br>192.168.100.10]
            VM2[App Server<br>192.168.100.11]
            VM3[DB Server<br>192.168.100.12]
        end
    end

    INET --> GW_EXT
    GW_EXT --> FLOAT1
    GW_EXT --> FLOAT2
    FLOAT1 --> ROUTER
    FLOAT2 --> ROUTER
    ROUTER --> GW_PRIV
    GW_PRIV --> VM1
    GW_PRIV --> VM2
    GW_PRIV --> VM3

    FLOAT1 -.->|NAT| VM1
    FLOAT2 -.->|NAT| VM2
```

## Flux Réseau Détaillé

```mermaid
sequenceDiagram
    participant Ext as Internet
    participant FIP as Floating IP
    participant Router as Neutron Router
    participant OVS as OVS Bridge
    participant VM

    Note over Ext,VM: Trafic entrant (vers VM)
    Ext->>FIP: Paquet vers 203.0.113.105
    FIP->>Router: DNAT vers 192.168.100.10
    Router->>OVS: Route vers subnet
    OVS->>VM: Livré à la VM

    Note over VM,Ext: Trafic sortant (depuis VM)
    VM->>OVS: Paquet depuis 192.168.100.10
    OVS->>Router: Via gateway
    Router->>FIP: SNAT vers 203.0.113.105
    FIP->>Ext: Vers Internet
```

## Configuration OVS

```mermaid
graph TB
    subgraph "Compute Node"
        subgraph "Open vSwitch"
            BR_INT[br-int<br>Integration Bridge]
            BR_TUN[br-tun<br>Tunnel Bridge]
            BR_EX[br-ex<br>External Bridge]
        end

        subgraph "Instances"
            TAP1[tap-xxx<br>VM1 vNIC]
            TAP2[tap-yyy<br>VM2 vNIC]
        end

        ETH0[eth0<br>Physical NIC]
    end

    subgraph "Other Nodes"
        OTHER[VXLAN Tunnels]
    end

    TAP1 --> BR_INT
    TAP2 --> BR_INT
    BR_INT --> BR_TUN
    BR_INT --> BR_EX
    BR_TUN --> OTHER
    BR_EX --> ETH0
```

```bash
# Commandes OVS de diagnostic
ovs-vsctl show
ovs-ofctl dump-flows br-int
ovs-vsctl list-ports br-int

# Voir les namespaces réseau
ip netns list
ip netns exec qrouter-xxx ip a
ip netns exec qdhcp-xxx ip a
```

## Erreurs Courantes à Éviter

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| Pas de gateway externe | VMs sans accès internet | Configurer router external-gateway |
| Security group bloquant | Connexion refusée | Vérifier les règles SG |
| DHCP non fonctionnel | VM sans IP | Vérifier dhcp-agent, logs |
| MTU incorrect (VXLAN) | Paquets fragmentés/perdus | Configurer MTU 1450 |
| Port security bloquant | Spoofing interdit | Désactiver si nécessaire |
| Floating IP non routée | Timeout connexion | Vérifier router et external network |

## Diagnostic Réseau

```bash
# État des agents
openstack network agent list

# Détail d'un agent
openstack network agent show <agent-id>

# Ports d'une instance
openstack port list --server my-instance

# Détails d'un port
openstack port show <port-id>

# Test de connectivité depuis un namespace
ip netns exec qrouter-<router-id> ping 8.8.8.8

# Logs Neutron
docker logs neutron_server
docker logs neutron_openvswitch_agent
docker logs neutron_l3_agent
docker logs neutron_dhcp_agent
```

## Ressources

- [Neutron Documentation](https://docs.openstack.org/neutron/latest/)
- [Neutron API Reference](https://docs.openstack.org/api-ref/network/)
- [Open vSwitch](https://www.openvswitch.org/)
- [Network Troubleshooting](https://docs.openstack.org/neutron/latest/admin/intro-basic-networking.html)

## Automatisation

### Script de vérification Neutron

```bash
#!/bin/bash
set -euo pipefail

echo "==> Vérification de Neutron (Network)"

# Source credentials
source /etc/kolla/admin-openrc.sh

# Vérifier les agents Neutron
echo ""
echo "1. Agents Neutron:"
openstack network agent list -f table

# Compter les agents actifs
AGENTS_UP=$(openstack network agent list -f value -c Alive | grep -c ":-)" || echo "0")
AGENTS_TOTAL=$(openstack network agent list -f value | wc -l)
echo "✓ ${AGENTS_UP}/${AGENTS_TOTAL} agents actifs"

# Vérifier les réseaux
echo ""
echo "2. Réseaux configurés:"
openstack network list -f table
NETWORK_COUNT=$(openstack network list -f value | wc -l)
echo "✓ ${NETWORK_COUNT} réseau(x)"

# Vérifier les sous-réseaux
echo ""
echo "3. Sous-réseaux:"
openstack subnet list -f table
SUBNET_COUNT=$(openstack subnet list -f value | wc -l)
echo "✓ ${SUBNET_COUNT} sous-réseau(x)"

# Vérifier les routeurs
echo ""
echo "4. Routeurs virtuels:"
openstack router list -f table
ROUTER_COUNT=$(openstack router list -f value | wc -l)
echo "✓ ${ROUTER_COUNT} routeur(s)"

# Vérifier les floating IPs
echo ""
echo "5. Floating IPs:"
FLOATINGIP_COUNT=$(openstack floating ip list -f value | wc -l)
echo "✓ ${FLOATINGIP_COUNT} floating IP(s) allouée(s)"

if [ "$FLOATINGIP_COUNT" -gt 0 ]; then
  openstack floating ip list -f table
fi

# Vérifier les security groups
echo ""
echo "6. Security Groups:"
SG_COUNT=$(openstack security group list -f value | wc -l)
echo "✓ ${SG_COUNT} security group(s)"

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Neutron: ${AGENTS_UP} agents, ${NETWORK_COUNT} réseaux, ${ROUTER_COUNT} routeurs"
```

> **Note** : Ce script vérifie que tous les agents Neutron sont actifs (L3, DHCP, OVS) et liste les réseaux, routeurs et floating IPs configurés.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je comprends la différence entre provider networks et tenant networks
- [ ] Je sais créer une topologie réseau complète (réseau privé, routeur, accès externe)
- [ ] Je maîtrise la gestion des security groups et des règles de firewall
- [ ] J'ai créé et associé une floating IP à une instance
- [ ] Je comprends le rôle de chaque agent Neutron (L3, DHCP, OVS, Metadata)

---

**Prochaine étape** : [[01-concepts/01-06-glance-images|Glance - Service d'Images]]
