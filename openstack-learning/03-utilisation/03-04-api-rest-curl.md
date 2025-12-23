# API REST OpenStack avec cURL

## Introduction

Interagir directement avec les APIs REST OpenStack via cURL ou des clients HTTP est utile pour le debugging avancé, l'intégration avec des outils qui n'ont pas de SDK OpenStack, ou simplement pour comprendre comment les services communiquent entre eux. Chaque action du CLI correspond à un ou plusieurs appels REST sous-jacents.

Toute interaction commence par obtenir un token Keystone en envoyant vos credentials à l'endpoint d'authentification. Ce token est ensuite inclus dans l'header `X-Auth-Token` de toutes les requêtes suivantes. Le token a une durée de vie limitée (typiquement 1 heure) et doit être renouvelé.

Cette documentation couvre l'authentification, les appels aux principaux services, et des patterns utiles pour l'automatisation via curl.

## Prérequis

Avant de commencer ce module, vous devez avoir :
- [[openstack-learning/03-utilisation/03-01-openstackclient-installation|Client OpenStack configuré]] avec accès à l'environnement
- [[openstack-learning/01-concepts/01-03-keystone-identite|Compréhension de Keystone]] et du fonctionnement des tokens
- Connaissance de base de HTTP/REST et JSON
- Outils `curl` et `jq` installés sur votre poste

## Points à Apprendre

### [[Authentification Keystone]]
- Obtenir un token
- Scopé vs non-scopé
- Catalogue de services

### [[Appels aux services]]
- Nova (compute)
- Neutron (network)
- Glance (images)
- Cinder (volumes)

### [[Patterns et bonnes pratiques]]
- Variables réutilisables
- Gestion des erreurs
- Scripts

## Authentification

### Obtenir un Token

```bash
# Variables de configuration
KEYSTONE_URL="http://keystone.example.com:5000"
USERNAME="admin"
PASSWORD="adminpassword"
PROJECT="admin"
DOMAIN="Default"

# Requête d'authentification
curl -s -X POST "${KEYSTONE_URL}/v3/auth/tokens" \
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
  }" \
  -D - -o /tmp/auth_response.json 2>/dev/null

# Extraire le token du header X-Subject-Token
TOKEN=$(grep -i "X-Subject-Token" /tmp/auth_response.json | awk '{print $2}' | tr -d '\r')
echo "Token: ${TOKEN:0:50}..."

# Extraire les endpoints du catalogue
cat /tmp/auth_response.json | jq '.token.catalog'
```

### Script d'Authentification Réutilisable

```bash
#!/bin/bash
# openstack-auth.sh

KEYSTONE_URL="${OS_AUTH_URL:-http://localhost:5000}"

get_token() {
    local response=$(curl -si -X POST "${KEYSTONE_URL}/v3/auth/tokens" \
        -H "Content-Type: application/json" \
        -d "{
            \"auth\": {
                \"identity\": {
                    \"methods\": [\"password\"],
                    \"password\": {
                        \"user\": {
                            \"name\": \"${OS_USERNAME}\",
                            \"domain\": {\"name\": \"${OS_USER_DOMAIN_NAME:-Default}\"},
                            \"password\": \"${OS_PASSWORD}\"
                        }
                    }
                },
                \"scope\": {
                    \"project\": {
                        \"name\": \"${OS_PROJECT_NAME}\",
                        \"domain\": {\"name\": \"${OS_PROJECT_DOMAIN_NAME:-Default}\"}
                    }
                }
            }
        }" 2>/dev/null)

    echo "$response" | grep -i "x-subject-token" | awk '{print $2}' | tr -d '\r'
}

# Utilisation
source /etc/kolla/admin-openrc.sh
export OS_TOKEN=$(get_token)
echo "Token: ${OS_TOKEN:0:50}..."
```

## Endpoints des Services

### Récupérer les Endpoints

```bash
# Depuis le catalogue dans la réponse d'auth
NOVA_URL=$(cat /tmp/auth_response.json | jq -r '.token.catalog[] | select(.name=="nova") | .endpoints[] | select(.interface=="public") | .url')
NEUTRON_URL=$(cat /tmp/auth_response.json | jq -r '.token.catalog[] | select(.name=="neutron") | .endpoints[] | select(.interface=="public") | .url')
GLANCE_URL=$(cat /tmp/auth_response.json | jq -r '.token.catalog[] | select(.name=="glance") | .endpoints[] | select(.interface=="public") | .url')
CINDER_URL=$(cat /tmp/auth_response.json | jq -r '.token.catalog[] | select(.name=="cinderv3") | .endpoints[] | select(.interface=="public") | .url')

echo "Nova: $NOVA_URL"
echo "Neutron: $NEUTRON_URL"
echo "Glance: $GLANCE_URL"
echo "Cinder: $CINDER_URL"
```

## Nova API (Compute)

### Lister les Serveurs

```bash
# Liste simple
curl -s -X GET "${NOVA_URL}/servers" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.servers[] | {id, name}'

# Liste détaillée
curl -s -X GET "${NOVA_URL}/servers/detail" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.servers[] | {name, status, addresses}'

# Filtrer par statut
curl -s -X GET "${NOVA_URL}/servers/detail?status=ACTIVE" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.servers[].name'
```

### Créer un Serveur

```bash
# Récupérer les IDs nécessaires
IMAGE_ID=$(curl -s "${GLANCE_URL}/v2/images" -H "X-Auth-Token: ${TOKEN}" | jq -r '.images[] | select(.name=="ubuntu-22.04") | .id')
FLAVOR_ID=$(curl -s "${NOVA_URL}/flavors" -H "X-Auth-Token: ${TOKEN}" | jq -r '.flavors[] | select(.name=="m1.small") | .id')
NETWORK_ID=$(curl -s "${NEUTRON_URL}/v2.0/networks" -H "X-Auth-Token: ${TOKEN}" | jq -r '.networks[] | select(.name=="private-net") | .id')

# Créer le serveur
curl -s -X POST "${NOVA_URL}/servers" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"server\": {
      \"name\": \"api-test-server\",
      \"imageRef\": \"${IMAGE_ID}\",
      \"flavorRef\": \"${FLAVOR_ID}\",
      \"networks\": [{\"uuid\": \"${NETWORK_ID}\"}],
      \"key_name\": \"default-key\"
    }
  }" | jq '.'
```

### Actions sur un Serveur

```bash
SERVER_ID="abc123..."

# Arrêter
curl -s -X POST "${NOVA_URL}/servers/${SERVER_ID}/action" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"os-stop": null}'

# Démarrer
curl -s -X POST "${NOVA_URL}/servers/${SERVER_ID}/action" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"os-start": null}'

# Reboot
curl -s -X POST "${NOVA_URL}/servers/${SERVER_ID}/action" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"reboot": {"type": "SOFT"}}'

# Supprimer
curl -s -X DELETE "${NOVA_URL}/servers/${SERVER_ID}" \
  -H "X-Auth-Token: ${TOKEN}"
```

### Console VNC

```bash
curl -s -X POST "${NOVA_URL}/servers/${SERVER_ID}/action" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"os-getVNCConsole": {"type": "novnc"}}' | jq '.console.url'
```

## Neutron API (Network)

### Réseaux

```bash
# Lister les réseaux
curl -s -X GET "${NEUTRON_URL}/v2.0/networks" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.networks[] | {id, name, status}'

# Créer un réseau
curl -s -X POST "${NEUTRON_URL}/v2.0/networks" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "network": {
      "name": "api-test-network",
      "admin_state_up": true
    }
  }' | jq '.'
```

### Floating IPs

```bash
# Lister
curl -s -X GET "${NEUTRON_URL}/v2.0/floatingips" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.floatingips[] | {id, floating_ip_address, status}'

# Créer
EXTERNAL_NET_ID=$(curl -s "${NEUTRON_URL}/v2.0/networks?router:external=true" \
  -H "X-Auth-Token: ${TOKEN}" | jq -r '.networks[0].id')

curl -s -X POST "${NEUTRON_URL}/v2.0/floatingips" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"floatingip\": {
      \"floating_network_id\": \"${EXTERNAL_NET_ID}\"
    }
  }" | jq '.'

# Associer à un port
PORT_ID="..."
FLOATINGIP_ID="..."

curl -s -X PUT "${NEUTRON_URL}/v2.0/floatingips/${FLOATINGIP_ID}" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"floatingip\": {
      \"port_id\": \"${PORT_ID}\"
    }
  }" | jq '.'
```

### Security Groups

```bash
# Lister
curl -s -X GET "${NEUTRON_URL}/v2.0/security-groups" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.security_groups[] | {id, name}'

# Ajouter une règle
SG_ID="..."
curl -s -X POST "${NEUTRON_URL}/v2.0/security-group-rules" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"security_group_rule\": {
      \"security_group_id\": \"${SG_ID}\",
      \"direction\": \"ingress\",
      \"protocol\": \"tcp\",
      \"port_range_min\": 22,
      \"port_range_max\": 22,
      \"remote_ip_prefix\": \"0.0.0.0/0\"
    }
  }" | jq '.'
```

## Glance API (Images)

```bash
# Lister les images
curl -s -X GET "${GLANCE_URL}/v2/images" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.images[] | {id, name, status, size}'

# Détails d'une image
IMAGE_ID="..."
curl -s -X GET "${GLANCE_URL}/v2/images/${IMAGE_ID}" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.'

# Créer une image (metadata)
curl -s -X POST "${GLANCE_URL}/v2/images" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "api-test-image",
    "container_format": "bare",
    "disk_format": "qcow2",
    "visibility": "private"
  }' | jq '.'

# Upload des données de l'image
curl -X PUT "${GLANCE_URL}/v2/images/${NEW_IMAGE_ID}/file" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @image.qcow2
```

## Cinder API (Volumes)

```bash
# Lister les volumes
curl -s -X GET "${CINDER_URL}/volumes/detail" \
  -H "X-Auth-Token: ${TOKEN}" | jq '.volumes[] | {id, name, status, size}'

# Créer un volume
curl -s -X POST "${CINDER_URL}/volumes" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "volume": {
      "name": "api-test-volume",
      "size": 10
    }
  }' | jq '.'

# Attacher à un serveur
VOLUME_ID="..."
SERVER_ID="..."
curl -s -X POST "${NOVA_URL}/servers/${SERVER_ID}/os-volume_attachments" \
  -H "X-Auth-Token: ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"volumeAttachment\": {
      \"volumeId\": \"${VOLUME_ID}\"
    }
  }" | jq '.'
```

## Script Complet

```bash
#!/bin/bash
# openstack-api.sh - Wrapper pour appels API

# Configuration
KEYSTONE_URL="${OS_AUTH_URL:-http://localhost:5000}"
TOKEN=""

# Fonction d'authentification
authenticate() {
    local response=$(curl -si -X POST "${KEYSTONE_URL}/v3/auth/tokens" \
        -H "Content-Type: application/json" \
        -d "{
            \"auth\": {
                \"identity\": {
                    \"methods\": [\"password\"],
                    \"password\": {
                        \"user\": {
                            \"name\": \"${OS_USERNAME}\",
                            \"domain\": {\"name\": \"${OS_USER_DOMAIN_NAME:-Default}\"},
                            \"password\": \"${OS_PASSWORD}\"
                        }
                    }
                },
                \"scope\": {
                    \"project\": {
                        \"name\": \"${OS_PROJECT_NAME}\",
                        \"domain\": {\"name\": \"${OS_PROJECT_DOMAIN_NAME:-Default}\"}
                    }
                }
            }
        }" 2>/dev/null)

    TOKEN=$(echo "$response" | grep -i "x-subject-token" | awk '{print $2}' | tr -d '\r')

    # Extraire les endpoints
    local body=$(echo "$response" | sed -n '/^{/,$p')
    NOVA_URL=$(echo "$body" | jq -r '.token.catalog[] | select(.name=="nova") | .endpoints[] | select(.interface=="public") | .url')
    NEUTRON_URL=$(echo "$body" | jq -r '.token.catalog[] | select(.name=="neutron") | .endpoints[] | select(.interface=="public") | .url')
}

# Fonction API générique
api_call() {
    local method=$1
    local url=$2
    local data=$3

    if [ -z "$TOKEN" ]; then
        authenticate
    fi

    if [ -n "$data" ]; then
        curl -s -X "$method" "$url" \
            -H "X-Auth-Token: ${TOKEN}" \
            -H "Content-Type: application/json" \
            -d "$data"
    else
        curl -s -X "$method" "$url" \
            -H "X-Auth-Token: ${TOKEN}"
    fi
}

# Commandes
case "$1" in
    auth)
        source /etc/kolla/admin-openrc.sh
        authenticate
        echo "Token: ${TOKEN:0:50}..."
        ;;
    servers)
        source /etc/kolla/admin-openrc.sh
        authenticate
        api_call GET "${NOVA_URL}/servers/detail" | jq '.servers[] | {name, status}'
        ;;
    *)
        echo "Usage: $0 {auth|servers}"
        ;;
esac
```

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Savez obtenir un token d'authentification Keystone via curl
- [ ] Comprenez la structure des requêtes API (headers, body JSON)
- [ ] Avez réussi à lister des ressources (servers, networks) via l'API
- [ ] Avez créé au moins une ressource (serveur ou réseau) en utilisant curl
- [ ] Comprenez comment extraire et utiliser les endpoints du catalogue de services

## Ressources

- [Keystone API Reference](https://docs.openstack.org/api-ref/identity/v3/)
- [Nova API Reference](https://docs.openstack.org/api-ref/compute/)
- [Neutron API Reference](https://docs.openstack.org/api-ref/network/)
- [Glance API Reference](https://docs.openstack.org/api-ref/image/)
- [Cinder API Reference](https://docs.openstack.org/api-ref/block-storage/)

## Automatisation

### Script bash : Wrapper curl complet pour OpenStack

```bash
#!/bin/bash
set -euo pipefail

# Wrapper curl pour API REST OpenStack
# Usage: source openstack-api.sh && os_api <method> <service> <path> [data]

KEYSTONE_URL="${OS_AUTH_URL:-http://localhost:5000}"
TOKEN=""
TOKEN_EXPIRES=""
SERVICE_CATALOG=""

# Authentification et récupération du token
os_authenticate() {
    echo "Authenticating..." >&2

    local response=$(mktemp)
    local headers=$(mktemp)

    curl -si -X POST "${KEYSTONE_URL}/v3/auth/tokens" \
        -H "Content-Type: application/json" \
        -d "{
            \"auth\": {
                \"identity\": {
                    \"methods\": [\"password\"],
                    \"password\": {
                        \"user\": {
                            \"name\": \"${OS_USERNAME}\",
                            \"domain\": {\"name\": \"${OS_USER_DOMAIN_NAME:-Default}\"},
                            \"password\": \"${OS_PASSWORD}\"
                        }
                    }
                },
                \"scope\": {
                    \"project\": {
                        \"name\": \"${OS_PROJECT_NAME}\",
                        \"domain\": {\"name\": \"${OS_PROJECT_DOMAIN_NAME:-Default}\"}
                    }
                }
            }
        }" > "$headers" 2>/dev/null

    # Extraire le token
    TOKEN=$(grep -i "x-subject-token" "$headers" | awk '{print $2}' | tr -d '\r')

    # Extraire le catalogue
    SERVICE_CATALOG=$(sed -n '/^{/,$p' "$headers")

    rm -f "$headers" "$response"

    if [ -z "$TOKEN" ]; then
        echo "Authentication failed" >&2
        return 1
    fi

    echo "Authenticated successfully" >&2
}

# Obtenir l'endpoint d'un service
os_get_endpoint() {
    local service=$1
    local interface=${2:-public}

    if [ -z "$SERVICE_CATALOG" ]; then
        os_authenticate
    fi

    echo "$SERVICE_CATALOG" | jq -r \
        ".token.catalog[] | select(.name==\"$service\") | .endpoints[] | select(.interface==\"$interface\") | .url"
}

# Appel API générique
os_api() {
    local method=$1
    local service=$2
    local path=$3
    local data=${4:-}

    # Authentifier si besoin
    if [ -z "$TOKEN" ]; then
        os_authenticate
    fi

    # Obtenir l'endpoint
    local endpoint=$(os_get_endpoint "$service")

    if [ -z "$endpoint" ]; then
        echo "Service $service not found" >&2
        return 1
    fi

    # Construire l'URL
    local url="${endpoint}${path}"

    # Exécuter la requête
    if [ -n "$data" ]; then
        curl -s -X "$method" "$url" \
            -H "X-Auth-Token: $TOKEN" \
            -H "Content-Type: application/json" \
            -d "$data" | jq '.'
    else
        curl -s -X "$method" "$url" \
            -H "X-Auth-Token: $TOKEN" | jq '.'
    fi
}

# Fonctions utilitaires spécifiques

# Nova: Lister les serveurs
os_servers_list() {
    os_api GET nova "/servers/detail"
}

# Nova: Créer un serveur
os_server_create() {
    local name=$1
    local image_id=$2
    local flavor_id=$3
    local network_id=$4

    local data="{
        \"server\": {
            \"name\": \"$name\",
            \"imageRef\": \"$image_id\",
            \"flavorRef\": \"$flavor_id\",
            \"networks\": [{\"uuid\": \"$network_id\"}]
        }
    }"

    os_api POST nova "/servers" "$data"
}

# Nova: Supprimer un serveur
os_server_delete() {
    local server_id=$1
    os_api DELETE nova "/servers/$server_id"
}

# Neutron: Lister les réseaux
os_networks_list() {
    os_api GET neutron "/v2.0/networks"
}

# Neutron: Créer un floating IP
os_floatingip_create() {
    local network_id=$1

    local data="{
        \"floatingip\": {
            \"floating_network_id\": \"$network_id\"
        }
    }"

    os_api POST neutron "/v2.0/floatingips" "$data"
}

# Glance: Lister les images
os_images_list() {
    os_api GET glance "/v2/images"
}

# Cinder: Lister les volumes
os_volumes_list() {
    os_api GET cinderv3 "/volumes/detail"
}

# Script de démonstration
if [ "${BASH_SOURCE[0]}" = "${0}" ]; then
    # Charger les credentials
    source "${OPENRC_FILE:-/etc/kolla/admin-openrc.sh}"

    echo "=== OpenStack API Demo ==="

    # Authentifier
    os_authenticate

    echo -e "\n=== Servers ==="
    os_servers_list | jq '.servers[] | {name, status, id}'

    echo -e "\n=== Networks ==="
    os_networks_list | jq '.networks[] | {name, id, status}'

    echo -e "\n=== Images ==="
    os_images_list | jq '.images[] | {name, id, status}'
fi
```

### Script Python : Client API REST avec requests

```python
#!/usr/bin/env python3
"""
Client API REST OpenStack avec requests
"""
import os
import requests
from typing import Dict, Optional
import json

class OpenStackAPI:
    """Client API REST pour OpenStack"""

    def __init__(self, auth_url: str, username: str, password: str,
                 project_name: str, user_domain: str = 'Default',
                 project_domain: str = 'Default'):
        self.auth_url = auth_url
        self.username = username
        self.password = password
        self.project_name = project_name
        self.user_domain = user_domain
        self.project_domain = project_domain

        self.token: Optional[str] = None
        self.catalog: Dict = {}

    def authenticate(self):
        """Obtenir un token Keystone"""
        url = f"{self.auth_url}/v3/auth/tokens"

        data = {
            "auth": {
                "identity": {
                    "methods": ["password"],
                    "password": {
                        "user": {
                            "name": self.username,
                            "domain": {"name": self.user_domain},
                            "password": self.password
                        }
                    }
                },
                "scope": {
                    "project": {
                        "name": self.project_name,
                        "domain": {"name": self.project_domain}
                    }
                }
            }
        }

        response = requests.post(url, json=data)
        response.raise_for_status()

        self.token = response.headers['X-Subject-Token']
        self.catalog = response.json()['token']['catalog']

        print(f"✅ Authenticated as {self.username}")

    def get_endpoint(self, service_name: str, interface: str = 'public') -> str:
        """Récupérer l'endpoint d'un service"""
        for service in self.catalog:
            if service['name'] == service_name:
                for endpoint in service['endpoints']:
                    if endpoint['interface'] == interface:
                        return endpoint['url']

        raise ValueError(f"Service {service_name} not found")

    def request(self, method: str, service: str, path: str, data: Optional[Dict] = None) -> Dict:
        """Exécuter une requête API"""
        if not self.token:
            self.authenticate()

        endpoint = self.get_endpoint(service)
        url = f"{endpoint}{path}"

        headers = {
            'X-Auth-Token': self.token,
            'Content-Type': 'application/json'
        }

        response = requests.request(method, url, headers=headers, json=data)
        response.raise_for_status()

        if response.text:
            return response.json()
        return {}

    # Méthodes Nova
    def list_servers(self):
        """Lister les serveurs"""
        return self.request('GET', 'nova', '/servers/detail')

    def create_server(self, name: str, image_id: str, flavor_id: str, network_id: str):
        """Créer un serveur"""
        data = {
            "server": {
                "name": name,
                "imageRef": image_id,
                "flavorRef": flavor_id,
                "networks": [{"uuid": network_id}]
            }
        }
        return self.request('POST', 'nova', '/servers', data)

    def delete_server(self, server_id: str):
        """Supprimer un serveur"""
        return self.request('DELETE', 'nova', f'/servers/{server_id}')

    # Méthodes Neutron
    def list_networks(self):
        """Lister les réseaux"""
        return self.request('GET', 'neutron', '/v2.0/networks')

    def create_floatingip(self, network_id: str):
        """Créer une floating IP"""
        data = {
            "floatingip": {
                "floating_network_id": network_id
            }
        }
        return self.request('POST', 'neutron', '/v2.0/floatingips', data)

    # Méthodes Glance
    def list_images(self):
        """Lister les images"""
        return self.request('GET', 'glance', '/v2/images')

def main():
    """Exemple d'utilisation"""
    # Charger depuis variables d'environnement
    api = OpenStackAPI(
        auth_url=os.getenv('OS_AUTH_URL', 'http://localhost:5000'),
        username=os.getenv('OS_USERNAME', 'admin'),
        password=os.getenv('OS_PASSWORD'),
        project_name=os.getenv('OS_PROJECT_NAME', 'admin')
    )

    # Authentifier
    api.authenticate()

    # Lister les serveurs
    print("\n=== Servers ===")
    servers = api.list_servers()
    for server in servers.get('servers', []):
        print(f"  - {server['name']}: {server['status']}")

    # Lister les réseaux
    print("\n=== Networks ===")
    networks = api.list_networks()
    for network in networks.get('networks', []):
        print(f"  - {network['name']}: {network['id']}")

    # Lister les images
    print("\n=== Images ===")
    images = api.list_images()
    for image in images.get('images', []):
        print(f"  - {image['name']}: {image['status']}")

if __name__ == '__main__':
    main()
```

> **PRA** : Ces scripts permettent d'interagir directement avec l'API REST OpenStack via curl ou Python requests, utile pour le debugging ou l'intégration avec des systèmes tiers.

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Savez obtenir un token d'authentification Keystone via curl
- [ ] Comprenez la structure des requêtes API (headers, body JSON)
- [ ] Avez réussi à lister des ressources (servers, networks) via l'API
- [ ] Avez créé au moins une ressource (serveur ou réseau) en utilisant curl
- [ ] Comprenez comment extraire et utiliser les endpoints du catalogue de services

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-05-sdk-python-openstacksdk]]
