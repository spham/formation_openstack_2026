# Ressources Réseau Terraform

## Introduction

Les ressources réseau Terraform pour OpenStack permettent de gérer l'intégralité de l'infrastructure Neutron : réseaux, sous-réseaux, routeurs, security groups, floating IPs, et ports. Une bonne gestion du réseau est cruciale car c'est souvent la source des problèmes les plus complexes à diagnostiquer.

Cette documentation couvre la création d'une infrastructure réseau complète avec Terraform, des patterns réutilisables pour différents scénarios, et les bonnes pratiques pour éviter les problèmes courants.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-01-terraform-provider-config|04-01 Configuration du Provider]]
- Comprendre les concepts Neutron : [[openstack-learning/01-concepts/01-04-neutron-reseau|Neutron Réseau]]
- Connaître les bases du routage réseau et des security groups
- Disposer d'un réseau externe configuré dans OpenStack

## Points à Apprendre

### [[Réseaux et sous-réseaux]]
### [[Routeurs]]
### [[Security Groups]]
### [[Floating IPs]]
### [[Ports]]

## Infrastructure Réseau Complète

```hcl
# Réseau privé
resource "openstack_networking_network_v2" "private" {
  name           = "${var.prefix}-private-net"
  admin_state_up = true
}

# Sous-réseau
resource "openstack_networking_subnet_v2" "private" {
  name            = "${var.prefix}-private-subnet"
  network_id      = openstack_networking_network_v2.private.id
  cidr            = "192.168.100.0/24"
  ip_version      = 4
  gateway_ip      = "192.168.100.1"
  dns_nameservers = ["8.8.8.8", "8.8.4.4"]

  allocation_pool {
    start = "192.168.100.10"
    end   = "192.168.100.200"
  }
}

# Référence au réseau externe existant
data "openstack_networking_network_v2" "external" {
  name = "external-net"
}

# Routeur
resource "openstack_networking_router_v2" "main" {
  name                = "${var.prefix}-router"
  admin_state_up      = true
  external_network_id = data.openstack_networking_network_v2.external.id
}

# Interface du routeur vers le réseau privé
resource "openstack_networking_router_interface_v2" "private" {
  router_id = openstack_networking_router_v2.main.id
  subnet_id = openstack_networking_subnet_v2.private.id
}
```

## Security Groups

```hcl
# Security group SSH + ICMP
resource "openstack_networking_secgroup_v2" "base" {
  name        = "${var.prefix}-base-sg"
  description = "Base security group with SSH and ICMP"
}

resource "openstack_networking_secgroup_rule_v2" "ssh" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

resource "openstack_networking_secgroup_rule_v2" "icmp" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "icmp"
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Security group pour serveurs web
resource "openstack_networking_secgroup_v2" "web" {
  name        = "${var.prefix}-web-sg"
  description = "Web servers security group"
}

resource "openstack_networking_secgroup_rule_v2" "http" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 80
  port_range_max    = 80
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.web.id
}

resource "openstack_networking_secgroup_rule_v2" "https" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 443
  port_range_max    = 443
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.web.id
}

# Règle autorisant le trafic depuis un autre SG
resource "openstack_networking_secgroup_v2" "database" {
  name        = "${var.prefix}-database-sg"
  description = "Database servers security group"
}

resource "openstack_networking_secgroup_rule_v2" "mysql_from_web" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 3306
  port_range_max    = 3306
  remote_group_id   = openstack_networking_secgroup_v2.web.id
  security_group_id = openstack_networking_secgroup_v2.database.id
}
```

## Floating IPs

```hcl
# Créer une floating IP
resource "openstack_networking_floatingip_v2" "web" {
  pool = "external-net"
}

# Associer à un port
resource "openstack_networking_floatingip_associate_v2" "web" {
  floating_ip = openstack_networking_floatingip_v2.web.address
  port_id     = openstack_networking_port_v2.web.id
}

# OU associer directement à une instance
resource "openstack_compute_floatingip_associate_v2" "web" {
  floating_ip = openstack_networking_floatingip_v2.web.address
  instance_id = openstack_compute_instance_v2.web.id
}
```

## Ports

```hcl
# Port avec IP fixe
resource "openstack_networking_port_v2" "web" {
  name           = "${var.prefix}-web-port"
  network_id     = openstack_networking_network_v2.private.id
  admin_state_up = true

  fixed_ip {
    subnet_id  = openstack_networking_subnet_v2.private.id
    ip_address = "192.168.100.50"
  }

  security_group_ids = [
    openstack_networking_secgroup_v2.base.id,
    openstack_networking_secgroup_v2.web.id,
  ]
}

# Instance utilisant ce port
resource "openstack_compute_instance_v2" "web" {
  name      = "${var.prefix}-web"
  image_id  = data.openstack_images_image_v2.ubuntu.id
  flavor_id = data.openstack_compute_flavor_v2.small.id
  key_pair  = "default-key"

  network {
    port = openstack_networking_port_v2.web.id
  }
}
```

## Infrastructure Multi-Tier

```hcl
# Variables
variable "prefix" {
  default = "myapp"
}

variable "tiers" {
  type = map(object({
    cidr         = string
    gateway      = string
    pool_start   = string
    pool_end     = string
  }))
  default = {
    "web" = {
      cidr       = "192.168.10.0/24"
      gateway    = "192.168.10.1"
      pool_start = "192.168.10.10"
      pool_end   = "192.168.10.100"
    }
    "app" = {
      cidr       = "192.168.20.0/24"
      gateway    = "192.168.20.1"
      pool_start = "192.168.20.10"
      pool_end   = "192.168.20.100"
    }
    "db" = {
      cidr       = "192.168.30.0/24"
      gateway    = "192.168.30.1"
      pool_start = "192.168.30.10"
      pool_end   = "192.168.30.50"
    }
  }
}

# Réseaux par tier
resource "openstack_networking_network_v2" "tiers" {
  for_each       = var.tiers
  name           = "${var.prefix}-${each.key}-net"
  admin_state_up = true
}

resource "openstack_networking_subnet_v2" "tiers" {
  for_each        = var.tiers
  name            = "${var.prefix}-${each.key}-subnet"
  network_id      = openstack_networking_network_v2.tiers[each.key].id
  cidr            = each.value.cidr
  gateway_ip      = each.value.gateway
  dns_nameservers = ["8.8.8.8"]

  allocation_pool {
    start = each.value.pool_start
    end   = each.value.pool_end
  }
}

# Routeur connecté à tous les tiers
resource "openstack_networking_router_v2" "main" {
  name                = "${var.prefix}-router"
  external_network_id = data.openstack_networking_network_v2.external.id
}

resource "openstack_networking_router_interface_v2" "tiers" {
  for_each  = var.tiers
  router_id = openstack_networking_router_v2.main.id
  subnet_id = openstack_networking_subnet_v2.tiers[each.key].id
}
```

## Diagramme Architecture

```mermaid
graph TB
    subgraph "External"
        INET[Internet]
        EXT_NET[external-net]
    end

    subgraph "Routeur"
        ROUTER[main-router]
    end

    subgraph "Tier Web"
        WEB_NET[web-net<br>192.168.10.0/24]
        WEB1[web-01]
        WEB2[web-02]
    end

    subgraph "Tier App"
        APP_NET[app-net<br>192.168.20.0/24]
        APP1[app-01]
        APP2[app-02]
    end

    subgraph "Tier DB"
        DB_NET[db-net<br>192.168.30.0/24]
        DB1[db-01]
    end

    INET --> EXT_NET
    EXT_NET --> ROUTER
    ROUTER --> WEB_NET
    ROUTER --> APP_NET
    ROUTER --> DB_NET

    WEB_NET --> WEB1
    WEB_NET --> WEB2
    APP_NET --> APP1
    APP_NET --> APP2
    DB_NET --> DB1
```

## Outputs Réseau

```hcl
output "network_ids" {
  value = {
    for k, v in openstack_networking_network_v2.tiers : k => v.id
  }
}

output "subnet_ids" {
  value = {
    for k, v in openstack_networking_subnet_v2.tiers : k => v.id
  }
}

output "router_id" {
  value = openstack_networking_router_v2.main.id
}

output "security_group_ids" {
  value = {
    base     = openstack_networking_secgroup_v2.base.id
    web      = openstack_networking_secgroup_v2.web.id
    database = openstack_networking_secgroup_v2.database.id
  }
}

output "floating_ips" {
  value = {
    web = openstack_networking_floatingip_v2.web.address
  }
}
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Subnet CIDR overlap" | CIDRs qui se chevauchent | Vérifier les plages |
| "External network not found" | Mauvais nom de réseau | Vérifier avec `openstack network list` |
| "Port in use" | Port déjà attaché | Détacher d'abord |
| "Router interface add failed" | Subnet déjà connecté | Vérifier les interfaces existantes |
| "Security group rule conflict" | Règle dupliquée | Vérifier les règles existantes |

## Ressources

- [openstack_networking_network_v2](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/resources/networking_network_v2)
- [openstack_networking_secgroup_v2](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/resources/networking_secgroup_v2)
- [openstack_networking_floatingip_v2](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/resources/networking_floatingip_v2)

## Automatisation

### Module Réseau Complet

```hcl
# modules/network/main.tf
terraform {
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# Data source réseau externe
data "openstack_networking_network_v2" "external" {
  name     = var.external_network_name
  external = true
}

# Réseau privé
resource "openstack_networking_network_v2" "network" {
  name           = "${var.name_prefix}-network"
  admin_state_up = true
}

# Sous-réseau
resource "openstack_networking_subnet_v2" "subnet" {
  name            = "${var.name_prefix}-subnet"
  network_id      = openstack_networking_network_v2.network.id
  cidr            = var.subnet_cidr
  ip_version      = 4
  dns_nameservers = var.dns_nameservers

  allocation_pool {
    start = var.allocation_pool_start
    end   = var.allocation_pool_end
  }
}

# Routeur
resource "openstack_networking_router_v2" "router" {
  name                = "${var.name_prefix}-router"
  admin_state_up      = true
  external_network_id = data.openstack_networking_network_v2.external.id
}

# Interface routeur
resource "openstack_networking_router_interface_v2" "interface" {
  router_id = openstack_networking_router_v2.router.id
  subnet_id = openstack_networking_subnet_v2.subnet.id
}

# Security group base
resource "openstack_networking_secgroup_v2" "base" {
  name        = "${var.name_prefix}-base-sg"
  description = "Security group de base"
}

# Règles SSH et ICMP
resource "openstack_networking_secgroup_rule_v2" "ssh" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = var.ssh_allowed_cidr
  security_group_id = openstack_networking_secgroup_v2.base.id
}

resource "openstack_networking_secgroup_rule_v2" "icmp" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "icmp"
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Security group web
resource "openstack_networking_secgroup_v2" "web" {
  count       = var.create_web_sg ? 1 : 0
  name        = "${var.name_prefix}-web-sg"
  description = "Security group pour serveurs web"
}

resource "openstack_networking_secgroup_rule_v2" "http" {
  count             = var.create_web_sg ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 80
  port_range_max    = 80
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.web[0].id
}

resource "openstack_networking_secgroup_rule_v2" "https" {
  count             = var.create_web_sg ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 443
  port_range_max    = 443
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.web[0].id
}

# modules/network/variables.tf
variable "name_prefix" {
  description = "Préfixe pour les noms de ressources"
  type        = string
}

variable "subnet_cidr" {
  description = "CIDR du sous-réseau"
  type        = string
  default     = "192.168.100.0/24"
}

variable "allocation_pool_start" {
  description = "Début du pool DHCP"
  type        = string
  default     = "192.168.100.10"
}

variable "allocation_pool_end" {
  description = "Fin du pool DHCP"
  type        = string
  default     = "192.168.100.250"
}

variable "dns_nameservers" {
  description = "Serveurs DNS"
  type        = list(string)
  default     = ["8.8.8.8", "8.8.4.4"]
}

variable "external_network_name" {
  description = "Nom du réseau externe"
  type        = string
  default     = "external-net"
}

variable "ssh_allowed_cidr" {
  description = "CIDR autorisé pour SSH"
  type        = string
  default     = "0.0.0.0/0"
}

variable "create_web_sg" {
  description = "Créer un security group web"
  type        = bool
  default     = false
}

# modules/network/outputs.tf
output "network_id" {
  description = "ID du réseau"
  value       = openstack_networking_network_v2.network.id
}

output "subnet_id" {
  description = "ID du sous-réseau"
  value       = openstack_networking_subnet_v2.subnet.id
}

output "router_id" {
  description = "ID du routeur"
  value       = openstack_networking_router_v2.router.id
}

output "base_sg_id" {
  description = "ID du security group base"
  value       = openstack_networking_secgroup_v2.base.id
}

output "web_sg_id" {
  description = "ID du security group web"
  value       = var.create_web_sg ? openstack_networking_secgroup_v2.web[0].id : null
}
```

> **PRA** : Ce module Terraform permet de recréer une infrastructure réseau complète (network, subnet, router, security groups) de manière reproductible avec support multi-environnement et règles de sécurité configurables.

## Checkpoint

- [ ] J'ai créé une infrastructure réseau complète (réseau, sous-réseau, routeur)
- [ ] Je sais configurer des security groups avec des règles personnalisées
- [ ] J'ai testé l'allocation et l'association de floating IPs
- [ ] Je comprends la création de ports avec IP fixe
- [ ] Je sais déployer une architecture multi-tier avec for_each

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-04-ressources-stockage]]
