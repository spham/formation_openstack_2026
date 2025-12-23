# Module Terraform - Réseau Projet

## Introduction

Un module réseau projet encapsule toute l'infrastructure réseau nécessaire pour un projet OpenStack : réseau privé, sous-réseau, routeur connecté au réseau externe, security groups de base, et optionnellement des règles de firewall spécifiques. Ce module garantit une isolation réseau cohérente et reproductible pour chaque projet ou environnement.

L'approche modulaire permet de déployer rapidement des environnements identiques (dev, staging, production) avec des paramètres différents (CIDR, quotas, règles de sécurité). Elle simplifie également le nettoyage des ressources en fin de projet.

Ce module est conçu pour s'intégrer avec le module compute-instance, fournissant les IDs de réseau et security groups nécessaires au déploiement d'instances.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-03-ressources-reseau|04-03 Ressources Réseau]]
- Comprendre la composition de modules Terraform
- Connaître les patterns de réseaux multi-tier
- Savoir utiliser les outputs d'un module dans un autre

## Structure du Module

```
modules/
└── project-network/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    ├── security-groups.tf
    └── README.md
```

## Points à Apprendre

### [[Variables du module]]
### [[Ressources réseau]]
### [[Security groups dynamiques]]
### [[Outputs pour intégration]]

## Variables

```hcl
# modules/project-network/variables.tf

variable "project_name" {
  description = "Nom du projet (préfixe pour les ressources)"
  type        = string
}

variable "environment" {
  description = "Environnement (dev, staging, production)"
  type        = string
  default     = "dev"
}

variable "network_cidr" {
  description = "CIDR du réseau privé"
  type        = string
  default     = "192.168.0.0/24"
}

variable "dns_nameservers" {
  description = "Serveurs DNS"
  type        = list(string)
  default     = ["8.8.8.8", "8.8.4.4"]
}

variable "allocation_pool" {
  description = "Pool d'allocation DHCP"
  type = object({
    start = string
    end   = string
  })
  default = null
}

variable "external_network_name" {
  description = "Nom du réseau externe"
  type        = string
  default     = "external-net"
}

variable "create_router" {
  description = "Créer un routeur vers le réseau externe"
  type        = bool
  default     = true
}

variable "enable_dhcp" {
  description = "Activer DHCP sur le sous-réseau"
  type        = bool
  default     = true
}

variable "security_group_rules" {
  description = "Règles de security group additionnelles"
  type = list(object({
    name             = string
    description      = string
    direction        = string
    protocol         = string
    port_range_min   = number
    port_range_max   = number
    remote_ip_prefix = string
  }))
  default = []
}

variable "common_ports" {
  description = "Ports communs à ouvrir"
  type = object({
    ssh   = bool
    http  = bool
    https = bool
    icmp  = bool
  })
  default = {
    ssh   = true
    http  = false
    https = false
    icmp  = true
  }
}

variable "tags" {
  description = "Tags à appliquer aux ressources"
  type        = map(string)
  default     = {}
}
```

## Main - Ressources Réseau

```hcl
# modules/project-network/main.tf

locals {
  prefix = "${var.project_name}-${var.environment}"

  # Calculer gateway et pool par défaut si non spécifiés
  network_parts   = split("/", var.network_cidr)
  network_address = local.network_parts[0]
  network_octets  = split(".", local.network_address)
  gateway_ip      = "${local.network_octets[0]}.${local.network_octets[1]}.${local.network_octets[2]}.1"

  default_pool = {
    start = "${local.network_octets[0]}.${local.network_octets[1]}.${local.network_octets[2]}.10"
    end   = "${local.network_octets[0]}.${local.network_octets[1]}.${local.network_octets[2]}.250"
  }

  allocation_pool = var.allocation_pool != null ? var.allocation_pool : local.default_pool

  default_tags = {
    managed_by  = "terraform"
    project     = var.project_name
    environment = var.environment
  }
  all_tags = merge(local.default_tags, var.tags)
}

# Réseau externe (data source)
data "openstack_networking_network_v2" "external" {
  count = var.create_router ? 1 : 0
  name  = var.external_network_name
}

# Réseau privé
resource "openstack_networking_network_v2" "main" {
  name           = "${local.prefix}-network"
  admin_state_up = true

  tags = [for k, v in local.all_tags : "${k}=${v}"]
}

# Sous-réseau
resource "openstack_networking_subnet_v2" "main" {
  name            = "${local.prefix}-subnet"
  network_id      = openstack_networking_network_v2.main.id
  cidr            = var.network_cidr
  ip_version      = 4
  gateway_ip      = local.gateway_ip
  enable_dhcp     = var.enable_dhcp
  dns_nameservers = var.dns_nameservers

  allocation_pool {
    start = local.allocation_pool.start
    end   = local.allocation_pool.end
  }

  tags = [for k, v in local.all_tags : "${k}=${v}"]
}

# Routeur
resource "openstack_networking_router_v2" "main" {
  count               = var.create_router ? 1 : 0
  name                = "${local.prefix}-router"
  admin_state_up      = true
  external_network_id = data.openstack_networking_network_v2.external[0].id

  tags = [for k, v in local.all_tags : "${k}=${v}"]
}

# Interface routeur
resource "openstack_networking_router_interface_v2" "main" {
  count     = var.create_router ? 1 : 0
  router_id = openstack_networking_router_v2.main[0].id
  subnet_id = openstack_networking_subnet_v2.main.id
}
```

## Security Groups

```hcl
# modules/project-network/security-groups.tf

# Security group de base
resource "openstack_networking_secgroup_v2" "base" {
  name        = "${local.prefix}-base-sg"
  description = "Base security group for ${var.project_name}"
}

# Règle SSH
resource "openstack_networking_secgroup_rule_v2" "ssh" {
  count             = var.common_ports.ssh ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Règle ICMP
resource "openstack_networking_secgroup_rule_v2" "icmp" {
  count             = var.common_ports.icmp ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "icmp"
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Règle HTTP
resource "openstack_networking_secgroup_rule_v2" "http" {
  count             = var.common_ports.http ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 80
  port_range_max    = 80
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Règle HTTPS
resource "openstack_networking_secgroup_rule_v2" "https" {
  count             = var.common_ports.https ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 443
  port_range_max    = 443
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Règles personnalisées
resource "openstack_networking_secgroup_rule_v2" "custom" {
  count = length(var.security_group_rules)

  direction         = var.security_group_rules[count.index].direction
  ethertype         = "IPv4"
  protocol          = var.security_group_rules[count.index].protocol
  port_range_min    = var.security_group_rules[count.index].port_range_min
  port_range_max    = var.security_group_rules[count.index].port_range_max
  remote_ip_prefix  = var.security_group_rules[count.index].remote_ip_prefix
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Security group pour trafic interne
resource "openstack_networking_secgroup_v2" "internal" {
  name        = "${local.prefix}-internal-sg"
  description = "Allow all traffic within the project network"
}

resource "openstack_networking_secgroup_rule_v2" "internal_ingress" {
  direction         = "ingress"
  ethertype         = "IPv4"
  remote_ip_prefix  = var.network_cidr
  security_group_id = openstack_networking_secgroup_v2.internal.id
}
```

## Outputs

```hcl
# modules/project-network/outputs.tf

output "network_id" {
  description = "ID du réseau privé"
  value       = openstack_networking_network_v2.main.id
}

output "network_name" {
  description = "Nom du réseau privé"
  value       = openstack_networking_network_v2.main.name
}

output "subnet_id" {
  description = "ID du sous-réseau"
  value       = openstack_networking_subnet_v2.main.id
}

output "subnet_cidr" {
  description = "CIDR du sous-réseau"
  value       = openstack_networking_subnet_v2.main.cidr
}

output "gateway_ip" {
  description = "IP de la gateway"
  value       = openstack_networking_subnet_v2.main.gateway_ip
}

output "router_id" {
  description = "ID du routeur"
  value       = var.create_router ? openstack_networking_router_v2.main[0].id : null
}

output "security_group_ids" {
  description = "IDs des security groups"
  value = {
    base     = openstack_networking_secgroup_v2.base.id
    internal = openstack_networking_secgroup_v2.internal.id
  }
}

output "security_group_names" {
  description = "Noms des security groups"
  value = {
    base     = openstack_networking_secgroup_v2.base.name
    internal = openstack_networking_secgroup_v2.internal.name
  }
}

output "external_network_id" {
  description = "ID du réseau externe"
  value       = var.create_router ? data.openstack_networking_network_v2.external[0].id : null
}
```

## Utilisation du Module

```hcl
# Exemple d'utilisation

# Réseau pour environnement de développement
module "dev_network" {
  source = "./modules/project-network"

  project_name          = "myapp"
  environment           = "dev"
  network_cidr          = "192.168.10.0/24"
  external_network_name = "external-net"

  common_ports = {
    ssh   = true
    http  = true
    https = true
    icmp  = true
  }

  tags = {
    team = "backend"
  }
}

# Réseau pour production avec règles personnalisées
module "prod_network" {
  source = "./modules/project-network"

  project_name          = "myapp"
  environment           = "production"
  network_cidr          = "10.0.0.0/24"
  external_network_name = "external-net"

  allocation_pool = {
    start = "10.0.0.20"
    end   = "10.0.0.200"
  }

  common_ports = {
    ssh   = false  # SSH via bastion uniquement
    http  = true
    https = true
    icmp  = false
  }

  security_group_rules = [
    {
      name             = "ssh-from-bastion"
      description      = "SSH from bastion only"
      direction        = "ingress"
      protocol         = "tcp"
      port_range_min   = 22
      port_range_max   = 22
      remote_ip_prefix = "10.0.100.0/24"
    },
    {
      name             = "prometheus"
      description      = "Prometheus metrics"
      direction        = "ingress"
      protocol         = "tcp"
      port_range_min   = 9090
      port_range_max   = 9090
      remote_ip_prefix = "10.0.50.0/24"
    }
  ]
}

# Utilisation avec le module compute-instance
module "webserver" {
  source = "./modules/compute-instance"

  name               = "web-01"
  image_name         = "ubuntu-22.04"
  flavor_name        = "m1.small"
  key_pair           = "default-key"
  network_id         = module.dev_network.network_id
  security_group_ids = [
    module.dev_network.security_group_ids.base,
    module.dev_network.security_group_ids.internal
  ]
  floating_ip_pool   = "external-net"
}
```

## Diagramme Architecture

```mermaid
graph TB
    subgraph "Module project-network"
        subgraph "Ressources Créées"
            NET[Network<br>myapp-dev-network]
            SUB[Subnet<br>192.168.10.0/24]
            RTR[Router<br>myapp-dev-router]
            SG_BASE[SG Base<br>SSH, ICMP, HTTP/S]
            SG_INT[SG Internal<br>All from CIDR]
        end
    end

    subgraph "Ressources Externes"
        EXT[external-net]
    end

    subgraph "Consommateurs"
        INST1[Instance 1]
        INST2[Instance 2]
        INST3[Instance 3]
    end

    EXT --> RTR
    RTR --> SUB
    SUB --> NET
    NET --> INST1
    NET --> INST2
    NET --> INST3
    SG_BASE --> INST1
    SG_BASE --> INST2
    SG_INT --> INST2
    SG_INT --> INST3
```

## Environnements Multiples

```hcl
# environments.tf

variable "environments" {
  type = map(object({
    cidr         = string
    common_ports = object({
      ssh   = bool
      http  = bool
      https = bool
      icmp  = bool
    })
  }))
  default = {
    "dev" = {
      cidr = "192.168.10.0/24"
      common_ports = {
        ssh   = true
        http  = true
        https = true
        icmp  = true
      }
    }
    "staging" = {
      cidr = "192.168.20.0/24"
      common_ports = {
        ssh   = true
        http  = true
        https = true
        icmp  = true
      }
    }
    "production" = {
      cidr = "10.0.0.0/24"
      common_ports = {
        ssh   = false
        http  = true
        https = true
        icmp  = false
      }
    }
  }
}

module "networks" {
  source   = "./modules/project-network"
  for_each = var.environments

  project_name = "myapp"
  environment  = each.key
  network_cidr = each.value.cidr
  common_ports = each.value.common_ports
}

output "all_network_ids" {
  value = { for k, v in module.networks : k => v.network_id }
}
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "CIDR overlap" | CIDRs qui se chevauchent | Utiliser des plages différentes par environnement |
| "External network not found" | Nom incorrect | Vérifier `openstack network list --external` |
| "Router interface add failed" | Subnet déjà connecté | Vérifier les routeurs existants |
| "Security group rule exists" | Règle dupliquée | Vérifier les règles existantes |
| "Quota exceeded" | Limite de réseaux/routeurs | Augmenter les quotas projet |

## Ressources

- [Terraform Networking Resources](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs/resources/networking_network_v2)
- [Module Composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition)

## Automatisation

### Module Réseau Projet Complet

```hcl
# modules/project-network/main.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

locals {
  prefix = "${var.project_name}-${var.environment}"

  # Calcul automatique gateway et pool
  network_parts  = split("/", var.network_cidr)
  network_octets = split(".", local.network_parts[0])
  gateway_ip     = "${local.network_octets[0]}.${local.network_octets[1]}.${local.network_octets[2]}.1"

  default_pool = {
    start = "${local.network_octets[0]}.${local.network_octets[1]}.${local.network_octets[2]}.10"
    end   = "${local.network_octets[0]}.${local.network_octets[1]}.${local.network_octets[2]}.250"
  }

  allocation_pool = var.allocation_pool != null ? var.allocation_pool : local.default_pool
}

# Réseau externe
data "openstack_networking_network_v2" "external" {
  count = var.create_router ? 1 : 0
  name  = var.external_network_name
}

# Réseau privé
resource "openstack_networking_network_v2" "network" {
  name           = "${local.prefix}-network"
  admin_state_up = true
}

# Sous-réseau
resource "openstack_networking_subnet_v2" "subnet" {
  name            = "${local.prefix}-subnet"
  network_id      = openstack_networking_network_v2.network.id
  cidr            = var.network_cidr
  ip_version      = 4
  gateway_ip      = local.gateway_ip
  enable_dhcp     = var.enable_dhcp
  dns_nameservers = var.dns_nameservers

  allocation_pool {
    start = local.allocation_pool.start
    end   = local.allocation_pool.end
  }
}

# Routeur
resource "openstack_networking_router_v2" "router" {
  count               = var.create_router ? 1 : 0
  name                = "${local.prefix}-router"
  admin_state_up      = true
  external_network_id = data.openstack_networking_network_v2.external[0].id
}

resource "openstack_networking_router_interface_v2" "interface" {
  count     = var.create_router ? 1 : 0
  router_id = openstack_networking_router_v2.router[0].id
  subnet_id = openstack_networking_subnet_v2.subnet.id
}

# Security Groups
resource "openstack_networking_secgroup_v2" "base" {
  name        = "${local.prefix}-base-sg"
  description = "Security group de base pour ${var.project_name}"
}

# Règles dynamiques
resource "openstack_networking_secgroup_rule_v2" "ssh" {
  count             = var.allow_ssh ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = var.ssh_allowed_cidr
  security_group_id = openstack_networking_secgroup_v2.base.id
}

resource "openstack_networking_secgroup_rule_v2" "icmp" {
  count             = var.allow_icmp ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "icmp"
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

resource "openstack_networking_secgroup_rule_v2" "http" {
  count             = var.allow_http ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 80
  port_range_max    = 80
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

resource "openstack_networking_secgroup_rule_v2" "https" {
  count             = var.allow_https ? 1 : 0
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 443
  port_range_max    = 443
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.base.id
}

# Security group interne
resource "openstack_networking_secgroup_v2" "internal" {
  name        = "${local.prefix}-internal-sg"
  description = "Trafic interne projet"
}

resource "openstack_networking_secgroup_rule_v2" "internal_ingress" {
  direction         = "ingress"
  ethertype         = "IPv4"
  remote_ip_prefix  = var.network_cidr
  security_group_id = openstack_networking_secgroup_v2.internal.id
}

# modules/project-network/variables.tf
variable "project_name" {
  description = "Nom du projet"
  type        = string
}

variable "environment" {
  description = "Environnement"
  type        = string
}

variable "network_cidr" {
  description = "CIDR du réseau"
  type        = string
}

variable "dns_nameservers" {
  description = "Serveurs DNS"
  type        = list(string)
  default     = ["8.8.8.8", "8.8.4.4"]
}

variable "allocation_pool" {
  description = "Pool d'allocation DHCP"
  type = object({
    start = string
    end   = string
  })
  default = null
}

variable "external_network_name" {
  description = "Nom du réseau externe"
  type        = string
  default     = "external-net"
}

variable "create_router" {
  description = "Créer un routeur"
  type        = bool
  default     = true
}

variable "enable_dhcp" {
  description = "Activer DHCP"
  type        = bool
  default     = true
}

variable "allow_ssh" {
  description = "Autoriser SSH"
  type        = bool
  default     = true
}

variable "allow_icmp" {
  description = "Autoriser ICMP"
  type        = bool
  default     = true
}

variable "allow_http" {
  description = "Autoriser HTTP"
  type        = bool
  default     = false
}

variable "allow_https" {
  description = "Autoriser HTTPS"
  type        = bool
  default     = false
}

variable "ssh_allowed_cidr" {
  description = "CIDR autorisé pour SSH"
  type        = string
  default     = "0.0.0.0/0"
}

# modules/project-network/outputs.tf
output "network_id" {
  value = openstack_networking_network_v2.network.id
}

output "subnet_id" {
  value = openstack_networking_subnet_v2.subnet.id
}

output "router_id" {
  value = var.create_router ? openstack_networking_router_v2.router[0].id : null
}

output "base_sg_id" {
  value = openstack_networking_secgroup_v2.base.id
}

output "internal_sg_id" {
  value = openstack_networking_secgroup_v2.internal.id
}

output "network_cidr" {
  value = var.network_cidr
}
```

> **PRA** : Ce module réseau projet permet de recréer une infrastructure réseau complète par environnement de manière reproductible avec calcul automatique des pools DHCP et règles de sécurité configurables.

## Checkpoint

- [ ] J'ai créé un module réseau projet complet et réutilisable
- [ ] Je sais générer dynamiquement des security groups avec des règles personnalisables
- [ ] J'ai testé le déploiement d'environnements multiples (dev, staging, prod) avec for_each
- [ ] Je comprends comment composer les modules (réseau + compute)
- [ ] J'ai utilisé les outputs du module réseau pour déployer des instances

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-07-data-sources]]
