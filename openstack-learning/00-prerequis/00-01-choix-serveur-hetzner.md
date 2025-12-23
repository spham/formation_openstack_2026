# Choix du Serveur Hetzner pour OpenStack

## Introduction

Le choix du serveur dédié est une décision fondamentale qui conditionnera les performances et les capacités de votre infrastructure OpenStack. Hetzner propose une gamme de serveurs dédiés offrant un excellent rapport qualité-prix, particulièrement adaptés aux déploiements OpenStack en production ou en environnement de développement.

OpenStack est une plateforme gourmande en ressources, notamment en RAM et en CPU, car elle exécute de nombreux services conteneurisés (avec Kolla-Ansible) et doit également supporter la virtualisation des workloads. Un dimensionnement insuffisant entraînera des performances dégradées, des erreurs de scheduling Nova, et une expérience utilisateur frustrante.

Pour un déploiement "all-in-one" (tous les services sur une seule machine), il faut anticiper les besoins du control plane OpenStack lui-même, plus les ressources nécessaires aux VMs que vous créerez. Le ratio recommandé est de réserver environ 30-40% des ressources pour OpenStack et le reste pour les workloads.

## Prérequis

- Aucun - c'est le premier module de la formation

## Points à Apprendre

### [[Comparatif des gammes Hetzner]]
- Gamme AX : serveurs AMD Ryzen (meilleur rapport prix/performance)
- Gamme EX : serveurs Intel Xeon (compatibilité maximale)
- Différences entre NVMe et HDD pour le stockage

### [[Dimensionnement RAM pour OpenStack]]
- Minimum 32 GB pour un lab fonctionnel
- 64 GB recommandé pour production light
- 128 GB pour multi-tenant ou clusters K8s

### [[Dimensionnement CPU]]
- Importance du nombre de cores vs fréquence
- Impact sur le scheduler Nova et l'overcommit
- Considérations pour la nested virtualization

### [[Stratégie de stockage]]
- NVMe vs SSD vs HDD
- Configuration RAID logiciel vs matériel
- Séparation système/données/volumes Cinder

## Comparatif des Serveurs Recommandés

| Serveur | CPU | RAM | Stockage | Prix/mois | Cas d'usage |
|---------|-----|-----|----------|-----------|-------------|
| AX41-NVMe | AMD Ryzen 5 3600 (6c/12t) | 64 GB | 2x512 GB NVMe | ~45€ | Lab/Dev |
| AX52 | AMD Ryzen 7 5700X (8c/16t) | 64 GB | 2x1 TB NVMe | ~75€ | Production light |
| AX102 | AMD Ryzen 9 5950X (16c/32t) | 128 GB | 2x1.92 TB NVMe | ~130€ | Production |

## Diagramme de Décision

```mermaid
flowchart TD
    A[Besoin OpenStack] --> B{Quel usage ?}
    B -->|Lab/Apprentissage| C[AX41-NVMe]
    B -->|Dev/Test| D{Budget ?}
    B -->|Production| E{Nombre de VMs ?}

    D -->|< 50€| C
    D -->|50-80€| F[AX52]

    E -->|< 10 VMs| F
    E -->|10-30 VMs| G[AX102]
    E -->|> 30 VMs| H[Multi-node setup]

    C --> I[64GB RAM suffisant]
    F --> J[Bon compromis]
    G --> K[Headroom confortable]
    H --> L[Plusieurs AX52/AX102]
```

## Commandes Utiles

### Vérifier les spécifications après livraison

```bash
# Informations CPU
lscpu | grep -E "Model name|Core|Thread|CPU\(s\)"

# Mémoire totale
free -h

# Disques disponibles
lsblk -d -o NAME,SIZE,MODEL,ROTA

# Test rapide des performances disque
fio --name=random-write --ioengine=posixaio --rw=randwrite \
    --bs=4k --size=1g --numjobs=1 --runtime=60 --time_based
```

### Commander un serveur (Robot API)

```bash
# Lister les serveurs disponibles
curl -u "$HETZNER_USER:$HETZNER_PASS" \
    https://robot-ws.your-server.de/product

# Vérifier le statut d'un serveur
curl -u "$HETZNER_USER:$HETZNER_PASS" \
    https://robot-ws.your-server.de/server/$SERVER_IP
```

## Erreurs Courantes à Éviter

| Erreur | Conséquence | Solution |
|--------|-------------|----------|
| Sous-dimensionner la RAM (< 32 GB) | Services OOM, instances qui ne démarrent pas | Minimum 64 GB recommandé |
| Choisir HDD au lieu de NVMe | Latence élevée, boot lent des VMs | Toujours privilégier NVMe |
| Ignorer la bande passante | Bottleneck sur les images/volumes | Vérifier 1 Gbps minimum |
| Ne pas prévoir l'évolution | Devoir migrer rapidement | Prendre une marge de 30% |
| Oublier les IPs supplémentaires | Pas de floating IPs disponibles | Commander IPs failover |

## Calcul du Dimensionnement

```mermaid
graph LR
    subgraph "Ressources Totales (ex: AX52)"
        A[64 GB RAM<br>8 cores]
    end

    subgraph "Réservé OpenStack (~30%)"
        B[~20 GB RAM<br>2-3 cores]
    end

    subgraph "Disponible Workloads (~70%)"
        C[~44 GB RAM<br>5-6 cores]
    end

    A --> B
    A --> C

    subgraph "Exemples de VMs"
        D[10x small<br>2GB/1vCPU]
        E[4x medium<br>8GB/2vCPU]
        F[2x large<br>16GB/4vCPU]
    end

    C --> D
    C --> E
    C --> F
```

## Ressources

- [Hetzner Dedicated Servers](https://www.hetzner.com/dedicated-rootserver)
- [Hetzner Robot API](https://robot.your-server.de/doc/webservice/en.html)
- [OpenStack Hardware Requirements](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html#host-machine-requirements)

## Automatisation

### Script d'interrogation API Hetzner Robot

```bash
#!/bin/bash
set -euo pipefail

# Variables d'environnement requises
: "${HETZNER_USER:?Variable HETZNER_USER non définie}"
: "${HETZNER_PASS:?Variable HETZNER_PASS non définie}"

ROBOT_API="https://robot-ws.your-server.de"

echo "=== Serveurs disponibles à la commande ==="
curl -s -u "${HETZNER_USER}:${HETZNER_PASS}" \
    "${ROBOT_API}/product" \
    | jq -r '.[] | select(.name | contains("AX")) | "\(.name): \(.price.monthly.net)€/mois - RAM: \(.ram) - CPU: \(.cpu)"'

echo ""
echo "=== Serveurs actuellement loués ==="
curl -s -u "${HETZNER_USER}:${HETZNER_PASS}" \
    "${ROBOT_API}/server" \
    | jq -r '.[] | "IP: \(.server_ip) - \(.product) - Statut: \(.status) - Datacenter: \(.dc)"'

echo ""
echo "=== Détails d'un serveur spécifique ==="
if [ -n "${SERVER_IP:-}" ]; then
    curl -s -u "${HETZNER_USER}:${HETZNER_PASS}" \
        "${ROBOT_API}/server/${SERVER_IP}" \
        | jq '.'
else
    echo "Définir SERVER_IP pour voir les détails d'un serveur"
fi
```

> **PRA** : Ce script peut être exécuté pour lister les serveurs disponibles chez Hetzner et vérifier les serveurs actuellement loués. Utile pour automatiser le choix et le provisioning de serveurs.

## Checkpoint

- [ ] Je sais choisir le serveur Hetzner adapté à mon besoin (AX41/AX52/AX102)
- [ ] Je comprends le ratio ressources OpenStack vs workloads (30-40% / 60-70%)
- [ ] J'ai vérifié les spécifications de mon serveur avec `lscpu` et `free -h`
- [ ] Je comprends pourquoi NVMe est recommandé pour OpenStack

---

**Prochaine étape** : [[openstack-learning/00-prerequis/00-02-configuration-reseau-hetzner]]
