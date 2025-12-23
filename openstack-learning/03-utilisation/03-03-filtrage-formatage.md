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

## Automatisation

### Script bash : Extraction et filtrage avancé

```bash
#!/bin/bash
set -euo pipefail

# Script de filtrage et reporting avancé OpenStack
# Usage: ./openstack-filter.sh

source "${OPENRC_FILE:-/etc/kolla/admin-openrc.sh}"

# Générer rapport JSON des instances
generate_instance_report() {
    local output_file="${1:-instance-report.json}"

    echo "Generating instance report..."

    openstack server list -f json --all-projects | jq '
        map({
            id: .ID,
            name: .Name,
            status: .Status,
            project: .Project,
            created: .Created,
            flavor: .Flavor,
            image: .Image
        }) | group_by(.status) | map({
            status: .[0].status,
            count: length,
            instances: map(.name)
        })
    ' > "$output_file"

    echo "Report saved to: $output_file"
}

# Trouver les instances avec des problèmes
find_problem_instances() {
    echo "=== Instances with Problems ==="

    # Instances en ERROR
    echo -e "\nERROR status:"
    openstack server list --status ERROR -f value -c Name -c ID | \
        while read -r name id; do
            echo "  - $name ($id)"
        done

    # Instances SHUTOFF depuis plus de 7 jours
    echo -e "\nSHUTOFF > 7 days:"
    openstack server list --status SHUTOFF -f json | jq -r '
        .[] | select(.Created | fromdateiso8601 < (now - 604800)) |
        "  - \(.Name) (shutoff since \(.Created))"
    '

    # Instances sans floating IP
    echo -e "\nNo Floating IP:"
    openstack server list -f json | jq -r '
        .[] | select(.Networks | test("^[0-9]") and (test("([0-9]{1,3}\\.){3}[0-9]{1,3}.*([0-9]{1,3}\\.){3}[0-9]{1,3}") | not)) |
        "  - \(.Name)"
    '
}

# Créer inventaire Ansible dynamique
generate_ansible_inventory() {
    local group_prefix="${1:-openstack}"

    echo "[${group_prefix}_all]"
    openstack server list --status ACTIVE -f json | jq -r '
        .[] | .Name + " ansible_host=" + (.Networks | split("=")[1] | split(",")[0] | gsub("^ "; ""))
    '

    echo ""
    echo "[${group_prefix}_web]"
    openstack server list --status ACTIVE --name "^web-" -f json | jq -r '
        .[] | .Name + " ansible_host=" + (.Networks | split("=")[1] | split(",")[0] | gsub("^ "; ""))
    '

    echo ""
    echo "[${group_prefix}_db]"
    openstack server list --status ACTIVE --name "^db-" -f json | jq -r '
        .[] | .Name + " ansible_host=" + (.Networks | split("=")[1] | split(",")[0] | gsub("^ "; ""))
    '
}

# Rapport d'utilisation par projet
usage_by_project() {
    echo "=== Resource Usage by Project ==="
    echo ""

    openstack server list --all-projects -f json | jq -r '
        group_by(.Project) | map({
            project: .[0].Project,
            count: length,
            instances: map(.Name)
        }) | .[] | "Project: \(.project)\n  Instances: \(.count)\n  Names: \(.instances | join(", "))\n"
    '
}

# Extraire IPs pour fichier hosts
generate_hosts_file() {
    echo "# OpenStack instances - $(date)"

    openstack server list --status ACTIVE -f json | jq -r '
        .[] | (.Networks | split("=")[1] | split(",")[0] | gsub("^ "; "")) + " " + .Name + ".local " + .Name
    '
}

# Recherche multi-critères
advanced_search() {
    local status="${1:-ACTIVE}"
    local name_pattern="${2:-.*}"
    local min_age_days="${3:-0}"

    echo "=== Advanced Search ==="
    echo "Status: $status"
    echo "Name pattern: $name_pattern"
    echo "Min age (days): $min_age_days"
    echo ""

    local min_timestamp=$(($(date +%s) - (min_age_days * 86400)))

    openstack server list --status "$status" -f json | jq --arg pattern "$name_pattern" --argjson min_ts "$min_timestamp" '
        .[] | select(.Name | test($pattern)) |
        select(.Created | fromdateiso8601 < $min_ts) |
        {name: .Name, id: .ID, status: .Status, created: .Created}
    '
}

# Menu interactif
show_menu() {
    echo "=== OpenStack Filter & Report Tools ==="
    echo "1. Generate instance report (JSON)"
    echo "2. Find problem instances"
    echo "3. Generate Ansible inventory"
    echo "4. Usage by project"
    echo "5. Generate /etc/hosts entries"
    echo "6. Advanced search"
    echo "0. Exit"
    echo ""
    read -p "Choose option: " choice

    case $choice in
        1) generate_instance_report ;;
        2) find_problem_instances ;;
        3) generate_ansible_inventory ;;
        4) usage_by_project ;;
        5) generate_hosts_file ;;
        6)
            read -p "Status (ACTIVE): " status
            read -p "Name pattern (.*): " pattern
            read -p "Min age days (0): " age
            advanced_search "${status:-ACTIVE}" "${pattern:-.*}" "${age:-0}"
            ;;
        0) exit 0 ;;
        *) echo "Invalid option" ;;
    esac
}

# Exécution
if [ $# -eq 0 ]; then
    show_menu
else
    case "$1" in
        report) generate_instance_report "$2" ;;
        problems) find_problem_instances ;;
        ansible) generate_ansible_inventory "$2" ;;
        usage) usage_by_project ;;
        hosts) generate_hosts_file ;;
        *) echo "Usage: $0 {report|problems|ansible|usage|hosts}"; exit 1 ;;
    esac
fi
```

### Script Python : Parsing et transformation de données

```python
#!/usr/bin/env python3
"""
Parsing et transformation de données OpenStack
"""
import json
import subprocess
from datetime import datetime, timedelta
from typing import List, Dict
import argparse

def run_openstack_cmd(cmd: List[str]) -> List[Dict]:
    """Execute openstack command and return JSON"""
    result = subprocess.run(
        ['openstack'] + cmd + ['-f', 'json'],
        capture_output=True,
        text=True,
        check=True
    )
    return json.loads(result.stdout)

def filter_by_age(instances: List[Dict], days: int) -> List[Dict]:
    """Filtre les instances par âge"""
    cutoff = datetime.now() - timedelta(days=days)

    filtered = []
    for instance in instances:
        created = datetime.fromisoformat(instance['Created'].replace('Z', '+00:00'))
        if created < cutoff:
            filtered.append(instance)

    return filtered

def group_by_status(instances: List[Dict]) -> Dict[str, List[str]]:
    """Groupe les instances par statut"""
    groups = {}
    for instance in instances:
        status = instance['Status']
        if status not in groups:
            groups[status] = []
        groups[status].append(instance['Name'])

    return groups

def extract_ips(instances: List[Dict]) -> Dict[str, Dict]:
    """Extrait les IPs fixes et flottantes"""
    result = {}

    for instance in instances:
        networks = instance.get('Networks', '')
        # Parse: "network-name=ip1, ip2"
        ips = {'fixed': [], 'floating': []}

        for part in networks.split(';'):
            if '=' in part:
                net_part = part.split('=')[1]
                for ip in net_part.split(','):
                    ip = ip.strip()
                    # Simple heuristic: floating IPs are often in public ranges
                    if ip.startswith('10.') or ip.startswith('192.168.') or ip.startswith('172.'):
                        ips['fixed'].append(ip)
                    else:
                        ips['floating'].append(ip)

        result[instance['Name']] = ips

    return result

def generate_csv_report(instances: List[Dict], output_file: str):
    """Génère un rapport CSV"""
    import csv

    with open(output_file, 'w', newline='') as f:
        writer = csv.DictWriter(f, fieldnames=['Name', 'ID', 'Status', 'Flavor', 'Created'])
        writer.writeheader()

        for instance in instances:
            writer.writerow({
                'Name': instance['Name'],
                'ID': instance['ID'],
                'Status': instance['Status'],
                'Flavor': instance.get('Flavor', ''),
                'Created': instance['Created']
            })

    print(f"CSV report saved to: {output_file}")

def main():
    parser = argparse.ArgumentParser(description='OpenStack data parsing and filtering')
    parser.add_argument('--older-than', type=int, help='Filter instances older than N days')
    parser.add_argument('--group-by-status', action='store_true', help='Group by status')
    parser.add_argument('--extract-ips', action='store_true', help='Extract IPs')
    parser.add_argument('--csv', help='Generate CSV report')
    args = parser.parse_args()

    # Récupérer les instances
    instances = run_openstack_cmd(['server', 'list', '--all-projects'])

    # Appliquer les filtres
    if args.older_than:
        instances = filter_by_age(instances, args.older_than)
        print(f"Found {len(instances)} instances older than {args.older_than} days")

    # Actions
    if args.group_by_status:
        groups = group_by_status(instances)
        print("\n=== Instances by Status ===")
        for status, names in sorted(groups.items()):
            print(f"{status}: {len(names)} instances")
            for name in sorted(names):
                print(f"  - {name}")

    if args.extract_ips:
        ips = extract_ips(instances)
        print("\n=== IP Addresses ===")
        for name, addrs in sorted(ips.items()):
            print(f"{name}:")
            if addrs['fixed']:
                print(f"  Fixed: {', '.join(addrs['fixed'])}")
            if addrs['floating']:
                print(f"  Floating: {', '.join(addrs['floating'])}")

    if args.csv:
        generate_csv_report(instances, args.csv)

if __name__ == '__main__':
    main()
```

> **PRA** : Ces scripts permettent de filtrer et transformer les données OpenStack pour générer des rapports personnalisés, des inventaires Ansible, ou identifier rapidement des problèmes.

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Comprenez les différents formats de sortie (-f json, yaml, value, shell)
- [ ] Savez utiliser les filtres côté serveur (--name, --status, --flavor)
- [ ] Maîtrisez l'extraction de données avec jq et les filtres JSON
- [ ] Avez créé au moins un script bash d'automatisation utilisant le CLI OpenStack
- [ ] Savez combiner plusieurs commandes pour créer des rapports personnalisés

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-04-api-rest-curl]]
