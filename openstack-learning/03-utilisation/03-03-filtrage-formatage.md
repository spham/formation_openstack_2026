# Filtrage et Formatage des Sorties

## Introduction

Le client OpenStack offre de puissantes options de filtrage et de formatage qui facilitent l'extraction d'informations spécifiques et l'intégration dans des scripts. Maîtriser ces options transforme le CLI en un outil d'automatisation efficace, permettant de parser les sorties pour les utiliser dans des pipelines shell ou des scripts plus complexes.

Les formats de sortie disponibles (table, JSON, YAML, CSV, value, shell) répondent à différents besoins : table pour la lecture humaine, JSON pour le parsing programmatique, value pour l'extraction de valeurs simples dans des scripts bash. Combinés avec les options de filtrage côté serveur et les outils Unix classiques (grep, jq, awk), vous pouvez extraire précisément les informations dont vous avez besoin.

Cette documentation couvre les techniques essentielles pour manipuler efficacement les sorties du CLI OpenStack.

## Prérequis

Avant de commencer ce module, vous devez avoir :
- [[openstack-learning/03-utilisation/03-02-commandes-essentielles|Commandes OpenStack essentielles maîtrisées]]
- Connaissance de base du scripting bash
- Outil `jq` installé pour le parsing JSON (`apt install jq`)
- Expérience avec les commandes Unix (grep, awk, sed)

## Points à Apprendre

### [[Formats de sortie]]
- Table, JSON, YAML, CSV
- Value et shell
- Colonnes personnalisées

### [[Filtrage côté serveur]]
- Options --name, --status
- Filtres par propriétés
- Pagination

### [[Traitement avec jq]]
- Parsing JSON
- Filtres et transformations
- Scripts complexes

### [[Intégration bash]]
- Extraction de valeurs
- Boucles et itérations
- Scripts d'automatisation

## Formats de Sortie

### Table (défaut)

```bash
# Format lisible pour humains
openstack server list
+--------------------------------------+-------------+--------+
| ID                                   | Name        | Status |
+--------------------------------------+-------------+--------+
| a1b2c3d4-...                        | web-server  | ACTIVE |
| e5f6g7h8-...                        | db-server   | ACTIVE |
+--------------------------------------+-------------+--------+
```

### JSON

```bash
# Format JSON pour parsing
openstack server list -f json
[
  {
    "ID": "a1b2c3d4-...",
    "Name": "web-server",
    "Status": "ACTIVE",
    "Networks": "private-net=192.168.100.10"
  },
  ...
]

# JSON indenté (par défaut)
openstack server show myserver -f json | jq .
```

### YAML

```bash
openstack server list -f yaml
- ID: a1b2c3d4-...
  Name: web-server
  Status: ACTIVE
  Networks: private-net=192.168.100.10
```

### CSV

```bash
openstack server list -f csv
"ID","Name","Status","Networks"
"a1b2c3d4-...","web-server","ACTIVE","private-net=192.168.100.10"

# Sans header
openstack server list -f csv --quote none | tail -n +2
```

### Value

```bash
# Une valeur par ligne, sans headers
openstack server list -f value -c Name -c Status
web-server ACTIVE
db-server ACTIVE

# Juste les noms
openstack server list -f value -c Name
web-server
db-server

# Juste les IDs
openstack server list -f value -c ID
a1b2c3d4-...
e5f6g7h8-...
```

### Shell

```bash
# Variables shell exportables
openstack server show myserver -f shell
id="a1b2c3d4-..."
name="web-server"
status="ACTIVE"
addresses="private-net=192.168.100.10"

# Utilisation
eval $(openstack server show myserver -f shell)
echo $name $status
```

## Sélection de Colonnes

```bash
# Colonnes spécifiques
openstack server list -c ID -c Name -c Status

# Toutes les colonnes disponibles (wide)
openstack server list --long

# Voir les colonnes disponibles
openstack server list --help | grep -A 20 "output formatters"
```

### Colonnes Disponibles par Ressource

```bash
# Servers
openstack server list -c ID -c Name -c Status -c Networks -c "Flavor Name" -c Image

# Networks
openstack network list -c ID -c Name -c Status -c Subnets

# Volumes
openstack volume list -c ID -c Name -c Status -c Size -c "Attached to"

# Images
openstack image list -c ID -c Name -c Status -c Size
```

## Filtrage Côté Serveur

### Par Nom (Regex)

```bash
# Instances commençant par "web"
openstack server list --name "^web"

# Contenant "prod"
openstack server list --name "prod"

# Pattern exact
openstack server list --name "^web-server-01$"
```

### Par Statut

```bash
# Instances actives
openstack server list --status ACTIVE

# Instances en erreur
openstack server list --status ERROR

# Arrêtées
openstack server list --status SHUTOFF
```

### Par Projet (Admin)

```bash
# Tous les projets
openstack server list --all-projects

# Projet spécifique
openstack server list --project production
```

### Par Autres Attributs

```bash
# Par flavor
openstack server list --flavor m1.small

# Par image
openstack server list --image ubuntu-22.04

# Par host (admin)
openstack server list --host compute-node-1

# Par availability zone
openstack server list --availability-zone nova

# Combinaisons
openstack server list --status ACTIVE --flavor m1.small --name "^web"
```

### Filtres Réseau

```bash
# Réseaux externes
openstack network list --external

# Réseaux internes
openstack network list --internal

# Par statut
openstack network list --status ACTIVE

# Agents par type
openstack network agent list --agent-type "Open vSwitch agent"
openstack network agent list --agent-type "DHCP agent"
```

## Traitement avec jq

### Bases de jq

```bash
# Extraire une liste de noms
openstack server list -f json | jq '.[].Name'

# Sans guillemets
openstack server list -f json | jq -r '.[].Name'

# Plusieurs champs
openstack server list -f json | jq -r '.[] | "\(.Name) \(.Status)"'

# Filtrer par condition
openstack server list -f json | jq '.[] | select(.Status == "ACTIVE")'

# Compter
openstack server list -f json | jq length
```

### Exemples Pratiques

```bash
# IDs des instances actives
openstack server list -f json | jq -r '.[] | select(.Status == "ACTIVE") | .ID'

# Nom et IP de chaque instance
openstack server list -f json | jq -r '.[] | "\(.Name): \(.Networks)"'

# Extraire les IPs
openstack server list -f json | jq -r '.[].Networks' | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}'

# Formater en tableau custom
openstack server list -f json | jq -r '
  ["NAME", "STATUS", "IP"],
  (.[] | [.Name, .Status, .Networks]) | @tsv
' | column -t
```

### Traitement JSON Complexe

```bash
# Détails d'une instance spécifique
openstack server show myserver -f json | jq '{
  name: .name,
  status: .status,
  flavor: .flavor,
  created: .created,
  addresses: .addresses
}'

# Extraire les security groups
openstack server show myserver -f json | jq '.security_groups[].name'

# Volumes attachés
openstack server show myserver -f json | jq '.volumes_attached[].id'
```

## Scripts d'Automatisation

### Boucle sur les Instances

```bash
#!/bin/bash
# Redémarrer toutes les instances d'un projet

for server in $(openstack server list -f value -c ID); do
    echo "Rebooting: $server"
    openstack server reboot --soft $server
    sleep 2
done
```

### Nettoyage des Ressources

```bash
#!/bin/bash
# Supprimer les instances en ERROR

openstack server list --status ERROR -f value -c ID | while read id; do
    echo "Deleting instance: $id"
    openstack server delete $id
done

# Supprimer les floating IPs non utilisées
openstack floating ip list --status DOWN -f value -c ID | while read id; do
    echo "Deleting floating IP: $id"
    openstack floating ip delete $id
done

# Supprimer les volumes detached
openstack volume list --status available -f value -c ID | while read id; do
    echo "Deleting volume: $id"
    openstack volume delete $id
done
```

### Création en Masse

```bash
#!/bin/bash
# Créer plusieurs instances avec nommage séquentiel

PREFIX="worker"
COUNT=5
IMAGE="ubuntu-22.04"
FLAVOR="m1.small"
NETWORK="private-net"

for i in $(seq 1 $COUNT); do
    name="${PREFIX}-$(printf '%02d' $i)"
    echo "Creating: $name"
    openstack server create \
        --image $IMAGE \
        --flavor $FLAVOR \
        --network $NETWORK \
        --key-name default-key \
        $name &
done

wait
echo "All instances created"
openstack server list --name "^${PREFIX}-"
```

### Rapport d'Utilisation

```bash
#!/bin/bash
# Générer un rapport d'utilisation

echo "=== OpenStack Usage Report ==="
echo "Date: $(date)"
echo ""

echo "=== Instances ==="
openstack server list --all-projects -f json | jq -r '
  group_by(.Status) |
  map({status: .[0].Status, count: length}) |
  .[] | "\(.status): \(.count)"
'

echo ""
echo "=== Volumes ==="
total_gb=$(openstack volume list --all-projects -f json | jq '[.[].Size] | add')
echo "Total: ${total_gb} GB"

echo ""
echo "=== Floating IPs ==="
used=$(openstack floating ip list --status ACTIVE -f value | wc -l)
free=$(openstack floating ip list --status DOWN -f value | wc -l)
echo "Used: $used, Free: $free"

echo ""
echo "=== Networks ==="
openstack network list -f value -c Name | wc -l | xargs echo "Total networks:"
```

### Export Inventaire

```bash
#!/bin/bash
# Exporter l'inventaire au format Ansible

echo "[openstack_instances]"
openstack server list -f json | jq -r '.[] | select(.Status == "ACTIVE") |
  .Name + " ansible_host=" + (.Networks | split("=")[1] | split(",")[0])
'

# Exemple de sortie:
# [openstack_instances]
# web-server-01 ansible_host=192.168.100.10
# db-server-01 ansible_host=192.168.100.11
```

## Tableaux de Référence

### Options de Format

| Format | Option | Usage |
|--------|--------|-------|
| Table | `-f table` | Lecture humaine |
| JSON | `-f json` | Parsing, API |
| YAML | `-f yaml` | Configuration |
| CSV | `-f csv` | Excel, import |
| Value | `-f value` | Scripts bash |
| Shell | `-f shell` | Variables shell |

### Filtres Courants (server list)

| Option | Description |
|--------|-------------|
| `--name <regex>` | Filtrer par nom |
| `--status <status>` | ACTIVE, ERROR, SHUTOFF |
| `--flavor <flavor>` | Par flavor |
| `--image <image>` | Par image |
| `--project <project>` | Par projet (admin) |
| `--all-projects` | Tous les projets |
| `--host <host>` | Par hyperviseur |
| `--limit <n>` | Limiter les résultats |

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Comprenez les différents formats de sortie (-f json, yaml, value, shell)
- [ ] Savez utiliser les filtres côté serveur (--name, --status, --flavor)
- [ ] Maîtrisez l'extraction de données avec jq et les filtres JSON
- [ ] Avez créé au moins un script bash d'automatisation utilisant le CLI OpenStack
- [ ] Savez combiner plusieurs commandes pour créer des rapports personnalisés

## Ressources

- [OpenStack CLI Output Formats](https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/server.html)
- [jq Manual](https://stedolan.github.io/jq/manual/)
- [Bash Scripting Guide](https://tldp.org/LDP/abs/html/)

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-04-api-rest-curl]]
