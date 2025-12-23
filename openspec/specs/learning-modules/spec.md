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

