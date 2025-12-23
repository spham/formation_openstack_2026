## ADDED Requirements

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
