# Module Terraform - Instance Standard

## Introduction

Les modules Terraform permettent d'encapsuler et de réutiliser des configurations complexes. Un module "instance standard" regroupe les ressources couramment déployées ensemble : instance, port réseau, security groups, floating IP, et volumes. Cela simplifie le code appelant et garantit la cohérence des déploiements.

Ce module est conçu pour être flexible et couvrir la majorité des cas d'usage de déploiement d'instances dans OpenStack.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-02-ressources-compute|04-02 Ressources Compute]]
- Avoir complété [[openstack-learning/04-terraform/04-03-ressources-reseau|04-03 Ressources Réseau]]
- Avoir complété [[openstack-learning/04-terraform/04-04-ressources-stockage|04-04 Ressources Stockage]]
- Comprendre les concepts de modules Terraform (variables, outputs)
- Savoir structurer un projet Terraform avec modules réutilisables

## Structure du Module

```
modules/
└── compute-instance/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── README.md
```

## Variables

```hcl
# modules/compute-instance/variables.tf

variable "name" {
  description = "Nom de l'instance"
  type        = string
}

variable "image_name" {
  description = "Nom de l'image"
  type        = string
  default     = "ubuntu-22.04"
}

variable "image_id" {
  description = "ID de l'image (prioritaire sur image_name)"
  type        = string
  default     = ""
}

variable "flavor_name" {
  description = "Nom du flavor"
  type        = string
  default     = "m1.small"
}

variable "flavor_id" {
  description = "ID du flavor (prioritaire sur flavor_name)"
  type        = string
  default     = ""
}

variable "key_pair" {
  description = "Nom de la keypair SSH"
  type        = string
}

variable "network_id" {
  description = "ID du réseau"
  type        = string
}

variable "subnet_id" {
  description = "ID du sous-réseau (optionnel, pour IP fixe)"
  type        = string
  default     = ""
}

variable "fixed_ip" {
  description = "IP fixe (optionnel)"
  type        = string
  default     = ""
}

variable "security_group_ids" {
  description = "Liste des IDs de security groups"
  type        = list(string)
  default     = []
}

variable "security_group_names" {
  description = "Liste des noms de security groups"
  type        = list(string)
  default     = ["default"]
}

variable "floating_ip_pool" {
  description = "Pool pour floating IP (vide = pas de floating IP)"
  type        = string
  default     = ""
}

variable "user_data" {
  description = "User data (cloud-init)"
  type        = string
  default     = ""
}

variable "user_data_file" {
  description = "Fichier user data"
  type        = string
  default     = ""
}

variable "metadata" {
  description = "Metadata de l'instance"
  type        = map(string)
  default     = {}
}

variable "tags" {
  description = "Tags de l'instance"
  type        = list(string)
  default     = []
}

variable "boot_from_volume" {
  description = "Booter depuis un volume"
  type        = bool
  default     = false
}

variable "boot_volume_size" {
  description = "Taille du volume de boot (GB)"
  type        = number
  default     = 40
}

variable "boot_volume_delete_on_termination" {
  description = "Supprimer le volume de boot à la destruction"
  type        = bool
  default     = true
}

variable "additional_volumes" {
  description = "Volumes additionnels à créer et attacher"
  type = list(object({
    name = string
    size = number
  }))
  default = []
}

variable "availability_zone" {
  description = "Zone de disponibilité"
  type        = string
  default     = ""
}

variable "server_group_id" {
  description = "ID du server group (pour affinity/anti-affinity)"
  type        = string
  default     = ""
}
```

## Main

```hcl
# modules/compute-instance/main.tf

# Data sources pour résoudre les noms en IDs
data "openstack_images_image_v2" "image" {
  count       = var.image_id == "" ? 1 : 0
  name        = var.image_name
  most_recent = true
}

data "openstack_compute_flavor_v2" "flavor" {
  count = var.flavor_id == "" ? 1 : 0
  name  = var.flavor_name
}

locals {
  image_id  = var.image_id != "" ? var.image_id : data.openstack_images_image_v2.image[0].id
  flavor_id = var.flavor_id != "" ? var.flavor_id : data.openstack_compute_flavor_v2.flavor[0].id

  user_data = var.user_data != "" ? var.user_data : (
    var.user_data_file != "" ? file(var.user_data_file) : ""
  )

  default_metadata = {
    managed_by = "terraform"
  }
  metadata = merge(local.default_metadata, var.metadata)
}

# Port réseau
resource "openstack_networking_port_v2" "port" {
  name           = "${var.name}-port"
  network_id     = var.network_id
  admin_state_up = true

  dynamic "fixed_ip" {
    for_each = var.fixed_ip != "" ? [var.fixed_ip] : []
    content {
      subnet_id  = var.subnet_id
      ip_address = fixed_ip.value
    }
  }

  security_group_ids = length(var.security_group_ids) > 0 ? var.security_group_ids : null
}

# Instance
resource "openstack_compute_instance_v2" "instance" {
  name              = var.name
  flavor_id         = local.flavor_id
  key_pair          = var.key_pair
  availability_zone = var.availability_zone != "" ? var.availability_zone : null
  user_data         = local.user_data != "" ? local.user_data : null
  metadata          = local.metadata
  tags              = var.tags

  # Security groups par nom (si pas d'IDs spécifiés)
  security_groups = length(var.security_group_ids) == 0 ? var.security_group_names : null

  # Réseau via port
  network {
    port = openstack_networking_port_v2.port.id
  }

  # Boot depuis image ou volume
  dynamic "block_device" {
    for_each = var.boot_from_volume ? [1] : []
    content {
      uuid                  = local.image_id
      source_type           = "image"
      destination_type      = "volume"
      volume_size           = var.boot_volume_size
      boot_index            = 0
      delete_on_termination = var.boot_volume_delete_on_termination
    }
  }

  # Si pas boot from volume, spécifier l'image
  image_id = var.boot_from_volume ? null : local.image_id

  # Scheduler hints pour server group
  dynamic "scheduler_hints" {
    for_each = var.server_group_id != "" ? [var.server_group_id] : []
    content {
      group = scheduler_hints.value
    }
  }

  lifecycle {
    ignore_changes = [user_data]
  }
}

# Floating IP
resource "openstack_networking_floatingip_v2" "fip" {
  count = var.floating_ip_pool != "" ? 1 : 0
  pool  = var.floating_ip_pool
}

resource "openstack_networking_floatingip_associate_v2" "fip_assoc" {
  count       = var.floating_ip_pool != "" ? 1 : 0
  floating_ip = openstack_networking_floatingip_v2.fip[0].address
  port_id     = openstack_networking_port_v2.port.id
}

# Volumes additionnels
resource "openstack_blockstorage_volume_v3" "additional" {
  count = length(var.additional_volumes)

  name = "${var.name}-${var.additional_volumes[count.index].name}"
  size = var.additional_volumes[count.index].size
}

resource "openstack_compute_volume_attach_v2" "additional" {
  count = length(var.additional_volumes)

  instance_id = openstack_compute_instance_v2.instance.id
  volume_id   = openstack_blockstorage_volume_v3.additional[count.index].id
}
```

## Outputs

```hcl
# modules/compute-instance/outputs.tf

output "id" {
  description = "ID de l'instance"
  value       = openstack_compute_instance_v2.instance.id
}

output "name" {
  description = "Nom de l'instance"
  value       = openstack_compute_instance_v2.instance.name
}

output "private_ip" {
  description = "IP privée de l'instance"
  value       = openstack_networking_port_v2.port.all_fixed_ips[0]
}

output "floating_ip" {
  description = "Floating IP (si créée)"
  value       = var.floating_ip_pool != "" ? openstack_networking_floatingip_v2.fip[0].address : null
}

output "port_id" {
  description = "ID du port"
  value       = openstack_networking_port_v2.port.id
}

output "volume_ids" {
  description = "IDs des volumes additionnels"
  value       = openstack_blockstorage_volume_v3.additional[*].id
}

output "access_ip" {
  description = "IP d'accès (floating si disponible, sinon privée)"
  value       = var.floating_ip_pool != "" ? openstack_networking_floatingip_v2.fip[0].address : openstack_networking_port_v2.port.all_fixed_ips[0]
}

output "ssh_command" {
  description = "Commande SSH"
  value       = "ssh -i ~/.ssh/id_rsa ubuntu@${var.floating_ip_pool != "" ? openstack_networking_floatingip_v2.fip[0].address : openstack_networking_port_v2.port.all_fixed_ips[0]}"
}
```

## Utilisation du Module

```hcl
# Exemple d'utilisation

module "webserver" {
  source = "./modules/compute-instance"

  name         = "web-server-01"
  image_name   = "ubuntu-22.04"
  flavor_name  = "m1.small"
  key_pair     = "default-key"
  network_id   = openstack_networking_network_v2.private.id

  security_group_names = ["default", "web-servers"]
  floating_ip_pool     = "external-net"

  metadata = {
    role        = "webserver"
    environment = "production"
  }

  tags = ["web", "production"]

  user_data = <<-EOF
    #cloud-config
    packages:
      - nginx
    runcmd:
      - systemctl enable nginx
      - systemctl start nginx
  EOF
}

# Instance avec boot from volume et volumes additionnels
module "database" {
  source = "./modules/compute-instance"

  name                              = "db-server-01"
  image_name                        = "ubuntu-22.04"
  flavor_name                       = "m1.medium"
  key_pair                          = "default-key"
  network_id                        = openstack_networking_network_v2.private.id
  boot_from_volume                  = true
  boot_volume_size                  = 50
  boot_volume_delete_on_termination = false

  security_group_names = ["default", "database"]

  additional_volumes = [
    { name = "data", size = 100 },
    { name = "logs", size = 50 }
  ]

  metadata = {
    role = "database"
  }
}

# Outputs
output "webserver_ip" {
  value = module.webserver.access_ip
}

output "webserver_ssh" {
  value = module.webserver.ssh_command
}

output "database_ip" {
  value = module.database.private_ip
}
```

## Ressources

- [Terraform Modules](https://developer.hashicorp.com/terraform/language/modules)
- [Module Best Practices](https://developer.hashicorp.com/terraform/language/modules/develop)

## Automatisation

### Module Instance Standard Complet

```hcl
# modules/standard-instance/main.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# Data sources
data "openstack_images_image_v2" "image" {
  count       = var.image_id == "" ? 1 : 0
  name        = var.image_name
  most_recent = true
}

data "openstack_compute_flavor_v2" "flavor" {
  count = var.flavor_id == "" ? 1 : 0
  name  = var.flavor_name
}

locals {
  image_id  = var.image_id != "" ? var.image_id : data.openstack_images_image_v2.image[0].id
  flavor_id = var.flavor_id != "" ? var.flavor_id : data.openstack_compute_flavor_v2.flavor[0].id

  metadata = merge(
    {
      managed_by  = "terraform"
      environment = var.environment
      role        = var.role
    },
    var.metadata
  )
}

# Port réseau
resource "openstack_networking_port_v2" "port" {
  name           = "${var.name}-port"
  network_id     = var.network_id
  admin_state_up = true

  dynamic "fixed_ip" {
    for_each = var.fixed_ip != "" ? [1] : []
    content {
      subnet_id  = var.subnet_id
      ip_address = var.fixed_ip
    }
  }

  security_group_ids = var.security_group_ids
}

# Instance
resource "openstack_compute_instance_v2" "instance" {
  name              = var.name
  flavor_id         = local.flavor_id
  key_pair          = var.key_pair
  availability_zone = var.availability_zone
  metadata          = local.metadata
  tags              = var.tags

  # Réseau
  network {
    port = openstack_networking_port_v2.port.id
  }

  # Boot from volume ou image
  dynamic "block_device" {
    for_each = var.boot_from_volume ? [1] : []
    content {
      uuid                  = local.image_id
      source_type           = "image"
      destination_type      = "volume"
      volume_size           = var.boot_volume_size
      boot_index            = 0
      delete_on_termination = var.boot_volume_delete_on_termination
    }
  }

  image_id = var.boot_from_volume ? null : local.image_id

  # User data
  user_data = var.user_data_file != "" ? file(var.user_data_file) : var.user_data

  lifecycle {
    ignore_changes = [user_data]
  }
}

# Floating IP
resource "openstack_networking_floatingip_v2" "fip" {
  count = var.assign_floating_ip ? 1 : 0
  pool  = var.floating_ip_pool
}

resource "openstack_networking_floatingip_associate_v2" "fip_assoc" {
  count       = var.assign_floating_ip ? 1 : 0
  floating_ip = openstack_networking_floatingip_v2.fip[0].address
  port_id     = openstack_networking_port_v2.port.id
}

# Volumes additionnels
resource "openstack_blockstorage_volume_v3" "volumes" {
  for_each = { for v in var.additional_volumes : v.name => v }

  name = "${var.name}-${each.value.name}"
  size = each.value.size
}

resource "openstack_compute_volume_attach_v2" "attachments" {
  for_each = { for v in var.additional_volumes : v.name => v }

  instance_id = openstack_compute_instance_v2.instance.id
  volume_id   = openstack_blockstorage_volume_v3.volumes[each.key].id
}

# modules/standard-instance/variables.tf
variable "name" {
  description = "Nom de l'instance"
  type        = string
}

variable "environment" {
  description = "Environnement (dev, staging, production)"
  type        = string
  default     = "dev"
}

variable "role" {
  description = "Rôle de l'instance (web, app, db, etc.)"
  type        = string
  default     = "generic"
}

variable "image_name" {
  description = "Nom de l'image"
  type        = string
  default     = "ubuntu-22.04"
}

variable "image_id" {
  description = "ID de l'image"
  type        = string
  default     = ""
}

variable "flavor_name" {
  description = "Nom du flavor"
  type        = string
  default     = "m1.small"
}

variable "flavor_id" {
  description = "ID du flavor"
  type        = string
  default     = ""
}

variable "network_id" {
  description = "ID du réseau"
  type        = string
}

variable "subnet_id" {
  description = "ID du sous-réseau"
  type        = string
  default     = ""
}

variable "fixed_ip" {
  description = "IP fixe"
  type        = string
  default     = ""
}

variable "security_group_ids" {
  description = "IDs des security groups"
  type        = list(string)
  default     = []
}

variable "key_pair" {
  description = "Keypair SSH"
  type        = string
}

variable "availability_zone" {
  description = "Zone de disponibilité"
  type        = string
  default     = ""
}

variable "boot_from_volume" {
  description = "Boot depuis volume"
  type        = bool
  default     = false
}

variable "boot_volume_size" {
  description = "Taille volume boot (GB)"
  type        = number
  default     = 40
}

variable "boot_volume_delete_on_termination" {
  description = "Supprimer volume boot à la destruction"
  type        = bool
  default     = true
}

variable "assign_floating_ip" {
  description = "Assigner une floating IP"
  type        = bool
  default     = false
}

variable "floating_ip_pool" {
  description = "Pool de floating IPs"
  type        = string
  default     = "external-net"
}

variable "user_data" {
  description = "User data inline"
  type        = string
  default     = ""
}

variable "user_data_file" {
  description = "Fichier user data"
  type        = string
  default     = ""
}

variable "metadata" {
  description = "Metadata additionnelle"
  type        = map(string)
  default     = {}
}

variable "tags" {
  description = "Tags"
  type        = list(string)
  default     = []
}

variable "additional_volumes" {
  description = "Volumes additionnels"
  type = list(object({
    name = string
    size = number
  }))
  default = []
}

# modules/standard-instance/outputs.tf
output "id" {
  value = openstack_compute_instance_v2.instance.id
}

output "name" {
  value = openstack_compute_instance_v2.instance.name
}

output "private_ip" {
  value = openstack_networking_port_v2.port.all_fixed_ips[0]
}

output "floating_ip" {
  value = var.assign_floating_ip ? openstack_networking_floatingip_v2.fip[0].address : null
}

output "access_ip" {
  value = var.assign_floating_ip ? openstack_networking_floatingip_v2.fip[0].address : openstack_networking_port_v2.port.all_fixed_ips[0]
}
```

> **PRA** : Ce module instance standard permet de recréer des instances OpenStack complètes de manière reproductible avec tous les composants (réseau, stockage, floating IP, user data, metadata) configurables via variables.

## Checkpoint

- [ ] J'ai créé mon premier module Terraform réutilisable
- [ ] Je comprends la structure variables.tf, main.tf, outputs.tf
- [ ] J'ai testé le module avec différentes configurations (boot from volume, floating IP, volumes additionnels)
- [ ] Je sais utiliser dynamic blocks pour gérer les configurations conditionnelles
- [ ] J'ai déployé plusieurs instances en utilisant le même module

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-06-module-reseau-projet]]
