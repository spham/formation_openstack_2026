# GitLab CI/CD pour Terraform OpenStack

## Introduction

L'intégration de Terraform avec GitLab CI/CD automatise le déploiement d'infrastructure OpenStack de manière sécurisée et traçable. Une pipeline bien conçue inclut la validation du code, le plan avec review, l'apply contrôlé, et la gestion sécurisée des credentials. Le workflow GitFlow avec merge requests assure une revue avant tout changement d'infrastructure.

GitLab offre des fonctionnalités natives pour Terraform : backend HTTP pour l'état, gestion des secrets, environnements avec protection, et artifacts pour les plans. Ces fonctionnalités simplifient la mise en place d'un workflow IaC professionnel sans outils externes.

Cette documentation présente une pipeline complète pour gérer l'infrastructure OpenStack, du lint au destroy, avec les bonnes pratiques de sécurité et les patterns pour environnements multiples.

## Prérequis

- Avoir complété [[openstack-learning/04-terraform/04-05-module-instance-standard|04-05 Module Instance Standard]]
- Accès à une instance GitLab (gitlab.com ou self-hosted)
- Connaissance de base de GitLab CI/CD (.gitlab-ci.yml, stages, jobs)
- Projet Git avec code Terraform fonctionnel
- Credentials OpenStack pour la CI

## Points à Apprendre

### [[Configuration pipeline]]
### [[Gestion des secrets]]
### [[Backend state GitLab]]
### [[Environnements protégés]]
### [[Workflow merge request]]

## Structure du Projet

```
terraform-openstack/
├── .gitlab-ci.yml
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
│   ├── compute-instance/
│   ├── project-network/
│   └── ...
├── scripts/
│   └── terraform-wrapper.sh
└── README.md
```

## Pipeline GitLab CI/CD

```yaml
# .gitlab-ci.yml

stages:
  - validate
  - plan
  - apply
  - destroy

variables:
  TF_ROOT: ${CI_PROJECT_DIR}/environments/${TF_ENV}
  TF_STATE_NAME: ${TF_ENV}
  TF_CACHE_KEY: ${TF_ENV}
  # Terraform version
  TF_VERSION: "1.6.0"

# Image avec Terraform et OpenStack CLI
image:
  name: hashicorp/terraform:${TF_VERSION}
  entrypoint: [""]

# Cache pour les plugins Terraform
cache:
  key: ${TF_CACHE_KEY}
  paths:
    - ${TF_ROOT}/.terraform/

# Template pour jobs Terraform
.terraform_template: &terraform_template
  before_script:
    - cd ${TF_ROOT}
    - terraform --version
    # Configuration du backend GitLab
    - |
      cat > backend.tf <<EOF
      terraform {
        backend "http" {
          address        = "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/terraform/state/${TF_STATE_NAME}"
          lock_address   = "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/terraform/state/${TF_STATE_NAME}/lock"
          unlock_address = "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/terraform/state/${TF_STATE_NAME}/lock"
          username       = "gitlab-ci-token"
          password       = "${CI_JOB_TOKEN}"
          lock_method    = "POST"
          unlock_method  = "DELETE"
          retry_wait_min = 5
        }
      }
      EOF
    - terraform init -reconfigure

# ===================
# VALIDATE
# ===================
validate:
  stage: validate
  <<: *terraform_template
  script:
    - terraform fmt -check -recursive
    - terraform validate
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# ===================
# PLAN
# ===================
plan:dev:
  stage: plan
  <<: *terraform_template
  variables:
    TF_ENV: dev
  script:
    - terraform plan -out=plan.tfplan
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    reports:
      terraform: ${TF_ROOT}/plan.json
    expire_in: 1 week
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

plan:staging:
  stage: plan
  <<: *terraform_template
  variables:
    TF_ENV: staging
  script:
    - terraform plan -out=plan.tfplan
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    expire_in: 1 week
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
    - if: '$CI_COMMIT_TAG'

plan:production:
  stage: plan
  <<: *terraform_template
  variables:
    TF_ENV: production
  script:
    - terraform plan -out=plan.tfplan
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    expire_in: 1 week
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'

# ===================
# APPLY
# ===================
apply:dev:
  stage: apply
  <<: *terraform_template
  variables:
    TF_ENV: dev
  script:
    - terraform apply -auto-approve plan.tfplan
  dependencies:
    - plan:dev
  environment:
    name: development
    url: https://horizon.dev.example.com
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

apply:staging:
  stage: apply
  <<: *terraform_template
  variables:
    TF_ENV: staging
  script:
    - terraform apply -auto-approve plan.tfplan
  dependencies:
    - plan:staging
  environment:
    name: staging
    url: https://horizon.staging.example.com
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

apply:production:
  stage: apply
  <<: *terraform_template
  variables:
    TF_ENV: production
  script:
    - terraform apply -auto-approve plan.tfplan
  dependencies:
    - plan:production
  environment:
    name: production
    url: https://horizon.example.com
    deployment_tier: production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'
      when: manual
  # Protection supplémentaire
  allow_failure: false

# ===================
# DESTROY
# ===================
destroy:dev:
  stage: destroy
  <<: *terraform_template
  variables:
    TF_ENV: dev
  script:
    - terraform destroy -auto-approve
  environment:
    name: development
    action: stop
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual
  allow_failure: true
```

## Gestion des Secrets

```yaml
# Variables à configurer dans GitLab CI/CD Settings

# Variables d'environnement OpenStack (Protected + Masked)
# OS_AUTH_URL=https://keystone.example.com:5000/v3
# OS_USERNAME=terraform-user
# OS_PASSWORD=***
# OS_PROJECT_NAME=infrastructure
# OS_USER_DOMAIN_NAME=Default
# OS_PROJECT_DOMAIN_NAME=Default
# OS_REGION_NAME=RegionOne

# Ou via Application Credentials (recommandé)
# OS_AUTH_URL=https://keystone.example.com:5000/v3
# OS_APPLICATION_CREDENTIAL_ID=xxx
# OS_APPLICATION_CREDENTIAL_SECRET=***
# OS_AUTH_TYPE=v3applicationcredential
```

### Fichier de Variables par Environnement

```hcl
# environments/production/variables.tf

variable "openstack_auth_url" {
  description = "OpenStack Auth URL"
  type        = string
  default     = ""  # Vient de OS_AUTH_URL
}

# Pas de valeurs sensibles dans le code !
# Utiliser les variables d'environnement GitLab
```

```hcl
# environments/production/provider.tf

terraform {
  required_version = ">= 1.5.0"
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.54.0"
    }
  }
}

# Le provider utilise automatiquement OS_* variables
provider "openstack" {}
```

## Backend State GitLab

```hcl
# Configuration automatique via CI, mais voici la version manuelle

terraform {
  backend "http" {
    address        = "https://gitlab.example.com/api/v4/projects/123/terraform/state/production"
    lock_address   = "https://gitlab.example.com/api/v4/projects/123/terraform/state/production/lock"
    unlock_address = "https://gitlab.example.com/api/v4/projects/123/terraform/state/production/lock"
    username       = "gitlab-ci-token"
    password       = "glpat-xxxx"  # Personal Access Token ou CI_JOB_TOKEN
    lock_method    = "POST"
    unlock_method  = "DELETE"
  }
}
```

### Accès au State en Local

```bash
# Pour développement local avec state GitLab
export GITLAB_TOKEN="glpat-xxx"
export PROJECT_ID="123"
export STATE_NAME="dev"

# Générer le backend config
cat > backend.tf <<EOF
terraform {
  backend "http" {
    address        = "https://gitlab.example.com/api/v4/projects/${PROJECT_ID}/terraform/state/${STATE_NAME}"
    lock_address   = "https://gitlab.example.com/api/v4/projects/${PROJECT_ID}/terraform/state/${STATE_NAME}/lock"
    unlock_address = "https://gitlab.example.com/api/v4/projects/${PROJECT_ID}/terraform/state/${STATE_NAME}/lock"
    username       = "api"
    password       = "${GITLAB_TOKEN}"
    lock_method    = "POST"
    unlock_method  = "DELETE"
  }
}
EOF

terraform init
```

## Pipeline Avancée avec Merge Request

```yaml
# .gitlab-ci.yml (version avancée)

include:
  - template: Terraform/Base.gitlab-ci.yml

stages:
  - validate
  - security
  - plan
  - apply
  - cleanup

variables:
  TF_ROOT: ${CI_PROJECT_DIR}/environments/${TF_ENV}
  TF_STATE_NAME: ${TF_ENV}

# Lint et format
fmt:
  stage: validate
  image: hashicorp/terraform:1.6.0
  script:
    - terraform fmt -check -recursive -diff
  allow_failure: true

# Validation
validate:
  stage: validate
  extends: .terraform:validate
  parallel:
    matrix:
      - TF_ENV: [dev, staging, production]

# Scan de sécurité avec tfsec
security:scan:
  stage: security
  image: aquasec/tfsec:latest
  script:
    - tfsec . --format json --out tfsec-report.json
  artifacts:
    reports:
      sast: tfsec-report.json
    paths:
      - tfsec-report.json
  allow_failure: true

# Plan avec commentaire automatique sur MR
plan:
  stage: plan
  extends: .terraform:plan
  parallel:
    matrix:
      - TF_ENV: [dev, staging, production]
  artifacts:
    reports:
      terraform: ${TF_ROOT}/plan.json
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# Commentaire automatique du plan sur la MR
comment:plan:
  stage: plan
  image: curlimages/curl:latest
  needs:
    - job: plan
      artifacts: true
  script:
    - |
      # Poster le plan en commentaire
      PLAN_OUTPUT=$(cat ${TF_ROOT}/plan.txt | head -100)
      curl --request POST \
        --header "PRIVATE-TOKEN: ${GITLAB_TOKEN}" \
        --header "Content-Type: application/json" \
        --data "{\"body\": \"## Terraform Plan\n\`\`\`\n${PLAN_OUTPUT}\n\`\`\`\"}" \
        "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/merge_requests/${CI_MERGE_REQUEST_IID}/notes"
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

# Apply conditionnel
apply:dev:
  stage: apply
  extends: .terraform:apply
  variables:
    TF_ENV: dev
  environment:
    name: development
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual
  needs:
    - job: plan
      artifacts: true
      parallel:
        matrix:
          - TF_ENV: dev
```

## Diagramme Workflow

```mermaid
graph TD
    subgraph "Merge Request"
        MR[Create MR] --> LINT[terraform fmt]
        LINT --> VALIDATE[terraform validate]
        VALIDATE --> TFSEC[tfsec scan]
        TFSEC --> PLAN_MR[terraform plan]
        PLAN_MR --> COMMENT[Post plan as comment]
        COMMENT --> REVIEW[Code Review]
        REVIEW --> MERGE[Merge to main]
    end

    subgraph "Main Branch"
        MERGE --> PLAN_MAIN[terraform plan]
        PLAN_MAIN --> APPLY_DEV[Apply Dev<br>Manual]
        APPLY_DEV --> APPLY_STAGING[Apply Staging<br>Manual]
    end

    subgraph "Tagged Release"
        TAG[Create Tag] --> PLAN_PROD[terraform plan production]
        PLAN_PROD --> APPLY_PROD[Apply Production<br>Manual + Protected]
    end
```

## Image Docker Personnalisée

```dockerfile
# Dockerfile.terraform
FROM hashicorp/terraform:1.6.0

# Installer OpenStack CLI pour validation
RUN apk add --no-cache \
    python3 \
    py3-pip \
    jq \
    curl \
    bash

RUN pip3 install --no-cache-dir python-openstackclient

# Installer tfsec
RUN wget -O /usr/local/bin/tfsec \
    https://github.com/aquasecurity/tfsec/releases/latest/download/tfsec-linux-amd64 && \
    chmod +x /usr/local/bin/tfsec

# Installer terraform-docs
RUN wget -O /tmp/terraform-docs.tar.gz \
    https://github.com/terraform-docs/terraform-docs/releases/download/v0.16.0/terraform-docs-v0.16.0-linux-amd64.tar.gz && \
    tar -xzf /tmp/terraform-docs.tar.gz -C /usr/local/bin terraform-docs

ENTRYPOINT []
```

```yaml
# Utilisation dans .gitlab-ci.yml
image: ${CI_REGISTRY_IMAGE}/terraform:latest

# Build de l'image
build:image:
  stage: .pre
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t ${CI_REGISTRY_IMAGE}/terraform:latest -f Dockerfile.terraform .
    - docker push ${CI_REGISTRY_IMAGE}/terraform:latest
  rules:
    - changes:
        - Dockerfile.terraform
```

## Environnements Protégés

```yaml
# Settings → CI/CD → Variables
# Configurer les variables par environnement

# Production uniquement
# OS_PASSWORD: *** (Protected, Masked, Environment: production)

# Staging
# OS_PASSWORD: *** (Protected, Masked, Environment: staging)

# Dev
# OS_PASSWORD: *** (Masked, Environment: development)
```

### Configuration des Environnements

Dans GitLab → Settings → CI/CD → Environments:

1. **development**: Pas de protection
2. **staging**: Required approvals: 1
3. **production**:
   - Required approvals: 2
   - Allowed to deploy: Maintainers only
   - Protected branches only

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "State lock timeout" | Pipeline concurrent | Attendre ou force-unlock |
| "401 Unauthorized" | Token expiré/invalide | Vérifier CI_JOB_TOKEN ou PAT |
| "Plan file not found" | Artifact non passé | Vérifier `dependencies` |
| "Variable not set" | Secret manquant | Configurer dans CI/CD Settings |
| "Permission denied" | Environnement protégé | Vérifier les droits utilisateur |

## Ressources

- [GitLab Terraform Integration](https://docs.gitlab.com/ee/user/infrastructure/iac/)
- [GitLab CI/CD Variables](https://docs.gitlab.com/ee/ci/variables/)
- [Protected Environments](https://docs.gitlab.com/ee/ci/environments/protected_environments.html)

## Automatisation

### Pipeline GitLab CI Complète

```yaml
# .gitlab-ci.yml
stages:
  - validate
  - security
  - plan
  - apply
  - cleanup

variables:
  TF_ROOT: ${CI_PROJECT_DIR}/environments/${TF_ENV}
  TF_STATE_NAME: ${TF_ENV}
  TF_VERSION: "1.6.0"
  TF_CACHE_KEY: ${TF_ENV}

image:
  name: hashicorp/terraform:${TF_VERSION}
  entrypoint: [""]

cache:
  key: ${TF_CACHE_KEY}
  paths:
    - ${TF_ROOT}/.terraform/

.terraform_base: &terraform_base
  before_script:
    - cd ${TF_ROOT}
    - terraform --version
    # Configuration backend GitLab
    - |
      cat > backend.tf <<EOF
      terraform {
        backend "http" {
          address        = "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/terraform/state/${TF_STATE_NAME}"
          lock_address   = "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/terraform/state/${TF_STATE_NAME}/lock"
          unlock_address = "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/terraform/state/${TF_STATE_NAME}/lock"
          username       = "gitlab-ci-token"
          password       = "${CI_JOB_TOKEN}"
          lock_method    = "POST"
          unlock_method  = "DELETE"
          retry_wait_min = 5
        }
      }
      EOF
    - terraform init -reconfigure

# Validation
validate:
  stage: validate
  <<: *terraform_base
  script:
    - terraform fmt -check -recursive
    - terraform validate
  parallel:
    matrix:
      - TF_ENV: [dev, staging, production]
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# Scan sécurité
security:tfsec:
  stage: security
  image: aquasec/tfsec:latest
  script:
    - tfsec . --format json --out tfsec-report.json
  artifacts:
    reports:
      sast: tfsec-report.json
  allow_failure: true
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# Plan Dev
plan:dev:
  stage: plan
  <<: *terraform_base
  variables:
    TF_ENV: dev
  script:
    - terraform plan -out=plan.tfplan
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    expire_in: 1 week
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# Plan Staging
plan:staging:
  stage: plan
  <<: *terraform_base
  variables:
    TF_ENV: staging
  script:
    - terraform plan -out=plan.tfplan
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    expire_in: 1 week
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# Plan Production
plan:production:
  stage: plan
  <<: *terraform_base
  variables:
    TF_ENV: production
  script:
    - terraform plan -out=plan.tfplan
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    expire_in: 1 week
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'

# Apply Dev
apply:dev:
  stage: apply
  <<: *terraform_base
  variables:
    TF_ENV: dev
  script:
    - terraform apply -auto-approve plan.tfplan
  dependencies:
    - plan:dev
  environment:
    name: development
    deployment_tier: development
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

# Apply Staging
apply:staging:
  stage: apply
  <<: *terraform_base
  variables:
    TF_ENV: staging
  script:
    - terraform apply -auto-approve plan.tfplan
  dependencies:
    - plan:staging
  environment:
    name: staging
    deployment_tier: staging
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

# Apply Production
apply:production:
  stage: apply
  <<: *terraform_base
  variables:
    TF_ENV: production
  script:
    - terraform apply -auto-approve plan.tfplan
  dependencies:
    - plan:production
  environment:
    name: production
    deployment_tier: production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'
      when: manual
  allow_failure: false

# Destroy (Dev uniquement)
destroy:dev:
  stage: cleanup
  <<: *terraform_base
  variables:
    TF_ENV: dev
  script:
    - terraform destroy -auto-approve
  environment:
    name: development
    action: stop
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual
  allow_failure: true
```

> **PRA** : Cette pipeline GitLab CI permet de recréer l'infrastructure OpenStack de manière reproductible avec validation automatique, scan de sécurité, plans par environnement, et déploiement contrôlé avec approbations manuelles.

## Checkpoint

- [ ] J'ai configuré une pipeline GitLab CI/CD pour Terraform
- [ ] Je comprends les stages validate, plan, apply et leur ordre d'exécution
- [ ] J'ai testé le backend state HTTP de GitLab
- [ ] Je sais configurer des environnements protégés avec approbations
- [ ] J'ai implémenté le workflow avec merge requests et plan automatique

---

**Prochaine étape** : [[openstack-learning/04-terraform/04-09-secrets-management]]
