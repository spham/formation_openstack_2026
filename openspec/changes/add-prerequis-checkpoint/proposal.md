# Change: Ajouter sections Prérequis et Checkpoint aux modules

## Why

Les fichiers de formation existants manquent de deux sections essentielles pour un apprentissage structuré : les prérequis (pour savoir quoi lire avant) et les checkpoints (pour valider sa progression).

## What Changes

- Ajout section `## Prérequis` avec liens wiki `[[]]` vers les modules requis
- Ajout section `## Checkpoint` avec items `[ ]` de validation

## Impact

- Affected specs: `learning-modules`
- Affected files: 56 fichiers dans `openstack-learning/`
- Breaking: Non - ajout de contenu uniquement
- Position des sections :
  - Prérequis : après Introduction
  - Checkpoint : à la fin du fichier (avant le lien "Prochaine étape")
