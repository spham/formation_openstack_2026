# Ressources Compute Terraform

## Introduction

Les ressources compute sont au cœur de tout déploiement OpenStack avec Terraform. La ressource principale `openstack_compute_instance_v2` permet de créer et gérer des instances (VMs) de manière déclarative. Elle supporte toutes les fonctionnalités Nova : flavors, images, réseaux, volumes, metadata, user_data, et scheduling.

Cette documentation couvre la création d'instances simples et avancées, la gestion du cycle de vie, et les patterns courants pour des déploiements reproductibles.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-01-terraform-provider-config|04-01 Configuration du Provider]]
- Comprendre les concepts Nova : [[openstack-learning/01-concepts/01-03-nova-compute|Nova Compute]]
- Disposer d'images et flavors dans OpenStack
- Avoir un réseau configuré pour les instances

## Points à Apprendre

### [[Instances basiques]]
- Création simple
- Images et flavors
- Key pairs

### [[Configuration avancée]]
- User data (cloud-init)
- Metadata
- Scheduling hints

### [[Volumes et stockage]]
- Boot from volume
- Volumes additionnels
- Block device mapping

### [[Lifecycle management]]
- Create before destroy
- Ignore changes
- Timeouts

## Ressource Instance de Base

```hcl
# Instance simple
resource "openstack_compute_instance_v2" "basic" {
  name            = "basic-instance"
  image_name      = "ubuntu-22.04"
  flavor_name     = "m1.small"
  key_pair        = "my-keypair"
  security_groups = ["default"]

  network {
    name = "private-net"
  }
}
```

### Avec Data Sources (Recommandé)

```hcl
# Data sources pour résoudre les IDs
data "openstack_images_image_v2" "ubuntu" {
  name        = "ubuntu-22.04"
  most_recent = true
}

data "openstack_compute_flavor_v2" "small" {
  name = "m1.small"
}

data "openstack_networking_network_v2" "private" {
  name = "private-net"
}

data "openstack_compute_keypair_v2" "mykey" {
  name = "default-key"
}

# Instance avec références
resource "openstack_compute_instance_v2" "web" {
  name            = "web-server"
  image_id        = data.openstack_images_image_v2.ubuntu.id
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = data.openstack_compute_keypair_v2.mykey.name
  security_groups = ["default", "web-servers"]

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  tags = ["web", "production"]
}
```

## User Data (Cloud-Init)

```hcl
# Inline
resource "openstack_compute_instance_v2" "with_userdata" {
  name       = "configured-instance"
  image_id   = data.openstack_images_image_v2.ubuntu.id
  flavor_id  = data.openstack_compute_flavor_v2.small.id
  key_pair   = "default-key"

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  user_data = <<-EOF
    #cloud-config
    package_update: true
    packages:
      - nginx
      - curl
    runcmd:
      - systemctl enable nginx
      - systemctl start nginx
  EOF
}

# Depuis un fichier
resource "openstack_compute_instance_v2" "with_file" {
  name       = "configured-instance"
  image_id   = data.openstack_images_image_v2.ubuntu.id
  flavor_id  = data.openstack_compute_flavor_v2.small.id
  key_pair   = "default-key"

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  user_data = file("${path.module}/cloud-init.yaml")
}

# Avec templatefile
resource "openstack_compute_instance_v2" "templated" {
  name       = "templated-instance"
  image_id   = data.openstack_images_image_v2.ubuntu.id
  flavor_id  = data.openstack_compute_flavor_v2.small.id
  key_pair   = "default-key"

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  user_data = templatefile("${path.module}/cloud-init.yaml.tpl", {
    hostname     = "web-server-01"
    environment  = var.environment
    packages     = ["nginx", "docker.io"]
  })
}
```

### Template cloud-init

```yaml
# cloud-init.yaml.tpl
#cloud-config
hostname: ${hostname}

write_files:
  - path: /etc/environment
    content: |
      ENVIRONMENT=${environment}
    append: true

package_update: true
packages:
%{ for pkg in packages ~}
  - ${pkg}
%{ endfor ~}

runcmd:
  - echo "Instance configured for ${environment}"
```

## Metadata

```hcl
resource "openstack_compute_instance_v2" "with_metadata" {
  name       = "instance-with-metadata"
  image_id   = data.openstack_images_image_v2.ubuntu.id
  flavor_id  = data.openstack_compute_flavor_v2.small.id
  key_pair   = "default-key"

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  metadata = {
    environment = "production"
    role        = "webserver"
    owner       = "devops-team"
    managed_by  = "terraform"
  }
}
```

## Boot from Volume

```hcl
# Créer une instance qui boot depuis un volume
resource "openstack_compute_instance_v2" "boot_from_volume" {
  name            = "persistent-instance"
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = "default-key"
  security_groups = ["default"]

  block_device {
    uuid                  = data.openstack_images_image_v2.ubuntu.id
    source_type           = "image"
    destination_type      = "volume"
    volume_size           = 40
    boot_index            = 0
    delete_on_termination = true
  }

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}

# Avec volume préexistant
resource "openstack_blockstorage_volume_v3" "boot_volume" {
  name        = "boot-volume"
  size        = 40
  image_id    = data.openstack_images_image_v2.ubuntu.id
  volume_type = "standard"
}

resource "openstack_compute_instance_v2" "from_existing_volume" {
  name            = "instance-existing-volume"
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = "default-key"
  security_groups = ["default"]

  block_device {
    uuid                  = openstack_blockstorage_volume_v3.boot_volume.id
    source_type           = "volume"
    destination_type      = "volume"
    boot_index            = 0
    delete_on_termination = false
  }

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}
```

## Volumes Additionnels

```hcl
# Volume de données
resource "openstack_blockstorage_volume_v3" "data" {
  name = "data-volume"
  size = 100
}

# Attachement
resource "openstack_compute_volume_attach_v2" "attach" {
  instance_id = openstack_compute_instance_v2.web.id
  volume_id   = openstack_blockstorage_volume_v3.data.id
  device      = "/dev/vdb"
}
```

## Instances Multiples

```hcl
# Avec count
resource "openstack_compute_instance_v2" "workers" {
  count = 3

  name            = "worker-${count.index + 1}"
  image_id        = data.openstack_images_image_v2.ubuntu.id
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = "default-key"
  security_groups = ["default"]

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  metadata = {
    index = count.index
    role  = "worker"
  }
}

# Avec for_each
variable "instances" {
  type = map(object({
    flavor = string
    image  = string
  }))
  default = {
    "web-01" = { flavor = "m1.small", image = "ubuntu-22.04" }
    "web-02" = { flavor = "m1.small", image = "ubuntu-22.04" }
    "db-01"  = { flavor = "m1.medium", image = "ubuntu-22.04" }
  }
}

data "openstack_images_image_v2" "images" {
  for_each    = var.instances
  name        = each.value.image
  most_recent = true
}

data "openstack_compute_flavor_v2" "flavors" {
  for_each = toset([for i in var.instances : i.flavor])
  name     = each.value
}

resource "openstack_compute_instance_v2" "instances" {
  for_each = var.instances

  name            = each.key
  image_id        = data.openstack_images_image_v2.images[each.key].id
  flavor_id       = data.openstack_compute_flavor_v2.flavors[each.value.flavor].id
  key_pair        = "default-key"
  security_groups = ["default"]

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}
```

## Scheduling Hints

```hcl
# Server group pour anti-affinity
resource "openstack_compute_servergroup_v2" "webservers" {
  name     = "webservers-group"
  policies = ["anti-affinity"]
}

resource "openstack_compute_instance_v2" "web" {
  count = 3

  name            = "web-${count.index + 1}"
  image_id        = data.openstack_images_image_v2.ubuntu.id
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = "default-key"
  security_groups = ["default"]

  scheduler_hints {
    group = openstack_compute_servergroup_v2.webservers.id
  }

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}
```

## Lifecycle Management

```hcl
resource "openstack_compute_instance_v2" "managed" {
  name       = "managed-instance"
  image_id   = data.openstack_images_image_v2.ubuntu.id
  flavor_id  = data.openstack_compute_flavor_v2.small.id
  key_pair   = "default-key"

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }

  lifecycle {
    # Créer la nouvelle avant de détruire l'ancienne
    create_before_destroy = true

    # Ignorer les changements de user_data (évite recréation)
    ignore_changes = [user_data]

    # Empêcher la destruction accidentelle
    # prevent_destroy = true
  }

  timeouts {
    create = "30m"
    delete = "15m"
  }
}
```

## Outputs

```hcl
output "instance_id" {
  description = "ID of the instance"
  value       = openstack_compute_instance_v2.web.id
}

output "instance_ip" {
  description = "Private IP of the instance"
  value       = openstack_compute_instance_v2.web.access_ip_v4
}

output "instance_all_ips" {
  description = "All IP addresses"
  value       = openstack_compute_instance_v2.web.network[*].fixed_ip_v4
}

# Pour instances multiples
output "worker_ips" {
  value = {
    for k, v in openstack_compute_instance_v2.instances : k => v.access_ip_v4
  }
}
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "No valid host found" | Ressources insuffisantes | Vérifier quota, placement |
| "Image not found" | Nom/ID incorrect | Utiliser data source |
| "Flavor not found" | Flavor inexistant | Vérifier avec `openstack flavor list` |
| "Network not found" | Réseau mal spécifié | Utiliser uuid au lieu de name |
| "Quota exceeded" | Limite atteinte | Augmenter quotas |

## Checkpoint

- [ ] J'ai créé ma première instance avec Terraform et `terraform apply`
- [ ] Je sais utiliser les data sources pour résoudre les images et flavors
- [ ] Je comprends comment injecter du user_data (cloud-init) dans les instances
- [ ] J'ai testé le boot from volume et l'attachement de volumes additionnels
- [ ] Je sais gérer des instances multiples avec count ou for_each

## Ressources

- [openstack_compute_instance_v2](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/resources/compute_instance_v2)
- [Data Sources Compute](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/data-sources/compute_flavor_v2)

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-03-ressources-reseau]]
