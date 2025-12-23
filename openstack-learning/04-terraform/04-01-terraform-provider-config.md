# Configuration du Provider Terraform OpenStack

## Introduction

Terraform est l'outil Infrastructure as Code de référence pour provisionner des ressources cloud de manière déclarative et reproductible. Le provider OpenStack permet de gérer toutes les ressources OpenStack (instances, réseaux, volumes, etc.) avec la même approche que pour AWS, Azure ou GCP.

Pour un profil DevOps senior maîtrisant déjà Terraform, l'adaptation à OpenStack est naturelle. Les concepts sont les mêmes : providers, resources, data sources, modules. Seuls les noms des ressources et leurs attributs changent. Cette documentation se concentre sur la configuration du provider et les patterns spécifiques à OpenStack.

Le provider OpenStack officiel est maintenu par la communauté et supporte toutes les versions récentes d'OpenStack. Il utilise Gophercloud, le SDK Go pour OpenStack, ce qui garantit une bonne compatibilité avec les APIs.

## Prérequis

- Avoir complété la [[openstack-learning/03-utilisation/03-01-openstack-cli|Phase 3 - Utilisation]] (OpenStack CLI)
- Terraform installé (version 1.5+)
- Accès à un cloud OpenStack fonctionnel
- Credentials OpenStack (username/password ou application credential)
- Connaissance des concepts de base de Terraform (providers, resources, state)

## Points à Apprendre

### [[Installation du provider]]
- Version Terraform requise
- Configuration provider
- Versions lockfile

### [[Authentification]]
- Via variables
- Via clouds.yaml
- Via variables d'environnement

### [[Structure de projet]]
- Organisation des fichiers
- Workspaces
- Backend state

### [[Bonnes pratiques]]
- Versioning provider
- Variables sensibles
- État Terraform

## Installation et Prérequis

### Versions

```hcl
# versions.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}
```

### Configuration du Provider

```hcl
# provider.tf

# Option 1: Variables explicites
provider "openstack" {
  auth_url    = var.openstack_auth_url
  region      = var.openstack_region
  user_name   = var.openstack_username
  password    = var.openstack_password
  tenant_name = var.openstack_project
  domain_name = var.openstack_domain
}

# Option 2: Utiliser clouds.yaml
provider "openstack" {
  cloud = "mycloud"  # Nom du cloud dans clouds.yaml
}

# Option 3: Variables d'environnement (aucune config)
provider "openstack" {
  # Utilise OS_AUTH_URL, OS_USERNAME, OS_PASSWORD, etc.
}
```

### Variables

```hcl
# variables.tf
variable "openstack_auth_url" {
  description = "OpenStack authentication URL"
  type        = string
  default     = ""
}

variable "openstack_region" {
  description = "OpenStack region"
  type        = string
  default     = "RegionOne"
}

variable "openstack_username" {
  description = "OpenStack username"
  type        = string
  sensitive   = true
}

variable "openstack_password" {
  description = "OpenStack password"
  type        = string
  sensitive   = true
}

variable "openstack_project" {
  description = "OpenStack project/tenant name"
  type        = string
}

variable "openstack_domain" {
  description = "OpenStack domain"
  type        = string
  default     = "Default"
}
```

### Fichier de Variables

```hcl
# terraform.tfvars (ne pas commiter si contient des secrets!)
openstack_auth_url  = "http://keystone.example.com:5000/v3"
openstack_region    = "RegionOne"
openstack_project   = "production"
openstack_domain    = "Default"
# openstack_username et openstack_password via variables d'environnement
```

## Authentification

### Via Variables d'Environnement (Recommandé)

```bash
# Exporter les credentials
export TF_VAR_openstack_username="admin"
export TF_VAR_openstack_password="secret"

# Ou utiliser les variables OpenStack standard
export OS_AUTH_URL="http://keystone.example.com:5000/v3"
export OS_USERNAME="admin"
export OS_PASSWORD="secret"
export OS_PROJECT_NAME="production"
export OS_USER_DOMAIN_NAME="Default"
export OS_PROJECT_DOMAIN_NAME="Default"
export OS_REGION_NAME="RegionOne"

terraform plan
```

### Via clouds.yaml

```yaml
# ~/.config/openstack/clouds.yaml
clouds:
  mycloud:
    auth:
      auth_url: http://keystone.example.com:5000/v3
      username: admin
      password: secret
      project_name: production
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
```

```hcl
# provider.tf
provider "openstack" {
  cloud = "mycloud"
}
```

### Via Application Credentials

```bash
# Créer un application credential
openstack application credential create \
  --description "Terraform" \
  --role member \
  terraform-cred

# Résultat: ID et secret
```

```hcl
provider "openstack" {
  auth_url                      = var.openstack_auth_url
  application_credential_id     = var.app_credential_id
  application_credential_secret = var.app_credential_secret
}
```

## Structure de Projet Recommandée

```
terraform-openstack/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   └── ...
│   └── production/
│       └── ...
├── modules/
│   ├── compute/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── network/
│   │   └── ...
│   └── security/
│       └── ...
├── provider.tf
├── versions.tf
└── README.md
```

### Configuration par Environnement

```hcl
# environments/production/main.tf
terraform {
  backend "s3" {
    bucket         = "terraform-state"
    key            = "openstack/production/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

provider "openstack" {
  cloud = "production"
}

module "network" {
  source = "../../modules/network"
  # ...
}

module "compute" {
  source = "../../modules/compute"
  # ...
}
```

## Backend State

### Local (Dev)

```hcl
terraform {
  backend "local" {
    path = "terraform.tfstate"
  }
}
```

### S3 (Production)

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "openstack/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

### GitLab CI State

```hcl
terraform {
  backend "http" {
    address        = "https://gitlab.com/api/v4/projects/${PROJECT_ID}/terraform/state/production"
    lock_address   = "https://gitlab.com/api/v4/projects/${PROJECT_ID}/terraform/state/production/lock"
    unlock_address = "https://gitlab.com/api/v4/projects/${PROJECT_ID}/terraform/state/production/lock"
    username       = "gitlab-ci-token"
    password       = "${CI_JOB_TOKEN}"
    lock_method    = "POST"
    unlock_method  = "DELETE"
  }
}
```

## Exemple Minimal Complet

```hcl
# versions.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# provider.tf
provider "openstack" {
  cloud = "mycloud"
}

# main.tf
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

resource "openstack_compute_instance_v2" "example" {
  name            = "terraform-example"
  image_id        = data.openstack_images_image_v2.ubuntu.id
  flavor_id       = data.openstack_compute_flavor_v2.small.id
  key_pair        = "default-key"
  security_groups = ["default"]

  network {
    uuid = data.openstack_networking_network_v2.private.id
  }
}

# outputs.tf
output "instance_ip" {
  value = openstack_compute_instance_v2.example.access_ip_v4
}
```

### Exécution

```bash
# Initialiser
terraform init

# Voir le plan
terraform plan

# Appliquer
terraform apply

# Détruire
terraform destroy
```

## Erreurs Courantes à Éviter

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Provider not found" | Provider non déclaré | Ajouter required_providers |
| "Authentication failed" | Mauvais credentials | Vérifier variables/env |
| "Endpoint not found" | Mauvaise région | Vérifier region_name |
| "Permission denied" | Rôle insuffisant | Vérifier permissions projet |
| "State locked" | Autre execution en cours | Attendre ou `terraform force-unlock` |

## Ressources

- [Terraform OpenStack Provider](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs)
- [Provider GitHub](https://github.com/terraform-provider-openstack/terraform-provider-openstack)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)

## Automatisation

### Module Provider Complet

```hcl
# terraform-provider-module/versions.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# terraform-provider-module/variables.tf
variable "cloud_name" {
  description = "Nom du cloud dans clouds.yaml"
  type        = string
  default     = ""
}

variable "auth_url" {
  description = "URL d'authentification OpenStack"
  type        = string
  default     = ""
}

variable "region" {
  description = "Région OpenStack"
  type        = string
  default     = "RegionOne"
}

variable "username" {
  description = "Nom d'utilisateur OpenStack"
  type        = string
  default     = ""
  sensitive   = true
}

variable "password" {
  description = "Mot de passe OpenStack"
  type        = string
  default     = ""
  sensitive   = true
}

variable "project_name" {
  description = "Nom du projet OpenStack"
  type        = string
  default     = ""
}

variable "domain_name" {
  description = "Nom du domaine OpenStack"
  type        = string
  default     = "Default"
}

variable "use_application_credential" {
  description = "Utiliser application credentials au lieu de user/password"
  type        = bool
  default     = false
}

variable "app_credential_id" {
  description = "ID de l'application credential"
  type        = string
  default     = ""
  sensitive   = true
}

variable "app_credential_secret" {
  description = "Secret de l'application credential"
  type        = string
  default     = ""
  sensitive   = true
}

# terraform-provider-module/provider.tf
provider "openstack" {
  # Option 1: Utiliser clouds.yaml
  cloud  = var.cloud_name != "" ? var.cloud_name : null
  region = var.region

  # Option 2: Application Credentials (recommandé)
  auth_url                      = var.use_application_credential && var.auth_url != "" ? var.auth_url : null
  application_credential_id     = var.use_application_credential ? var.app_credential_id : null
  application_credential_secret = var.use_application_credential ? var.app_credential_secret : null

  # Option 3: Username/Password (legacy)
  user_name   = !var.use_application_credential && var.username != "" ? var.username : null
  password    = !var.use_application_credential && var.password != "" ? var.password : null
  tenant_name = !var.use_application_credential && var.project_name != "" ? var.project_name : null
  domain_name = !var.use_application_credential && var.domain_name != "" ? var.domain_name : null
}

# terraform-provider-module/outputs.tf
output "region" {
  description = "Région OpenStack configurée"
  value       = var.region
}

output "auth_method" {
  description = "Méthode d'authentification utilisée"
  value = var.cloud_name != "" ? "clouds.yaml" : (
    var.use_application_credential ? "application_credential" : "username_password"
  )
}

# terraform-provider-module/backend.tf.example
# Exemple de configuration backend pour production
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "openstack/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

> **PRA** : Ce module de configuration provider permet de recréer rapidement l'authentification OpenStack avec plusieurs méthodes (clouds.yaml, application credentials, username/password) de manière reproductible et sécurisée.

## Checkpoint

- [ ] Je sais installer et configurer le provider OpenStack dans Terraform
- [ ] Je comprends les différentes méthodes d'authentification (variables, clouds.yaml, variables d'environnement)
- [ ] J'ai testé `terraform init` avec succès sur mon environnement
- [ ] Je sais structurer un projet Terraform avec versions.tf, provider.tf et variables.tf
- [ ] Je comprends l'importance du backend state et comment le configurer

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-02-ressources-compute]]
