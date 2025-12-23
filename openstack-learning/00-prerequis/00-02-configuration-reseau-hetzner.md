# Configuration Réseau Hetzner pour OpenStack

## Introduction

La configuration réseau est l'aspect le plus critique et souvent le plus complexe d'un déploiement OpenStack sur serveur dédié. Contrairement aux environnements cloud managés où le réseau est abstrait, sur un serveur bare-metal Hetzner, vous devez comprendre et configurer explicitement les couches réseau pour permettre à vos VMs d'accéder à Internet.

Hetzner propose plusieurs options réseau : l'IP principale du serveur, des IPs failover (floating IPs), et des vSwitch pour créer des réseaux privés entre serveurs. Pour OpenStack, la configuration la plus courante utilise l'IP principale pour le management et des IPs failover pour les floating IPs des instances. Comprendre cette architecture est essentiel pour éviter de perdre l'accès SSH à votre serveur.

Le réseau OpenStack via Neutron ajoutera une couche d'abstraction supplémentaire avec des bridges virtuels (OVS ou Linux Bridge). Cette superposition de réseaux virtuels sur le réseau physique Hetzner nécessite une planification minutieuse des plages d'adresses et des VLANs.

## Prérequis

- [[openstack-learning/00-prerequis/00-01-choix-serveur-hetzner]] - Serveur Hetzner commandé et livré

## Points à Apprendre

### [[Architecture réseau Hetzner]]
- IP principale et gateway par défaut
- MAC address et restrictions Hetzner
- Fonctionnement du routage Hetzner

### [[Configuration des IPs Failover]]
- Commande d'IPs supplémentaires
- Attribution via Robot/API
- Configuration sur l'hôte Linux

### [[vSwitch Hetzner]]
- Création de réseaux privés L2
- Connexion entre serveurs dédiés
- Intégration avec OpenStack provider networks

### [[Planification des sous-réseaux]]
- Réseau management OpenStack
- Réseau provider (externe)
- Réseaux tenant (internes)

## Architecture Réseau Typique

```mermaid
graph TB
    subgraph "Internet"
        INET[Internet]
    end

    subgraph "Hetzner Network"
        GW[Gateway Hetzner<br>xxx.xxx.xxx.1]
        MAIN_IP[IP Principale<br>xxx.xxx.xxx.100]
        FLOAT1[Floating IP 1<br>yyy.yyy.yyy.10]
        FLOAT2[Floating IP 2<br>yyy.yyy.yyy.11]
    end

    subgraph "Serveur Dédié"
        ETH0[eth0 / enp0s31f6]

        subgraph "OpenStack Neutron"
            BR_EX[br-ex<br>External Bridge]
            BR_INT[br-int<br>Integration Bridge]
        end

        subgraph "VMs OpenStack"
            VM1[VM 1<br>192.168.100.10]
            VM2[VM 2<br>192.168.100.11]
        end
    end

    INET --> GW
    GW --> MAIN_IP
    GW --> FLOAT1
    GW --> FLOAT2

    MAIN_IP --> ETH0
    FLOAT1 -.->|NAT| VM1
    FLOAT2 -.->|NAT| VM2

    ETH0 --> BR_EX
    BR_EX --> BR_INT
    BR_INT --> VM1
    BR_INT --> VM2
```

## Configuration Netplan Recommandée

```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    # Interface principale
    enp0s31f6:  # Adapter au nom réel
      addresses:
        - xxx.xxx.xxx.100/32  # IP principale Hetzner
      routes:
        - to: default
          via: xxx.xxx.xxx.1  # Gateway Hetzner
          on-link: true
      nameservers:
        addresses:
          - 185.12.64.1      # DNS Hetzner
          - 185.12.64.2
```

## Commandes de Configuration

### Identifier les interfaces réseau

```bash
# Lister les interfaces
ip link show

# Voir la configuration actuelle
ip addr show

# Vérifier la route par défaut
ip route show default

# Tester la connectivité
ping -c 3 8.8.8.8
```

### Configurer une IP Failover

```bash
# Ajouter une IP failover (temporaire)
ip addr add yyy.yyy.yyy.10/32 dev enp0s31f6

# Vérifier
ip addr show enp0s31f6

# Route pour l'IP failover (si nécessaire)
ip route add yyy.yyy.yyy.10/32 dev enp0s31f6
```

### Utiliser l'API Hetzner Robot

```bash
# Lister les IPs failover
curl -u "$HETZNER_USER:$HETZNER_PASS" \
    https://robot-ws.your-server.de/failover

# Basculer une IP failover vers un autre serveur
curl -u "$HETZNER_USER:$HETZNER_PASS" \
    -X POST \
    -d "active_server_ip=xxx.xxx.xxx.100" \
    https://robot-ws.your-server.de/failover/yyy.yyy.yyy.10
```

### Créer un vSwitch (Robot Panel)

```bash
# Via API - Lister les vSwitch
curl -u "$HETZNER_USER:$HETZNER_PASS" \
    https://robot-ws.your-server.de/vswitch

# Créer un vSwitch
curl -u "$HETZNER_USER:$HETZNER_PASS" \
    -X POST \
    -d "name=openstack-private&vlan=4000" \
    https://robot-ws.your-server.de/vswitch
```

## Planification des Sous-réseaux

```mermaid
graph LR
    subgraph "Réseaux OpenStack"
        subgraph "External/Provider"
            EXT[Provider Network<br>IPs Failover Hetzner<br>Routé vers Internet]
        end

        subgraph "Internal/Tenant"
            MGMT[Management<br>10.0.0.0/24<br>API, Dashboard]
            TENANT1[Tenant Network 1<br>192.168.100.0/24]
            TENANT2[Tenant Network 2<br>192.168.101.0/24]
        end
    end

    EXT -->|Floating IP| TENANT1
    EXT -->|Floating IP| TENANT2
```

### Exemple de plan d'adressage

| Réseau | CIDR | Usage | VLAN |
|--------|------|-------|------|
| Management | 10.0.0.0/24 | Services OpenStack, API | - |
| Provider | IPs Failover | Accès externe VMs | - |
| Tenant default | 192.168.100.0/24 | Réseau par défaut VMs | 100 |
| Tenant K8s | 192.168.200.0/24 | Cluster Kubernetes | 200 |
| vSwitch private | 10.10.0.0/16 | Multi-serveur | 4000 |

## Erreurs Courantes à Éviter

| Erreur | Conséquence | Solution |
|--------|-------------|----------|
| Modifier la config réseau sans console KVM | Perte d'accès SSH définitive | Toujours garder une session console ouverte |
| Oublier `on-link: true` dans les routes | Pas de connectivité | Spécifier on-link pour gateway Hetzner |
| Utiliser l'IP principale comme floating | Conflit, perte de contrôle | Utiliser uniquement des IPs failover |
| Mauvaise MAC sur IP failover | Trafic bloqué par Hetzner | Vérifier la MAC virtuelle autorisée |
| Sous-réseaux qui se chevauchent | Routage incohérent | Planifier les CIDRs avant déploiement |

## Séquence de Configuration Sécurisée

```mermaid
sequenceDiagram
    participant Admin
    participant Robot
    participant Serveur
    participant Console

    Admin->>Robot: Commander IPs failover
    Robot-->>Admin: IPs attribuées

    Admin->>Console: Ouvrir console KVM (backup)
    Console-->>Admin: Console prête

    Admin->>Serveur: SSH - Backup config réseau
    Note over Serveur: cp /etc/netplan/*.yaml ~/backup/

    Admin->>Serveur: Appliquer nouvelle config
    Note over Serveur: netplan try --timeout 120

    alt Config OK
        Admin->>Serveur: Confirmer la config
    else Config KO
        Console->>Serveur: Restaurer via console
    end

    Admin->>Serveur: Tester connectivité
    Admin->>Robot: Vérifier statut IPs
```

## Configuration pour Kolla-Ansible

```yaml
# /etc/kolla/globals.yml - Section réseau
network_interface: "enp0s31f6"           # Interface management
neutron_external_interface: "enp0s31f6"  # Interface provider (peut être la même)
kolla_internal_vip_address: "10.0.0.254" # VIP interne (si HA)
kolla_external_vip_address: "xxx.xxx.xxx.100"  # VIP externe
```

## Ressources

- [Hetzner Network Docs](https://docs.hetzner.com/robot/dedicated-server/network/)
- [Hetzner Failover IPs](https://docs.hetzner.com/robot/dedicated-server/ip/failover/)
- [Hetzner vSwitch](https://docs.hetzner.com/robot/dedicated-server/network/vswitch/)
- [Netplan Documentation](https://netplan.io/reference)
- [OpenStack Neutron Networking](https://docs.openstack.org/neutron/latest/admin/intro-os-networking.html)

## Automatisation

### Script de configuration réseau avec API Hetzner

```bash
#!/bin/bash
set -euo pipefail

# Variables d'environnement requises
: "${HETZNER_USER:?Variable HETZNER_USER non définie}"
: "${HETZNER_PASS:?Variable HETZNER_PASS non définie}"
: "${MAIN_IP:?Variable MAIN_IP (IP principale du serveur) non définie}"
: "${GATEWAY:?Variable GATEWAY (Gateway Hetzner) non définie}"
: "${INTERFACE:?Variable INTERFACE (nom interface réseau, ex: enp0s31f6) non définie}"

ROBOT_API="https://robot-ws.your-server.de"
NETPLAN_FILE="/etc/netplan/01-netcfg.yaml"

echo "=== Configuration réseau automatique pour OpenStack ==="

# Backup de la configuration actuelle
if [ -f "${NETPLAN_FILE}" ]; then
    cp "${NETPLAN_FILE}" "${NETPLAN_FILE}.backup.$(date +%Y%m%d-%H%M%S)"
    echo "Backup créé: ${NETPLAN_FILE}.backup.*"
fi

# Générer la configuration netplan
cat > "${NETPLAN_FILE}" << EOF
network:
  version: 2
  renderer: networkd
  ethernets:
    ${INTERFACE}:
      addresses:
        - ${MAIN_IP}/32
      routes:
        - to: default
          via: ${GATEWAY}
          on-link: true
      nameservers:
        addresses:
          - 185.12.64.1
          - 185.12.64.2
EOF

echo "Configuration netplan générée: ${NETPLAN_FILE}"

# Lister les IPs failover disponibles
echo ""
echo "=== IPs Failover disponibles ==="
FAILOVER_IPS=$(curl -s -u "${HETZNER_USER}:${HETZNER_PASS}" \
    "${ROBOT_API}/failover" \
    | jq -r '.[] | "\(.failover_ip) -> \(.active_server_ip // "Non assignée")"')

echo "${FAILOVER_IPS}"

# Test de la configuration (timeout 60s)
echo ""
echo "Test de la configuration réseau (60s timeout)..."
echo "ATTENTION: Assurez-vous d'avoir accès à la console KVM en cas d'échec!"
netplan try --timeout 60

echo ""
echo "Configuration réseau appliquée avec succès!"
```

> **PRA** : Ce script peut être exécuté pour configurer automatiquement le réseau de base avec netplan et lister les IPs failover disponibles via l'API Robot. Toujours tester avec `netplan try` avant application définitive.

## Checkpoint

- [ ] Je sais identifier l'IP principale et les IPs failover de mon serveur
- [ ] Je comprends la différence entre IP principale et floating IPs pour OpenStack
- [ ] J'ai configuré netplan avec `on-link: true` pour le gateway Hetzner
- [ ] J'ai testé `netplan try` avant d'appliquer définitivement ma configuration
- [ ] Je sais utiliser l'API Robot pour gérer les IPs failover

---

**Prochaine étape** : [[openstack-learning/00-prerequis/00-03-preparation-os-base]]
