# Placement - Service de Gestion des Ressources

## Introduction

Placement est un service relativement récent d'OpenStack (extrait de Nova) qui maintient un inventaire des ressources disponibles dans le cloud. Son rôle est de répondre à la question : "Où puis-je placer cette instance ?" en tenant compte des ressources disponibles (vCPU, RAM, disque) et des contraintes (traits, aggregates).

Avant Placement, Nova gérait lui-même l'inventaire des ressources, ce qui posait des problèmes de scalabilité et de cohérence dans les grands déploiements. Placement centralise cette fonction et permet à d'autres services (pas seulement Nova) de déclarer et consommer des ressources. Cyborg (accélérateurs) et Neutron (bandwidth) utilisent également Placement.

Quand vous voyez l'erreur "No valid host was found" lors de la création d'une instance, c'est souvent lié à Placement : soit les ressources ne sont pas correctement rapportées, soit les allocations sont corrompues, soit les traits/traits requis ne correspondent pas. Comprendre Placement est essentiel pour diagnostiquer ces problèmes.

## Prérequis

- [[01-concepts/01-04-nova-compute|Nova Compute]] - Intégration entre Nova et Placement pour le scheduling

## Points à Apprendre

### [[Resource Providers]]
- Compute nodes comme providers
- Inventaire (VCPU, MEMORY_MB, DISK_GB)
- Resource classes custom

### [[Allocations]]
- Claim et release de ressources
- Consumer (instance)
- Heal allocations

### [[Traits]]
- Capacités des providers
- Standard vs custom traits
- Required/forbidden traits

### [[Aggregates et Host Groups]]
- Groupement logique
- Availability zones
- Affinity/anti-affinity

## Architecture Placement

```mermaid
graph TB
    subgraph "Services Consommateurs"
        NOVA_SCHED[Nova Scheduler]
        CYBORG[Cyborg]
    end

    subgraph "Placement Service"
        API[Placement API<br>:8778]
        DB[(Placement DB)]
    end

    subgraph "Resource Providers"
        RP1[Compute Node 1<br>VCPU: 16<br>RAM: 64GB]
        RP2[Compute Node 2<br>VCPU: 32<br>RAM: 128GB]
        RP3[Shared Storage<br>DISK_GB: 10TB]
    end

    NOVA_SCHED --> API
    CYBORG --> API
    API --> DB

    RP1 -->|Rapporte| API
    RP2 -->|Rapporte| API
    RP3 -->|Rapporte| API
```

## Flux de Placement

```mermaid
sequenceDiagram
    participant NovaCompute as Nova Compute
    participant Placement
    participant NovaSched as Nova Scheduler
    participant NovaCond as Nova Conductor

    Note over NovaCompute,Placement: Enregistrement des ressources
    NovaCompute->>Placement: PUT /resource_providers/{uuid}
    NovaCompute->>Placement: PUT /resource_providers/{uuid}/inventories
    Placement-->>NovaCompute: OK

    Note over NovaSched,Placement: Création d'instance
    NovaCond->>NovaSched: select_destinations(resources)

    NovaSched->>Placement: GET /allocation_candidates
    Note right of NovaSched: resources=VCPU:2,MEMORY_MB:4096

    Placement->>Placement: Trouver providers valides
    Placement-->>NovaSched: Liste de candidats

    NovaSched->>NovaSched: Appliquer filtres Nova
    NovaSched->>Placement: PUT /allocations/{consumer}
    Note right of NovaSched: Claim resources

    Placement-->>NovaSched: Allocation créée
    NovaSched-->>NovaCond: compute_node_1 selected
```

## Commandes Essentielles

### Resource Providers

```bash
# Lister les resource providers
openstack resource provider list

# Détails d'un provider
openstack resource provider show <uuid>

# Inventaire d'un provider
openstack resource provider inventory list <uuid>

# Classes de ressources standard
# VCPU, MEMORY_MB, DISK_GB, VGPU, SRIOV_NET_VF, etc.
```

### Allocations

```bash
# Voir les allocations d'un consommateur (instance)
openstack resource provider allocation show <instance-uuid>

# Voir les allocations sur un provider
openstack resource provider usage show <provider-uuid>

# Supprimer des allocations orphelines
nova-manage placement heal_allocations --verbose
```

### Traits

```bash
# Lister tous les traits standards
openstack trait list

# Traits d'un provider
openstack resource provider trait list <uuid>

# Ajouter un trait
openstack resource provider trait set \
  --trait CUSTOM_SSD \
  --trait HW_CPU_X86_AVX2 \
  <provider-uuid>
```

### Aggregates

```bash
# Créer un aggregate
openstack aggregate create \
  --zone availability-zone-1 \
  fast-compute

# Ajouter un host à l'aggregate
openstack aggregate add host fast-compute compute-node-1

# Lister les aggregates
openstack aggregate list
```

## Inventaire et Resource Classes

```mermaid
graph LR
    subgraph "Resource Provider: compute-node-1"
        subgraph "Inventaire"
            VCPU[VCPU<br>Total: 16<br>Used: 4<br>Reserved: 2]
            RAM[MEMORY_MB<br>Total: 65536<br>Used: 16384<br>Reserved: 4096]
            DISK[DISK_GB<br>Total: 500<br>Used: 100<br>Reserved: 50]
        end

        subgraph "Traits"
            T1[HW_CPU_X86_AVX2]
            T2[COMPUTE_DEVICE_TAGGING]
            T3[CUSTOM_FAST_NETWORK]
        end
    end

    subgraph "Allocation: instance-xxx"
        A_VCPU[VCPU: 2]
        A_RAM[MEMORY_MB: 4096]
        A_DISK[DISK_GB: 20]
    end

    A_VCPU -->|Consume| VCPU
    A_RAM -->|Consume| RAM
    A_DISK -->|Consume| DISK
```

### Calcul de capacité

```python
# Capacité disponible = (total - reserved) * allocation_ratio - used
#
# Exemple avec overcommit CPU 4:1
# VCPU disponible = (16 - 2) * 4 - 4 = 52 vCPUs
```

## Configuration Nova pour Placement

```yaml
# /etc/kolla/config/nova.conf
[DEFAULT]
# Ratio d'overcommit (affecte l'inventaire rapporté)
cpu_allocation_ratio = 4.0
ram_allocation_ratio = 1.0
disk_allocation_ratio = 1.0

[placement]
# Connexion à Placement (géré par Kolla)
auth_url = http://keystone:5000
auth_type = password
project_name = service
username = placement
password = xxx
region_name = RegionOne
```

## Debugging "No valid host"

```mermaid
flowchart TD
    A[No valid host was found] --> B{Placement répond ?}
    B -->|Non| C[Vérifier service placement]
    B -->|Oui| D{Providers existent ?}

    D -->|Non| E[Nova compute ne rapporte pas]
    D -->|Oui| F{Inventaire suffisant ?}

    F -->|Non| G[Ressources épuisées<br>ou mal configurées]
    F -->|Oui| H{Traits correspondent ?}

    H -->|Non| I[Image/Flavor demande<br>trait absent]
    H -->|Oui| J{Allocations corrompues ?}

    J -->|Oui| K[nova-manage placement<br>heal_allocations]
    J -->|Non| L[Vérifier filtres Nova]

    C --> M[docker logs placement_api]
    E --> N[docker logs nova_compute]
    G --> O[openstack resource provider<br>inventory list]
    I --> P[openstack resource provider<br>trait list]
```

### Commandes de diagnostic

```bash
# 1. Vérifier que Placement répond
curl -s http://placement:8778/ | jq .

# 2. Lister les providers
openstack resource provider list

# 3. Voir l'inventaire
openstack resource provider inventory list <uuid>

# 4. Voir les usages
openstack resource provider usage show <uuid>

# 5. Voir les traits
openstack resource provider trait list <uuid>

# 6. Tester une allocation candidate
openstack allocation candidate list --resource VCPU=2 --resource MEMORY_MB=4096

# 7. Heal allocations
nova-manage placement heal_allocations --verbose
nova-manage placement sync_aggregates

# 8. Vérifier les compute services
openstack compute service list
```

## Traits Standards Courants

| Trait | Description |
|-------|-------------|
| HW_CPU_X86_64 | Architecture x86_64 |
| HW_CPU_X86_AVX2 | Support AVX2 |
| HW_CPU_X86_VMX | Nested virtualization Intel |
| HW_CPU_X86_SVM | Nested virtualization AMD |
| COMPUTE_TRUSTED_CERTS | Supporte certificats de confiance |
| COMPUTE_DEVICE_TAGGING | Supporte tagging des devices |
| STORAGE_DISK_SSD | Stockage SSD |
| CUSTOM_* | Traits personnalisés |

### Utilisation dans Flavors

```bash
# Créer un flavor nécessitant un trait
openstack flavor create \
  --vcpus 4 \
  --ram 8192 \
  --disk 40 \
  --property trait:HW_CPU_X86_AVX2=required \
  compute-optimized

# Trait interdit (ne pas scheduler sur)
openstack flavor set \
  --property trait:CUSTOM_MAINTENANCE=forbidden \
  m1.small
```

## Erreurs Courantes à Éviter

| Erreur | Cause | Solution |
|--------|-------|----------|
| No allocation candidates | Ressources insuffisantes | Vérifier inventaire/quotas |
| Provider not found | Nova compute down | Redémarrer nova-compute |
| Inventory conflicts | Mise à jour concurrente | Retry ou heal |
| Trait required but missing | Flavor/Image incompatible | Ajouter trait au provider |
| Stale allocations | Instance supprimée, allocation reste | heal_allocations |

## Ressources

- [Placement Documentation](https://docs.openstack.org/placement/latest/)
- [Placement API Reference](https://docs.openstack.org/api-ref/placement/)
- [Resource Provider Inventory](https://docs.openstack.org/nova/latest/admin/configuration/schedulers.html)
- [Standard Resource Classes](https://docs.openstack.org/os-resource-classes/latest/)
- [Standard Traits](https://docs.openstack.org/os-traits/latest/)

## Automatisation

### Script de vérification Placement

```bash
#!/bin/bash
set -euo pipefail

echo "==> Vérification de Placement (Resource Management)"

# Source credentials
source /etc/kolla/admin-openrc.sh

# Vérifier les resource providers
echo ""
echo "1. Resource Providers:"
openstack resource provider list -f table

PROVIDER_COUNT=$(openstack resource provider list -f value | wc -l)
echo "✓ ${PROVIDER_COUNT} resource provider(s)"

# Pour chaque provider, afficher l'inventaire
if [ "$PROVIDER_COUNT" -gt 0 ]; then
  echo ""
  echo "2. Inventaire détaillé par provider:"

  for provider_uuid in $(openstack resource provider list -f value -c uuid); do
    provider_name=$(openstack resource provider show "$provider_uuid" -f value -c name)
    echo ""
    echo "  Provider: $provider_name ($provider_uuid)"

    # Inventaire
    echo "  Inventaire:"
    openstack resource provider inventory list "$provider_uuid" -f table 2>/dev/null | sed 's/^/    /'

    # Usages
    echo "  Usage actuel:"
    openstack resource provider usage show "$provider_uuid" -f table 2>/dev/null | sed 's/^/    /'

    # Traits
    TRAIT_COUNT=$(openstack resource provider trait list "$provider_uuid" -f value 2>/dev/null | wc -l)
    echo "  Traits: $TRAIT_COUNT trait(s)"
  done
fi

# Vérifier les allocations
echo ""
echo "3. Test de recherche de candidats pour allocation:"
CANDIDATES=$(openstack allocation candidate list \
  --resource VCPU=2 \
  --resource MEMORY_MB=4096 \
  -f value 2>/dev/null | wc -l)

if [ "$CANDIDATES" -gt 0 ]; then
  echo "✓ $CANDIDATES candidat(s) disponible(s) pour VCPU=2, MEMORY_MB=4096"
else
  echo "⚠ Aucun candidat trouvé (ressources insuffisantes ou mal configurées)"
fi

# Vérifier la cohérence avec nova-manage
if command -v nova-manage &> /dev/null; then
  echo ""
  echo "4. Vérification de cohérence (nova-manage):"
  docker exec -it nova_conductor nova-manage placement heal_allocations --dry-run 2>/dev/null || \
    echo "  ⚠ Impossible d'exécuter nova-manage placement"
fi

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Placement: ${PROVIDER_COUNT} provider(s), ${CANDIDATES} candidat(s) disponibles"
```

> **Note** : Ce script vérifie que les resource providers sont correctement enregistrés dans Placement, affiche leur inventaire et vérifie qu'il existe des candidats disponibles pour allouer des ressources.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je comprends le rôle de Placement dans le scheduling des instances
- [ ] Je sais lister les resource providers et consulter leur inventaire
- [ ] J'ai diagnostiqué une erreur "No valid host" en vérifiant Placement
- [ ] Je comprends le concept de traits et comment les utiliser dans les flavors
- [ ] J'ai exécuté nova-manage placement heal_allocations pour corriger des allocations

---

**Prochaine étape** : [[01-concepts/01-10-heat-orchestration|Heat - Service d'Orchestration]]
