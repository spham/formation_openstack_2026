# Troubleshooting Réseau OpenStack

## Introduction

Les problèmes réseau sont parmi les plus complexes à diagnostiquer dans OpenStack. L'architecture multiniveau (instance → port → bridge → OVS/OVN → physique) multiplie les points de défaillance potentiels. Une méthodologie systématique de diagnostic est essentielle pour isoler rapidement la cause.

Les symptômes courants incluent : instances inaccessibles, pas de connectivité entre VMs, floating IPs non fonctionnelles, DNS défaillant, ou problèmes de performance réseau. Chaque symptôme pointe vers une couche spécifique de l'architecture à investiguer.

Cette documentation fournit une approche méthodique du troubleshooting réseau, des commandes de diagnostic essentielles, et les solutions aux problèmes les plus fréquents.

## Prérequis

- [[openstack-learning/01-concepts/01-05-neutron-reseau|Compréhension de l'architecture réseau Neutron]]
- Connaissance des namespaces réseau Linux
- Maîtrise d'OVS (Open vSwitch) ou OVN
- Outils de diagnostic réseau (tcpdump, ping, traceroute)

## Points à Apprendre

### [[Diagnostic méthodique]]
### [[Outils de debug Neutron]]
### [[Problèmes OVS/OVN]]
### [[Floating IPs]]
### [[Performance réseau]]

## Architecture Réseau à Comprendre

```mermaid
graph TD
    subgraph "Instance"
        VM[VM eth0]
    end

    subgraph "Hypervisor"
        TAP[tap interface]
        QBR[qbr bridge]
        QVB[qvb veth]
        QVO[qvo veth]
        BR_INT[br-int OVS]
        BR_TUN[br-tun OVS]
    end

    subgraph "Network Node"
        BR_INT2[br-int OVS]
        ROUTER[qrouter namespace]
        DHCP[qdhcp namespace]
        BR_EXT[br-ext OVS]
    end

    subgraph "Externe"
        EXT[Réseau Externe]
    end

    VM --> TAP --> QBR --> QVB --> QVO --> BR_INT
    BR_INT --> BR_TUN --> |VXLAN/GRE| BR_INT2
    BR_INT2 --> ROUTER --> BR_EXT --> EXT
    BR_INT2 --> DHCP
```

## Méthodologie de Diagnostic

### Étape 1 : Identifier le Symptôme

```bash
#!/bin/bash
# network-diagnostic.sh

source /etc/kolla/admin-openrc.sh

INSTANCE_ID=$1

if [ -z "${INSTANCE_ID}" ]; then
    echo "Usage: $0 <instance-id>"
    exit 1
fi

echo "=== Instance Info ==="
openstack server show ${INSTANCE_ID} -f yaml

echo ""
echo "=== Network Ports ==="
openstack port list --server ${INSTANCE_ID}

echo ""
echo "=== Port Details ==="
for PORT in $(openstack port list --server ${INSTANCE_ID} -f value -c ID); do
    echo "Port: ${PORT}"
    openstack port show ${PORT} -f yaml
done

echo ""
echo "=== Security Groups ==="
SG=$(openstack server show ${INSTANCE_ID} -f value -c security_groups)
openstack security group show ${SG}
```

### Étape 2 : Vérifier la Couche Neutron

```bash
# Vérifier les agents Neutron
openstack network agent list

# Détails d'un agent
openstack network agent show <agent-id>

# Synchronisation L2/L3
docker exec neutron_openvswitch_agent ovs-vsctl show
docker exec neutron_l3_agent ip netns list

# Logs des agents
docker logs neutron_openvswitch_agent 2>&1 | tail -100
docker logs neutron_l3_agent 2>&1 | tail -100
```

### Étape 3 : Vérifier OVS

```bash
# État général OVS
docker exec openvswitch_vswitchd ovs-vsctl show

# Bridges
docker exec openvswitch_vswitchd ovs-vsctl list-br

# Ports d'un bridge
docker exec openvswitch_vswitchd ovs-vsctl list-ports br-int

# Flows (pour debug avancé)
docker exec openvswitch_vswitchd ovs-ofctl dump-flows br-int

# Statistiques
docker exec openvswitch_vswitchd ovs-ofctl dump-ports br-int
```

## Problèmes Courants et Solutions

### Instance sans Connectivité

```bash
# 1. Vérifier le port Neutron
PORT_ID=$(openstack port list --server ${INSTANCE_ID} -f value -c ID)
openstack port show ${PORT_ID}

# Vérifier le status (doit être ACTIVE)
PORT_STATUS=$(openstack port show ${PORT_ID} -f value -c status)
echo "Port status: ${PORT_STATUS}"

# 2. Vérifier la présence du port sur l'hyperviseur
HYPERVISOR=$(openstack server show ${INSTANCE_ID} -f value -c "OS-EXT-SRV-ATTR:host")
ssh ${HYPERVISOR} "docker exec openvswitch_vswitchd ovs-vsctl show | grep -A2 ${PORT_ID:0:11}"

# 3. Vérifier les security groups
openstack security group rule list ${SG}

# 4. Tester la connectivité depuis le namespace
docker exec neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} ping ${INSTANCE_IP}

# 5. Vérifier DHCP
docker exec neutron_dhcp_agent ip netns exec qdhcp-${NETWORK_ID} cat /var/lib/neutron/dhcp/${NETWORK_ID}/host
```

### Floating IP Non Fonctionnelle

```bash
# 1. Vérifier l'association
FIP_ID=$(openstack floating ip list --fixed-ip ${INSTANCE_IP} -f value -c ID)
openstack floating ip show ${FIP_ID}

# 2. Vérifier le router
ROUTER_ID=$(openstack floating ip show ${FIP_ID} -f value -c router_id)
openstack router show ${ROUTER_ID}

# 3. Vérifier le namespace du router
docker exec neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} ip addr
docker exec neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} iptables -t nat -L -n

# 4. Vérifier les règles NAT
docker exec neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} iptables -t nat -L PREROUTING -n
docker exec neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} iptables -t nat -L POSTROUTING -n

# 5. Tester depuis le namespace
docker exec neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} ping -c3 ${FIP_ADDRESS}
```

### DHCP Ne Fonctionne Pas

```bash
# 1. Vérifier l'agent DHCP
openstack network agent list --agent-type dhcp

# 2. Vérifier le namespace DHCP
NETWORK_ID=$(openstack network show ${NETWORK_NAME} -f value -c id)
docker exec neutron_dhcp_agent ip netns list | grep ${NETWORK_ID}

# 3. Vérifier le processus dnsmasq
docker exec neutron_dhcp_agent ip netns exec qdhcp-${NETWORK_ID} ps aux | grep dnsmasq

# 4. Vérifier la configuration
docker exec neutron_dhcp_agent cat /var/lib/neutron/dhcp/${NETWORK_ID}/opts
docker exec neutron_dhcp_agent cat /var/lib/neutron/dhcp/${NETWORK_ID}/host

# 5. Logs DHCP
docker logs neutron_dhcp_agent 2>&1 | grep -i dhcp | tail -50

# 6. Relancer le port DHCP
neutron dhcp-agent-network-remove ${DHCP_AGENT_ID} ${NETWORK_ID}
neutron dhcp-agent-network-add ${DHCP_AGENT_ID} ${NETWORK_ID}
```

### Pas de Connectivité Entre VMs

```bash
# 1. Vérifier qu'elles sont sur le même réseau
openstack port list --network ${NETWORK_ID}

# 2. Vérifier les security groups (traffic interne)
# Le SG doit autoriser le traffic depuis lui-même
openstack security group rule list ${SG} | grep "remote_group_id"

# 3. Ajouter une règle si manquante
openstack security group rule create \
    --ingress \
    --protocol any \
    --remote-group ${SG} \
    ${SG}

# 4. Vérifier la table ARP
docker exec neutron_openvswitch_agent ovs-appctl fdb/show br-int

# 5. Trace OVS
docker exec openvswitch_vswitchd ovs-appctl ofproto/trace br-int \
    "in_port=1,dl_src=${MAC_SRC},dl_dst=${MAC_DST}"
```

## Outils de Debug Avancés

### Packet Capture

```bash
# Sur l'hyperviseur - capture sur le tap interface
INSTANCE_PORT=$(openstack port list --server ${INSTANCE_ID} -f value -c ID)
TAP_INTERFACE="tap${INSTANCE_PORT:0:11}"

# Capture
ssh ${HYPERVISOR} "sudo tcpdump -i ${TAP_INTERFACE} -nn -v -w /tmp/capture.pcap"

# Ou depuis le container
docker exec openvswitch_vswitchd tcpdump -i ${TAP_INTERFACE} -nn

# Dans le namespace router
docker exec neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} \
    tcpdump -i qg-${PORT_ID:0:11} -nn icmp
```

### Debug OVS Flows

```bash
# Afficher les flows br-int
docker exec openvswitch_vswitchd ovs-ofctl dump-flows br-int --protocols=OpenFlow13

# Tracer un paquet spécifique
docker exec openvswitch_vswitchd ovs-appctl ofproto/trace br-int \
    "in_port=LOCAL,dl_src=fa:16:3e:xx:xx:xx,dl_dst=fa:16:3e:yy:yy:yy,dl_type=0x0800,nw_src=192.168.1.10,nw_dst=192.168.1.20"

# Statistiques des flows
docker exec openvswitch_vswitchd ovs-ofctl dump-aggregate br-int

# Debug mode
docker exec openvswitch_vswitchd ovs-appctl vlog/set dbg
```

### Debug Namespace

```bash
# Lister les namespaces
docker exec neutron_l3_agent ip netns list
docker exec neutron_dhcp_agent ip netns list

# Entrer dans un namespace
docker exec -it neutron_l3_agent ip netns exec qrouter-${ROUTER_ID} bash

# Tests depuis le namespace
ip addr
ip route
iptables -t nat -L -n -v
ping -c3 8.8.8.8
curl -v http://169.254.169.254/
```

## Diagramme de Troubleshooting

```mermaid
flowchart TD
    START[Instance sans réseau] --> CHECK_PORT{Port ACTIVE?}
    CHECK_PORT --> |Non| FIX_PORT[Recréer le port]
    CHECK_PORT --> |Oui| CHECK_SG{Security Group OK?}

    CHECK_SG --> |Non| FIX_SG[Ajouter règles SG]
    CHECK_SG --> |Oui| CHECK_DHCP{IP assignée?}

    CHECK_DHCP --> |Non| FIX_DHCP[Debug DHCP agent]
    CHECK_DHCP --> |Oui| CHECK_GW{Gateway accessible?}

    CHECK_GW --> |Non| FIX_ROUTER[Debug L3 agent/router]
    CHECK_GW --> |Oui| CHECK_EXT{Internet accessible?}

    CHECK_EXT --> |Non| FIX_NAT[Vérifier NAT/FIP]
    CHECK_EXT --> |Oui| RESOLVED[Résolu]

    FIX_PORT --> CHECK_PORT
    FIX_SG --> CHECK_DHCP
    FIX_DHCP --> CHECK_DHCP
    FIX_ROUTER --> CHECK_GW
    FIX_NAT --> CHECK_EXT
```

## Scripts Utiles

### Script de Test Complet

```bash
#!/bin/bash
# full-network-test.sh

INSTANCE_ID=$1
source /etc/kolla/admin-openrc.sh

echo "=== Full Network Test for ${INSTANCE_ID} ==="

# Get instance info
INSTANCE_IP=$(openstack server show ${INSTANCE_ID} -f value -c addresses | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | head -1)
NETWORK_ID=$(openstack server show ${INSTANCE_ID} -f value -c addresses | cut -d= -f1)
PORT_ID=$(openstack port list --server ${INSTANCE_ID} -f value -c ID | head -1)
HYPERVISOR=$(openstack server show ${INSTANCE_ID} -f value -c "OS-EXT-SRV-ATTR:host")

echo "Instance IP: ${INSTANCE_IP}"
echo "Network: ${NETWORK_ID}"
echo "Port: ${PORT_ID}"
echo "Hypervisor: ${HYPERVISOR}"

# Test 1: Port status
echo ""
echo "=== Test 1: Port Status ==="
PORT_STATUS=$(openstack port show ${PORT_ID} -f value -c status)
if [ "${PORT_STATUS}" == "ACTIVE" ]; then
    echo "✓ Port is ACTIVE"
else
    echo "✗ Port is ${PORT_STATUS}"
fi

# Test 2: OVS presence
echo ""
echo "=== Test 2: OVS Port ==="
ssh ${HYPERVISOR} "docker exec openvswitch_vswitchd ovs-vsctl show | grep -q ${PORT_ID:0:11}" && \
    echo "✓ Port found in OVS" || \
    echo "✗ Port NOT found in OVS"

# Test 3: Security group rules
echo ""
echo "=== Test 3: Security Groups ==="
SG=$(openstack server show ${INSTANCE_ID} -f value -c security_groups | tr -d "[]'")
SSH_RULE=$(openstack security group rule list ${SG} -f value | grep "22:22")
if [ -n "${SSH_RULE}" ]; then
    echo "✓ SSH rule exists"
else
    echo "✗ No SSH rule"
fi

# Test 4: DHCP
echo ""
echo "=== Test 4: DHCP ==="
DHCP_AGENT=$(openstack network agent list --network ${NETWORK_ID} --agent-type dhcp -f value -c Host | head -1)
if [ -n "${DHCP_AGENT}" ]; then
    echo "✓ DHCP agent: ${DHCP_AGENT}"
else
    echo "✗ No DHCP agent for network"
fi

echo ""
echo "=== Tests Complete ==="
```

## Erreurs Courantes

| Symptôme | Cause Probable | Solution |
|----------|----------------|----------|
| No DHCP lease | Agent DHCP down | Restart neutron_dhcp_agent |
| FIP timeout | NAT rules manquantes | Reschedule router |
| Inter-VM blocked | SG manquant remote-group | Ajouter règle interne |
| MTU issues | VXLAN overhead | Ajuster MTU (1450 pour VXLAN) |
| ARP timeout | OVS flow missing | Check L2 agent, restart |

## Checkpoint

- [ ] Je comprends l'architecture réseau multiniveau d'OpenStack (instance -> OVS -> physique)
- [ ] Je sais diagnostiquer des problèmes de connectivité réseau avec une approche méthodique
- [ ] Je maîtrise l'utilisation des namespaces réseau pour le troubleshooting
- [ ] Je sais débugger les floating IPs et les problèmes de NAT
- [ ] Je peux effectuer des captures réseau (tcpdump) et analyser les flows OVS

## Ressources

- [Neutron Troubleshooting](https://docs.openstack.org/neutron/latest/admin/intro-debugging.html)
- [OVS Debugging](https://docs.openvswitch.org/en/latest/topics/debugging/)
- [Network Namespaces](https://docs.openstack.org/neutron/latest/admin/intro-network-namespaces.html)

## Automatisation

### Script de Diagnostic Réseau Complet

```bash
#!/bin/bash
# network-diagnostic-full.sh - Diagnostic réseau automatisé complet

set -euo pipefail

INSTANCE_ID=$1
REPORT_FILE="/tmp/network-diagnostic-$(date +%Y%m%d-%H%M%S).txt"

if [ -z "${INSTANCE_ID}" ]; then
    echo "Usage: $0 <instance-id>"
    exit 1
fi

source /etc/kolla/admin-openrc.sh

# Fonctions de logging
log_section() {
    echo "" | tee -a ${REPORT_FILE}
    echo "========================================" | tee -a ${REPORT_FILE}
    echo "$1" | tee -a ${REPORT_FILE}
    echo "========================================" | tee -a ${REPORT_FILE}
}

log() {
    echo "$1" | tee -a ${REPORT_FILE}
}

# 1. Informations générales de l'instance
log_section "1. INFORMATIONS INSTANCE"
openstack server show ${INSTANCE_ID} | tee -a ${REPORT_FILE}

INSTANCE_IP=$(openstack server show ${INSTANCE_ID} -f value -c addresses | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | head -1)
NETWORK_ID=$(openstack server show ${INSTANCE_ID} -f value -c addresses | cut -d= -f1)
PORT_ID=$(openstack port list --server ${INSTANCE_ID} -f value -c ID | head -1)
HYPERVISOR=$(openstack server show ${INSTANCE_ID} -f value -c "OS-EXT-SRV-ATTR:host")

log "Instance IP: ${INSTANCE_IP}"
log "Network ID: ${NETWORK_ID}"
log "Port ID: ${PORT_ID}"
log "Hypervisor: ${HYPERVISOR}"

# 2. Vérification du port Neutron
log_section "2. PORT NEUTRON"
openstack port show ${PORT_ID} | tee -a ${REPORT_FILE}

PORT_STATUS=$(openstack port show ${PORT_ID} -f value -c status)
log "Port Status: ${PORT_STATUS}"

if [ "${PORT_STATUS}" != "ACTIVE" ]; then
    log "WARNING: Port is not ACTIVE!"
fi

# 3. Security Groups
log_section "3. SECURITY GROUPS"
SG=$(openstack server show ${INSTANCE_ID} -f value -c security_groups | tr -d "[]'")
log "Security Group: ${SG}"
openstack security group rule list ${SG} | tee -a ${REPORT_FILE}

# Vérifier si SSH est autorisé
SSH_ALLOWED=$(openstack security group rule list ${SG} -f value | grep -q "22:22" && echo "YES" || echo "NO")
log "SSH Rule Present: ${SSH_ALLOWED}"

# 4. Agents Neutron
log_section "4. NEUTRON AGENTS"
openstack network agent list | tee -a ${REPORT_FILE}

AGENTS_DOWN=$(openstack network agent list -f value | grep -c "xxx" || true)
if [ ${AGENTS_DOWN} -gt 0 ]; then
    log "WARNING: ${AGENTS_DOWN} agents are down!"
fi

# 5. OVS sur l'hyperviseur
log_section "5. OPEN VSWITCH (Hypervisor: ${HYPERVISOR})"
ssh ${HYPERVISOR} "docker exec openvswitch_vswitchd ovs-vsctl show" | tee -a ${REPORT_FILE}

# Vérifier la présence du port
log ""
log "Checking port ${PORT_ID:0:11} in OVS..."
PORT_IN_OVS=$(ssh ${HYPERVISOR} "docker exec openvswitch_vswitchd ovs-vsctl show | grep -q ${PORT_ID:0:11}" && echo "FOUND" || echo "NOT FOUND")
log "Port in OVS: ${PORT_IN_OVS}"

# 6. Network namespaces
log_section "6. NETWORK NAMESPACES"

# DHCP namespace
DHCP_NS=$(ssh ${HYPERVISOR} "docker exec neutron_dhcp_agent ip netns list | grep qdhcp-${NETWORK_ID}" || true)
if [ -n "${DHCP_NS}" ]; then
    log "DHCP Namespace: ${DHCP_NS}"
    log ""
    log "DHCP dnsmasq process:"
    ssh ${HYPERVISOR} "docker exec neutron_dhcp_agent ip netns exec ${DHCP_NS} ps aux | grep dnsmasq" | tee -a ${REPORT_FILE}
else
    log "WARNING: No DHCP namespace found for network ${NETWORK_ID}"
fi

# Router namespace
ROUTER_ID=$(openstack router list -f value -c ID | head -1)
if [ -n "${ROUTER_ID}" ]; then
    ROUTER_NS="qrouter-${ROUTER_ID}"
    log ""
    log "Router Namespace: ${ROUTER_NS}"
    log "Router interfaces:"
    ssh ${HYPERVISOR} "docker exec neutron_l3_agent ip netns exec ${ROUTER_NS} ip addr" 2>/dev/null | tee -a ${REPORT_FILE} || log "Router namespace not found on this host"
fi

# 7. Tests de connectivité
log_section "7. CONNECTIVITY TESTS"

# Ping depuis le namespace DHCP
if [ -n "${DHCP_NS}" ]; then
    log "Ping from DHCP namespace to instance:"
    ssh ${HYPERVISOR} "docker exec neutron_dhcp_agent ip netns exec ${DHCP_NS} ping -c3 ${INSTANCE_IP}" 2>&1 | tee -a ${REPORT_FILE} || log "Ping failed"
fi

# 8. Floating IP (si présente)
FIP=$(openstack floating ip list --fixed-ip ${INSTANCE_IP} -f value -c "Floating IP Address" || true)
if [ -n "${FIP}" ]; then
    log_section "8. FLOATING IP"
    log "Floating IP: ${FIP}"

    FIP_ID=$(openstack floating ip list --fixed-ip ${INSTANCE_IP} -f value -c ID)
    openstack floating ip show ${FIP_ID} | tee -a ${REPORT_FILE}

    # Vérifier les règles NAT
    if [ -n "${ROUTER_NS}" ]; then
        log ""
        log "NAT rules in router namespace:"
        ssh ${HYPERVISOR} "docker exec neutron_l3_agent ip netns exec ${ROUTER_NS} iptables -t nat -L -n -v | grep ${INSTANCE_IP}" 2>/dev/null | tee -a ${REPORT_FILE} || log "No NAT rules found"
    fi
else
    log_section "8. FLOATING IP"
    log "No Floating IP assigned"
fi

# 9. Packet capture suggestion
log_section "9. PACKET CAPTURE (Manual)"
TAP_INTERFACE="tap${PORT_ID:0:11}"
log "To capture packets on the tap interface, run:"
log "ssh ${HYPERVISOR} \"docker exec openvswitch_vswitchd tcpdump -i ${TAP_INTERFACE} -nn -w /tmp/capture.pcap\""

# 10. Résumé et recommandations
log_section "10. DIAGNOSTIC SUMMARY"

ISSUES=0

if [ "${PORT_STATUS}" != "ACTIVE" ]; then
    log "ISSUE: Port is ${PORT_STATUS} (should be ACTIVE)"
    ISSUES=$((ISSUES + 1))
fi

if [ "${PORT_IN_OVS}" != "FOUND" ]; then
    log "ISSUE: Port not found in OVS"
    ISSUES=$((ISSUES + 1))
fi

if [ "${SSH_ALLOWED}" != "YES" ]; then
    log "WARNING: No SSH rule in security group"
fi

if [ ${AGENTS_DOWN} -gt 0 ]; then
    log "ISSUE: ${AGENTS_DOWN} Neutron agents are down"
    ISSUES=$((ISSUES + 1))
fi

if [ -z "${DHCP_NS}" ]; then
    log "ISSUE: DHCP namespace not found"
    ISSUES=$((ISSUES + 1))
fi

log ""
if [ ${ISSUES} -eq 0 ]; then
    log "STATUS: No critical issues detected"
    log "RECOMMENDATION: Check instance console log and inside guest network configuration"
else
    log "STATUS: ${ISSUES} critical issue(s) found"
    log "RECOMMENDATION: Address issues above before proceeding"
fi

log ""
log "Full report saved to: ${REPORT_FILE}"

echo ""
echo "========================================="
echo "Diagnostic completed!"
echo "Report: ${REPORT_FILE}"
echo "========================================="
```

> **PRA** : Ce script de diagnostic automatisé vérifie tous les aspects du réseau pour une instance et génère un rapport complet. Lors d'un incident réseau, il permet d'identifier rapidement la cause racine et d'économiser un temps précieux.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-07-troubleshooting-compute]]
