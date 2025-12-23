# Glance - Service d'Images

## Introduction

Glance est le service de gestion des images d'OpenStack. Il stocke et distribue les images de machines virtuelles utilisées pour démarrer les instances Nova. Une image contient un système d'exploitation pré-installé et configuré, prêt à être cloné pour créer de nouvelles VMs. Glance agit comme un registre centralisé d'images.

Glance supporte plusieurs formats d'images : QCOW2 (le plus courant avec QEMU/KVM), RAW, VHD, VMDK, et d'autres. Les images peuvent être stockées localement sur le filesystem, ou sur des backends distribués comme Ceph, Swift, ou des serveurs NFS. Le choix du backend impacte les performances de boot des instances et la résilience.

Les images cloud-ready sont spécialement préparées pour fonctionner dans un environnement cloud : elles incluent cloud-init pour la configuration automatique, ont un kernel optimisé, et sont compressées pour réduire le temps de transfert. Les principales distributions Linux fournissent des images cloud officielles prêtes à l'emploi.

## Prérequis

- [[01-concepts/01-03-keystone-identite|Keystone]] - Partage et visibilité des images entre projets

## Points à Apprendre

### [[Formats d'images]]
- QCOW2 vs RAW
- Conversion d'images
- Compression et optimisation

### [[Propriétés d'images]]
- Metadata standard
- Propriétés hardware (hw_*)
- Visibilité et partage

### [[Backends de stockage]]
- File (local)
- Ceph RBD
- Swift Object Storage

### [[Images cloud-init]]
- Sources officielles
- Personnalisation
- Multi-architecture

## Architecture Glance

```mermaid
graph TB
    subgraph "Clients"
        CLI[OpenStack CLI]
        NOVA[Nova Compute]
    end

    subgraph "Glance Service"
        API[Glance API<br>:9292]
        REGISTRY[Image Registry<br>Metadata]
    end

    subgraph "Storage Backends"
        FILE[(File Backend<br>/var/lib/glance)]
        CEPH[(Ceph RBD)]
        SWIFT[(Swift Object)]
    end

    subgraph "Database"
        DB[(MariaDB<br>Image metadata)]
    end

    CLI --> API
    NOVA --> API

    API --> REGISTRY
    REGISTRY --> DB

    API --> FILE
    API --> CEPH
    API --> SWIFT
```

## Flux d'Utilisation d'Image

```mermaid
sequenceDiagram
    participant Admin
    participant Glance
    participant Storage
    participant Nova
    participant Compute

    Note over Admin,Storage: Upload d'une image
    Admin->>Glance: POST /images (metadata)
    Glance-->>Admin: Image ID (queued)

    Admin->>Glance: PUT /images/{id}/file (data)
    Glance->>Storage: Stocker image
    Storage-->>Glance: Stored
    Glance-->>Admin: Image active

    Note over Nova,Compute: Utilisation pour instance
    Nova->>Glance: GET /images/{id}
    Glance-->>Nova: Image metadata + URL

    Compute->>Storage: Télécharger image
    Storage-->>Compute: Image data
    Compute->>Compute: Créer disque VM
```

## Commandes Essentielles

### Gestion des images

```bash
# Lister les images
openstack image list

# Détails d'une image
openstack image show ubuntu-22.04

# Télécharger une image cloud officielle
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img

# Uploader vers Glance
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --file jammy-server-cloudimg-amd64.img \
  ubuntu-22.04-cloudimg

# Avec propriétés spécifiques
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --file cirros-0.6.2-x86_64-disk.img \
  --property hw_disk_bus=virtio \
  --property hw_vif_model=virtio \
  --property os_distro=cirros \
  --property os_version=0.6.2 \
  cirros-0.6.2
```

### Modification d'images

```bash
# Modifier les propriétés
openstack image set \
  --property hw_qemu_guest_agent=yes \
  --property os_require_quiesce=yes \
  ubuntu-22.04-cloudimg

# Changer la visibilité
openstack image set --public ubuntu-22.04-cloudimg
openstack image set --private ubuntu-22.04-cloudimg
openstack image set --shared ubuntu-22.04-cloudimg

# Partager avec un projet (si shared)
openstack image add project ubuntu-22.04-cloudimg <project-id>

# Protéger contre la suppression
openstack image set --protected ubuntu-22.04-cloudimg

# Supprimer (déprotéger d'abord si nécessaire)
openstack image set --unprotected ubuntu-22.04-cloudimg
openstack image delete ubuntu-22.04-cloudimg
```

### Téléchargement

```bash
# Télécharger une image depuis Glance
openstack image save --file local-copy.img ubuntu-22.04-cloudimg
```

## Formats d'Images

| Format | Extension | Description | Cas d'usage |
|--------|-----------|-------------|-------------|
| QCOW2 | .qcow2, .img | QEMU Copy-On-Write | KVM (défaut) |
| RAW | .raw, .img | Image brute | Performance max |
| VHD | .vhd | Virtual Hard Disk | Hyper-V |
| VMDK | .vmdk | VMware Disk | VMware |
| ISO | .iso | Image CD/DVD | Installation |
| AKI/ARI/AMI | - | Amazon format | Legacy |

### Conversion d'images

```bash
# Convertir RAW vers QCOW2
qemu-img convert -f raw -O qcow2 image.raw image.qcow2

# Convertir QCOW2 vers RAW
qemu-img convert -f qcow2 -O raw image.qcow2 image.raw

# Convertir VMDK vers QCOW2
qemu-img convert -f vmdk -O qcow2 image.vmdk image.qcow2

# Compresser QCOW2
qemu-img convert -c -f qcow2 -O qcow2 image.qcow2 image-compressed.qcow2

# Informations sur une image
qemu-img info image.qcow2
```

## Sources d'Images Cloud

```mermaid
graph LR
    subgraph "Distributions"
        UBUNTU[Ubuntu Cloud Images]
        DEBIAN[Debian Cloud Images]
        CENTOS[CentOS/Rocky/Alma]
        FEDORA[Fedora Cloud]
    end

    subgraph "Minimal/Test"
        CIRROS[CirrOS<br>Image de test]
    end

    subgraph "Spécialisées"
        FLATCAR[Flatcar Linux<br>Container OS]
        TALOS[Talos Linux<br>Kubernetes]
    end

    UBUNTU --> GLANCE[Glance]
    DEBIAN --> GLANCE
    CENTOS --> GLANCE
    FEDORA --> GLANCE
    CIRROS --> GLANCE
    FLATCAR --> GLANCE
    TALOS --> GLANCE
```

### URLs des images officielles

```bash
# Ubuntu 22.04 LTS
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img

# Ubuntu 24.04 LTS
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

# Debian 12
wget https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-generic-amd64.qcow2

# Rocky Linux 9
wget https://download.rockylinux.org/pub/rocky/9/images/x86_64/Rocky-9-GenericCloud.latest.x86_64.qcow2

# CirrOS (test)
wget https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img

# Fedora Cloud
wget https://download.fedoraproject.org/pub/fedora/linux/releases/40/Cloud/x86_64/images/Fedora-Cloud-Base-Generic.x86_64-40-1.14.qcow2
```

## Propriétés d'Images Importantes

```bash
# Propriétés hardware recommandées
openstack image set \
  --property hw_disk_bus=virtio \
  --property hw_vif_model=virtio \
  --property hw_video_model=virtio \
  --property hw_qemu_guest_agent=yes \
  ubuntu-22.04

# Boot UEFI (si nécessaire)
openstack image set \
  --property hw_firmware_type=uefi \
  --property hw_machine_type=q35 \
  windows-server-2022

# Exigences minimum
openstack image set \
  --min-disk 20 \
  --min-ram 2048 \
  ubuntu-22.04
```

### Propriétés courantes

| Propriété | Description | Exemple |
|-----------|-------------|---------|
| hw_disk_bus | Type de bus disque | virtio, scsi, ide |
| hw_vif_model | Modèle carte réseau | virtio, e1000 |
| hw_qemu_guest_agent | Agent QEMU | yes, no |
| hw_firmware_type | Type firmware | bios, uefi |
| os_distro | Distribution | ubuntu, centos |
| os_version | Version | 22.04, 9 |
| os_admin_user | Utilisateur par défaut | ubuntu, cloud-user |

## Script de Provisioning d'Images

```bash
#!/bin/bash
# provision-images.sh

IMAGES_DIR="/var/lib/glance/staging"
mkdir -p $IMAGES_DIR

# Fonction de téléchargement et upload
upload_image() {
  local name=$1
  local url=$2
  local disk_format=${3:-qcow2}

  local filename=$(basename $url)
  local filepath="${IMAGES_DIR}/${filename}"

  echo "==> Téléchargement de $name..."
  wget -q -c -O "$filepath" "$url"

  echo "==> Upload vers Glance..."
  openstack image create \
    --disk-format $disk_format \
    --container-format bare \
    --public \
    --property hw_disk_bus=virtio \
    --property hw_vif_model=virtio \
    --file "$filepath" \
    "$name"

  echo "==> $name uploadée avec succès"
}

# Images à provisionner
upload_image "cirros-0.6.2" \
  "https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img"

upload_image "ubuntu-22.04" \
  "https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img"

upload_image "ubuntu-24.04" \
  "https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img"

upload_image "debian-12" \
  "https://cloud.debian.org/images/cloud/bookworm/latest/debian-12-generic-amd64.qcow2"

echo "==> Toutes les images sont prêtes!"
openstack image list
```

## Erreurs Courantes à Éviter

| Erreur | Symptôme | Solution |
|--------|----------|----------|
| Mauvais format déclaré | Instance ne boot pas | Vérifier disk-format |
| Image corrompue | Checksum mismatch | Re-télécharger, vérifier MD5 |
| Taille min-disk incorrecte | Flavor rejeté | Ajuster min-disk |
| Pas de cloud-init | Config réseau échoue | Utiliser image cloud-ready |
| Visibilité privée | Autre projet ne voit pas | Partager ou rendre public |
| Espace stockage | Upload échoue | Libérer espace backend |

## Diagnostic

```bash
# Vérifier l'état d'une image
openstack image show ubuntu-22.04 -c status

# Voir toutes les propriétés
openstack image show ubuntu-22.04 --max-width 200

# Logs Glance
docker logs glance_api

# Espace utilisé
du -sh /var/lib/glance/images/

# Vérifier intégrité
openstack image show ubuntu-22.04 -c checksum
md5sum /var/lib/glance/images/<image-id>
```

## Ressources

- [Glance Documentation](https://docs.openstack.org/glance/latest/)
- [Glance API Reference](https://docs.openstack.org/api-ref/image/)
- [Ubuntu Cloud Images](https://cloud-images.ubuntu.com/)
- [Debian Cloud Images](https://cloud.debian.org/images/cloud/)
- [CirrOS](https://github.com/cirros-dev/cirros)

## Automatisation

### Script de vérification Glance

```bash
#!/bin/bash
set -euo pipefail

echo "==> Vérification de Glance (Images)"

# Source credentials
source /etc/kolla/admin-openrc.sh

# Lister les images disponibles
echo ""
echo "1. Images disponibles:"
openstack image list -f table

IMAGE_COUNT=$(openstack image list -f value | wc -l)
echo "✓ ${IMAGE_COUNT} image(s) disponible(s)"

# Détails par format
if [ "$IMAGE_COUNT" -gt 0 ]; then
  echo ""
  echo "2. Répartition par format:"
  openstack image list -f value -c "Disk Format" | sort | uniq -c

  echo ""
  echo "3. Répartition par visibilité:"
  openstack image list -f value -c "Visibility" | sort | uniq -c

  # Vérifier les images avec propriétés importantes
  echo ""
  echo "4. Images avec propriétés hardware:"
  for img_id in $(openstack image list -f value -c ID); do
    img_name=$(openstack image show "$img_id" -f value -c name)
    hw_props=$(openstack image show "$img_id" -f value -c properties | grep -oP 'hw_[^=]+' | head -3 | tr '\n' ' ' || echo "aucune")
    echo "  - $img_name: $hw_props"
  done
fi

# Vérifier l'espace de stockage (si backend file)
if [ -d /var/lib/glance/images ]; then
  echo ""
  echo "5. Espace de stockage utilisé:"
  du -sh /var/lib/glance/images/ 2>/dev/null || echo "  ⚠ Impossible d'accéder au stockage"
fi

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Glance: ${IMAGE_COUNT} image(s) disponible(s)"
```

> **Note** : Ce script liste toutes les images disponibles dans Glance, affiche leurs formats et propriétés, et vérifie l'espace de stockage utilisé.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je sais télécharger et uploader des images cloud officielles vers Glance
- [ ] Je comprends la différence entre les formats QCOW2 et RAW
- [ ] J'ai configuré les propriétés hardware appropriées (virtio, guest agent)
- [ ] Je sais convertir des images entre différents formats avec qemu-img
- [ ] Je comprends les différents niveaux de visibilité (public, private, shared)

---

**Prochaine étape** : [[01-concepts/01-07-cinder-volumes|Cinder - Service Block Storage]]
