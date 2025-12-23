# Gestion des Secrets Terraform OpenStack

## Introduction

La gestion des secrets est critique pour tout déploiement Terraform en production. Les credentials OpenStack (username, password, application credentials), les clés SSH, les mots de passe de base de données ne doivent jamais être stockés en clair dans le code ou le state. Plusieurs approches existent : variables d'environnement, fichiers chiffrés, Vault, ou secrets managers cloud.

Pour OpenStack, les secrets principaux sont les credentials d'authentification Keystone, mais aussi les données sensibles injectées dans les instances via user_data (clés API, tokens, mots de passe applicatifs). Le state Terraform contient également des informations sensibles et doit être protégé.

Cette documentation présente les bonnes pratiques et outils pour sécuriser les secrets dans un workflow Terraform OpenStack, du développement local à la CI/CD en production.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-08-gitlab-ci-terraform|04-08 GitLab CI/CD]]
- Comprendre les risques liés aux secrets en clair
- Connaître les Application Credentials OpenStack
- Accès à un outil de gestion de secrets (Vault, SOPS, ou GitLab Variables)

## Points à Apprendre

### [[Variables sensibles]]
### [[Application Credentials]]
### [[HashiCorp Vault]]
### [[SOPS encryption]]
### [[Secrets en CI/CD]]

## Variables Sensibles Terraform

```hcl
# variables.tf

variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true  # Masque la valeur dans les logs
}

variable "api_key" {
  description = "External API key"
  type        = string
  sensitive   = true
}

variable "ssh_private_key" {
  description = "SSH private key for provisioning"
  type        = string
  sensitive   = true
  default     = ""
}
```

### Passage des Variables Sensibles

```bash
# Option 1: Variables d'environnement (recommandé pour CI)
export TF_VAR_db_password="secure_password_123"
export TF_VAR_api_key="sk-xxxxx"
terraform apply

# Option 2: Fichier .tfvars (NE PAS COMMITER)
# secrets.tfvars (ajouté à .gitignore)
db_password = "secure_password_123"
api_key     = "sk-xxxxx"

terraform apply -var-file="secrets.tfvars"

# Option 3: Prompt interactif
terraform apply
# Terraform demandera les valeurs manquantes
```

### Protection du State

```hcl
# Le state contient les valeurs sensibles en clair
# Toujours utiliser un backend sécurisé

terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "openstack/terraform.tfstate"
    region         = "eu-west-1"
    encrypt        = true  # Chiffrement côté serveur
    dynamodb_table = "terraform-locks"
    # Utiliser SSE-KMS pour plus de contrôle
    kms_key_id     = "arn:aws:kms:eu-west-1:xxx:key/xxx"
  }
}

# Ou backend GitLab (chiffré par défaut)
terraform {
  backend "http" {
    # ...
  }
}
```

## Application Credentials OpenStack

```bash
# Créer un application credential (plus sécurisé que user/password)
openstack application credential create \
  --description "Terraform automation" \
  --role member \
  --role load-balancer_member \
  --expiration "2025-12-31T23:59:59" \
  terraform-prod

# Résultat
#+-------------+----------------------------------+
#| Field       | Value                            |
#+-------------+----------------------------------+
#| id          | abc123...                        |
#| name        | terraform-prod                   |
#| secret      | xyz789...                        |
#| expires_at  | 2025-12-31T23:59:59.000000       |
#+-------------+----------------------------------+

# IMPORTANT: Le secret n'est affiché qu'une fois!
```

```hcl
# provider.tf avec Application Credentials

provider "openstack" {
  auth_url                      = var.openstack_auth_url
  application_credential_id     = var.openstack_app_cred_id
  application_credential_secret = var.openstack_app_cred_secret
}

# variables.tf
variable "openstack_auth_url" {
  type = string
}

variable "openstack_app_cred_id" {
  type      = string
  sensitive = true
}

variable "openstack_app_cred_secret" {
  type      = string
  sensitive = true
}
```

```bash
# Utilisation via variables d'environnement
export OS_AUTH_URL="https://keystone.example.com:5000/v3"
export OS_APPLICATION_CREDENTIAL_ID="abc123..."
export OS_APPLICATION_CREDENTIAL_SECRET="xyz789..."
export OS_AUTH_TYPE="v3applicationcredential"

terraform plan
```

## HashiCorp Vault Integration

### Configuration du Provider Vault

```hcl
# versions.tf
terraform {
  required_providers {
    vault = {
      source  = "hashicorp/vault"
      version = "~> 3.0"
    }
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# provider.tf
provider "vault" {
  address = var.vault_address
  # Auth via VAULT_TOKEN env var ou autre méthode
}

# Récupérer les secrets depuis Vault
data "vault_kv_secret_v2" "openstack" {
  mount = "secret"
  name  = "openstack/production"
}

provider "openstack" {
  auth_url    = data.vault_kv_secret_v2.openstack.data["auth_url"]
  username    = data.vault_kv_secret_v2.openstack.data["username"]
  password    = data.vault_kv_secret_v2.openstack.data["password"]
  tenant_name = data.vault_kv_secret_v2.openstack.data["project_name"]
  domain_name = data.vault_kv_secret_v2.openstack.data["domain_name"]
}
```

### Secrets Dynamiques avec Vault

```hcl
# Utiliser le secrets engine OpenStack de Vault
# (génère des credentials temporaires)

data "vault_openstack_access_credentials" "creds" {
  backend = "openstack"
  role    = "terraform-role"
}

provider "openstack" {
  auth_url    = var.openstack_auth_url
  token       = data.vault_openstack_access_credentials.creds.token
}
```

### Injection de Secrets dans les Instances

```hcl
# Récupérer un secret pour l'application
data "vault_kv_secret_v2" "db_creds" {
  mount = "secret"
  name  = "database/production"
}

resource "openstack_compute_instance_v2" "app" {
  name      = "app-server"
  image_id  = data.openstack_images_image_v2.ubuntu.id
  flavor_id = data.openstack_compute_flavor_v2.small.id
  key_pair  = "default-key"

  network {
    uuid = var.network_id
  }

  user_data = templatefile("${path.module}/cloud-init.yaml.tpl", {
    db_host     = var.db_host
    db_username = data.vault_kv_secret_v2.db_creds.data["username"]
    db_password = data.vault_kv_secret_v2.db_creds.data["password"]
  })
}
```

## SOPS pour Fichiers Chiffrés

### Installation et Configuration

```bash
# Installer SOPS
brew install sops  # macOS
# ou télécharger depuis https://github.com/mozilla/sops/releases

# Générer une clé AGE (alternative simple à GPG)
age-keygen -o ~/.config/sops/age/keys.txt

# Créer .sops.yaml
cat > .sops.yaml <<EOF
creation_rules:
  - path_regex: .*\.enc\.yaml$
    age: age1xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  - path_regex: secrets/.*\.yaml$
    age: age1xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
EOF
```

### Chiffrement des Secrets

```yaml
# secrets/production.yaml (avant chiffrement)
openstack:
  username: terraform-user
  password: super_secret_password
  project: production

database:
  password: db_password_123

api_keys:
  external_api: sk-xxxxxxxxxxxxx
```

```bash
# Chiffrer le fichier
sops -e secrets/production.yaml > secrets/production.enc.yaml

# Le fichier chiffré peut être commité
git add secrets/production.enc.yaml
```

### Utilisation avec Terraform

```hcl
# Utiliser le provider SOPS
terraform {
  required_providers {
    sops = {
      source  = "carlpett/sops"
      version = "~> 0.7"
    }
  }
}

provider "sops" {}

# Décrypter le fichier de secrets
data "sops_file" "secrets" {
  source_file = "${path.module}/secrets/production.enc.yaml"
}

# Utiliser les secrets
provider "openstack" {
  auth_url    = var.openstack_auth_url
  username    = data.sops_file.secrets.data["openstack.username"]
  password    = data.sops_file.secrets.data["openstack.password"]
  tenant_name = data.sops_file.secrets.data["openstack.project"]
  domain_name = "Default"
}

resource "openstack_compute_instance_v2" "app" {
  # ...

  user_data = templatefile("${path.module}/cloud-init.yaml.tpl", {
    db_password = data.sops_file.secrets.data["database.password"]
    api_key     = data.sops_file.secrets.data["api_keys.external_api"]
  })
}
```

## Secrets en CI/CD GitLab

```yaml
# .gitlab-ci.yml

variables:
  # Ces variables viennent de Settings → CI/CD → Variables
  # Configurées comme Protected + Masked

  # Pour SOPS avec AGE
  SOPS_AGE_KEY_FILE: /tmp/age-key.txt

.setup_secrets: &setup_secrets
  before_script:
    # Configurer la clé AGE pour SOPS
    - echo "$SOPS_AGE_PRIVATE_KEY" > /tmp/age-key.txt
    - chmod 600 /tmp/age-key.txt

    # Ou exporter les variables OpenStack
    - export OS_AUTH_URL="$OPENSTACK_AUTH_URL"
    - export OS_APPLICATION_CREDENTIAL_ID="$OS_APP_CRED_ID"
    - export OS_APPLICATION_CREDENTIAL_SECRET="$OS_APP_CRED_SECRET"
    - export OS_AUTH_TYPE="v3applicationcredential"

plan:production:
  stage: plan
  <<: *setup_secrets
  script:
    - cd environments/production
    - terraform init
    - terraform plan -out=plan.tfplan
  # ...
```

### Variables GitLab Recommandées

| Variable | Type | Scope | Description |
|----------|------|-------|-------------|
| `OPENSTACK_AUTH_URL` | Variable | All | URL Keystone |
| `OS_APP_CRED_ID` | Variable, Protected | production | App Credential ID |
| `OS_APP_CRED_SECRET` | Variable, Protected, Masked | production | App Credential Secret |
| `SOPS_AGE_PRIVATE_KEY` | Variable, Protected, Masked | All | Clé privée AGE |
| `VAULT_TOKEN` | Variable, Protected, Masked | All | Token Vault |

## Diagramme Flux des Secrets

```mermaid
graph TD
    subgraph "Sources de Secrets"
        ENV[Variables Environnement]
        VAULT[HashiCorp Vault]
        SOPS[Fichiers SOPS]
        GITLAB[GitLab CI Variables]
    end

    subgraph "Terraform"
        PROVIDER[Provider OpenStack]
        DATA[Data Sources]
        RESOURCE[Resources]
        USERDATA[User Data]
    end

    subgraph "OpenStack"
        KEYSTONE[Keystone Auth]
        INSTANCE[Instances]
        METADATA[Instance Metadata]
    end

    ENV --> PROVIDER
    VAULT --> DATA
    SOPS --> DATA
    GITLAB --> ENV

    DATA --> PROVIDER
    PROVIDER --> KEYSTONE
    DATA --> USERDATA
    USERDATA --> RESOURCE
    RESOURCE --> INSTANCE
    RESOURCE --> METADATA

    style VAULT fill:#7B68EE
    style SOPS fill:#32CD32
    style GITLAB fill:#FC6D26
```

## Bonnes Pratiques

### Checklist Sécurité

```markdown
## Avant Commit
- [ ] Aucun secret en clair dans le code
- [ ] .gitignore inclut *.tfvars, secrets/, .env
- [ ] Variables sensibles marquées `sensitive = true`
- [ ] Pas de credentials dans terraform.tfstate local

## Configuration
- [ ] Backend state chiffré (S3+KMS, GitLab, etc.)
- [ ] Application Credentials au lieu de user/password
- [ ] Rotation des credentials planifiée
- [ ] Audit des accès aux secrets

## CI/CD
- [ ] Variables Protected pour production
- [ ] Variables Masked pour tous les secrets
- [ ] Environnements protégés avec approbation
- [ ] Logs nettoyés des valeurs sensibles
```

### Rotation des Credentials

```bash
#!/bin/bash
# scripts/rotate-credentials.sh

# Créer un nouveau application credential
NEW_CRED=$(openstack application credential create \
  --description "Terraform $(date +%Y-%m-%d)" \
  --role member \
  terraform-new -f json)

NEW_ID=$(echo $NEW_CRED | jq -r '.id')
NEW_SECRET=$(echo $NEW_CRED | jq -r '.secret')

# Mettre à jour dans Vault
vault kv put secret/openstack/production \
  app_credential_id="$NEW_ID" \
  app_credential_secret="$NEW_SECRET"

# Tester
export OS_APPLICATION_CREDENTIAL_ID="$NEW_ID"
export OS_APPLICATION_CREDENTIAL_SECRET="$NEW_SECRET"
openstack token issue

# Supprimer l'ancien credential
openstack application credential delete terraform-old
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| Secret visible dans logs | `sensitive` non défini | Ajouter `sensitive = true` |
| "Invalid credentials" | Secret mal passé | Vérifier export/TF_VAR_ |
| State non chiffré | Backend local | Migrer vers backend sécurisé |
| SOPS decrypt failed | Clé manquante | Vérifier SOPS_AGE_KEY_FILE |
| Vault token expired | Token court terme | Utiliser auth method appropriée |

## Ressources

- [Terraform Sensitive Variables](https://developer.hashicorp.com/terraform/language/values/variables#suppressing-values-in-cli-output)
- [Vault Terraform Provider](https://registry.terraform.io/providers/hashicorp/vault/latest/docs)
- [SOPS](https://github.com/mozilla/sops)
- [OpenStack Application Credentials](https://docs.openstack.org/keystone/latest/user/application_credentials.html)

## Automatisation

### Configuration Vault Complète

```hcl
# terraform-vault-config/versions.tf
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    vault = {
      source  = "hashicorp/vault"
      version = "~> 3.0"
    }
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# terraform-vault-config/vault.tf
provider "vault" {
  address = var.vault_address
  # Auth via VAULT_TOKEN variable d'environnement
}

# Récupérer les secrets OpenStack depuis Vault
data "vault_kv_secret_v2" "openstack" {
  mount = "secret"
  name  = "openstack/${var.environment}"
}

# Configurer le provider OpenStack avec les secrets Vault
provider "openstack" {
  auth_url                      = data.vault_kv_secret_v2.openstack.data["auth_url"]
  application_credential_id     = data.vault_kv_secret_v2.openstack.data["app_credential_id"]
  application_credential_secret = data.vault_kv_secret_v2.openstack.data["app_credential_secret"]
}

# terraform-vault-config/variables.tf
variable "vault_address" {
  description = "URL du serveur Vault"
  type        = string
  default     = "https://vault.example.com"
}

variable "environment" {
  description = "Environnement (dev, staging, production)"
  type        = string
}

# terraform-vault-config/.sops.yaml
creation_rules:
  - path_regex: secrets/.*\.enc\.yaml$
    age: age1xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# terraform-vault-config/sops-integration.tf
terraform {
  required_providers {
    sops = {
      source  = "carlpett/sops"
      version = "~> 0.7"
    }
  }
}

provider "sops" {}

# Déchiffrer les secrets SOPS
data "sops_file" "secrets" {
  source_file = "${path.module}/secrets/${var.environment}.enc.yaml"
}

# Utiliser les secrets déchiffrés
provider "openstack" {
  auth_url                      = data.sops_file.secrets.data["openstack.auth_url"]
  application_credential_id     = data.sops_file.secrets.data["openstack.app_cred_id"]
  application_credential_secret = data.sops_file.secrets.data["openstack.app_cred_secret"]
}

# terraform-vault-config/secrets/production.yaml.example
# Fichier à chiffrer avec: sops -e production.yaml > production.enc.yaml
openstack:
  auth_url: https://keystone.example.com:5000/v3
  app_cred_id: abc123...
  app_cred_secret: xyz789...

database:
  host: db.example.com
  username: app_user
  password: secure_password_123

api_keys:
  monitoring: mon_key_xxx
  external_api: api_key_yyy

# terraform-vault-config/gitlab-ci-secrets.yml
# .gitlab-ci.yml avec gestion des secrets
variables:
  SOPS_AGE_KEY_FILE: /tmp/age-key.txt
  VAULT_ADDR: https://vault.example.com

.setup_vault: &setup_vault
  before_script:
    # Configurer Vault
    - export VAULT_TOKEN="${VAULT_CI_TOKEN}"
    - export VAULT_ADDR="${VAULT_ADDR}"

.setup_sops: &setup_sops
  before_script:
    # Configurer SOPS avec AGE
    - echo "${SOPS_AGE_PRIVATE_KEY}" > ${SOPS_AGE_KEY_FILE}
    - chmod 600 ${SOPS_AGE_KEY_FILE}

.setup_openstack_appcred: &setup_openstack_appcred
  before_script:
    # Configurer OpenStack avec Application Credentials
    - export OS_AUTH_URL="${OPENSTACK_AUTH_URL}"
    - export OS_APPLICATION_CREDENTIAL_ID="${OS_APP_CRED_ID}"
    - export OS_APPLICATION_CREDENTIAL_SECRET="${OS_APP_CRED_SECRET}"
    - export OS_AUTH_TYPE="v3applicationcredential"

plan:production:
  stage: plan
  image: hashicorp/terraform:1.6.0
  variables:
    TF_ENV: production
  before_script:
    # Combiner les setups
    - !reference [.setup_vault, before_script]
    - !reference [.setup_openstack_appcred, before_script]
    - cd ${TF_ROOT}
    - terraform init
  script:
    - terraform plan -out=plan.tfplan
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'

# terraform-vault-config/scripts/create-app-credential.sh
#!/bin/bash
# Script pour créer et stocker un Application Credential dans Vault

set -e

ENVIRONMENT=${1:-production}
DESCRIPTION="Terraform ${ENVIRONMENT} $(date +%Y-%m-%d)"

echo "Création de l'Application Credential pour ${ENVIRONMENT}..."

# Créer l'application credential
CRED_JSON=$(openstack application credential create \
  --description "${DESCRIPTION}" \
  --role member \
  --expiration "2026-12-31T23:59:59" \
  "terraform-${ENVIRONMENT}" \
  -f json)

APP_CRED_ID=$(echo ${CRED_JSON} | jq -r '.id')
APP_CRED_SECRET=$(echo ${CRED_JSON} | jq -r '.secret')
AUTH_URL=$(echo ${CRED_JSON} | jq -r '.auth_url // "https://keystone.example.com:5000/v3"')

echo "Application Credential créé: ${APP_CRED_ID}"

# Stocker dans Vault
vault kv put secret/openstack/${ENVIRONMENT} \
  auth_url="${AUTH_URL}" \
  app_credential_id="${APP_CRED_ID}" \
  app_credential_secret="${APP_CRED_SECRET}"

echo "Secrets stockés dans Vault: secret/openstack/${ENVIRONMENT}"

# Tester l'authentification
export OS_AUTH_URL="${AUTH_URL}"
export OS_APPLICATION_CREDENTIAL_ID="${APP_CRED_ID}"
export OS_APPLICATION_CREDENTIAL_SECRET="${APP_CRED_SECRET}"
export OS_AUTH_TYPE="v3applicationcredential"

echo "Test de l'authentification..."
openstack token issue

echo "Configuration complétée avec succès!"

# terraform-vault-config/scripts/rotate-credentials.sh
#!/bin/bash
# Script de rotation des credentials

set -e

ENVIRONMENT=${1:-production}
OLD_CRED_NAME="terraform-${ENVIRONMENT}-old"
NEW_CRED_NAME="terraform-${ENVIRONMENT}"

echo "Rotation des credentials pour ${ENVIRONMENT}..."

# Créer nouveau credential
NEW_CRED_JSON=$(openstack application credential create \
  --description "Terraform ${ENVIRONMENT} $(date +%Y-%m-%d)" \
  --role member \
  "${NEW_CRED_NAME}" \
  -f json)

NEW_ID=$(echo ${NEW_CRED_JSON} | jq -r '.id')
NEW_SECRET=$(echo ${NEW_CRED_JSON} | jq -r '.secret')

# Mettre à jour Vault
vault kv put secret/openstack/${ENVIRONMENT} \
  app_credential_id="${NEW_ID}" \
  app_credential_secret="${NEW_SECRET}"

echo "Nouveaux credentials stockés dans Vault"

# Tester
export OS_APPLICATION_CREDENTIAL_ID="${NEW_ID}"
export OS_APPLICATION_CREDENTIAL_SECRET="${NEW_SECRET}"
openstack token issue

echo "Test réussi, suppression de l'ancien credential..."

# Supprimer l'ancien
openstack application credential delete ${OLD_CRED_NAME} || true

echo "Rotation complétée!"
```

> **PRA** : Cette configuration complète de gestion des secrets permet de recréer un environnement sécurisé pour Terraform avec HashiCorp Vault ou SOPS, scripts de rotation automatique des credentials, et intégration GitLab CI pour un workflow de déploiement sécurisé et reproductible.

## Checkpoint

- [ ] Je comprends l'importance de ne jamais commiter de secrets en clair
- [ ] J'ai configuré des variables sensibles avec `sensitive = true`
- [ ] J'ai testé les Application Credentials OpenStack pour Terraform
- [ ] Je sais utiliser au moins une solution de gestion de secrets (Vault, SOPS, ou GitLab Variables)
- [ ] J'ai vérifié que mon backend state est chiffré

---

**Prochaine section** : [[openstack-learning/05-provisioning/05-01-ansible-openstack]]
