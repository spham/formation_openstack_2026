# Change: Ajouter section Automatisation à chaque module

## Why

Les commandes manuelles sont utiles pour l'apprentissage, mais un DevOps doit pouvoir reconstruire l'infrastructure rapidement en cas de PRA. Chaque module doit inclure une version automatisée (script/playbook) des opérations manuelles.

## What Changes

- Ajout section `## Automatisation` à la fin de chaque fichier (avant Checkpoint)
- Contenu : script bash idempotent OU playbook Ansible OU code Terraform selon le contexte
- L'automatisation doit être reproductible et utilisable en production

## Impact

- Affected specs: `learning-modules`
- Affected files: 56 fichiers dans `openstack-learning/`
- Breaking: Non - ajout de contenu uniquement

## Principes

1. **Idempotence** : relancer le script ne casse rien
2. **Variables** : pas de valeurs hardcodées, utiliser des variables d'environnement
3. **Erreurs** : gestion des erreurs avec `set -euo pipefail` (bash) ou `failed_when` (Ansible)
4. **Logs** : afficher ce qui se passe pour le debugging
