# Data Sources Terraform OpenStack

## Introduction

Les data sources Terraform permettent de récupérer des informations sur des ressources existantes dans OpenStack sans les gérer directement. Elles sont essentielles pour référencer des éléments partagés (images, flavors, réseaux externes) ou créés en dehors de Terraform. L'utilisation de data sources plutôt que de valeurs codées en dur rend le code plus portable et robuste.

Les data sources résolvent les noms en IDs, vérifient l'existence des ressources avant le déploiement, et permettent d'extraire des attributs utiles (taille d'image, specs de flavor, CIDR de réseau). Elles échouent au plan si la ressource n'existe pas, évitant des erreurs tardives à l'apply.

Cette documentation couvre les data sources les plus utilisées pour Nova, Glance, Neutron et Cinder, avec des patterns pour gérer les cas dynamiques et multiples ressources.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-01-terraform-provider-config|04-01 Configuration du Provider]]
- Disposer de ressources OpenStack existantes (images, flavors, réseaux)
- Comprendre la différence entre resources et data sources
- Connaître les patterns Terraform pour gérer les ressources conditionnelles

## Points à Apprendre

### [[Data sources compute]]
### [[Data sources images]]
### [[Data sources réseau]]
### [[Data sources stockage]]
### [[Patterns avancés]]

## Data Sources Compute

```hcl
# Récupérer un flavor par nom
data "openstack_compute_flavor_v2" "small" {
  name = "m1.small"
}

# Récupérer un flavor par specs
data "openstack_compute_flavor_v2" "by_specs" {
  vcpus = 2
  ram   = 4096
}

# Keypair existante
data "openstack_compute_keypair_v2" "default" {
  name = "default-key"
}

# Availability zones
data "openstack_compute_availability_zones_v2" "zones" {}

# Server group
data "openstack_compute_servergroup_v2" "antiaffinity" {
  name = "web-servers-group"
}

# Utilisation
resource "openstack_compute_instance_v2" "app" {
  name      = "app-server"
  flavor_id = data.openstack_compute_flavor_v2.small.id
  key_pair  = data.openstack_compute_keypair_v2.default.name

  availability_zone = data.openstack_compute_availability_zones_v2.zones.names[0]

  scheduler_hints {
    group = data.openstack_compute_servergroup_v2.antiaffinity.id
  }

  # ...
}

# Outputs utiles
output "flavor_specs" {
  value = {
    id    = data.openstack_compute_flavor_v2.small.id
    vcpus = data.openstack_compute_flavor_v2.small.vcpus
    ram   = data.openstack_compute_flavor_v2.small.ram
    disk  = data.openstack_compute_flavor_v2.small.disk
  }
}

output "available_zones" {
  value = data.openstack_compute_availability_zones_v2.zones.names
}
```

## Data Sources Images

```hcl
# Image par nom (la plus récente)
data "openstack_images_image_v2" "ubuntu" {
  name        = "ubuntu-22.04"
  most_recent = true
}

# Image par tag
data "openstack_images_image_v2" "base" {
  tag         = "base-image"
  most_recent = true
}

# Image par propriétés
data "openstack_images_image_v2" "by_properties" {
  properties = {
    os_distro  = "ubuntu"
    os_version = "22.04"
  }
  most_recent = true
}

# Image par ID (pour référence explicite)
data "openstack_images_image_v2" "specific" {
  name = "ubuntu-22.04-2024-01-15"
}

# Plusieurs images avec for_each
variable "os_images" {
  type = map(string)
  default = {
    ubuntu = "ubuntu-22.04"
    debian = "debian-12"
    rocky  = "rocky-9"
  }
}

data "openstack_images_image_v2" "images" {
  for_each    = var.os_images
  name        = each.value
  most_recent = true
}

# Utilisation
resource "openstack_compute_instance_v2" "multi_os" {
  for_each = var.os_images

  name     = "${each.key}-server"
  image_id = data.openstack_images_image_v2.images[each.key].id
  # ...
}

# Outputs
output "ubuntu_image_info" {
  value = {
    id          = data.openstack_images_image_v2.ubuntu.id
    size        = data.openstack_images_image_v2.ubuntu.size_bytes
    min_disk    = data.openstack_images_image_v2.ubuntu.min_disk_gb
    min_ram     = data.openstack_images_image_v2.ubuntu.min_ram_mb
    created_at  = data.openstack_images_image_v2.ubuntu.created_at
    checksum    = data.openstack_images_image_v2.ubuntu.checksum
  }
}
```

## Data Sources Réseau

```hcl
# Réseau externe
data "openstack_networking_network_v2" "external" {
  name     = "external-net"
  external = true
}

# Réseau par ID
data "openstack_networking_network_v2" "by_id" {
  network_id = "abc123-..."
}

# Sous-réseau
data "openstack_networking_subnet_v2" "private" {
  name = "private-subnet"
}

# Sous-réseau par CIDR
data "openstack_networking_subnet_v2" "by_cidr" {
  cidr = "192.168.1.0/24"
}

# Routeur
data "openstack_networking_router_v2" "main" {
  name = "main-router"
}

# Security group
data "openstack_networking_secgroup_v2" "default" {
  name = "default"
}

# Port
data "openstack_networking_port_v2" "existing" {
  name = "my-port"
}

# Floating IP par adresse
data "openstack_networking_floatingip_v2" "reserved" {
  address = "203.0.113.50"
}

# Utilisation combinée
resource "openstack_compute_instance_v2" "with_network" {
  name       = "network-instance"
  image_id   = data.openstack_images_image_v2.ubuntu.id
  flavor_id  = data.openstack_compute_flavor_v2.small.id
  key_pair   = "default-key"

  security_groups = [
    data.openstack_networking_secgroup_v2.default.name
  ]

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}

resource "openstack_networking_floatingip_associate_v2" "fip" {
  floating_ip = data.openstack_networking_floatingip_v2.reserved.address
  instance_id = openstack_compute_instance_v2.with_network.id
}
```

## Data Sources Stockage

```hcl
# Volume existant
data "openstack_blockstorage_volume_v3" "data_volume" {
  name = "persistent-data"
}

# Snapshot
data "openstack_blockstorage_snapshot_v3" "backup" {
  name        = "weekly-backup"
  most_recent = true
}

# Volume type
data "openstack_blockstorage_availability_zones_v3" "zones" {}

# Utilisation
resource "openstack_compute_instance_v2" "with_existing_volume" {
  name       = "instance-existing-vol"
  image_id   = data.openstack_images_image_v2.ubuntu.id
  flavor_id  = data.openstack_compute_flavor_v2.small.id
  key_pair   = "default-key"

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}

resource "openstack_compute_volume_attach_v2" "attach" {
  instance_id = openstack_compute_instance_v2.with_existing_volume.id
  volume_id   = data.openstack_blockstorage_volume_v3.data_volume.id
}

# Créer un volume depuis un snapshot existant
resource "openstack_blockstorage_volume_v3" "restored" {
  name        = "restored-from-backup"
  size        = data.openstack_blockstorage_snapshot_v3.backup.size
  snapshot_id = data.openstack_blockstorage_snapshot_v3.backup.id
}
```

## Patterns Avancés

### Gestion des Ressources Optionnelles

```hcl
# Data source conditionnelle
variable "use_existing_network" {
  type    = bool
  default = false
}

variable "existing_network_name" {
  type    = string
  default = ""
}

data "openstack_networking_network_v2" "existing" {
  count = var.use_existing_network ? 1 : 0
  name  = var.existing_network_name
}

resource "openstack_networking_network_v2" "new" {
  count = var.use_existing_network ? 0 : 1
  name  = "${var.prefix}-network"
}

locals {
  network_id = var.use_existing_network ? (
    data.openstack_networking_network_v2.existing[0].id
  ) : (
    openstack_networking_network_v2.new[0].id
  )
}
```

### Résolution Dynamique de Multiples Ressources

```hcl
# Liste d'images à résoudre
variable "instance_configs" {
  type = map(object({
    image_name  = string
    flavor_name = string
  }))
  default = {
    "web-1" = { image_name = "ubuntu-22.04", flavor_name = "m1.small" }
    "web-2" = { image_name = "ubuntu-22.04", flavor_name = "m1.small" }
    "db-1"  = { image_name = "ubuntu-22.04", flavor_name = "m1.medium" }
  }
}

# Collecter les noms uniques
locals {
  unique_images  = toset([for k, v in var.instance_configs : v.image_name])
  unique_flavors = toset([for k, v in var.instance_configs : v.flavor_name])
}

# Data sources pour chaque nom unique
data "openstack_images_image_v2" "images" {
  for_each    = local.unique_images
  name        = each.value
  most_recent = true
}

data "openstack_compute_flavor_v2" "flavors" {
  for_each = local.unique_flavors
  name     = each.value
}

# Créer les instances
resource "openstack_compute_instance_v2" "instances" {
  for_each = var.instance_configs

  name      = each.key
  image_id  = data.openstack_images_image_v2.images[each.value.image_name].id
  flavor_id = data.openstack_compute_flavor_v2.flavors[each.value.flavor_name].id
  key_pair  = "default-key"

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}
```

### Validation avec Data Sources

```hcl
# Vérifier qu'une image existe avant déploiement
variable "required_image" {
  type    = string
  default = "ubuntu-22.04"
}

data "openstack_images_image_v2" "validate" {
  name        = var.required_image
  most_recent = true

  lifecycle {
    postcondition {
      condition     = self.min_disk_gb <= 40
      error_message = "Image requires more than 40GB disk, adjust boot volume size."
    }
  }
}

# Vérifier les quotas disponibles (via flavor)
data "openstack_compute_flavor_v2" "target" {
  name = var.flavor_name

  lifecycle {
    postcondition {
      condition     = self.ram >= 2048
      error_message = "Flavor must have at least 2GB RAM for this workload."
    }
  }
}
```

## Diagramme Flux Data Sources

```mermaid
graph LR
    subgraph "Terraform Configuration"
        VAR[Variables<br>Noms/Tags]
        DS[Data Sources]
        RES[Resources]
    end

    subgraph "OpenStack APIs"
        GLANCE[Glance<br>Images]
        NOVA[Nova<br>Flavors, Keypairs]
        NEUTRON[Neutron<br>Networks, SGs]
        CINDER[Cinder<br>Volumes]
    end

    VAR --> DS
    DS --> |Query| GLANCE
    DS --> |Query| NOVA
    DS --> |Query| NEUTRON
    DS --> |Query| CINDER

    GLANCE --> |ID, Attributes| DS
    NOVA --> |ID, Attributes| DS
    NEUTRON --> |ID, Attributes| DS
    CINDER --> |ID, Attributes| DS

    DS --> |Resolved IDs| RES
```

## Liste Complète des Data Sources

| Service | Data Source | Usage Principal |
|---------|-------------|-----------------|
| **Compute** | `openstack_compute_flavor_v2` | Résoudre flavor par nom/specs |
| | `openstack_compute_keypair_v2` | Référencer keypair existante |
| | `openstack_compute_availability_zones_v2` | Lister les AZ |
| | `openstack_compute_servergroup_v2` | Référencer server group |
| **Images** | `openstack_images_image_v2` | Résoudre image par nom/tag |
| **Network** | `openstack_networking_network_v2` | Résoudre réseau |
| | `openstack_networking_subnet_v2` | Résoudre sous-réseau |
| | `openstack_networking_router_v2` | Référencer routeur |
| | `openstack_networking_secgroup_v2` | Référencer security group |
| | `openstack_networking_port_v2` | Référencer port |
| | `openstack_networking_floatingip_v2` | Référencer floating IP |
| **Storage** | `openstack_blockstorage_volume_v3` | Référencer volume |
| | `openstack_blockstorage_snapshot_v3` | Référencer snapshot |
| **Identity** | `openstack_identity_project_v3` | Référencer projet |
| | `openstack_identity_user_v3` | Référencer utilisateur |
| | `openstack_identity_role_v3` | Référencer rôle |

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "No image found" | Nom incorrect ou image absente | Vérifier avec `openstack image list` |
| "Multiple resources found" | Plusieurs ressources avec même nom | Ajouter `most_recent = true` ou filtres |
| "Flavor not found" | Flavor inexistant | Vérifier avec `openstack flavor list` |
| "No matching network" | Réseau absent | Vérifier nom exact et permissions |
| "Attribute not exported" | Attribut non disponible | Consulter la documentation du provider |

## Ressources

- [OpenStack Provider Data Sources](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs)
- [Terraform Data Sources](https://developer.hashicorp.com/terraform/language/data-sources)

## Automatisation

### Module Data Sources avec Validation

```hcl
# modules/openstack-datasources/main.tf
terraform {
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# Images
data "openstack_images_image_v2" "images" {
  for_each    = toset(var.image_names)
  name        = each.value
  most_recent = true

  lifecycle {
    postcondition {
      condition     = self.status == "active"
      error_message = "Image ${each.value} n'est pas active"
    }
    postcondition {
      condition     = self.min_disk_gb <= var.max_disk_requirement
      error_message = "Image ${each.value} nécessite plus de ${var.max_disk_requirement}GB"
    }
  }
}

# Flavors
data "openstack_compute_flavor_v2" "flavors" {
  for_each = toset(var.flavor_names)
  name     = each.value

  lifecycle {
    postcondition {
      condition     = self.ram >= var.min_ram_mb
      error_message = "Flavor ${each.value} a moins de ${var.min_ram_mb}MB RAM"
    }
  }
}

# Réseaux
data "openstack_networking_network_v2" "networks" {
  for_each = toset(var.network_names)
  name     = each.value

  lifecycle {
    postcondition {
      condition     = self.admin_state_up == true
      error_message = "Réseau ${each.value} n'est pas actif"
    }
  }
}

# Réseau externe
data "openstack_networking_network_v2" "external" {
  count    = var.external_network_name != "" ? 1 : 0
  name     = var.external_network_name
  external = true

  lifecycle {
    postcondition {
      condition     = self.external == true
      error_message = "Le réseau ${var.external_network_name} n'est pas externe"
    }
  }
}

# Security groups
data "openstack_networking_secgroup_v2" "secgroups" {
  for_each = toset(var.security_group_names)
  name     = each.value
}

# Keypairs
data "openstack_compute_keypair_v2" "keypairs" {
  for_each = toset(var.keypair_names)
  name     = each.value
}

# Availability zones
data "openstack_compute_availability_zones_v2" "zones" {}

# modules/openstack-datasources/variables.tf
variable "image_names" {
  description = "Noms des images à résoudre"
  type        = list(string)
  default     = []
}

variable "flavor_names" {
  description = "Noms des flavors à résoudre"
  type        = list(string)
  default     = []
}

variable "network_names" {
  description = "Noms des réseaux à résoudre"
  type        = list(string)
  default     = []
}

variable "external_network_name" {
  description = "Nom du réseau externe"
  type        = string
  default     = ""
}

variable "security_group_names" {
  description = "Noms des security groups"
  type        = list(string)
  default     = []
}

variable "keypair_names" {
  description = "Noms des keypairs"
  type        = list(string)
  default     = []
}

variable "max_disk_requirement" {
  description = "Taille disque max requise (GB)"
  type        = number
  default     = 100
}

variable "min_ram_mb" {
  description = "RAM minimum requise (MB)"
  type        = number
  default     = 512
}

# modules/openstack-datasources/outputs.tf
output "image_ids" {
  description = "Map des IDs d'images"
  value = {
    for k, v in data.openstack_images_image_v2.images : k => v.id
  }
}

output "image_details" {
  description = "Détails complets des images"
  value = {
    for k, v in data.openstack_images_image_v2.images : k => {
      id          = v.id
      min_disk_gb = v.min_disk_gb
      min_ram_mb  = v.min_ram_mb
      size_bytes  = v.size_bytes
      status      = v.status
    }
  }
}

output "flavor_ids" {
  description = "Map des IDs de flavors"
  value = {
    for k, v in data.openstack_compute_flavor_v2.flavors : k => v.id
  }
}

output "flavor_specs" {
  description = "Specs des flavors"
  value = {
    for k, v in data.openstack_compute_flavor_v2.flavors : k => {
      id    = v.id
      vcpus = v.vcpus
      ram   = v.ram
      disk  = v.disk
    }
  }
}

output "network_ids" {
  description = "Map des IDs de réseaux"
  value = {
    for k, v in data.openstack_networking_network_v2.networks : k => v.id
  }
}

output "external_network_id" {
  description = "ID du réseau externe"
  value       = var.external_network_name != "" ? data.openstack_networking_network_v2.external[0].id : null
}

output "security_group_ids" {
  description = "Map des IDs de security groups"
  value = {
    for k, v in data.openstack_networking_secgroup_v2.secgroups : k => v.id
  }
}

output "availability_zones" {
  description = "Liste des zones de disponibilité"
  value       = data.openstack_compute_availability_zones_v2.zones.names
}

# Exemple d'utilisation
# main.tf
module "datasources" {
  source = "./modules/openstack-datasources"

  image_names  = ["ubuntu-22.04", "debian-12", "rocky-9"]
  flavor_names = ["m1.small", "m1.medium", "m1.large"]
  network_names = ["private-net"]
  external_network_name = "external-net"
  security_group_names = ["default", "web-servers"]
  keypair_names = ["default-key"]

  max_disk_requirement = 50
  min_ram_mb          = 2048
}

output "resolved_images" {
  value = module.datasources.image_ids
}

output "resolved_flavors" {
  value = module.datasources.flavor_specs
}
```

> **PRA** : Ce module data sources permet de résoudre et valider automatiquement les ressources OpenStack existantes (images, flavors, réseaux) avec validations intégrées pour garantir leur disponibilité et conformité avant déploiement.

## Checkpoint

- [ ] Je comprends quand utiliser data sources vs resources
- [ ] J'ai testé la résolution d'images et flavors avec data sources
- [ ] Je sais utiliser most_recent et les filtres pour obtenir la bonne ressource
- [ ] J'ai implémenté des patterns dynamiques avec for_each sur data sources
- [ ] Je sais ajouter des validations avec lifecycle postconditions

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-08-gitlab-ci-terraform]]
