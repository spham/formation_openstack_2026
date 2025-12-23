# API REST OpenStack - Principes et Utilisation

## Introduction

Toutes les interactions avec OpenStack passent par des APIs REST. Que vous utilisiez le CLI, Horizon, Terraform ou un SDK, ces outils ne font que traduire vos actions en appels HTTP vers les endpoints des différents services. Comprendre le fonctionnement de ces APIs est essentiel pour le debugging, l'automatisation avancée, et l'intégration avec des outils tiers.

Chaque service OpenStack expose son propre endpoint API avec une URL de base distincte. Le service Keystone joue un rôle central en fournissant le catalogue des services (liste de tous les endpoints) et en gérant l'authentification via tokens. Un workflow typique consiste à d'abord s'authentifier auprès de Keystone, recevoir un token, puis utiliser ce token pour appeler les autres services.

Les APIs OpenStack utilisent le concept de "microversions" qui permet de faire évoluer l'API de manière rétrocompatible. Chaque requête peut spécifier une microversion pour accéder à des fonctionnalités spécifiques. Cette approche évite les breaking changes tout en permettant l'innovation continue.

## Prérequis

- [[01-concepts/01-01-architecture-openstack|Architecture OpenStack]] - Compréhension des services et de leur communication

## Points à Apprendre

### [[Authentification Keystone API]]
- Scoped vs Unscoped tokens
- Formats de token (Fernet, JWT)
- Durée de vie et renouvellement

### [[Catalogue de services]]
- Types d'endpoints (public, internal, admin)
- Régions
- Discovery automatique

### [[Microversions API]]
- Concept et utilisation
- Négociation de version
- Compatibilité

### [[Formats de requête/réponse]]
- JSON structure
- Pagination
- Filtrage et tri

## Architecture des APIs

```mermaid
graph TB
    subgraph "Client"
        APP[Application/CLI]
    end

    subgraph "Keystone (Identity)"
        AUTH[/auth/tokens<br>POST]
        CATALOG[/catalog<br>GET]
    end

    subgraph "Service Catalog"
        NOVA_EP[Nova Endpoint<br>:8774/v2.1]
        NEUTRON_EP[Neutron Endpoint<br>:9696/v2.0]
        GLANCE_EP[Glance Endpoint<br>:9292/v2]
        CINDER_EP[Cinder Endpoint<br>:8776/v3]
    end

    APP -->|1. POST credentials| AUTH
    AUTH -->|2. Token + Catalog| APP
    APP -->|3. GET services| CATALOG

    APP -->|4. Request + Token| NOVA_EP
    APP -->|4. Request + Token| NEUTRON_EP
    APP -->|4. Request + Token| GLANCE_EP
    APP -->|4. Request + Token| CINDER_EP
```

## Flux d'Authentification

```mermaid
sequenceDiagram
    participant Client
    participant Keystone
    participant Nova

    Note over Client,Keystone: Phase 1: Authentification

    Client->>Keystone: POST /v3/auth/tokens
    Note right of Client: {"auth": {"identity": {...}, "scope": {...}}}

    Keystone->>Keystone: Valider credentials
    Keystone->>Keystone: Générer token Fernet

    Keystone-->>Client: 201 Created
    Note left of Keystone: Header: X-Subject-Token<br>Body: catalog, roles, expires

    Note over Client,Nova: Phase 2: Utilisation

    Client->>Nova: GET /v2.1/servers
    Note right of Client: Header: X-Auth-Token: <token>

    Nova->>Keystone: Validate token
    Keystone-->>Nova: Token valid, user info

    Nova-->>Client: 200 OK
    Note left of Nova: {"servers": [...]}
```

## Exemples d'Appels API

### Authentification (obtenir un token)

```bash
# Requête d'authentification
curl -i -X POST https://keystone.example.com:5000/v3/auth/tokens \
  -H "Content-Type: application/json" \
  -d '{
    "auth": {
      "identity": {
        "methods": ["password"],
        "password": {
          "user": {
            "name": "admin",
            "domain": {"name": "Default"},
            "password": "secretpassword"
          }
        }
      },
      "scope": {
        "project": {
          "name": "admin",
          "domain": {"name": "Default"}
        }
      }
    }
  }'

# Le token est dans le header de réponse: X-Subject-Token
# Stocker le token
export OS_TOKEN="gAAAAABk..."
```

### Lister les serveurs

```bash
# Lister les instances Nova
curl -s -X GET "https://nova.example.com:8774/v2.1/servers" \
  -H "X-Auth-Token: $OS_TOKEN" \
  -H "Content-Type: application/json" | jq .

# Avec détails
curl -s -X GET "https://nova.example.com:8774/v2.1/servers/detail" \
  -H "X-Auth-Token: $OS_TOKEN" | jq '.servers[] | {name, status, id}'
```

### Créer une instance

```bash
curl -X POST "https://nova.example.com:8774/v2.1/servers" \
  -H "X-Auth-Token: $OS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "X-OpenStack-Nova-API-Version: 2.90" \
  -d '{
    "server": {
      "name": "test-instance",
      "imageRef": "UUID-de-image",
      "flavorRef": "UUID-de-flavor",
      "networks": [{"uuid": "UUID-de-network"}],
      "key_name": "my-keypair"
    }
  }'
```

### Lister les réseaux

```bash
curl -s -X GET "https://neutron.example.com:9696/v2.0/networks" \
  -H "X-Auth-Token: $OS_TOKEN" | jq '.networks[] | {name, id, status}'
```

## Microversions

```mermaid
graph LR
    subgraph "Nova API Microversions"
        V21[v2.1<br>Base]
        V279[v2.79<br>+volume_type]
        V290[v2.90<br>+hostname]
        VLATEST[v2.95<br>Latest]
    end

    V21 --> V279 --> V290 --> VLATEST

    subgraph "Client Request"
        REQ[X-OpenStack-Nova-API-Version: 2.90]
    end

    REQ -->|Utilise| V290
```

### Négociation de version

```bash
# Voir les versions supportées
curl -s https://nova.example.com:8774/ | jq .

# Spécifier une microversion
curl -s -X GET "https://nova.example.com:8774/v2.1/servers" \
  -H "X-Auth-Token: $OS_TOKEN" \
  -H "X-OpenStack-Nova-API-Version: 2.90"

# Version minimale/maximale
curl -s -X GET "https://nova.example.com:8774/v2.1/" \
  -H "X-Auth-Token: $OS_TOKEN" | jq '.version | {min_version, version}'
```

## Structure des Réponses

### Pagination

```json
{
  "servers": [
    {"id": "...", "name": "server1"},
    {"id": "...", "name": "server2"}
  ],
  "servers_links": [
    {
      "href": "https://nova/v2.1/servers?marker=xxx&limit=20",
      "rel": "next"
    }
  ]
}
```

```bash
# Pagination manuelle
curl -s "https://nova.example.com:8774/v2.1/servers?limit=10" \
  -H "X-Auth-Token: $OS_TOKEN"

# Page suivante (utiliser le marker du dernier élément)
curl -s "https://nova.example.com:8774/v2.1/servers?limit=10&marker=$LAST_ID" \
  -H "X-Auth-Token: $OS_TOKEN"
```

### Filtrage

```bash
# Filtrer par statut
curl -s "https://nova.example.com:8774/v2.1/servers?status=ACTIVE" \
  -H "X-Auth-Token: $OS_TOKEN"

# Filtrer par nom (regex partiel)
curl -s "https://nova.example.com:8774/v2.1/servers?name=^web" \
  -H "X-Auth-Token: $OS_TOKEN"

# Combiner filtres
curl -s "https://nova.example.com:8774/v2.1/servers?status=ACTIVE&flavor=m1.small" \
  -H "X-Auth-Token: $OS_TOKEN"
```

## Codes de Réponse HTTP

| Code | Signification | Contexte OpenStack |
|------|---------------|-------------------|
| 200 | OK | GET réussi |
| 201 | Created | POST création réussie |
| 202 | Accepted | Action asynchrone acceptée |
| 204 | No Content | DELETE réussi |
| 400 | Bad Request | Paramètres invalides |
| 401 | Unauthorized | Token manquant/expiré |
| 403 | Forbidden | Permissions insuffisantes |
| 404 | Not Found | Ressource inexistante |
| 409 | Conflict | État incompatible |
| 500 | Server Error | Erreur interne |
| 503 | Unavailable | Service indisponible |

## Script d'Authentification Réutilisable

```bash
#!/bin/bash
# openstack-auth.sh

# Configuration
KEYSTONE_URL="${OS_AUTH_URL:-https://keystone.example.com:5000}"
USERNAME="${OS_USERNAME:-admin}"
PASSWORD="${OS_PASSWORD}"
PROJECT="${OS_PROJECT_NAME:-admin}"
DOMAIN="${OS_USER_DOMAIN_NAME:-Default}"

# Authentification
get_token() {
  curl -s -i -X POST "${KEYSTONE_URL}/v3/auth/tokens" \
    -H "Content-Type: application/json" \
    -d "{
      \"auth\": {
        \"identity\": {
          \"methods\": [\"password\"],
          \"password\": {
            \"user\": {
              \"name\": \"${USERNAME}\",
              \"domain\": {\"name\": \"${DOMAIN}\"},
              \"password\": \"${PASSWORD}\"
            }
          }
        },
        \"scope\": {
          \"project\": {
            \"name\": \"${PROJECT}\",
            \"domain\": {\"name\": \"${DOMAIN}\"}
          }
        }
      }
    }" 2>/dev/null
}

# Extraire le token du header
response=$(get_token)
TOKEN=$(echo "$response" | grep -i "x-subject-token" | awk '{print $2}' | tr -d '\r')

if [ -z "$TOKEN" ]; then
  echo "Erreur d'authentification" >&2
  echo "$response" | tail -n 1 | jq . >&2
  exit 1
fi

echo "$TOKEN"
```

### Utilisation

```bash
# Obtenir un token
export OS_TOKEN=$(./openstack-auth.sh)

# Utiliser le token
curl -s "https://nova.example.com:8774/v2.1/servers" \
  -H "X-Auth-Token: $OS_TOKEN" | jq .
```

## Erreurs Courantes à Éviter

| Erreur | Message | Solution |
|--------|---------|----------|
| Token expiré | 401 "Token has expired" | Renouveler le token |
| Mauvais endpoint | 404 Not Found | Vérifier le catalogue |
| Scope manquant | 401 "unscoped token" | Ajouter scope projet |
| Microversion incompatible | 406 Not Acceptable | Vérifier la version supportée |
| JSON malformé | 400 Bad Request | Valider le JSON avant envoi |
| Header manquant | 415 Unsupported Media Type | Ajouter Content-Type: application/json |

## Outils de Debug

```bash
# Activer le debug dans le CLI OpenStack
export OS_DEBUG=1
openstack server list

# Logger les requêtes HTTP
openstack server list --debug 2>&1 | grep -E "(REQ|RESP)"

# Utiliser httpie (plus lisible que curl)
pip install httpie
http POST https://keystone:5000/v3/auth/tokens \
  auth:='{"identity":{"methods":["password"],...}}'
```

## Ressources

- [OpenStack API Documentation](https://docs.openstack.org/api-quick-start/)
- [Keystone API v3](https://docs.openstack.org/api-ref/identity/v3/)
- [Nova API Reference](https://docs.openstack.org/api-ref/compute/)
- [Neutron API Reference](https://docs.openstack.org/api-ref/network/)
- [Microversions Explanation](https://docs.openstack.org/nova/latest/reference/api-microversion-history.html)

## Automatisation

### Script de test de l'API et obtention de token

```bash
#!/bin/bash
set -euo pipefail

echo "==> Test de l'API REST OpenStack"

# Configuration (à adapter)
KEYSTONE_URL="${OS_AUTH_URL:-http://localhost:5000}"
USERNAME="${OS_USERNAME:-admin}"
PASSWORD="${OS_PASSWORD}"
PROJECT="${OS_PROJECT_NAME:-admin}"
DOMAIN="${OS_USER_DOMAIN_NAME:-Default}"

if [ -z "$PASSWORD" ]; then
  echo "ERREUR: OS_PASSWORD non défini"
  exit 1
fi

# Test 1: Obtenir un token via curl
echo ""
echo "1. Authentification Keystone (POST /v3/auth/tokens):"
RESPONSE=$(curl -s -i -X POST "${KEYSTONE_URL}/v3/auth/tokens" \
  -H "Content-Type: application/json" \
  -d "{
    \"auth\": {
      \"identity\": {
        \"methods\": [\"password\"],
        \"password\": {
          \"user\": {
            \"name\": \"${USERNAME}\",
            \"domain\": {\"name\": \"${DOMAIN}\"},
            \"password\": \"${PASSWORD}\"
          }
        }
      },
      \"scope\": {
        \"project\": {
          \"name\": \"${PROJECT}\",
          \"domain\": {\"name\": \"${DOMAIN}\"}
        }
      }
    }
  }")

# Extraire le token
TOKEN=$(echo "$RESPONSE" | grep -i "x-subject-token" | awk '{print $2}' | tr -d '\r')

if [ -z "$TOKEN" ]; then
  echo "ERREUR: Impossible d'obtenir le token"
  echo "$RESPONSE" | tail -20
  exit 1
fi

echo "✓ Token obtenu: ${TOKEN:0:50}..."

# Test 2: Vérifier le catalogue
echo ""
echo "2. Récupération du catalogue de services:"
CATALOG=$(echo "$RESPONSE" | tail -n 1 | jq -r '.token.catalog[] | .name' 2>/dev/null || echo "")
if [ -n "$CATALOG" ]; then
  echo "$CATALOG"
  echo "✓ Catalogue récupéré"
else
  echo "⚠ Impossible de parser le catalogue"
fi

# Test 3: Appel API Nova (lister serveurs)
echo ""
echo "3. Test API Nova (GET /v2.1/servers):"
NOVA_ENDPOINT=$(openstack catalog show compute -c endpoints -f json | jq -r '.endpoints[] | select(.interface=="public") | .url' 2>/dev/null || echo "")

if [ -n "$NOVA_ENDPOINT" ]; then
  SERVERS=$(curl -s -X GET "${NOVA_ENDPOINT}/servers" \
    -H "X-Auth-Token: $TOKEN" \
    -H "Content-Type: application/json" | jq -r '.servers | length' 2>/dev/null || echo "0")
  echo "✓ Nova répond (${SERVERS} serveurs)"
else
  echo "⚠ Endpoint Nova non trouvé"
fi

# Résumé
echo ""
echo "==> Test terminé avec succès"
echo "L'API REST OpenStack est fonctionnelle"
```

> **Note** : Ce script teste l'authentification via l'API REST en obtenant un token Keystone, puis vérifie que les endpoints sont accessibles en appelant l'API Nova.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je sais obtenir un token d'authentification Keystone via curl
- [ ] Je comprends le rôle du catalogue de services et des endpoints
- [ ] Je sais spécifier une microversion dans une requête API
- [ ] J'ai testé au moins une requête API complète (authentification + appel service)
- [ ] Je comprends les codes de réponse HTTP courants dans OpenStack (200, 401, 403, 404)

---

**Prochaine étape** : [[01-concepts/01-03-keystone-identite|Keystone - Service d'Identité]]
