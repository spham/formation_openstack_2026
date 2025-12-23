# Documentation et Runbooks

## Introduction

Une documentation opérationnelle de qualité est essentielle pour la maintenance d'OpenStack. Les runbooks standardisent les procédures, réduisent les erreurs humaines, et accélèrent la résolution d'incidents. Une bonne documentation permet à n'importe quel membre de l'équipe d'intervenir efficacement, même à 3h du matin lors d'un incident.

La documentation doit être maintenue à jour, testée régulièrement, et facilement accessible. Elle couvre les procédures courantes (restart services, ajout de nœuds), les troubleshooting guides, et les runbooks d'incidents. L'utilisation de templates standardisés garantit la cohérence.

Cette documentation fournit les templates et bonnes pratiques pour créer une documentation opérationnelle efficace pour OpenStack.

## Prérequis

- Tous les modules précédents de maintenance complétés
- Compréhension complète de l'infrastructure OpenStack
- Expérience pratique avec les opérations quotidiennes
- Outils de documentation (Markdown, MkDocs ou équivalent)

## Points à Apprendre

### [[Structure documentation]]
### [[Templates runbooks]]
### [[Procédures standards]]
### [[Maintenance de la doc]]
### [[Accessibilité]]

## Structure de Documentation

```
docs/
├── README.md
├── architecture/
│   ├── overview.md
│   ├── network-topology.md
│   └── service-dependencies.md
├── operations/
│   ├── daily-checks.md
│   ├── weekly-maintenance.md
│   └── monthly-reviews.md
├── runbooks/
│   ├── templates/
│   │   └── runbook-template.md
│   ├── incidents/
│   │   ├── service-down.md
│   │   ├── database-issues.md
│   │   └── network-problems.md
│   └── procedures/
│       ├── add-compute-node.md
│       ├── upgrade-openstack.md
│       └── backup-restore.md
├── troubleshooting/
│   ├── nova/
│   ├── neutron/
│   └── cinder/
└── contacts/
    └── oncall.md
```

## Template Runbook

```markdown
# Runbook: [TITRE]

## Metadata
- **Version**: 1.0
- **Dernière mise à jour**: 2024-01-15
- **Auteur**: DevOps Team
- **Reviewers**: @alice, @bob
- **Tags**: #compute #nova #incident

## Description
[Description courte du runbook - 2-3 phrases]

## Quand utiliser ce runbook
- Condition 1
- Condition 2
- Symptômes observés

## Prérequis
- [ ] Accès SSH aux controllers
- [ ] Credentials admin OpenStack
- [ ] Accès au monitoring

## Impact
- **Services affectés**: Nova, instances utilisateurs
- **Downtime estimé**: 5-15 minutes
- **Risque**: Moyen

## Procédure

### Étape 1: [Nom de l'étape]
**Durée estimée**: 2 minutes

```bash
# Commande à exécuter
source /etc/kolla/admin-openrc.sh
openstack compute service list
```

**Résultat attendu**: Liste des services compute avec leur état

**Si erreur**:
- Vérifier [X]
- Voir section Troubleshooting

### Étape 2: [Nom de l'étape]
...

## Vérification
Comment vérifier que la procédure a réussi:
1. Check 1
2. Check 2
3. Check 3

## Rollback
Si la procédure échoue, comment revenir à l'état initial:
1. Step 1
2. Step 2

## Troubleshooting
### Problème 1
**Symptôme**: ...
**Cause**: ...
**Solution**: ...

## Contacts
- On-call: +33 1 23 45 67 89
- Escalation: infra@example.com

## Historique
| Date | Version | Changement | Auteur |
|------|---------|------------|--------|
| 2024-01-15 | 1.0 | Création | Alice |
```

## Runbooks Essentiels

### Service Down

```markdown
# Runbook: Service OpenStack Down

## Description
Procédure de diagnostic et restauration quand un service OpenStack est down.

## Symptômes
- Alertes Prometheus: OpenStackServiceDown
- Erreurs API: 503 Service Unavailable
- Horizon affiche "Service unreachable"

## Procédure

### 1. Identifier le service affecté
```bash
source /etc/kolla/admin-openrc.sh
openstack service list
openstack compute service list  # pour Nova
openstack network agent list    # pour Neutron
```

### 2. Vérifier le container
```bash
SERVICE="nova_api"  # adapter selon le service
docker ps -a | grep ${SERVICE}
docker logs ${SERVICE} --tail 100
```

### 3. Vérifier les dépendances
```bash
# MariaDB
docker exec mariadb mysql -e "SELECT 1"

# RabbitMQ
docker exec rabbitmq rabbitmqctl status

# Memcached
docker exec memcached memcached-tool localhost stats
```

### 4. Redémarrer le service
```bash
docker restart ${SERVICE}
sleep 10
docker logs ${SERVICE} --tail 50
```

### 5. Si le problème persiste
```bash
# Récupérer plus de logs
docker logs ${SERVICE} 2>&1 | grep -i error | tail -100

# Vérifier la configuration
docker exec ${SERVICE} cat /etc/${SERVICE}/${SERVICE}.conf | grep -v "^#" | grep -v "^$"

# Redéployer le service
kolla-ansible -i /etc/kolla/inventory reconfigure --tags ${SERVICE}
```

## Vérification
```bash
openstack service list
curl -s http://localhost:${SERVICE_PORT}/healthcheck
```
```

### Ajout Compute Node

```markdown
# Runbook: Ajout d'un Compute Node

## Description
Procédure complète pour ajouter un nouveau nœud compute au cluster OpenStack.

## Prérequis
- [ ] Serveur provisionné avec Ubuntu 22.04
- [ ] Connectivité réseau vers les controllers
- [ ] Clé SSH déployée
- [ ] Mise à jour de l'inventaire Ansible

## Procédure

### 1. Préparation du serveur (10 min)
```bash
NEW_HOST="compute-04"

# Vérifier la connectivité
ssh ubuntu@${NEW_HOST} "hostname && ip addr"

# Installer les prérequis
ssh ubuntu@${NEW_HOST} << 'EOF'
sudo apt-get update
sudo apt-get install -y python3 python3-pip docker.io
sudo systemctl enable docker
sudo systemctl start docker
EOF
```

### 2. Mise à jour inventaire
```ini
# /etc/kolla/inventory
[compute]
compute-01
compute-02
compute-03
compute-04  # Nouveau
```

### 3. Bootstrap (5 min)
```bash
kolla-ansible -i /etc/kolla/inventory bootstrap-servers --limit ${NEW_HOST}
```

### 4. Prechecks (2 min)
```bash
kolla-ansible -i /etc/kolla/inventory prechecks --limit ${NEW_HOST}
```

### 5. Déploiement (15 min)
```bash
kolla-ansible -i /etc/kolla/inventory deploy --limit ${NEW_HOST}
```

### 6. Vérification
```bash
source /etc/kolla/admin-openrc.sh
openstack compute service list --host ${NEW_HOST}
openstack hypervisor show ${NEW_HOST}

# Tester la création d'instance
openstack server create --image cirros --flavor m1.tiny --network private-net test-${NEW_HOST}
```

## Rollback
```bash
# Supprimer le compute
openstack compute service delete ${NEW_HOST}
kolla-ansible -i /etc/kolla/inventory destroy --limit ${NEW_HOST} --yes-i-really-really-mean-it
```
```

## Procédures Standards

### Daily Checks

```markdown
# Procédure: Vérifications Quotidiennes

## Objectif
Vérifier la santé du cluster OpenStack chaque matin.

## Checklist

### 1. Services OpenStack
```bash
source /etc/kolla/admin-openrc.sh
openstack compute service list
openstack network agent list
openstack volume service list
```
- [ ] Tous les services UP
- [ ] Pas de services disabled

### 2. Monitoring
- [ ] Dashboard Grafana accessible
- [ ] Pas d'alertes critiques actives
- [ ] Métriques récentes (< 5 min)

### 3. Logs
```bash
# Erreurs récentes
docker logs nova_api 2>&1 | grep -i error | tail -20
docker logs neutron_server 2>&1 | grep -i error | tail -20
```
- [ ] Pas d'erreurs répétitives

### 4. Capacité
```bash
openstack hypervisor stats show
cinder get-pools --detail
```
- [ ] CPU < 80%
- [ ] RAM < 85%
- [ ] Storage < 80%

### 5. Backups
```bash
ls -la /var/backup/mariadb/*.sql.gz | tail -1
```
- [ ] Backup < 24h

## Actions si problème
- Erreurs critiques → Créer ticket incident
- Capacité > seuil → Planifier scaling
- Backup manquant → Investiguer immédiatement
```

### Weekly Maintenance

```markdown
# Procédure: Maintenance Hebdomadaire

## Planification
- **Jour**: Mercredi
- **Heure**: 10:00-12:00
- **Durée**: ~2h

## Checklist

### 1. Revue des métriques (30 min)
- [ ] Tendances de capacité
- [ ] Performance API
- [ ] Incidents de la semaine

### 2. Mises à jour sécurité (30 min)
```bash
# Sur chaque nœud
apt-get update
apt-get upgrade -y --only-upgrade

# Vérifier les CVE OpenStack
# https://security.openstack.org/
```

### 3. Nettoyage (30 min)
```bash
# Instances en erreur > 7 jours
./scripts/cleanup-error-instances.sh

# Volumes orphelins
./scripts/cleanup-orphan-volumes.sh

# Images inutilisées
./scripts/cleanup-unused-images.sh
```

### 4. Test de backup (15 min)
```bash
./scripts/verify-backups.sh
```

### 5. Documentation (15 min)
- [ ] Mettre à jour les runbooks si nécessaire
- [ ] Documenter les changements de la semaine
```

## Diagramme Documentation Flow

```mermaid
graph TD
    INCIDENT[Incident] --> FIND[Chercher Runbook]
    FIND --> EXISTS{Existe?}

    EXISTS --> |Oui| EXECUTE[Exécuter Runbook]
    EXISTS --> |Non| ADHOC[Résolution Ad-hoc]

    EXECUTE --> WORKS{Fonctionne?}
    WORKS --> |Oui| RESOLVE[Incident Résolu]
    WORKS --> |Non| UPDATE_RB[Mettre à jour Runbook]

    ADHOC --> RESOLVE
    ADHOC --> CREATE_RB[Créer Nouveau Runbook]

    RESOLVE --> POSTMORTEM[Post-Mortem]
    POSTMORTEM --> DOC_UPDATE[Mise à jour Doc]
    UPDATE_RB --> DOC_UPDATE
    CREATE_RB --> DOC_UPDATE

    DOC_UPDATE --> REVIEW[Review par Équipe]
    REVIEW --> PUBLISH[Publication]
```

## Outils de Documentation

### MkDocs Configuration

```yaml
# mkdocs.yml

site_name: OpenStack Operations Guide
site_url: https://docs.internal.example.com/openstack

theme:
  name: material
  features:
    - navigation.tabs
    - navigation.sections
    - navigation.expand
    - search.highlight
    - content.code.copy

nav:
  - Home: index.md
  - Architecture:
      - Overview: architecture/overview.md
      - Network: architecture/network.md
  - Operations:
      - Daily Checks: operations/daily.md
      - Weekly: operations/weekly.md
  - Runbooks:
      - Incidents: runbooks/incidents/index.md
      - Procedures: runbooks/procedures/index.md
  - Troubleshooting:
      - Nova: troubleshooting/nova.md
      - Neutron: troubleshooting/neutron.md
      - Cinder: troubleshooting/cinder.md

markdown_extensions:
  - admonition
  - codehilite
  - toc:
      permalink: true
  - pymdownx.superfences
  - pymdownx.tabbed

plugins:
  - search
  - git-revision-date
```

### Script de Génération

```bash
#!/bin/bash
# generate-docs.sh

# Générer les docs depuis le code
cd /opt/openstack-docs

# Extraire les commandes des scripts
for script in scripts/*.sh; do
    echo "Documenting ${script}..."
    # Extraire les commentaires en-tête
    head -50 ${script} | grep "^#" > docs/scripts/$(basename ${script}).md
done

# Générer la liste des services
source /etc/kolla/admin-openrc.sh
openstack service list -f json > docs/generated/services.json

# Build
mkdocs build

# Deploy
rsync -avz site/ docs-server:/var/www/docs/
```

## Template Post-Mortem

```markdown
# Post-Mortem: [Titre de l'Incident]

## Résumé
- **Date**: YYYY-MM-DD
- **Durée**: Xh Xm
- **Impact**: [Description de l'impact]
- **Sévérité**: P1/P2/P3

## Timeline
| Heure | Événement |
|-------|-----------|
| HH:MM | Première alerte |
| HH:MM | Équipe notifiée |
| HH:MM | Diagnostic commencé |
| HH:MM | Cause identifiée |
| HH:MM | Fix appliqué |
| HH:MM | Services restaurés |
| HH:MM | Incident clôturé |

## Cause Racine
[Description détaillée de ce qui a causé l'incident]

## Résolution
[Ce qui a été fait pour résoudre l'incident]

## Impact Mesuré
- Nombre d'utilisateurs affectés: X
- Requêtes en erreur: X
- Perte de données: Oui/Non

## Leçons Apprises
1. Ce qui a bien fonctionné
2. Ce qui peut être amélioré

## Actions
| Action | Propriétaire | Deadline | Status |
|--------|--------------|----------|--------|
| [Action 1] | @alice | YYYY-MM-DD | TODO |
| [Action 2] | @bob | YYYY-MM-DD | TODO |
```

## Erreurs Courantes

| Erreur | Impact | Solution |
|--------|--------|----------|
| Doc pas à jour | Procédures incorrectes | Review mensuelle |
| Doc inaccessible | Perte de temps | Backup + multiple accès |
| Trop complexe | Pas utilisée | Simplifier, tester |
| Pas de templates | Inconsistance | Standardiser |
| Pas de review | Erreurs non détectées | Process de review |

## Checkpoint

- [ ] J'ai créé une structure de documentation organisée pour mon infrastructure
- [ ] J'ai rédigé des runbooks pour les incidents courants avec des templates standardisés
- [ ] J'ai documenté les procédures de maintenance quotidiennes et hebdomadaires
- [ ] J'ai mis en place un processus de review et de mise à jour de la documentation
- [ ] J'ai rendu la documentation facilement accessible à toute l'équipe

## Ressources

- [MkDocs Documentation](https://www.mkdocs.org/)
- [Runbook Best Practices](https://www.atlassian.com/incident-management/kpis/runbooks)
- [Post-Mortem Template](https://sre.google/sre-book/postmortem-culture/)

## Automatisation

### Template de Runbook Automatisé

```bash
#!/bin/bash
# runbook-generator.sh - Générateur de runbook automatisé

RUNBOOK_NAME=$1
RUNBOOK_DIR="/opt/runbooks"

if [ -z "${RUNBOOK_NAME}" ]; then
    echo "Usage: $0 <runbook-name>"
    exit 1
fi

RUNBOOK_FILE="${RUNBOOK_DIR}/${RUNBOOK_NAME}.md"

# Créer le runbook à partir du template
cat > ${RUNBOOK_FILE} << 'EOF'
# Runbook: ${RUNBOOK_TITLE}

## Metadata
- **Version**: 1.0
- **Dernière mise à jour**: $(date +%Y-%m-%d)
- **Auteur**: DevOps Team
- **Tags**: #openstack #ops

## Description
[Description courte du runbook]

## Quand utiliser ce runbook
- Condition 1
- Condition 2

## Prérequis
- [ ] Accès SSH aux controllers
- [ ] Credentials admin OpenStack
- [ ] Accès au monitoring

## Impact
- **Services affectés**: [Liste]
- **Downtime estimé**: X minutes
- **Risque**: Faible/Moyen/Élevé

## Procédure Automatisée

### Script de diagnostic
```bash
#!/bin/bash
# diagnostic-${RUNBOOK_NAME}.sh

set -euo pipefail

source /etc/kolla/admin-openrc.sh

# Étape 1: Vérifications
echo "=== Diagnostic ${RUNBOOK_NAME} ==="

# Ajouter les commandes de diagnostic ici

# Rapport
echo "Diagnostic terminé"
```

### Script de résolution
```bash
#!/bin/bash
# fix-${RUNBOOK_NAME}.sh

set -euo pipefail

source /etc/kolla/admin-openrc.sh

# Étape 1: Backup
echo "Creating backup..."

# Étape 2: Fix
echo "Applying fix..."

# Étape 3: Vérification
echo "Verifying fix..."

echo "Fix completed"
```

## Vérification
Comment vérifier que la procédure a réussi:
1. Check 1: \`command\`
2. Check 2: \`command\`

## Rollback
Si la procédure échoue:
```bash
#!/bin/bash
# rollback-${RUNBOOK_NAME}.sh
```

## Troubleshooting
### Problème 1
**Symptôme**: ...
**Cause**: ...
**Solution**: ...

## Historique
| Date | Version | Changement | Auteur |
|------|---------|------------|--------|
| $(date +%Y-%m-%d) | 1.0 | Création | Script |
EOF

# Remplacer les variables
sed -i "s/\${RUNBOOK_NAME}/${RUNBOOK_NAME}/g" ${RUNBOOK_FILE}
sed -i "s/\${RUNBOOK_TITLE}/$(echo ${RUNBOOK_NAME} | tr '_' ' ' | tr '-' ' ' | awk '{for(i=1;i<=NF;i++) $i=toupper(substr($i,1,1)) tolower(substr($i,2))}1')/g" ${RUNBOOK_FILE}

echo "Runbook créé: ${RUNBOOK_FILE}"
echo "Éditez le fichier pour ajouter le contenu spécifique"
```

### Script de Génération de Documentation Auto

```python
#!/usr/bin/env python3
# doc-generator.py - Génère la documentation depuis les scripts ops

import os
import re
import json
from datetime import datetime

SCRIPTS_DIR = "/opt/scripts"
DOCS_DIR = "/opt/docs/scripts"

def extract_metadata(script_path):
    """Extrait les métadonnées d'un script bash"""
    metadata = {
        'name': os.path.basename(script_path),
        'description': '',
        'usage': '',
        'parameters': [],
        'examples': []
    }

    with open(script_path, 'r') as f:
        content = f.read()

        # Description (premier commentaire après shebang)
        desc_match = re.search(r'#!/bin/bash\n# (.*?)\n\n', content, re.DOTALL)
        if desc_match:
            metadata['description'] = desc_match.group(1).replace('# ', '').strip()

        # Usage
        usage_match = re.search(r'echo "Usage: (.*?)"', content)
        if usage_match:
            metadata['usage'] = usage_match.group(1)

        # Parameters
        param_matches = re.findall(r'(\w+)=\$\{(\d+):-([^}]*)?\}', content)
        for match in param_matches:
            metadata['parameters'].append({
                'name': match[0],
                'position': int(match[1]),
                'default': match[2]
            })

        # Examples
        example_matches = re.findall(r'# Example: (.*?)$', content, re.MULTILINE)
        metadata['examples'] = example_matches

    return metadata

def generate_markdown(metadata):
    """Génère le Markdown depuis les métadonnées"""
    md = f"""# {metadata['name']}

## Description
{metadata['description']}

## Usage
```bash
{metadata['usage']}
```

## Paramètres
"""

    if metadata['parameters']:
        md += "| Nom | Position | Défaut |\n"
        md += "|-----|----------|--------|\n"
        for param in metadata['parameters']:
            md += f"| {param['name']} | {param['position']} | {param.get('default', 'N/A')} |\n"
    else:
        md += "Aucun paramètre\n"

    if metadata['examples']:
        md += "\n## Exemples\n\n"
        for example in metadata['examples']:
            md += f"```bash\n{example}\n```\n\n"

    md += f"\n---\n*Généré automatiquement le {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}*\n"

    return md

def main():
    """Génère la documentation pour tous les scripts"""
    os.makedirs(DOCS_DIR, exist_ok=True)

    scripts = []
    for filename in os.listdir(SCRIPTS_DIR):
        if filename.endswith('.sh'):
            script_path = os.path.join(SCRIPTS_DIR, filename)
            print(f"Processing {filename}...")

            metadata = extract_metadata(script_path)
            scripts.append(metadata)

            # Générer le markdown
            md_content = generate_markdown(metadata)
            md_path = os.path.join(DOCS_DIR, f"{filename}.md")

            with open(md_path, 'w') as f:
                f.write(md_content)

    # Générer l'index
    index_md = "# Scripts OpenStack\n\n"
    index_md += "Liste des scripts d'opérations disponibles:\n\n"

    for script in sorted(scripts, key=lambda x: x['name']):
        index_md += f"- [{script['name']}]({script['name']}.md) - {script['description'][:80]}\n"

    with open(os.path.join(DOCS_DIR, 'index.md'), 'w') as f:
        f.write(index_md)

    print(f"\nDocumentation générée dans {DOCS_DIR}")
    print(f"Total de scripts documentés: {len(scripts)}")

if __name__ == '__main__':
    main()
```

```bash
#!/bin/bash
# Automatisation de la génération de docs

# Générer la doc depuis les scripts
python3 /opt/scripts/doc-generator.py

# Build MkDocs
cd /opt/docs
mkdocs build

# Deploy
rsync -avz site/ docs-server:/var/www/openstack-docs/

echo "Documentation générée et déployée!"
```

> **PRA** : Ces outils automatisent la création et la maintenance de runbooks : template standardisé, génération automatique de documentation depuis les scripts, et déploiement. La documentation reste ainsi à jour avec le code opérationnel.

---

**Prochaine section** : [[openstack-learning/99-ressources/ressources-principales]]
