# learning-modules Specification

## Purpose
TBD - created by archiving change add-prerequis-checkpoint. Update Purpose after archive.
## Requirements
### Requirement: Section Prérequis

Chaque module MUST inclure une section Prérequis listant les modules à étudier avant.

#### Scenario: Module avec prérequis
- **GIVEN** un module qui dépend d'autres modules
- **WHEN** le contenu est affiché
- **THEN** une section `## Prérequis` MUST apparaître après l'Introduction
- **AND** chaque prérequis MUST être un lien wiki `[[openstack-learning/XX-folder/XX-XX-fichier]]`

#### Scenario: Premier module d'une phase
- **GIVEN** le premier module d'une phase (ex: 00-01, 01-01)
- **WHEN** le contenu est affiché
- **THEN** la section Prérequis MUST indiquer "Aucun" ou lister les phases précédentes requises

### Requirement: Section Checkpoint

Chaque module MUST inclure une section Checkpoint pour valider l'apprentissage.

#### Scenario: Contenu du checkpoint
- **GIVEN** un module de formation
- **WHEN** le contenu est affiché
- **THEN** une section `## Checkpoint` MUST apparaître avant le lien "Prochaine étape"
- **AND** la section MUST contenir 3-5 items au format `- [ ] texte`

#### Scenario: Types d'items checkpoint
- **GIVEN** une section Checkpoint
- **WHEN** les items sont listés
- **THEN** au moins un item MUST commencer par "Je sais..."
- **AND** au moins un item MUST commencer par "Je comprends..."
- **AND** au moins un item MUST commencer par "J'ai testé..."

### Requirement: Section Automatisation

Chaque module MUST inclure une section Automatisation avec du code reproductible pour un PRA.

#### Scenario: Contenu de la section
- **GIVEN** un module avec des commandes manuelles
- **WHEN** la section Automatisation est ajoutée
- **THEN** elle MUST contenir un script bash idempotent OU un playbook Ansible OU du code Terraform
- **AND** le code MUST utiliser des variables (pas de valeurs hardcodées)
- **AND** le code MUST être reproductible (relancer = même résultat)

#### Scenario: Position de la section
- **GIVEN** un fichier de module
- **WHEN** le contenu est affiché
- **THEN** la section `## Automatisation` MUST apparaître après les Ressources et avant le Checkpoint

#### Scenario: Type d'automatisation par phase
- **GIVEN** un module d'une phase spécifique
- **WHEN** l'automatisation est choisie
- **THEN** le format MUST correspondre au contexte :
  - Phase 0-2 : Scripts bash + Ansible
  - Phase 3 : Scripts bash + SDK Python
  - Phase 4 : Terraform
  - Phase 5 : Ansible + Terraform
  - Phase 6 : Scripts bash + Ansible
  - Phase 99 : N/A (ressources documentaires)

