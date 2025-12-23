# Horizon - Dashboard Web

## Introduction

Horizon est l'interface web officielle d'OpenStack, offrant une alternative graphique au CLI pour les utilisateurs qui préfèrent un environnement visuel. C'est souvent le premier point de contact des nouveaux utilisateurs avec OpenStack, permettant de visualiser et gérer les ressources de manière intuitive.

Horizon est construit sur Django et fournit des tableaux de bord adaptés aux différents rôles : les utilisateurs standard gèrent leurs instances et réseaux dans leur projet, tandis que les administrateurs accèdent à des fonctionnalités supplémentaires comme la gestion des utilisateurs, quotas, et hyperviseurs. L'interface est extensible via des plugins pour les services additionnels.

Pour un DevOps/MLOps expérimenté, Horizon est surtout utile pour la visualisation rapide de l'état du cloud, le debugging visuel (topologie réseau, console VNC), et les opérations ponctuelles. L'automatisation via Terraform/Ansible reste préférable pour les opérations répétitives, mais Horizon complète bien ces outils.

## Prérequis

- [[01-concepts/01-03-keystone-identite|Keystone]] - Authentification et sélection de projet dans Horizon

## Points à Apprendre

### [[Accès et authentification]]
- URL et connexion
- Sélection de projet
- Changement de mot de passe

### [[Panneaux utilisateur]]
- Compute (instances, images, keypairs)
- Network (réseaux, routeurs, security groups)
- Volumes

### [[Panneaux administrateur]]
- Gestion des utilisateurs
- Hyperviseurs et services
- Quotas et flavors

### [[Customisation]]
- Thèmes et branding
- Plugins et panels
- Configuration

## Interface Horizon

```mermaid
graph TB
    subgraph "Horizon Dashboard"
        subgraph "Project (User View)"
            COMPUTE[Compute]
            NETWORK[Network]
            VOLUMES[Volumes]
            ORCHESTRATION[Orchestration]
        end

        subgraph "Admin View"
            ADM_COMPUTE[Compute Admin]
            ADM_NETWORK[Network Admin]
            ADM_SYSTEM[System Info]
            ADM_IDENTITY[Identity]
        end

        subgraph "Identity"
            PROJECTS[Projects]
            USERS[Users]
            GROUPS[Groups]
            ROLES[Roles]
        end
    end

    subgraph "Compute Panel"
        INSTANCES[Instances]
        IMAGES[Images]
        KEYPAIRS[Key Pairs]
        FLAVORS[Flavors]
    end

    subgraph "Network Panel"
        NETWORKS[Networks]
        ROUTERS[Routers]
        SEC_GROUPS[Security Groups]
        FLOATING[Floating IPs]
    end

    COMPUTE --> INSTANCES
    COMPUTE --> IMAGES
    COMPUTE --> KEYPAIRS
    NETWORK --> NETWORKS
    NETWORK --> ROUTERS
    NETWORK --> SEC_GROUPS
    NETWORK --> FLOATING
```

## Accès Initial

### URL et connexion

```bash
# URL typique après déploiement Kolla
# https://<VIP-or-IP>/

# Ou via HTTP si TLS non configuré
# http://<IP>:80/

# Récupérer le mot de passe admin (Kolla)
cat /etc/kolla/passwords.yml | grep keystone_admin
```

### Configuration du navigateur

```
URL: https://openstack.example.com/
Domain: Default
Username: admin
Password: <keystone_admin_password>
```

## Navigation Principale

### Panel Compute - Instances

```mermaid
graph LR
    subgraph "Actions Instance"
        CREATE[Créer Instance]
        CONSOLE[Console VNC]
        LOG[Voir Logs]
        SNAPSHOT[Créer Snapshot]
        RESIZE[Redimensionner]
        ACTIONS[Start/Stop/Reboot]
    end

    subgraph "Informations Affichées"
        NAME[Nom]
        STATUS[Status]
        NETWORK[IP Addresses]
        FLAVOR[Flavor]
        KEYPAIR[Key Pair]
        AGE[Age]
    end
```

### Création d'Instance via Horizon

1. **Project > Compute > Instances > Launch Instance**
2. **Details** : Nom, description, count
3. **Source** : Image ou Volume, taille du disque
4. **Flavor** : Sélection des ressources
5. **Networks** : Réseaux à connecter
6. **Security Groups** : Règles firewall
7. **Key Pair** : Clé SSH
8. **Configuration** : User data (cloud-init)

### Panel Network - Topologie

```mermaid
graph TB
    subgraph "Network Topology View"
        EXTERNAL[External Network<br>Public]
        ROUTER[Router]
        PRIVATE[Private Network<br>192.168.100.0/24]

        EXTERNAL --> ROUTER
        ROUTER --> PRIVATE

        subgraph "Instances"
            VM1[Web Server<br>.10]
            VM2[App Server<br>.11]
        end

        PRIVATE --> VM1
        PRIVATE --> VM2
    end
```

## Fonctionnalités Utiles

### Console VNC

```mermaid
sequenceDiagram
    participant Browser
    participant Horizon
    participant NoVNCProxy
    participant Compute
    participant VM

    Browser->>Horizon: Demander console
    Horizon->>NoVNCProxy: Obtenir URL console

    NoVNCProxy->>Compute: Connexion VNC
    Compute->>VM: Accès framebuffer

    NoVNCProxy-->>Horizon: URL websocket
    Horizon-->>Browser: Afficher console

    Browser->>NoVNCProxy: WebSocket stream
    NoVNCProxy->>VM: Affichage en temps réel
```

Pour accéder à la console :
1. Project > Compute > Instances
2. Cliquer sur l'instance
3. Onglet "Console"

### Logs d'Instance

Affiche la sortie console de l'instance (utile pour debug boot) :
1. Project > Compute > Instances
2. Cliquer sur l'instance
3. Onglet "Log"

### Graphiques de Topologie Réseau

Visualisation interactive des réseaux :
1. Project > Network > Network Topology
2. Vue graphique ou tabulaire

## Administration

### Gestion des Quotas

```
Admin > System > Defaults
- Modifier les quotas par défaut

Admin > Identity > Projects > [Project] > Modify Quotas
- Quotas spécifiques par projet
```

### Vue des Hyperviseurs

```
Admin > Compute > Hypervisors
- Liste des compute nodes
- Ressources utilisées/disponibles
- vCPUs, RAM, instances
```

### État des Services

```
Admin > System > System Information
- Services Compute (nova-*)
- Agents Network (neutron-*)
- Services Block Storage (cinder-*)
```

## Configuration Horizon (Kolla)

```yaml
# /etc/kolla/globals.yml
enable_horizon: "yes"

# Configuration TLS
kolla_enable_tls_external: "yes"
kolla_external_fqdn: "openstack.example.com"
```

```python
# /etc/kolla/config/horizon/custom_local_settings
# Personnalisations Django

# Timeout de session (secondes)
SESSION_TIMEOUT = 3600

# Nombre d'items par page
API_RESULT_LIMIT = 1000
API_RESULT_PAGE_SIZE = 20

# Désactiver certains panels
HORIZON_CONFIG["password_autocomplete"] = "off"

# Thème personnalisé
# AVAILABLE_THEMES = [
#     ('default', 'Default', 'themes/default'),
#     ('custom', 'Custom Theme', 'themes/custom'),
# ]
```

## Limitations et Alternatives

| Aspect | Horizon | CLI/API |
|--------|---------|---------|
| Visualisation | Excellente | Limitée |
| Automatisation | Impossible | Excellente |
| Bulk operations | Limitées | Scripting |
| Debug réseau | Bonne (topologie) | Avancée (tcpdump) |
| Performance | Lente sur gros datasets | Rapide |

### Alternatives à Horizon

- **Skyline** : Nouveau dashboard moderne (Vue.js)
- **CloudKitty Dashboard** : Pour le billing
- **Grafana + Prometheus** : Pour le monitoring
- **Custom portals** : Via API/SDK

## Erreurs Courantes

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| 500 Internal Server Error | Page blanche | Vérifier logs horizon, keystone |
| Session expirée fréquemment | Déconnexions | Augmenter SESSION_TIMEOUT |
| Panels manquants | Services non visibles | Vérifier que le service est activé |
| VNC ne marche pas | Console noire | Vérifier nova-novncproxy |
| Quotas non affichés | Données manquantes | Vérifier permissions admin |

## Diagnostic

```bash
# Logs Horizon
docker logs horizon

# Vérifier le service
curl -I http://localhost:80

# Logs Apache (dans le conteneur)
docker exec -it horizon cat /var/log/apache2/error.log

# État de la base de session
docker exec -it horizon ls -la /var/lib/horizon/

# Redémarrer Horizon
docker restart horizon
```

## Ressources

- [Horizon Documentation](https://docs.openstack.org/horizon/latest/)
- [Horizon Customization](https://docs.openstack.org/horizon/latest/configuration/customizing.html)
- [Horizon Plugins](https://docs.openstack.org/horizon/latest/contributor/plugins.html)
- [Skyline (nouveau dashboard)](https://docs.openstack.org/skyline/latest/)

## Automatisation

### Script de test HTTP Horizon

```bash
#!/bin/bash
set -euo pipefail

echo "==> Test de Horizon (Dashboard Web)"

# Configuration
HORIZON_URL="${HORIZON_URL:-http://localhost:80}"

# Test 1: Vérifier que Horizon répond
echo ""
echo "1. Vérification HTTP de Horizon:"
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "$HORIZON_URL" || echo "000")

if [ "$HTTP_CODE" = "200" ] || [ "$HTTP_CODE" = "302" ]; then
  echo "✓ Horizon répond (HTTP $HTTP_CODE)"
else
  echo "✗ Horizon ne répond pas (HTTP $HTTP_CODE)"
  exit 1
fi

# Test 2: Vérifier la page de login
echo ""
echo "2. Vérification de la page de login:"
LOGIN_PAGE=$(curl -s -L "$HORIZON_URL/auth/login/" | grep -c "OpenStack Dashboard" || echo "0")

if [ "$LOGIN_PAGE" -gt 0 ]; then
  echo "✓ Page de login accessible"
else
  echo "⚠ Page de login non détectée"
fi

# Test 3: Vérifier les conteneurs Docker Horizon (si Kolla)
if command -v docker &> /dev/null; then
  echo ""
  echo "3. État du conteneur Horizon:"

  if docker ps | grep -q horizon; then
    CONTAINER_STATUS=$(docker inspect horizon --format='{{.State.Status}}' 2>/dev/null || echo "unknown")
    echo "✓ Conteneur Horizon: $CONTAINER_STATUS"

    # Vérifier les logs pour des erreurs récentes
    ERROR_COUNT=$(docker logs --tail 50 horizon 2>&1 | grep -ic "error" || echo "0")
    echo "  - Erreurs récentes dans les logs: $ERROR_COUNT"
  else
    echo "⚠ Conteneur Horizon non trouvé"
  fi
fi

# Test 4: Test de connectivité vers Keystone depuis Horizon
echo ""
echo "4. Connectivité Horizon -> Keystone:"
KEYSTONE_URL=$(grep -oP 'OPENSTACK_KEYSTONE_URL = "\K[^"]+' /etc/kolla/config/horizon/custom_local_settings 2>/dev/null || echo "")

if [ -n "$KEYSTONE_URL" ]; then
  echo "  URL Keystone configurée: $KEYSTONE_URL"
  KEYSTONE_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$KEYSTONE_URL" || echo "000")

  if [ "$KEYSTONE_STATUS" = "200" ] || [ "$KEYSTONE_STATUS" = "300" ]; then
    echo "✓ Keystone accessible depuis Horizon"
  else
    echo "⚠ Keystone non accessible (HTTP $KEYSTONE_STATUS)"
  fi
else
  echo "  ⚠ Configuration Keystone non trouvée"
fi

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Horizon est accessible sur $HORIZON_URL"
```

> **Note** : Ce script vérifie que Horizon est accessible via HTTP, que la page de login s'affiche correctement, et que le conteneur Docker est en cours d'exécution.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je sais me connecter à Horizon et naviguer dans les différents panneaux
- [ ] J'ai créé au moins une instance via l'interface graphique
- [ ] Je sais accéder à la console VNC d'une instance pour le debugging
- [ ] J'ai visualisé la topologie réseau de mon projet
- [ ] Je comprends les limitations de Horizon par rapport au CLI/API pour l'automatisation

---

**Prochaine étape** : [[01-concepts/01-09-placement-ressources|Placement - Service de Gestion des Ressources]]
