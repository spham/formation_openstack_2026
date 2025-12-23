# GitLab CI/CD pour Provisioning

## Introduction

Une pipeline GitLab CI/CD complète pour le provisioning OpenStack orchestre Terraform, Ansible et Packer dans un workflow automatisé et contrôlé. Cette approche GitOps garantit que toute modification d'infrastructure passe par un processus de review, test et déploiement tracé. Les environnements sont reproductibles et les rollbacks possibles.

La pipeline typique comprend : validation du code (lint, format), plan Terraform avec review, apply contrôlé, configuration Ansible, et tests d'infrastructure. Les environnements (dev, staging, production) sont isolés avec des protections appropriées. Les secrets sont gérés via les variables CI/CD protégées.

Cette documentation présente une pipeline complète intégrant tous les outils de provisioning avec les bonnes pratiques de sécurité et de gestion des environnements.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir complété [[openstack-learning/05-provisioning/05-06-integration-terraform-ansible|05-06 : Intégration Terraform-Ansible]] - Comprendre l'orchestration
- Maîtriser GitLab CI/CD (voir [[openstack-learning/04-terraform/04-06-pipeline-gitlab-ci|04-06 : GitLab CI avec Terraform]])
- Connaître les concepts GitOps et Infrastructure as Code
- Savoir gérer les secrets et variables CI/CD dans GitLab

## Points à Apprendre

### [[Structure pipeline]]
### [[Stages et jobs]]
### [[Gestion des environnements]]
### [[Artifacts et cache]]
### [[Protected environments]]

## Structure du Projet

```
infrastructure/
├── .gitlab-ci.yml
├── .gitlab/
│   └── ci/
│       ├── terraform.yml
│       ├── ansible.yml
│       ├── packer.yml
│       └── test.yml
├── terraform/
│   ├── modules/
│   ├── environments/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── production/
│   └── ...
├── ansible/
│   ├── inventory/
│   ├── playbooks/
│   └── roles/
├── packer/
│   ├── templates/
│   └── scripts/
└── tests/
    ├── terraform/
    └── infrastructure/
```

## Pipeline Principale

```yaml
# .gitlab-ci.yml

stages:
  - validate
  - build-images
  - plan
  - deploy
  - configure
  - test
  - cleanup

# Variables globales
variables:
  TF_ROOT: ${CI_PROJECT_DIR}/terraform/environments/${TF_ENV}
  ANSIBLE_ROOT: ${CI_PROJECT_DIR}/ansible
  PACKER_ROOT: ${CI_PROJECT_DIR}/packer
  TF_STATE_NAME: ${TF_ENV}

# Inclure les configurations modulaires
include:
  - local: '.gitlab/ci/terraform.yml'
  - local: '.gitlab/ci/ansible.yml'
  - local: '.gitlab/ci/packer.yml'
  - local: '.gitlab/ci/test.yml'

# Workflow rules
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
    - if: '$CI_COMMIT_TAG'

# Default settings
default:
  tags:
    - docker
  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure
```

## Configuration Terraform

```yaml
# .gitlab/ci/terraform.yml

.terraform_base:
  image: hashicorp/terraform:1.6
  before_script:
    - cd ${TF_ROOT}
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
        }
      }
      EOF
    - terraform init -reconfigure
  cache:
    key: terraform-${TF_ENV}
    paths:
      - ${TF_ROOT}/.terraform/

# Validation
terraform:fmt:
  stage: validate
  extends: .terraform_base
  variables:
    TF_ENV: dev
  script:
    - terraform fmt -check -recursive -diff
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  allow_failure: true

terraform:validate:
  stage: validate
  extends: .terraform_base
  parallel:
    matrix:
      - TF_ENV: [dev, staging, production]
  script:
    - terraform validate
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

# Security scan
terraform:security:
  stage: validate
  image: aquasec/tfsec:latest
  script:
    - tfsec ${CI_PROJECT_DIR}/terraform --format json --out tfsec.json
  artifacts:
    reports:
      sast: tfsec.json
  allow_failure: true
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

# Plan
terraform:plan:dev:
  stage: plan
  extends: .terraform_base
  variables:
    TF_ENV: dev
  script:
    - terraform plan -out=plan.tfplan -input=false
    - terraform show -json plan.tfplan > plan.json
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.json
      - ${TF_ROOT}/plan.txt
    reports:
      terraform: ${TF_ROOT}/plan.json
    expire_in: 7 days
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

terraform:plan:staging:
  stage: plan
  extends: .terraform_base
  variables:
    TF_ENV: staging
  script:
    - terraform plan -out=plan.tfplan -input=false
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    expire_in: 7 days
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

terraform:plan:production:
  stage: plan
  extends: .terraform_base
  variables:
    TF_ENV: production
  script:
    - terraform plan -out=plan.tfplan -input=false
    - terraform show -no-color plan.tfplan > plan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
      - ${TF_ROOT}/plan.txt
    expire_in: 7 days
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'

# Apply
terraform:apply:dev:
  stage: deploy
  extends: .terraform_base
  variables:
    TF_ENV: dev
  script:
    - terraform apply -auto-approve plan.tfplan
    - terraform output -json > outputs.json
    - terraform output -raw ansible_inventory > ${ANSIBLE_ROOT}/inventory/terraform-dev.yml
  artifacts:
    paths:
      - ${ANSIBLE_ROOT}/inventory/terraform-dev.yml
      - ${TF_ROOT}/outputs.json
    expire_in: 7 days
  dependencies:
    - terraform:plan:dev
  environment:
    name: development
    url: https://horizon.dev.example.com
    on_stop: terraform:destroy:dev
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

terraform:apply:staging:
  stage: deploy
  extends: .terraform_base
  variables:
    TF_ENV: staging
  script:
    - terraform apply -auto-approve plan.tfplan
    - terraform output -raw ansible_inventory > ${ANSIBLE_ROOT}/inventory/terraform-staging.yml
  artifacts:
    paths:
      - ${ANSIBLE_ROOT}/inventory/terraform-staging.yml
  dependencies:
    - terraform:plan:staging
  environment:
    name: staging
    url: https://horizon.staging.example.com
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

terraform:apply:production:
  stage: deploy
  extends: .terraform_base
  variables:
    TF_ENV: production
  script:
    - terraform apply -auto-approve plan.tfplan
    - terraform output -raw ansible_inventory > ${ANSIBLE_ROOT}/inventory/terraform-prod.yml
  artifacts:
    paths:
      - ${ANSIBLE_ROOT}/inventory/terraform-prod.yml
  dependencies:
    - terraform:plan:production
  environment:
    name: production
    url: https://horizon.example.com
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'
      when: manual
  # Protection supplémentaire
  needs:
    - job: test:staging
      optional: true

# Destroy (pour dev)
terraform:destroy:dev:
  stage: cleanup
  extends: .terraform_base
  variables:
    TF_ENV: dev
    GIT_STRATEGY: none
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

## Configuration Ansible

```yaml
# .gitlab/ci/ansible.yml

.ansible_base:
  image:
    name: cytopia/ansible:latest
    entrypoint: [""]
  before_script:
    - cd ${ANSIBLE_ROOT}
    - ansible --version
    - ansible-galaxy collection install openstack.cloud
  cache:
    key: ansible-collections
    paths:
      - ~/.ansible/collections/

# Lint
ansible:lint:
  stage: validate
  extends: .ansible_base
  script:
    - ansible-lint playbooks/ roles/
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  allow_failure: true

# Syntax check
ansible:syntax:
  stage: validate
  extends: .ansible_base
  script:
    - ansible-playbook --syntax-check playbooks/*.yml
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

# Configure Dev
ansible:configure:dev:
  stage: configure
  extends: .ansible_base
  variables:
    TF_ENV: dev
    ANSIBLE_HOST_KEY_CHECKING: "False"
  script:
    # Attendre que les instances soient prêtes
    - sleep 60
    # Configuration
    - ansible-playbook -i inventory/terraform-dev.yml playbooks/site.yml
  dependencies:
    - terraform:apply:dev
  environment:
    name: development
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

ansible:configure:staging:
  stage: configure
  extends: .ansible_base
  variables:
    TF_ENV: staging
    ANSIBLE_HOST_KEY_CHECKING: "False"
  script:
    - sleep 60
    - ansible-playbook -i inventory/terraform-staging.yml playbooks/site.yml
  dependencies:
    - terraform:apply:staging
  environment:
    name: staging
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

ansible:configure:production:
  stage: configure
  extends: .ansible_base
  variables:
    TF_ENV: production
    ANSIBLE_HOST_KEY_CHECKING: "False"
  script:
    - sleep 60
    - ansible-playbook -i inventory/terraform-prod.yml playbooks/site.yml
  dependencies:
    - terraform:apply:production
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'
```

## Configuration Packer

```yaml
# .gitlab/ci/packer.yml

.packer_base:
  image:
    name: hashicorp/packer:1.10
    entrypoint: [""]
  before_script:
    - cd ${PACKER_ROOT}
    - packer plugins install github.com/hashicorp/openstack
    - packer plugins install github.com/hashicorp/ansible

# Validate
packer:validate:
  stage: validate
  extends: .packer_base
  script:
    - packer init templates/
    - packer validate -var-file=variables/common.pkrvars.hcl templates/
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      changes:
        - packer/**/*

# Build images (triggered manually or on specific tags)
packer:build:base:
  stage: build-images
  extends: .packer_base
  script:
    - |
      packer build \
        -var-file=variables/common.pkrvars.hcl \
        -var "image_version=${CI_COMMIT_SHORT_SHA}" \
        -machine-readable \
        templates/base-ubuntu.pkr.hcl | tee build.log
    - grep 'artifact,0,id' build.log | cut -d',' -f6 > base_image_id.txt
  artifacts:
    paths:
      - ${PACKER_ROOT}/base_image_id.txt
    expire_in: 30 days
  rules:
    - if: '$CI_COMMIT_TAG =~ /^image-.*/'
      when: manual
  environment:
    name: image-builds

packer:build:web:
  stage: build-images
  extends: .packer_base
  needs:
    - job: packer:build:base
      artifacts: true
  script:
    - BASE_IMAGE=$(cat base_image_id.txt)
    - |
      packer build \
        -var-file=variables/common.pkrvars.hcl \
        -var "source_image_id=${BASE_IMAGE}" \
        -var "image_version=${CI_COMMIT_SHORT_SHA}" \
        templates/web-server.pkr.hcl
  rules:
    - if: '$CI_COMMIT_TAG =~ /^image-.*/'
      when: manual
```

## Tests d'Infrastructure

```yaml
# .gitlab/ci/test.yml

.test_base:
  image: python:3.11
  before_script:
    - pip install pytest testinfra ansible paramiko

# Test Dev
test:dev:
  stage: test
  extends: .test_base
  variables:
    TF_ENV: dev
  script:
    - cd tests/infrastructure
    - pytest --ansible-inventory=${ANSIBLE_ROOT}/inventory/terraform-dev.yml -v
  dependencies:
    - ansible:configure:dev
  environment:
    name: development
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

test:staging:
  stage: test
  extends: .test_base
  variables:
    TF_ENV: staging
  script:
    - cd tests/infrastructure
    - pytest --ansible-inventory=${ANSIBLE_ROOT}/inventory/terraform-staging.yml -v
  dependencies:
    - ansible:configure:staging
  environment:
    name: staging
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# Smoke tests
test:smoke:
  stage: test
  image: curlimages/curl:latest
  script:
    - |
      # Récupérer les IPs depuis les outputs Terraform
      WEB_IP=$(cat terraform/environments/dev/outputs.json | jq -r '.web_floating_ip.value')

      # Test HTTP
      curl -f http://${WEB_IP}/ || exit 1

      # Test HTTPS si applicable
      # curl -f https://${WEB_IP}/ || exit 1
  dependencies:
    - terraform:apply:dev
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
```

## Diagramme Pipeline

```mermaid
graph TD
    subgraph "Merge Request"
        VALIDATE[Validate Stage]
        TF_FMT[terraform:fmt]
        TF_VAL[terraform:validate]
        TF_SEC[terraform:security]
        ANS_LINT[ansible:lint]
        ANS_SYN[ansible:syntax]
        PKR_VAL[packer:validate]

        VALIDATE --> TF_FMT
        VALIDATE --> TF_VAL
        VALIDATE --> TF_SEC
        VALIDATE --> ANS_LINT
        VALIDATE --> ANS_SYN
        VALIDATE --> PKR_VAL
    end

    subgraph "Main Branch"
        PLAN[Plan Stage]
        TF_PLAN_DEV[terraform:plan:dev]
        TF_PLAN_STG[terraform:plan:staging]

        DEPLOY[Deploy Stage]
        TF_APPLY_DEV[terraform:apply:dev]
        TF_APPLY_STG[terraform:apply:staging]

        CONFIG[Configure Stage]
        ANS_DEV[ansible:configure:dev]
        ANS_STG[ansible:configure:staging]

        TEST[Test Stage]
        TEST_DEV[test:dev]
        TEST_STG[test:staging]

        PLAN --> TF_PLAN_DEV
        PLAN --> TF_PLAN_STG
        TF_PLAN_DEV --> TF_APPLY_DEV
        TF_PLAN_STG --> TF_APPLY_STG
        TF_APPLY_DEV --> ANS_DEV
        TF_APPLY_STG --> ANS_STG
        ANS_DEV --> TEST_DEV
        ANS_STG --> TEST_STG
    end

    subgraph "Tagged Release"
        TF_PLAN_PROD[terraform:plan:production]
        TF_APPLY_PROD[terraform:apply:production]
        ANS_PROD[ansible:configure:production]

        TF_PLAN_PROD --> TF_APPLY_PROD
        TF_APPLY_PROD --> ANS_PROD
    end

    VALIDATE --> PLAN
    TEST_STG --> TF_PLAN_PROD
```

## Variables CI/CD

```yaml
# Configuration dans GitLab Settings → CI/CD → Variables

# OpenStack (Protected, Masked)
OS_AUTH_URL: https://keystone.example.com:5000/v3
OS_APPLICATION_CREDENTIAL_ID: xxx (Protected: production)
OS_APPLICATION_CREDENTIAL_SECRET: xxx (Protected, Masked)
OS_AUTH_TYPE: v3applicationcredential

# SSH
SSH_PRIVATE_KEY: |-
  -----BEGIN OPENSSH PRIVATE KEY-----
  ... (File type, Protected, Masked)

# Ansible Vault (si utilisé)
ANSIBLE_VAULT_PASSWORD: xxx (Protected, Masked)
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "State locked" | Pipeline concurrent | Utiliser resource_group ou attendre |
| "Artifact not found" | Dependencies manquantes | Vérifier dependencies/needs |
| "Permission denied" | Environment protégé | Vérifier droits utilisateur |
| "SSH timeout" | Instance pas prête | Augmenter sleep ou ajouter retry |
| "Cache miss" | Cache expiré | Régénérer ou augmenter TTL |

## Ressources

- [GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [GitLab Terraform Integration](https://docs.gitlab.com/ee/user/infrastructure/iac/)
- [GitLab Environments](https://docs.gitlab.com/ee/ci/environments/)

## Automatisation

### Pipeline GitLab CI Complète Provisioning

```yaml
# .gitlab-ci.yml - Pipeline complète pour provisioning OpenStack

stages:
  - validate
  - build-images
  - plan
  - deploy-infra
  - configure
  - test
  - promote
  - cleanup

# ===== VARIABLES GLOBALES =====
variables:
  TF_ROOT: ${CI_PROJECT_DIR}/terraform/environments/${TF_ENV}
  ANSIBLE_ROOT: ${CI_PROJECT_DIR}/ansible
  PACKER_ROOT: ${CI_PROJECT_DIR}/packer
  TF_STATE_NAME: ${TF_ENV}
  ANSIBLE_HOST_KEY_CHECKING: "False"
  ANSIBLE_FORCE_COLOR: "True"

# ===== WORKFLOW RULES =====
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'
    - if: '$CI_PIPELINE_SOURCE == "web"'

# ===== INCLUDES =====
include:
  - local: '.gitlab/ci/terraform.yml'
  - local: '.gitlab/ci/ansible.yml'
  - local: '.gitlab/ci/packer.yml'
  - local: '.gitlab/ci/tests.yml'

# ===== TEMPLATES DE BASE =====
.terraform_base: &terraform_base
  image:
    name: hashicorp/terraform:1.6
    entrypoint: [""]
  before_script:
    - cd ${TF_ROOT}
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
        }
      }
      EOF
    - terraform --version
    - terraform init -reconfigure
  cache:
    key: terraform-${TF_ENV}
    paths:
      - ${TF_ROOT}/.terraform/
      - ${TF_ROOT}/.terraform.lock.hcl

.ansible_base: &ansible_base
  image:
    name: cytopia/ansible:latest
    entrypoint: [""]
  before_script:
    - cd ${ANSIBLE_ROOT}
    - ansible --version
    - ansible-galaxy collection install openstack.cloud community.general
  cache:
    key: ansible-collections
    paths:
      - ~/.ansible/collections/

# ===== STAGE: VALIDATE =====

# Validation Terraform
terraform:fmt:
  stage: validate
  <<: *terraform_base
  variables:
    TF_ENV: dev
  script:
    - terraform fmt -check -recursive -diff ${CI_PROJECT_DIR}/terraform
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  allow_failure: true

terraform:validate:
  stage: validate
  <<: *terraform_base
  parallel:
    matrix:
      - TF_ENV: [dev, staging, production]
  script:
    - terraform validate
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

terraform:tfsec:
  stage: validate
  image: aquasec/tfsec:latest
  script:
    - tfsec ${CI_PROJECT_DIR}/terraform --format json --out tfsec-report.json
  artifacts:
    reports:
      sast: tfsec-report.json
    expire_in: 30 days
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  allow_failure: true

# Validation Ansible
ansible:lint:
  stage: validate
  <<: *ansible_base
  script:
    - ansible-lint playbooks/ roles/ --force-color
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  allow_failure: true

ansible:syntax:
  stage: validate
  <<: *ansible_base
  script:
    - ansible-playbook --syntax-check playbooks/*.yml
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'

# ===== STAGE: BUILD IMAGES (Packer) =====

packer:validate:
  stage: validate
  image:
    name: hashicorp/packer:1.10
    entrypoint: [""]
  script:
    - cd ${PACKER_ROOT}
    - packer init templates/
    - packer validate -var-file=variables/common.pkrvars.hcl templates/
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      changes:
        - packer/**/*

packer:build:base:
  stage: build-images
  image:
    name: hashicorp/packer:1.10
    entrypoint: [""]
  before_script:
    - cd ${PACKER_ROOT}
    - packer plugins install github.com/hashicorp/openstack
    - packer plugins install github.com/hashicorp/ansible
  script:
    - |
      packer build \
        -var-file=variables/common.pkrvars.hcl \
        -var "image_version=${CI_COMMIT_SHORT_SHA}" \
        -var "openstack_password=${OS_PASSWORD}" \
        -machine-readable \
        templates/base-ubuntu.pkr.hcl | tee packer-build.log
    - grep 'artifact,0,id' packer-build.log | cut -d',' -f6 > base-image-id.txt
  artifacts:
    paths:
      - ${PACKER_ROOT}/base-image-id.txt
      - ${PACKER_ROOT}/packer-build.log
    expire_in: 30 days
  rules:
    - if: '$CI_COMMIT_TAG =~ /^image-.*/'
      when: manual
  environment:
    name: image-builds
  timeout: 30m

# ===== STAGE: PLAN =====

.terraform_plan: &terraform_plan
  stage: plan
  <<: *terraform_base
  script:
    - terraform plan -out=tfplan -input=false
    - terraform show -json tfplan > tfplan.json
    - terraform show -no-color tfplan > tfplan.txt
  artifacts:
    paths:
      - ${TF_ROOT}/tfplan
      - ${TF_ROOT}/tfplan.json
      - ${TF_ROOT}/tfplan.txt
    reports:
      terraform: ${TF_ROOT}/tfplan.json
    expire_in: 7 days

terraform:plan:dev:
  <<: *terraform_plan
  variables:
    TF_ENV: dev
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

terraform:plan:staging:
  <<: *terraform_plan
  variables:
    TF_ENV: staging
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

terraform:plan:production:
  <<: *terraform_plan
  variables:
    TF_ENV: production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'

# ===== STAGE: DEPLOY INFRA =====

.terraform_apply: &terraform_apply
  stage: deploy-infra
  <<: *terraform_base
  script:
    - terraform apply -auto-approve tfplan
    - terraform output -json > outputs.json
    - terraform output -raw ansible_inventory > ${ANSIBLE_ROOT}/inventory/terraform-${TF_ENV}.yml
    - |
      # Générer un résumé du déploiement
      cat > deployment-summary.json <<EOF
      {
        "environment": "${TF_ENV}",
        "timestamp": "$(date -Iseconds)",
        "commit_sha": "${CI_COMMIT_SHORT_SHA}",
        "pipeline_id": "${CI_PIPELINE_ID}",
        "outputs": $(cat outputs.json)
      }
      EOF
  artifacts:
    paths:
      - ${ANSIBLE_ROOT}/inventory/terraform-${TF_ENV}.yml
      - ${TF_ROOT}/outputs.json
      - ${TF_ROOT}/deployment-summary.json
    expire_in: 30 days
  resource_group: ${TF_ENV}

terraform:apply:dev:
  <<: *terraform_apply
  variables:
    TF_ENV: dev
  dependencies:
    - terraform:plan:dev
  environment:
    name: development
    url: https://dev.example.com
    on_stop: terraform:destroy:dev
    auto_stop_in: 1 week
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

terraform:apply:staging:
  <<: *terraform_apply
  variables:
    TF_ENV: staging
  dependencies:
    - terraform:plan:staging
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual

terraform:apply:production:
  <<: *terraform_apply
  variables:
    TF_ENV: production
  dependencies:
    - terraform:plan:production
  environment:
    name: production
    url: https://example.com
    deployment_tier: production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'
      when: manual
  needs:
    - job: test:staging
      optional: true

# ===== STAGE: CONFIGURE =====

.ansible_configure: &ansible_configure
  stage: configure
  <<: *ansible_base
  script:
    # Attendre que les instances soient prêtes
    - echo "Waiting for instances to be ready..."
    - sleep 60

    # Vérifier la connectivité
    - |
      ansible -i inventory/terraform-${TF_ENV}.yml all -m ping || {
        echo "Retrying in 30s..."
        sleep 30
        ansible -i inventory/terraform-${TF_ENV}.yml all -m ping
      }

    # Exécuter les playbooks
    - |
      ansible-playbook \
        -i inventory/terraform-${TF_ENV}.yml \
        playbooks/site.yml \
        --extra-vars "environment=${TF_ENV}" \
        --extra-vars "ci_pipeline_id=${CI_PIPELINE_ID}" \
        --extra-vars "commit_sha=${CI_COMMIT_SHORT_SHA}" \
        -v
  artifacts:
    when: always
    paths:
      - ${ANSIBLE_ROOT}/logs/
    expire_in: 7 days

ansible:configure:dev:
  <<: *ansible_configure
  variables:
    TF_ENV: dev
  dependencies:
    - terraform:apply:dev
  environment:
    name: development
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

ansible:configure:staging:
  <<: *ansible_configure
  variables:
    TF_ENV: staging
  dependencies:
    - terraform:apply:staging
  environment:
    name: staging
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

ansible:configure:production:
  <<: *ansible_configure
  variables:
    TF_ENV: production
  dependencies:
    - terraform:apply:production
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'

# ===== STAGE: TEST =====

.infrastructure_test: &infrastructure_test
  stage: test
  image: python:3.11
  before_script:
    - pip install pytest testinfra ansible paramiko requests
  script:
    - cd tests/infrastructure
    - pytest --ansible-inventory=${ANSIBLE_ROOT}/inventory/terraform-${TF_ENV}.yml --verbose --junit-xml=test-results.xml
  artifacts:
    when: always
    reports:
      junit: tests/infrastructure/test-results.xml
    expire_in: 30 days

test:dev:
  <<: *infrastructure_test
  variables:
    TF_ENV: dev
  dependencies:
    - ansible:configure:dev
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

test:staging:
  <<: *infrastructure_test
  variables:
    TF_ENV: staging
  dependencies:
    - ansible:configure:staging
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

test:production:
  <<: *infrastructure_test
  variables:
    TF_ENV: production
  dependencies:
    - ansible:configure:production
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'

# Smoke tests
smoke:test:
  stage: test
  image: curlimages/curl:latest
  script:
    - |
      # Récupérer les URLs depuis les outputs Terraform
      cd ${TF_ROOT}
      WEB_URLS=$(cat outputs.json | jq -r '.web_urls.value[]')

      for url in $WEB_URLS; do
        echo "Testing $url..."
        curl -f -s -o /dev/null -w "%{http_code}" "$url" || exit 1
        echo "OK"
      done
  dependencies:
    - terraform:apply:dev
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

# ===== STAGE: PROMOTE =====

promote:production:
  stage: promote
  image: alpine:latest
  script:
    - |
      echo "Promoting to production..."
      echo "Pipeline ${CI_PIPELINE_ID} approved for production deployment"
      echo "Commit: ${CI_COMMIT_SHA}"
      echo "Tag: ${CI_COMMIT_TAG}"
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/'
      when: manual
  environment:
    name: production
    action: prepare

# ===== STAGE: CLEANUP =====

terraform:destroy:dev:
  stage: cleanup
  <<: *terraform_base
  variables:
    TF_ENV: dev
    GIT_STRATEGY: none
  script:
    - terraform destroy -auto-approve
  environment:
    name: development
    action: stop
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual
  allow_failure: true

cleanup:old-artifacts:
  stage: cleanup
  image: alpine:latest
  script:
    - echo "Cleaning up old artifacts..."
    - find ${CI_PROJECT_DIR} -name "*.tfplan" -mtime +7 -delete
    - find ${CI_PROJECT_DIR} -name "*.log" -mtime +30 -delete
  rules:
    - if: '$CI_PIPELINE_SOURCE == "schedule"'
  allow_failure: true
```

> **PRA** : Cette pipeline GitLab CI complète orchestre l'ensemble du cycle de vie du provisioning OpenStack (validation, build d'images Packer, plan/apply Terraform, configuration Ansible, tests) avec gestion multi-environnement (dev/staging/prod), approbations manuelles, artifacts, et nettoyage automatique, permettant un GitOps complet et traçable.

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai créé une pipeline GitLab CI complète (validate, plan, deploy, configure, test)
- [ ] Je comprends la gestion des environnements (dev, staging, production) dans GitLab
- [ ] J'ai configuré les artifacts et dependencies entre jobs
- [ ] Je sais protéger les environnements de production avec des approbations manuelles
- [ ] J'ai intégré Terraform state backend GitLab et les variables protégées

---

**Prochaine étape** : [[openstack-learning/05-provisioning/05-08-deploiement-kubernetes|Déploiement Kubernetes sur OpenStack]]
