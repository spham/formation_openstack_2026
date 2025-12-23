# Commandes OpenStack Essentielles

## Introduction

Cette référence couvre les commandes OpenStack les plus utilisées au quotidien. Pour un profil DevOps/MLOps, ces commandes constituent la base de l'automatisation et des opérations courantes. La syntaxe suit toujours le pattern `openstack <ressource> <action> [options]`.

Le client unifié OpenStack supporte des dizaines de types de ressources (server, network, volume, image, flavor, etc.) et des actions variées (list, show, create, delete, set, etc.). Maîtriser les commandes essentielles permet d'être productif rapidement, avant de découvrir les options avancées selon les besoins.

Chaque section présente les commandes par catégorie avec des exemples pratiques. Les options les plus utiles sont mises en évidence.

## Prérequis

Avant de commencer ce module, vous devez avoir :
- [[openstack-learning/03-utilisation/03-01-openstackclient-installation|Client OpenStack installé et configuré]]
- Authentification fonctionnelle (clouds.yaml ou openrc)
- Compréhension de base de l'architecture OpenStack
- Accès à un environnement OpenStack pour tester les commandes

## Points à Apprendre

### [[Gestion des instances (server)]]
### [[Gestion des réseaux (network)]]
### [[Gestion des volumes (volume)]]
### [[Gestion des images (image)]]
### [[Gestion des flavors]]
### [[Administration]]

## Instances (Servers)

### Listing et Information

```bash
# Lister les instances
openstack server list

# Instances de tous les projets (admin)
openstack server list --all-projects

# Filtrer par statut
openstack server list --status ACTIVE
openstack server list --status ERROR

# Filtrer par nom (regex)
openstack server list --name "^web-"

# Détails d'une instance
openstack server show myserver

# Colonnes spécifiques
openstack server list -c ID -c Name -c Status -c Networks
```

### Création

```bash
# Création simple
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --key-name mykey \
  myserver

# Avec security groups
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --security-group default \
  --security-group web-servers \
  --key-name mykey \
  webserver

# Avec user-data (cloud-init)
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --key-name mykey \
  --user-data cloud-init.yaml \
  myserver

# Boot from volume
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --boot-from-volume 40 \
  --network private-net \
  --key-name mykey \
  myserver

# Plusieurs instances
openstack server create \
  --image ubuntu-22.04 \
  --flavor m1.small \
  --network private-net \
  --min 3 --max 3 \
  webserver

# Attendre la création (bloquant)
openstack server create [...] --wait myserver
```

### Actions sur les Instances

```bash
# Arrêter
openstack server stop myserver

# Démarrer
openstack server start myserver

# Redémarrer (soft)
openstack server reboot myserver

# Redémarrer (hard)
openstack server reboot --hard myserver

# Suspendre (RAM sur disque)
openstack server suspend myserver
openstack server resume myserver

# Mettre en pause
openstack server pause myserver
openstack server unpause myserver

# Supprimer
openstack server delete myserver

# Forcer la suppression
openstack server delete --force myserver

# Supprimer plusieurs
openstack server delete server1 server2 server3
```

### Console et Logs

```bash
# URL de la console VNC
openstack console url show myserver

# Logs console
openstack console log show myserver

# Dernières N lignes
openstack console log show --lines 100 myserver
```

### Modification

```bash
# Renommer
openstack server set --name new-name myserver

# Modifier les propriétés
openstack server set --property key=value myserver

# Redimensionner (resize)
openstack server resize --flavor m1.medium myserver
openstack server resize confirm myserver
# ou annuler
openstack server resize revert myserver

# Rebuild (réinstaller)
openstack server rebuild --image ubuntu-24.04 myserver
```

## Réseaux (Networks)

### Réseaux

```bash
# Lister les réseaux
openstack network list

# Créer un réseau
openstack network create mynetwork

# Réseau externe (admin)
openstack network create \
  --provider-network-type flat \
  --provider-physical-network physnet1 \
  --external \
  external-net

# Détails
openstack network show mynetwork

# Supprimer
openstack network delete mynetwork
```

### Sous-réseaux

```bash
# Lister
openstack subnet list

# Créer
openstack subnet create \
  --network mynetwork \
  --subnet-range 192.168.100.0/24 \
  --gateway 192.168.100.1 \
  --dns-nameserver 8.8.8.8 \
  --allocation-pool start=192.168.100.10,end=192.168.100.200 \
  mysubnet

# Sans DHCP (pour réseau externe)
openstack subnet create \
  --network external-net \
  --subnet-range 203.0.113.0/24 \
  --no-dhcp \
  --gateway 203.0.113.1 \
  --allocation-pool start=203.0.113.100,end=203.0.113.200 \
  external-subnet
```

### Routeurs

```bash
# Lister
openstack router list

# Créer
openstack router create myrouter

# Ajouter gateway externe
openstack router set --external-gateway external-net myrouter

# Ajouter interface vers subnet
openstack router add subnet myrouter mysubnet

# Retirer interface
openstack router remove subnet myrouter mysubnet

# Supprimer
openstack router delete myrouter
```

### Floating IPs

```bash
# Lister
openstack floating ip list

# Créer
openstack floating ip create external-net

# Associer à une instance
openstack server add floating ip myserver 203.0.113.100

# Dissocier
openstack server remove floating ip myserver 203.0.113.100

# Supprimer
openstack floating ip delete 203.0.113.100
```

### Security Groups

```bash
# Lister
openstack security group list

# Créer
openstack security group create --description "Web servers" webservers

# Ajouter règle SSH
openstack security group rule create \
  --protocol tcp \
  --dst-port 22 \
  --remote-ip 0.0.0.0/0 \
  webservers

# HTTP/HTTPS
openstack security group rule create --protocol tcp --dst-port 80 webservers
openstack security group rule create --protocol tcp --dst-port 443 webservers

# ICMP (ping)
openstack security group rule create --protocol icmp webservers

# Depuis un autre security group
openstack security group rule create \
  --protocol tcp \
  --dst-port 3306 \
  --remote-group webservers \
  database-servers

# Lister les règles
openstack security group rule list webservers
```

### Ports

```bash
# Lister les ports
openstack port list

# Ports d'une instance
openstack port list --server myserver

# Créer un port
openstack port create \
  --network mynetwork \
  --fixed-ip subnet=mysubnet,ip-address=192.168.100.50 \
  myport

# Attacher à une instance
openstack server add port myserver myport
```

## Volumes (Block Storage)

```bash
# Lister
openstack volume list

# Créer
openstack volume create --size 50 myvolume

# Depuis une image (bootable)
openstack volume create --size 20 --image ubuntu-22.04 --bootable boot-volume

# Attacher à une instance
openstack server add volume myserver myvolume

# Détacher
openstack server remove volume myserver myvolume

# Étendre
openstack volume set --size 100 myvolume

# Snapshot
openstack volume snapshot create --volume myvolume mysnapshot

# Supprimer
openstack volume delete myvolume
```

## Images

```bash
# Lister
openstack image list

# Télécharger et uploader
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img
openstack image create \
  --disk-format qcow2 \
  --container-format bare \
  --public \
  --file jammy-server-cloudimg-amd64.img \
  ubuntu-22.04

# Avec propriétés
openstack image set \
  --property hw_disk_bus=virtio \
  --property hw_vif_model=virtio \
  --property os_distro=ubuntu \
  ubuntu-22.04

# Télécharger depuis Glance
openstack image save --file local-image.img ubuntu-22.04

# Supprimer
openstack image delete myimage
```

## Flavors

```bash
# Lister
openstack flavor list

# Créer (admin)
openstack flavor create \
  --vcpus 2 \
  --ram 4096 \
  --disk 40 \
  m1.medium

# Avec extra specs
openstack flavor create \
  --vcpus 4 \
  --ram 8192 \
  --disk 80 \
  --property hw:cpu_policy=dedicated \
  m1.highcpu

# Flavor privé (projet spécifique)
openstack flavor create --private \
  --vcpus 8 --ram 16384 --disk 100 \
  custom-large

openstack flavor set --project myproject custom-large
```

## Keypairs

```bash
# Lister
openstack keypair list

# Créer (génère la clé)
openstack keypair create mykey > mykey.pem
chmod 600 mykey.pem

# Importer une clé existante
openstack keypair create --public-key ~/.ssh/id_rsa.pub mykey

# Supprimer
openstack keypair delete mykey
```

## Administration

### Quotas

```bash
# Voir les quotas d'un projet
openstack quota show myproject

# Modifier
openstack quota set \
  --instances 50 \
  --cores 100 \
  --ram 204800 \
  --volumes 100 \
  --gigabytes 5000 \
  myproject
```

### Services

```bash
# Services Keystone
openstack service list

# Endpoints
openstack endpoint list

# Services Nova
openstack compute service list

# Agents Neutron
openstack network agent list
```

### Projets et Utilisateurs

```bash
# Projets
openstack project list
openstack project create myproject
openstack project delete myproject

# Utilisateurs
openstack user list
openstack user create --password secret --project myproject myuser
openstack user delete myuser

# Rôles
openstack role list
openstack role add --project myproject --user myuser member
```

## Cheatsheet Rapide

```bash
# === INSTANCES ===
osl='openstack server list'
osc='openstack server create'
oss='openstack server show'
osd='openstack server delete'

# === NETWORK ===
onl='openstack network list'
ofl='openstack floating ip list'
osgl='openstack security group list'

# === STORAGE ===
ovl='openstack volume list'
oil='openstack image list'

# === Quick commands ===
# Créer instance standard
openstack server create -i ubuntu-22.04 -f m1.small -n private-net -k mykey myvm

# IP flottante rapide
fip=$(openstack floating ip create external-net -f value -c floating_ip_address)
openstack server add floating ip myvm $fip
echo $fip
```

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Savez créer une instance avec toutes les options de base (image, flavor, network, keypair)
- [ ] Comprenez les différences entre stop, reboot, suspend et pause
- [ ] Savez créer un réseau complet (network, subnet, router, floating IP)
- [ ] Maîtrisez la création et l'attachement de volumes
- [ ] Savez configurer des security groups avec des règles personnalisées

## Ressources

- [OpenStack CLI Command Reference](https://docs.openstack.org/python-openstackclient/latest/cli/)
- [OpenStack API Reference](https://docs.openstack.org/api-ref/)

## Automatisation

### Script bash : Fonctions utilitaires OpenStack

```bash
#!/bin/bash
set -euo pipefail

# Bibliothèque de fonctions OpenStack réutilisables
# Usage: source openstack-functions.sh

OPENRC_FILE="${OPENRC_FILE:-/etc/kolla/admin-openrc.sh}"

# Charger les credentials
load_credentials() {
    if [ -f "$OPENRC_FILE" ]; then
        source "$OPENRC_FILE"
        echo "✅ Credentials loaded from $OPENRC_FILE"
    else
        echo "❌ OpenRC file not found: $OPENRC_FILE"
        return 1
    fi
}

# Créer une instance complète avec réseau
create_instance() {
    local name=$1
    local image=${2:-ubuntu-22.04}
    local flavor=${3:-m1.small}
    local network=${4:-private-net}
    local key=${5:-default-key}

    echo "Creating instance: $name"
    openstack server create \
        --image "$image" \
        --flavor "$flavor" \
        --network "$network" \
        --key-name "$key" \
        --wait \
        "$name"

    echo "✅ Instance $name created"
}

# Attacher une floating IP à une instance
attach_floating_ip() {
    local server=$1
    local pool=${2:-external-net}

    echo "Creating floating IP from pool: $pool"
    local fip=$(openstack floating ip create "$pool" -f value -c floating_ip_address)

    echo "Attaching $fip to $server"
    openstack server add floating ip "$server" "$fip"

    echo "✅ Floating IP attached: $fip"
    echo "$fip"
}

# Créer stack complète (réseau + instance + floating IP)
create_stack() {
    local prefix=$1
    local count=${2:-1}

    # Créer réseau
    echo "=== Creating network stack: ${prefix} ==="

    openstack network create "${prefix}-net"
    openstack subnet create \
        --network "${prefix}-net" \
        --subnet-range 192.168.100.0/24 \
        --gateway 192.168.100.1 \
        --dns-nameserver 8.8.8.8 \
        "${prefix}-subnet"

    openstack router create "${prefix}-router"
    openstack router set --external-gateway external-net "${prefix}-router"
    openstack router add subnet "${prefix}-router" "${prefix}-subnet"

    # Créer security group
    local sg="${prefix}-sg"
    openstack security group create --description "SG for $prefix" "$sg"
    openstack security group rule create --protocol tcp --dst-port 22 "$sg"
    openstack security group rule create --protocol tcp --dst-port 80 "$sg"
    openstack security group rule create --protocol tcp --dst-port 443 "$sg"
    openstack security group rule create --protocol icmp "$sg"

    # Créer instances
    for i in $(seq 1 "$count"); do
        local instance="${prefix}-$(printf '%02d' $i)"
        openstack server create \
            --image ubuntu-22.04 \
            --flavor m1.small \
            --network "${prefix}-net" \
            --security-group "$sg" \
            --key-name default-key \
            --wait \
            "$instance"

        # Attacher floating IP
        local fip=$(openstack floating ip create external-net -f value -c floating_ip_address)
        openstack server add floating ip "$instance" "$fip"
        echo "✅ $instance -> $fip"
    done

    echo "✅ Stack $prefix created"
}

# Détruire une stack complète
destroy_stack() {
    local prefix=$1

    echo "=== Destroying stack: ${prefix} ==="

    # Supprimer les instances
    for server in $(openstack server list --name "^${prefix}-" -f value -c ID); do
        echo "Deleting server: $server"
        # Libérer floating IPs
        for fip in $(openstack floating ip list --server "$server" -f value -c ID); do
            openstack floating ip delete "$fip"
        done
        openstack server delete --wait "$server"
    done

    # Supprimer security groups
    for sg in $(openstack security group list --project admin -f value -c ID -c Name | grep "^[^ ]* ${prefix}-" | awk '{print $1}'); do
        echo "Deleting security group: $sg"
        openstack security group delete "$sg"
    done

    # Supprimer routeur
    if openstack router show "${prefix}-router" &>/dev/null; then
        openstack router remove subnet "${prefix}-router" "${prefix}-subnet" || true
        openstack router delete "${prefix}-router"
    fi

    # Supprimer réseau
    openstack network delete "${prefix}-net" || true

    echo "✅ Stack $prefix destroyed"
}

# Lister les ressources d'un projet
list_resources() {
    echo "=== Project Resources ==="
    echo ""
    echo "Servers:"
    openstack server list -c Name -c Status -c Networks
    echo ""
    echo "Networks:"
    openstack network list -c Name -c Subnets
    echo ""
    echo "Floating IPs:"
    openstack floating ip list -c "Floating IP Address" -c "Fixed IP Address" -c Status
    echo ""
    echo "Volumes:"
    openstack volume list -c Name -c Status -c Size
}

# Exemple d'utilisation
if [ "${BASH_SOURCE[0]}" = "${0}" ]; then
    load_credentials

    case "${1:-}" in
        create)
            create_stack "${2:-test}" "${3:-1}"
            ;;
        destroy)
            destroy_stack "${2:-test}"
            ;;
        list)
            list_resources
            ;;
        *)
            echo "Usage: $0 {create|destroy|list} [prefix] [count]"
            exit 1
            ;;
    esac
fi
```

### Script Python : Opérations courantes avec openstacksdk

```python
#!/usr/bin/env python3
"""
Opérations OpenStack courantes via SDK
"""
import openstack
import argparse
from typing import List, Dict

def create_server_with_fip(conn, name: str, image: str = 'ubuntu-22.04',
                           flavor: str = 'm1.small', network: str = 'private-net') -> Dict:
    """Crée une instance avec floating IP"""
    print(f"Creating server: {name}")

    # Trouver les ressources
    image_obj = conn.compute.find_image(image)
    flavor_obj = conn.compute.find_flavor(flavor)
    network_obj = conn.network.find_network(network)

    # Créer l'instance
    server = conn.compute.create_server(
        name=name,
        image_id=image_obj.id,
        flavor_id=flavor_obj.id,
        networks=[{'uuid': network_obj.id}],
        key_name='default-key'
    )

    # Attendre qu'elle soit active
    server = conn.compute.wait_for_server(server, status='ACTIVE', wait=300)
    print(f"✅ Server {name} is ACTIVE")

    # Créer et attacher floating IP
    external_net = conn.network.find_network('external-net')
    fip = conn.network.create_ip(floating_network_id=external_net.id)
    conn.compute.add_floating_ip_to_server(server, fip.floating_ip_address)

    print(f"✅ Floating IP attached: {fip.floating_ip_address}")

    return {
        'server': server,
        'floating_ip': fip.floating_ip_address
    }

def cleanup_project(conn, dry_run: bool = True):
    """Nettoie les ressources orphelines"""
    print("=== Cleanup Resources ===")

    # Floating IPs non utilisées
    unused_fips = [
        fip for fip in conn.network.ips()
        if fip.status == 'DOWN'
    ]

    if unused_fips:
        print(f"\nUnused Floating IPs: {len(unused_fips)}")
        for fip in unused_fips:
            print(f"  - {fip.floating_ip_address}")
            if not dry_run:
                conn.network.delete_ip(fip)

    # Volumes detached
    detached_volumes = [
        vol for vol in conn.block_storage.volumes()
        if vol.status == 'available'
    ]

    if detached_volumes:
        print(f"\nDetached Volumes: {len(detached_volumes)}")
        for vol in detached_volumes:
            print(f"  - {vol.name} ({vol.size}GB)")
            if not dry_run:
                conn.block_storage.delete_volume(vol)

    # Serveurs en ERROR
    error_servers = [
        srv for srv in conn.compute.servers()
        if srv.status == 'ERROR'
    ]

    if error_servers:
        print(f"\nServers in ERROR: {len(error_servers)}")
        for srv in error_servers:
            print(f"  - {srv.name}")
            if not dry_run:
                conn.compute.delete_server(srv)

    if dry_run:
        print("\n⚠️  Dry-run mode. Use --no-dry-run to actually delete.")
    else:
        print("\n✅ Cleanup complete!")

def list_quota_usage(conn):
    """Affiche l'utilisation des quotas"""
    print("=== Quota Usage ===\n")

    # Compute
    limits = conn.compute.get_limits()
    print("Compute:")
    print(f"  Instances: {limits['absolute']['totalInstancesUsed']}/{limits['absolute']['maxTotalInstances']}")
    print(f"  Cores: {limits['absolute']['totalCoresUsed']}/{limits['absolute']['maxTotalCores']}")
    print(f"  RAM: {limits['absolute']['totalRAMUsed']}/{limits['absolute']['maxTotalRAMSize']} MB")

    # Network
    networks = list(conn.network.networks())
    print(f"\nNetwork:")
    print(f"  Networks: {len(networks)}")

    # Volume
    volumes = list(conn.block_storage.volumes())
    total_size = sum(v.size for v in volumes)
    print(f"\nVolume:")
    print(f"  Volumes: {len(volumes)}")
    print(f"  Total Size: {total_size} GB")

if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument('action', choices=['create', 'cleanup', 'quota'])
    parser.add_argument('--cloud', default='mycloud')
    parser.add_argument('--name', help='Server name (for create)')
    parser.add_argument('--no-dry-run', action='store_true', help='Actually delete (for cleanup)')
    args = parser.parse_args()

    conn = openstack.connect(cloud=args.cloud)

    if args.action == 'create':
        if not args.name:
            parser.error('--name required for create')
        create_server_with_fip(conn, args.name)

    elif args.action == 'cleanup':
        cleanup_project(conn, dry_run=not args.no_dry_run)

    elif args.action == 'quota':
        list_quota_usage(conn)
```

> **PRA** : Ces scripts fournissent des fonctions réutilisables pour les opérations OpenStack courantes, permettant de créer rapidement des stacks complètes ou de nettoyer les ressources orphelines.

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Savez créer une instance avec toutes les options de base (image, flavor, network, keypair)
- [ ] Comprenez les différences entre stop, reboot, suspend et pause
- [ ] Savez créer un réseau complet (network, subnet, router, floating IP)
- [ ] Maîtrisez la création et l'attachement de volumes
- [ ] Savez configurer des security groups avec des règles personnalisées

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-03-filtrage-formatage]]
