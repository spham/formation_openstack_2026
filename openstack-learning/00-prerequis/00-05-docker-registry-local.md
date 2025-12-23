# Docker Registry Local pour Kolla

## Introduction

Un registry Docker local est fortement recommandé pour les déploiements Kolla-Ansible, particulièrement dans un contexte de production ou de développement itératif. Kolla utilise des dizaines d'images Docker (une par service OpenStack), et les télécharger depuis quay.io ou Docker Hub à chaque déploiement est lent, consomme de la bande passante, et expose à des problèmes de rate limiting.

Avec un registry local, vous téléchargez les images une seule fois, puis les distribuez rapidement sur tous vos nœuds. Cela accélère considérablement les déploiements initiaux et les reconfigurations. En environnement air-gapped (sans accès Internet), un registry local devient même obligatoire.

Kolla-Ansible peut construire ses propres images depuis les sources ou utiliser des images pré-construites. Pour un déploiement rapide, nous utiliserons les images officielles pré-construites et les mirorerons dans notre registry local. Cette approche combine la fiabilité des images officielles avec la rapidité d'un accès local.

## Prérequis

- [[openstack-learning/00-prerequis/00-03-preparation-os-base]] - Docker installé et configuré

## Points à Apprendre

### [[Architecture Docker Registry]]
- Registry v2 API
- Storage backends
- Authentification et TLS

### [[Déploiement du registry]]
- Registry standalone
- Registry avec interface UI
- Configuration haute disponibilité

### [[Synchronisation des images Kolla]]
- Identification des images nécessaires
- Pull et push automatisé
- Gestion des versions/tags

### [[Intégration avec Kolla-Ansible]]
- Configuration globals.yml
- Préfixes d'images personnalisés
- Troubleshooting

## Architecture

```mermaid
graph LR
    subgraph "Internet"
        QUAY[quay.io/openstack.kolla]
        DOCKER[Docker Hub]
    end

    subgraph "Serveur OpenStack"
        subgraph "Registry Local"
            REG[Docker Registry<br>:5000]
            UI[Registry UI<br>:8080]
        end

        subgraph "Kolla-Ansible"
            KOLLA[kolla-ansible deploy]
        end

        subgraph "Services OpenStack"
            NOVA[nova-*]
            NEUTRON[neutron-*]
            KEYSTONE[keystone-*]
            GLANCE[glance-*]
            OTHER[...]
        end
    end

    QUAY -->|Pull once| REG
    DOCKER -->|Pull once| REG
    REG -->|Fast local pull| KOLLA
    KOLLA --> NOVA
    KOLLA --> NEUTRON
    KOLLA --> KEYSTONE
    KOLLA --> GLANCE
    KOLLA --> OTHER
    UI -->|Browse| REG
```

## Déploiement du Registry

### Option 1 : Registry simple

```bash
# Créer les répertoires
mkdir -p /opt/registry/{data,certs,auth}

# Démarrer le registry
docker run -d \
  --name registry \
  --restart always \
  -p 5000:5000 \
  -v /opt/registry/data:/var/lib/registry \
  registry:2

# Vérifier
curl http://localhost:5000/v2/_catalog
# {"repositories":[]}
```

### Option 2 : Registry avec UI et persistance

```yaml
# /opt/registry/docker-compose.yml
version: '3.8'

services:
  registry:
    image: registry:2
    container_name: registry
    restart: always
    ports:
      - "5000:5000"
    volumes:
      - ./data:/var/lib/registry
      - ./config.yml:/etc/docker/registry/config.yml:ro
    environment:
      REGISTRY_STORAGE_DELETE_ENABLED: "true"

  registry-ui:
    image: joxit/docker-registry-ui:latest
    container_name: registry-ui
    restart: always
    ports:
      - "8080:80"
    environment:
      - REGISTRY_TITLE=OpenStack Kolla Registry
      - REGISTRY_URL=http://registry:5000
      - SINGLE_REGISTRY=true
      - DELETE_IMAGES=true
    depends_on:
      - registry
```

```yaml
# /opt/registry/config.yml
version: 0.1
log:
  level: info
storage:
  filesystem:
    rootdirectory: /var/lib/registry
  delete:
    enabled: true
http:
  addr: :5000
  headers:
    X-Content-Type-Options: [nosniff]
    Access-Control-Allow-Origin: ['*']
    Access-Control-Allow-Methods: ['HEAD', 'GET', 'OPTIONS', 'DELETE']
    Access-Control-Allow-Headers: ['Authorization', 'Accept']
    Access-Control-Expose-Headers: ['Docker-Content-Digest']
```

```bash
# Démarrer avec docker-compose
cd /opt/registry
docker compose up -d

# Vérifier
docker compose ps
curl http://localhost:5000/v2/_catalog
```

### Configuration Docker pour registry insecure

```bash
# Sur chaque nœud qui doit accéder au registry
cat > /etc/docker/daemon.json << 'EOF'
{
  "insecure-registries": ["localhost:5000", "10.0.0.1:5000"],
  "storage-driver": "overlay2"
}
EOF

systemctl restart docker
```

## Synchronisation des Images Kolla

### Identifier les images nécessaires

```bash
# Version OpenStack cible
OPENSTACK_VERSION="2024.1"
KOLLA_TAG="${OPENSTACK_VERSION}-ubuntu-jammy"

# Liste des images core
KOLLA_IMAGES=(
  "kolla/ubuntu-source-base"
  "kolla/ubuntu-source-keystone"
  "kolla/ubuntu-source-keystone-fernet"
  "kolla/ubuntu-source-glance-api"
  "kolla/ubuntu-source-nova-api"
  "kolla/ubuntu-source-nova-conductor"
  "kolla/ubuntu-source-nova-novncproxy"
  "kolla/ubuntu-source-nova-scheduler"
  "kolla/ubuntu-source-nova-compute"
  "kolla/ubuntu-source-nova-libvirt"
  "kolla/ubuntu-source-neutron-server"
  "kolla/ubuntu-source-neutron-openvswitch-agent"
  "kolla/ubuntu-source-neutron-l3-agent"
  "kolla/ubuntu-source-neutron-dhcp-agent"
  "kolla/ubuntu-source-neutron-metadata-agent"
  "kolla/ubuntu-source-openvswitch-db-server"
  "kolla/ubuntu-source-openvswitch-vswitchd"
  "kolla/ubuntu-source-cinder-api"
  "kolla/ubuntu-source-cinder-scheduler"
  "kolla/ubuntu-source-cinder-volume"
  "kolla/ubuntu-source-horizon"
  "kolla/ubuntu-source-placement-api"
  "kolla/ubuntu-source-mariadb-server"
  "kolla/ubuntu-source-rabbitmq"
  "kolla/ubuntu-source-memcached"
  "kolla/ubuntu-source-cron"
  "kolla/ubuntu-source-fluentd"
  "kolla/ubuntu-source-haproxy"
  "kolla/ubuntu-source-keepalived"
)
```

### Script de synchronisation

```bash
#!/bin/bash
# sync-kolla-images.sh

SOURCE_REGISTRY="quay.io"
LOCAL_REGISTRY="localhost:5000"
OPENSTACK_VERSION="2024.1"
KOLLA_TAG="${OPENSTACK_VERSION}-ubuntu-jammy"

# Images à synchroniser
IMAGES=(
  "openstack.kolla/keystone"
  "openstack.kolla/glance-api"
  "openstack.kolla/nova-api"
  "openstack.kolla/nova-compute"
  "openstack.kolla/nova-conductor"
  "openstack.kolla/nova-scheduler"
  "openstack.kolla/nova-novncproxy"
  "openstack.kolla/nova-libvirt"
  "openstack.kolla/neutron-server"
  "openstack.kolla/neutron-openvswitch-agent"
  "openstack.kolla/neutron-l3-agent"
  "openstack.kolla/neutron-dhcp-agent"
  "openstack.kolla/neutron-metadata-agent"
  "openstack.kolla/openvswitch-db-server"
  "openstack.kolla/openvswitch-vswitchd"
  "openstack.kolla/cinder-api"
  "openstack.kolla/cinder-scheduler"
  "openstack.kolla/cinder-volume"
  "openstack.kolla/horizon"
  "openstack.kolla/placement-api"
  "openstack.kolla/mariadb-server"
  "openstack.kolla/rabbitmq"
  "openstack.kolla/memcached"
  "openstack.kolla/haproxy"
  "openstack.kolla/keepalived"
  "openstack.kolla/fluentd"
  "openstack.kolla/cron"
)

echo "Synchronisation des images Kolla..."
echo "Source: ${SOURCE_REGISTRY}"
echo "Destination: ${LOCAL_REGISTRY}"
echo "Tag: ${KOLLA_TAG}"
echo ""

for image in "${IMAGES[@]}"; do
  source_image="${SOURCE_REGISTRY}/${image}:${KOLLA_TAG}"
  # Extraire juste le nom de l'image sans le namespace
  image_name=$(basename ${image})
  dest_image="${LOCAL_REGISTRY}/kolla/${image_name}:${KOLLA_TAG}"

  echo ">>> Syncing: ${image_name}"

  # Pull depuis quay.io
  docker pull "${source_image}" || { echo "ERREUR: pull ${source_image}"; continue; }

  # Tag pour le registry local
  docker tag "${source_image}" "${dest_image}"

  # Push vers le registry local
  docker push "${dest_image}" || { echo "ERREUR: push ${dest_image}"; continue; }

  # Nettoyer l'image source (optionnel)
  # docker rmi "${source_image}"

  echo "<<< Done: ${image_name}"
  echo ""
done

echo "Synchronisation terminée!"
echo "Images disponibles:"
curl -s http://${LOCAL_REGISTRY}/v2/_catalog | jq .
```

### Exécution

```bash
chmod +x sync-kolla-images.sh
./sync-kolla-images.sh 2>&1 | tee sync-kolla.log
```

## Configuration Kolla-Ansible

```yaml
# /etc/kolla/globals.yml

# Utiliser le registry local
docker_registry: "localhost:5000"
docker_namespace: "kolla"

# Tag des images
openstack_release: "2024.1-ubuntu-jammy"

# OU si vous utilisez un préfixe différent
# docker_registry: "10.0.0.1:5000"
# docker_namespace: "openstack"
```

## Workflow Complet

```mermaid
sequenceDiagram
    participant Admin
    participant Script as sync-kolla-images.sh
    participant Quay as quay.io
    participant Local as Registry Local
    participant Kolla as Kolla-Ansible

    Admin->>Script: Exécuter sync

    loop Pour chaque image
        Script->>Quay: docker pull image:tag
        Quay-->>Script: Image téléchargée
        Script->>Script: docker tag (rename)
        Script->>Local: docker push
        Local-->>Script: Stocké
    end

    Script-->>Admin: Sync terminée

    Admin->>Kolla: kolla-ansible deploy

    loop Pour chaque service
        Kolla->>Local: Pull image
        Local-->>Kolla: Image (rapide, local)
        Kolla->>Kolla: Start container
    end

    Kolla-->>Admin: Déploiement terminé
```

## Maintenance du Registry

### Lister les images

```bash
# Liste des repositories
curl -s http://localhost:5000/v2/_catalog | jq .

# Tags d'une image spécifique
curl -s http://localhost:5000/v2/kolla/keystone/tags/list | jq .
```

### Supprimer des images obsolètes

```bash
# Activer la suppression dans la config du registry
# (déjà fait si vous avez utilisé notre config.yml)

# Supprimer un tag spécifique
# D'abord, récupérer le digest
DIGEST=$(curl -s -I -H "Accept: application/vnd.docker.distribution.manifest.v2+json" \
  http://localhost:5000/v2/kolla/keystone/manifests/old-tag \
  | grep Docker-Content-Digest | awk '{print $2}' | tr -d '\r')

# Supprimer
curl -X DELETE http://localhost:5000/v2/kolla/keystone/manifests/${DIGEST}

# Garbage collection (récupérer l'espace disque)
docker exec registry bin/registry garbage-collect /etc/docker/registry/config.yml
```

### Backup du registry

```bash
# Backup des données
tar -czvf registry-backup-$(date +%Y%m%d).tar.gz /opt/registry/data

# Ou rsync vers un autre serveur
rsync -avz /opt/registry/data/ backup-server:/backups/registry/
```

## Erreurs Courantes à Éviter

| Erreur | Conséquence | Solution |
|--------|-------------|----------|
| Registry non en insecure-registries | "x509: certificate signed by unknown authority" | Ajouter dans daemon.json |
| Mauvais tag des images | "Image not found" lors du deploy | Vérifier openstack_release dans globals.yml |
| Espace disque insuffisant | Registry corrompu | Prévoir 50+ GB, activer garbage collection |
| Registry non démarré au boot | Échec déploiement après reboot | Utiliser --restart always |
| Port 5000 bloqué | Pull échoue | Vérifier firewall/iptables |

## Ressources

- [Docker Registry Documentation](https://docs.docker.com/registry/)
- [Kolla Image Building](https://docs.openstack.org/kolla/latest/admin/image-building.html)
- [Quay.io Kolla Images](https://quay.io/organization/openstack.kolla)
- [Registry UI](https://github.com/Joxit/docker-registry-ui)

## Automatisation

### Docker Compose complet pour Registry

```yaml
# /opt/registry/docker-compose.yml
version: '3.8'

services:
  registry:
    image: registry:2
    container_name: registry
    restart: always
    ports:
      - "5000:5000"
    volumes:
      - ./data:/var/lib/registry
      - ./config.yml:/etc/docker/registry/config.yml:ro
    environment:
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:5000/v2/"]
      interval: 30s
      timeout: 10s
      retries: 3

  registry-ui:
    image: joxit/docker-registry-ui:latest
    container_name: registry-ui
    restart: always
    ports:
      - "8080:80"
    environment:
      - REGISTRY_TITLE=OpenStack Kolla Registry
      - REGISTRY_URL=http://registry:5000
      - SINGLE_REGISTRY=true
      - DELETE_IMAGES=true
      - SHOW_CONTENT_DIGEST=true
      - NGINX_PROXY_PASS_URL=http://registry:5000
    depends_on:
      - registry
```

### Script de synchronisation des images Kolla

```bash
#!/bin/bash
set -euo pipefail

# Variables d'environnement
: "${OPENSTACK_VERSION:=2024.1}"
: "${KOLLA_BASE_DISTRO:=ubuntu}"
: "${KOLLA_BASE_TAG:=jammy}"
: "${SOURCE_REGISTRY:=quay.io}"
: "${LOCAL_REGISTRY:=localhost:5000}"

KOLLA_TAG="${OPENSTACK_VERSION}-${KOLLA_BASE_DISTRO}-${KOLLA_BASE_TAG}"

# Liste complète des images Kolla pour un déploiement all-in-one
IMAGES=(
  "openstack.kolla/base"
  "openstack.kolla/cron"
  "openstack.kolla/fluentd"
  "openstack.kolla/kolla-toolbox"
  "openstack.kolla/mariadb-server"
  "openstack.kolla/mariadb-clustercheck"
  "openstack.kolla/rabbitmq"
  "openstack.kolla/memcached"
  "openstack.kolla/haproxy"
  "openstack.kolla/keepalived"
  "openstack.kolla/keystone"
  "openstack.kolla/keystone-fernet"
  "openstack.kolla/keystone-ssh"
  "openstack.kolla/glance-api"
  "openstack.kolla/placement-api"
  "openstack.kolla/nova-api"
  "openstack.kolla/nova-conductor"
  "openstack.kolla/nova-scheduler"
  "openstack.kolla/nova-novncproxy"
  "openstack.kolla/nova-compute"
  "openstack.kolla/nova-libvirt"
  "openstack.kolla/nova-ssh"
  "openstack.kolla/neutron-server"
  "openstack.kolla/neutron-openvswitch-agent"
  "openstack.kolla/neutron-l3-agent"
  "openstack.kolla/neutron-dhcp-agent"
  "openstack.kolla/neutron-metadata-agent"
  "openstack.kolla/openvswitch-db-server"
  "openstack.kolla/openvswitch-vswitchd"
  "openstack.kolla/cinder-api"
  "openstack.kolla/cinder-scheduler"
  "openstack.kolla/cinder-volume"
  "openstack.kolla/cinder-backup"
  "openstack.kolla/horizon"
)

echo "=== Synchronisation des images Kolla ==="
echo "Version OpenStack: ${OPENSTACK_VERSION}"
echo "Tag complet: ${KOLLA_TAG}"
echo "Source: ${SOURCE_REGISTRY}"
echo "Destination: ${LOCAL_REGISTRY}"
echo "Nombre d'images: ${#IMAGES[@]}"
echo ""

SUCCESS_COUNT=0
FAILED_IMAGES=()

for image in "${IMAGES[@]}"; do
  source_image="${SOURCE_REGISTRY}/${image}:${KOLLA_TAG}"
  image_name=$(basename "${image}")
  dest_image="${LOCAL_REGISTRY}/kolla/${image_name}:${KOLLA_TAG}"

  echo ">>> [$(date +%H:%M:%S)] Traitement: ${image_name}"

  # Pull depuis quay.io avec retry
  RETRY=0
  MAX_RETRY=3
  while [ ${RETRY} -lt ${MAX_RETRY} ]; do
    if docker pull "${source_image}"; then
      break
    fi
    RETRY=$((RETRY + 1))
    echo "Échec pull, tentative ${RETRY}/${MAX_RETRY}..."
    sleep 5
  done

  if [ ${RETRY} -eq ${MAX_RETRY} ]; then
    echo "ERREUR: Impossible de pull ${source_image}"
    FAILED_IMAGES+=("${image_name}")
    continue
  fi

  # Tag pour le registry local
  docker tag "${source_image}" "${dest_image}"

  # Push vers le registry local
  if docker push "${dest_image}"; then
    echo "OK: ${image_name} synchronisé"
    SUCCESS_COUNT=$((SUCCESS_COUNT + 1))

    # Nettoyer l'image source pour économiser l'espace
    docker rmi "${source_image}" 2>/dev/null || true
  else
    echo "ERREUR: Impossible de push ${dest_image}"
    FAILED_IMAGES+=("${image_name}")
  fi

  echo ""
done

echo "=== Résumé de synchronisation ==="
echo "Images réussies: ${SUCCESS_COUNT}/${#IMAGES[@]}"
if [ ${#FAILED_IMAGES[@]} -gt 0 ]; then
  echo "Images échouées: ${#FAILED_IMAGES[@]}"
  printf '  - %s\n' "${FAILED_IMAGES[@]}"
fi

echo ""
echo "=== Catalogue du registry local ==="
curl -s "http://${LOCAL_REGISTRY}/v2/_catalog" | jq -r '.repositories[]' | sort

echo ""
echo "Synchronisation terminée!"
```

> **PRA** : Ce docker-compose et script peuvent être exécutés pour déployer un registry local et synchroniser automatiquement toutes les images Kolla nécessaires. Idempotent avec retry automatique et nettoyage des images source.

## Checkpoint

- [ ] Je sais déployer un registry Docker local avec docker-compose
- [ ] Je comprends pourquoi un registry local accélère les déploiements Kolla
- [ ] J'ai synchronisé les images Kolla depuis quay.io vers mon registry local
- [ ] J'ai configuré `insecure-registries` dans daemon.json
- [ ] J'ai testé `curl http://localhost:5000/v2/_catalog` avec succès

---

**Prochaine étape** : [[openstack-learning/01-concepts/01-01-architecture-openstack]]
