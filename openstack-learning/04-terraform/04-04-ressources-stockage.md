# Ressources Stockage Terraform

## Introduction

Les ressources de stockage block (Cinder) permettent de gérer des volumes persistants indépendamment du cycle de vie des instances. Contrairement aux disques éphémères, les volumes Cinder persistent après la suppression d'une instance et peuvent être attachés à d'autres VMs, facilitant la migration de données et les sauvegardes.

Cette documentation couvre la création et gestion de volumes, les snapshots, les volume types, et l'intégration avec les instances.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-01-terraform-provider-config|04-01 Configuration du Provider]]
- Comprendre les concepts Cinder : [[openstack-learning/01-concepts/01-05-cinder-stockage|Cinder Stockage]]
- Connaître les différences entre volumes persistants et stockage éphémère
- Avoir des instances créées pour tester l'attachement

## Points à Apprendre

### [[Volumes basiques]]
### [[Snapshots]]
### [[Volume types]]
### [[Attachement aux instances]]

## Volumes Basiques

```hcl
# Volume simple
resource "openstack_blockstorage_volume_v3" "data" {
  name        = "${var.prefix}-data-volume"
  description = "Volume de données"
  size        = 100  # GB
}

# Volume depuis une image (bootable)
resource "openstack_blockstorage_volume_v3" "boot" {
  name        = "${var.prefix}-boot-volume"
  description = "Volume de boot"
  size        = 40
  image_id    = data.openstack_images_image_v2.ubuntu.id
}

# Volume avec type spécifique
resource "openstack_blockstorage_volume_v3" "fast" {
  name        = "${var.prefix}-fast-volume"
  size        = 50
  volume_type = "ssd"  # Doit exister dans OpenStack
}

# Plusieurs volumes
resource "openstack_blockstorage_volume_v3" "data_volumes" {
  count = 3

  name        = "${var.prefix}-data-${count.index + 1}"
  description = "Volume de données ${count.index + 1}"
  size        = 50
}
```

## Attachement aux Instances

```hcl
# Créer un volume
resource "openstack_blockstorage_volume_v3" "data" {
  name = "${var.prefix}-data"
  size = 100
}

# Attacher à une instance
resource "openstack_compute_volume_attach_v2" "data_attach" {
  instance_id = openstack_compute_instance_v2.app.id
  volume_id   = openstack_blockstorage_volume_v3.data.id
  device      = "/dev/vdb"  # Optionnel, auto-attribué sinon
}

# Instance avec volume intégré (boot from volume)
resource "openstack_compute_instance_v2" "with_boot_volume" {
  name            = "${var.prefix}-instance"
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = "default-key"
  security_groups = ["default"]

  # Boot depuis un volume créé à partir d'une image
  block_device {
    uuid                  = data.openstack_images_image_v2.ubuntu.id
    source_type           = "image"
    destination_type      = "volume"
    volume_size           = 40
    boot_index            = 0
    delete_on_termination = true
  }

  # Volume de données additionnel
  block_device {
    source_type           = "blank"
    destination_type      = "volume"
    volume_size           = 100
    boot_index            = 1
    delete_on_termination = true
  }

  network {
    uuid = openstack_networking_network_v2.private.id
  }
}
```

## Snapshots

```hcl
# Créer un snapshot d'un volume
resource "openstack_blockstorage_snapshot_v3" "backup" {
  name        = "${var.prefix}-snapshot-${formatdate("YYYY-MM-DD", timestamp())}"
  description = "Backup automatique"
  volume_id   = openstack_blockstorage_volume_v3.data.id
  force       = true  # Snapshot même si le volume est attaché
}

# Créer un volume depuis un snapshot
resource "openstack_blockstorage_volume_v3" "restored" {
  name        = "${var.prefix}-restored"
  description = "Volume restauré depuis snapshot"
  size        = 100
  snapshot_id = openstack_blockstorage_snapshot_v3.backup.id
}
```

## Configuration Instance + Stockage Complet

```hcl
# Variables
variable "prefix" {
  default = "myapp"
}

variable "data_volumes" {
  type = map(object({
    size        = number
    mount_point = string
  }))
  default = {
    "data" = {
      size        = 100
      mount_point = "/data"
    }
    "logs" = {
      size        = 50
      mount_point = "/var/log/app"
    }
  }
}

# Data sources
data "openstack_images_image_v2" "ubuntu" {
  name        = "ubuntu-22.04"
  most_recent = true
}

data "openstack_compute_flavor_v2" "medium" {
  name = "m1.medium"
}

data "openstack_networking_network_v2" "private" {
  name = "private-net"
}

# Volumes de données
resource "openstack_blockstorage_volume_v3" "data" {
  for_each = var.data_volumes

  name        = "${var.prefix}-${each.key}"
  description = "Volume ${each.key}"
  size        = each.value.size
}

# Instance
resource "openstack_compute_instance_v2" "app" {
  name            = "${var.prefix}-server"
  image_id        = data.openstack_images_image_v2.ubuntu.id
  flavor_id       = data.openstack_compute_flavor_v2.medium.id
  key_pair        = "default-key"
  security_groups = ["default"]

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  # User data pour monter les volumes
  user_data = templatefile("${path.module}/mount-volumes.sh.tpl", {
    volumes = var.data_volumes
  })
}

# Attachement des volumes
resource "openstack_compute_volume_attach_v2" "attachments" {
  for_each = var.data_volumes

  instance_id = openstack_compute_instance_v2.app.id
  volume_id   = openstack_blockstorage_volume_v3.data[each.key].id
}
```

### Script de montage

```bash
# mount-volumes.sh.tpl
#!/bin/bash
set -e

# Attendre que les volumes soient attachés
sleep 30

%{ for name, vol in volumes ~}
# Volume ${name}
DEVICE="/dev/vd${substr("bcdefghij", index(keys(volumes), name), 1)}"
MOUNT_POINT="${vol.mount_point}"

if [ -b "$DEVICE" ]; then
    # Créer le filesystem si nécessaire
    if ! blkid "$DEVICE" &>/dev/null; then
        mkfs.ext4 "$DEVICE"
    fi

    # Créer le point de montage
    mkdir -p "$MOUNT_POINT"

    # Ajouter au fstab
    echo "$DEVICE $MOUNT_POINT ext4 defaults,nofail 0 2" >> /etc/fstab

    # Monter
    mount "$MOUNT_POINT"

    echo "Volume ${name} monté sur $MOUNT_POINT"
fi
%{ endfor ~}
```

## Outputs

```hcl
output "volume_ids" {
  description = "IDs des volumes créés"
  value = {
    for k, v in openstack_blockstorage_volume_v3.data : k => v.id
  }
}

output "attachment_info" {
  description = "Informations d'attachement"
  value = {
    for k, v in openstack_compute_volume_attach_v2.attachments : k => {
      device    = v.device
      volume_id = v.volume_id
    }
  }
}

output "snapshot_id" {
  description = "ID du snapshot"
  value       = openstack_blockstorage_snapshot_v3.backup.id
}
```

## Lifecycle et Protection

```hcl
resource "openstack_blockstorage_volume_v3" "critical" {
  name = "${var.prefix}-critical-data"
  size = 500

  lifecycle {
    # Empêcher la destruction accidentelle
    prevent_destroy = true

    # Ignorer les changements de metadata
    ignore_changes = [metadata]
  }
}
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Volume is in use" | Volume attaché | Détacher avant suppression |
| "Quota exceeded" | Limite de gigabytes | Augmenter quota |
| "Volume type not found" | Type inexistant | Vérifier `openstack volume type list` |
| "Snapshot not found" | Snapshot supprimé | Vérifier l'existence |
| "Volume still creating" | Timeout | Augmenter timeout ou attendre |

## Checkpoint

- [ ] J'ai créé des volumes Cinder avec Terraform
- [ ] Je sais attacher et détacher des volumes aux instances
- [ ] J'ai testé la création de snapshots de volumes
- [ ] Je comprends la configuration boot from volume avec block_device
- [ ] Je sais gérer des volumes multiples avec for_each et les monter via user_data

## Ressources

- [openstack_blockstorage_volume_v3](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/resources/blockstorage_volume_v3)
- [openstack_blockstorage_snapshot_v3](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/resources/blockstorage_snapshot_v3)

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-05-module-instance-standard]]
