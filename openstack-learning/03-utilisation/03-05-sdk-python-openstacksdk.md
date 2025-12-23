# SDK Python OpenStack

## Introduction

Le SDK Python OpenStack (`openstacksdk`) est la bibliothèque officielle pour interagir avec OpenStack depuis Python. C'est un outil puissant pour l'automatisation avancée, le développement d'applications cloud-native, et l'intégration dans des pipelines CI/CD ou des outils d'orchestration custom.

Le SDK offre deux niveaux d'abstraction : une API de haut niveau (cloud layer) qui simplifie les opérations courantes avec une interface unifiée, et une API de bas niveau (proxy layer) qui expose toutes les fonctionnalités des services de manière plus granulaire. Pour la plupart des cas d'usage, l'API de haut niveau suffit.

L'authentification utilise le même fichier `clouds.yaml` que le CLI, ce qui simplifie la configuration. Le SDK gère automatiquement les tokens, le renouvellement, et la découverte des endpoints.

## Prérequis

Avant de commencer ce module, vous devez avoir :
- [[openstack-learning/03-utilisation/03-04-api-rest-curl|Compréhension des APIs REST OpenStack]]
- Connaissance de Python 3 et de la programmation orientée objet
- Environnement Python avec pip installé
- Fichier `clouds.yaml` configuré

## Points à Apprendre

### [[Installation et configuration]]
- Installation via pip
- Connexion avec clouds.yaml
- Gestion des connexions

### [[API Cloud (haut niveau)]]
- Connexion
- Opérations CRUD
- Patterns courants

### [[Proxy API (bas niveau)]]
- Accès aux services
- Opérations avancées
- Pagination

### [[Exemples pratiques]]
- Scripts d'automatisation
- Gestion d'infrastructure
- Intégration CI/CD

## Installation

```bash
# Dans un environnement virtuel
python3 -m venv ~/.venv/openstack
source ~/.venv/openstack/bin/activate

# Installer le SDK
pip install openstacksdk

# Vérifier
python -c "import openstack; print(openstack.__version__)"
```

## Configuration

Le SDK utilise le même fichier `clouds.yaml` que le CLI :

```yaml
# ~/.config/openstack/clouds.yaml
clouds:
  mycloud:
    auth:
      auth_url: http://keystone.example.com:5000/v3
      username: admin
      password: secret
      project_name: admin
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
```

## Connexion de Base

```python
import openstack

# Connexion via clouds.yaml
conn = openstack.connect(cloud='mycloud')

# Ou avec variables d'environnement (OS_*)
conn = openstack.connect()

# Ou connexion explicite
conn = openstack.connect(
    auth_url='http://keystone.example.com:5000/v3',
    project_name='admin',
    username='admin',
    password='secret',
    user_domain_name='Default',
    project_domain_name='Default',
    region_name='RegionOne'
)

# Vérifier la connexion
print(conn.current_project)
```

## API Cloud (Haut Niveau)

### Instances (Servers)

```python
import openstack

conn = openstack.connect(cloud='mycloud')

# Lister les instances
for server in conn.compute.servers():
    print(f"{server.name}: {server.status}")

# Filtrer
for server in conn.compute.servers(status='ACTIVE'):
    print(server.name)

# Chercher une instance
server = conn.compute.find_server('my-instance')
print(server.id, server.addresses)

# Créer une instance
image = conn.compute.find_image('ubuntu-22.04')
flavor = conn.compute.find_flavor('m1.small')
network = conn.network.find_network('private-net')

server = conn.compute.create_server(
    name='sdk-test-server',
    image_id=image.id,
    flavor_id=flavor.id,
    networks=[{'uuid': network.id}],
    key_name='default-key'
)

# Attendre que l'instance soit ACTIVE
server = conn.compute.wait_for_server(server)
print(f"Server {server.name} is {server.status}")

# Actions
conn.compute.stop_server(server)
conn.compute.start_server(server)
conn.compute.reboot_server(server)

# Supprimer
conn.compute.delete_server(server)
```

### Réseaux

```python
# Lister les réseaux
for network in conn.network.networks():
    print(f"{network.name}: {network.status}")

# Créer un réseau
network = conn.network.create_network(name='sdk-network')

# Créer un sous-réseau
subnet = conn.network.create_subnet(
    name='sdk-subnet',
    network_id=network.id,
    ip_version=4,
    cidr='192.168.200.0/24',
    gateway_ip='192.168.200.1',
    dns_nameservers=['8.8.8.8']
)

# Créer un routeur
router = conn.network.create_router(
    name='sdk-router',
    external_gateway_info={
        'network_id': conn.network.find_network('external-net').id
    }
)

# Attacher le subnet au routeur
conn.network.add_interface_to_router(router, subnet_id=subnet.id)

# Floating IPs
external_net = conn.network.find_network('external-net')
floating_ip = conn.network.create_ip(floating_network_id=external_net.id)
print(f"Created floating IP: {floating_ip.floating_ip_address}")

# Associer à un serveur
server = conn.compute.find_server('my-instance')
conn.compute.add_floating_ip_to_server(server, floating_ip.floating_ip_address)
```

### Security Groups

```python
# Créer un security group
sg = conn.network.create_security_group(
    name='sdk-web-servers',
    description='Web servers'
)

# Ajouter des règles
# SSH
conn.network.create_security_group_rule(
    security_group_id=sg.id,
    direction='ingress',
    protocol='tcp',
    port_range_min=22,
    port_range_max=22,
    remote_ip_prefix='0.0.0.0/0'
)

# HTTP
conn.network.create_security_group_rule(
    security_group_id=sg.id,
    direction='ingress',
    protocol='tcp',
    port_range_min=80,
    port_range_max=80,
    remote_ip_prefix='0.0.0.0/0'
)

# HTTPS
conn.network.create_security_group_rule(
    security_group_id=sg.id,
    direction='ingress',
    protocol='tcp',
    port_range_min=443,
    port_range_max=443,
    remote_ip_prefix='0.0.0.0/0'
)
```

### Volumes

```python
# Créer un volume
volume = conn.block_storage.create_volume(
    name='sdk-volume',
    size=50,
    description='Volume créé via SDK'
)

# Attendre qu'il soit disponible
conn.block_storage.wait_for_status(volume, status='available')

# Attacher à une instance
server = conn.compute.find_server('my-instance')
conn.compute.create_volume_attachment(
    server=server,
    volume_id=volume.id
)

# Créer un snapshot
snapshot = conn.block_storage.create_snapshot(
    name='sdk-snapshot',
    volume_id=volume.id
)
```

### Images

```python
# Lister les images
for image in conn.image.images():
    print(f"{image.name}: {image.status}")

# Télécharger une image
with open('/tmp/cirros.img', 'rb') as f:
    image = conn.image.create_image(
        name='sdk-image',
        disk_format='qcow2',
        container_format='bare',
        data=f,
        visibility='private'
    )

# Mettre à jour les propriétés
conn.image.update_image(
    image,
    hw_disk_bus='virtio',
    hw_vif_model='virtio'
)
```

## Script Complet d'Automatisation

```python
#!/usr/bin/env python3
"""
Script de provisioning d'infrastructure OpenStack
"""
import openstack
import argparse
import time

def create_infrastructure(conn, prefix):
    """Crée une infrastructure complète"""
    print(f"Creating infrastructure with prefix: {prefix}")

    # 1. Réseau
    print("Creating network...")
    network = conn.network.create_network(name=f'{prefix}-network')

    subnet = conn.network.create_subnet(
        name=f'{prefix}-subnet',
        network_id=network.id,
        ip_version=4,
        cidr='192.168.100.0/24',
        gateway_ip='192.168.100.1',
        dns_nameservers=['8.8.8.8', '8.8.4.4']
    )

    # 2. Routeur
    print("Creating router...")
    external_net = conn.network.find_network('external-net')
    router = conn.network.create_router(
        name=f'{prefix}-router',
        external_gateway_info={'network_id': external_net.id}
    )
    conn.network.add_interface_to_router(router, subnet_id=subnet.id)

    # 3. Security Group
    print("Creating security group...")
    sg = conn.network.create_security_group(
        name=f'{prefix}-sg',
        description=f'Security group for {prefix}'
    )

    for rule in [
        {'protocol': 'tcp', 'port': 22},
        {'protocol': 'tcp', 'port': 80},
        {'protocol': 'tcp', 'port': 443},
        {'protocol': 'icmp', 'port': None}
    ]:
        rule_params = {
            'security_group_id': sg.id,
            'direction': 'ingress',
            'protocol': rule['protocol'],
            'remote_ip_prefix': '0.0.0.0/0'
        }
        if rule['port']:
            rule_params['port_range_min'] = rule['port']
            rule_params['port_range_max'] = rule['port']
        conn.network.create_security_group_rule(**rule_params)

    # 4. Instances
    print("Creating instances...")
    image = conn.compute.find_image('ubuntu-22.04')
    flavor = conn.compute.find_flavor('m1.small')

    servers = []
    for i in range(2):
        server = conn.compute.create_server(
            name=f'{prefix}-server-{i+1:02d}',
            image_id=image.id,
            flavor_id=flavor.id,
            networks=[{'uuid': network.id}],
            security_groups=[{'name': sg.name}],
            key_name='default-key'
        )
        servers.append(server)

    # Attendre que toutes soient ACTIVE
    for server in servers:
        server = conn.compute.wait_for_server(server, wait=300)
        print(f"  {server.name}: {server.status}")

        # Assigner une floating IP
        floating_ip = conn.network.create_ip(floating_network_id=external_net.id)
        conn.compute.add_floating_ip_to_server(server, floating_ip.floating_ip_address)
        print(f"  Floating IP: {floating_ip.floating_ip_address}")

    print("Infrastructure created successfully!")
    return {
        'network': network,
        'subnet': subnet,
        'router': router,
        'security_group': sg,
        'servers': servers
    }


def destroy_infrastructure(conn, prefix):
    """Supprime l'infrastructure"""
    print(f"Destroying infrastructure with prefix: {prefix}")

    # 1. Supprimer les serveurs
    for server in conn.compute.servers():
        if server.name.startswith(prefix):
            print(f"Deleting server: {server.name}")
            # Libérer les floating IPs
            for network_name, addresses in server.addresses.items():
                for addr in addresses:
                    if addr.get('OS-EXT-IPS:type') == 'floating':
                        fip = conn.network.find_ip(addr['addr'])
                        if fip:
                            conn.network.delete_ip(fip)
            conn.compute.delete_server(server, wait=True)

    # 2. Security groups
    for sg in conn.network.security_groups():
        if sg.name.startswith(prefix):
            print(f"Deleting security group: {sg.name}")
            conn.network.delete_security_group(sg)

    # 3. Routeurs
    for router in conn.network.routers():
        if router.name.startswith(prefix):
            print(f"Deleting router: {router.name}")
            # Retirer les interfaces
            for port in conn.network.ports(device_id=router.id):
                if port.device_owner == 'network:router_interface':
                    conn.network.remove_interface_from_router(
                        router,
                        port_id=port.id
                    )
            conn.network.delete_router(router)

    # 4. Réseaux (et subnets associés)
    for network in conn.network.networks():
        if network.name.startswith(prefix):
            print(f"Deleting network: {network.name}")
            conn.network.delete_network(network)

    print("Infrastructure destroyed!")


if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument('action', choices=['create', 'destroy'])
    parser.add_argument('--prefix', default='myapp')
    parser.add_argument('--cloud', default='mycloud')
    args = parser.parse_args()

    conn = openstack.connect(cloud=args.cloud)

    if args.action == 'create':
        create_infrastructure(conn, args.prefix)
    else:
        destroy_infrastructure(conn, args.prefix)
```

## Gestion des Erreurs

```python
import openstack
from openstack import exceptions

conn = openstack.connect(cloud='mycloud')

try:
    server = conn.compute.find_server('nonexistent', ignore_missing=False)
except exceptions.ResourceNotFound:
    print("Server not found")

try:
    conn.compute.create_server(
        name='test',
        image_id='invalid',
        flavor_id='invalid'
    )
except exceptions.HttpException as e:
    print(f"API Error: {e.status_code} - {e.message}")
except exceptions.SDKException as e:
    print(f"SDK Error: {e}")
```

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Avez installé openstacksdk et réussi à vous connecter à OpenStack
- [ ] Savez utiliser l'API de haut niveau pour gérer les ressources de base (servers, networks, volumes)
- [ ] Comprenez la différence entre find, get et list pour récupérer des ressources
- [ ] Avez écrit un script Python complet de provisioning d'infrastructure
- [ ] Maîtrisez la gestion des erreurs et exceptions du SDK

## Ressources

- [OpenStack SDK Documentation](https://docs.openstack.org/openstacksdk/latest/)
- [API Reference](https://docs.openstack.org/openstacksdk/latest/user/index.html)
- [GitHub Repository](https://github.com/openstack/openstacksdk)

## Automatisation

### Script Python : Provisioning complet avec openstacksdk

```python
#!/usr/bin/env python3
"""
Provisioning complet d'infrastructure OpenStack
Usage: ./openstack-provision.py --action create --prefix myapp --count 3
"""
import openstack
import argparse
import sys
import time
from typing import List, Dict

class OpenStackProvisioner:
    """Provisioning automatisé OpenStack"""

    def __init__(self, cloud: str = 'mycloud'):
        self.conn = openstack.connect(cloud=cloud)
        print(f"Connected to OpenStack cloud: {cloud}")

    def create_network_stack(self, prefix: str) -> Dict:
        """Crée réseau, subnet, routeur"""
        print(f"\n=== Creating network stack: {prefix} ===")

        # Réseau
        network = self.conn.network.create_network(
            name=f'{prefix}-net'
        )
        print(f"✅ Network created: {network.id}")

        # Subnet
        subnet = self.conn.network.create_subnet(
            name=f'{prefix}-subnet',
            network_id=network.id,
            ip_version=4,
            cidr='192.168.100.0/24',
            gateway_ip='192.168.100.1',
            dns_nameservers=['8.8.8.8', '8.8.4.4']
        )
        print(f"✅ Subnet created: {subnet.id}")

        # Routeur
        external_net = self.conn.network.find_network('external-net')
        router = self.conn.network.create_router(
            name=f'{prefix}-router',
            external_gateway_info={'network_id': external_net.id}
        )
        self.conn.network.add_interface_to_router(router, subnet_id=subnet.id)
        print(f"✅ Router created: {router.id}")

        return {
            'network': network,
            'subnet': subnet,
            'router': router,
            'external_net': external_net
        }

    def create_security_group(self, prefix: str) -> object:
        """Crée un security group avec règles standard"""
        print(f"\n=== Creating security group: {prefix}-sg ===")

        sg = self.conn.network.create_security_group(
            name=f'{prefix}-sg',
            description=f'Security group for {prefix}'
        )

        # Règles standards
        rules = [
            {'protocol': 'tcp', 'port_min': 22, 'port_max': 22, 'desc': 'SSH'},
            {'protocol': 'tcp', 'port_min': 80, 'port_max': 80, 'desc': 'HTTP'},
            {'protocol': 'tcp', 'port_min': 443, 'port_max': 443, 'desc': 'HTTPS'},
            {'protocol': 'icmp', 'port_min': None, 'port_max': None, 'desc': 'ICMP'}
        ]

        for rule in rules:
            rule_params = {
                'security_group_id': sg.id,
                'direction': 'ingress',
                'protocol': rule['protocol'],
                'remote_ip_prefix': '0.0.0.0/0'
            }
            if rule['port_min']:
                rule_params['port_range_min'] = rule['port_min']
                rule_params['port_range_max'] = rule['port_max']

            self.conn.network.create_security_group_rule(**rule_params)
            print(f"  ✅ Rule added: {rule['desc']}")

        return sg

    def create_instances(self, prefix: str, count: int, network_id: str,
                        sg_name: str, external_net_id: str,
                        user_data: str = None) -> List[Dict]:
        """Crée N instances avec floating IPs"""
        print(f"\n=== Creating {count} instances ===")

        image = self.conn.compute.find_image('ubuntu-22.04')
        flavor = self.conn.compute.find_flavor('m1.small')

        instances = []

        for i in range(1, count + 1):
            name = f'{prefix}-{i:02d}'
            print(f"\nCreating instance: {name}")

            # Créer l'instance
            server = self.conn.compute.create_server(
                name=name,
                image_id=image.id,
                flavor_id=flavor.id,
                networks=[{'uuid': network_id}],
                security_groups=[{'name': sg_name}],
                key_name='default-key',
                user_data=user_data
            )

            # Attendre qu'elle soit ACTIVE
            server = self.conn.compute.wait_for_server(server, status='ACTIVE', wait=300)
            print(f"  ✅ Instance ACTIVE: {server.id}")

            # Créer et attacher floating IP
            fip = self.conn.network.create_ip(floating_network_id=external_net_id)
            self.conn.compute.add_floating_ip_to_server(server, fip.floating_ip_address)
            print(f"  ✅ Floating IP: {fip.floating_ip_address}")

            instances.append({
                'server': server,
                'floating_ip': fip.floating_ip_address
            })

        return instances

    def provision_full_stack(self, prefix: str, count: int, user_data_file: str = None):
        """Provisioning complet"""
        start_time = time.time()

        # User data
        user_data = None
        if user_data_file:
            with open(user_data_file, 'r') as f:
                user_data = f.read()

        # Créer le réseau
        network_stack = self.create_network_stack(prefix)

        # Créer le security group
        sg = self.create_security_group(prefix)

        # Créer les instances
        instances = self.create_instances(
            prefix=prefix,
            count=count,
            network_id=network_stack['network'].id,
            sg_name=sg.name,
            external_net_id=network_stack['external_net'].id,
            user_data=user_data
        )

        elapsed = time.time() - start_time

        print(f"\n=== Provisioning Complete ({elapsed:.1f}s) ===")
        print("\nInstances:")
        for inst in instances:
            print(f"  - {inst['server'].name}: {inst['floating_ip']}")

        # Générer commandes SSH
        print("\nSSH commands:")
        for inst in instances:
            print(f"  ssh ubuntu@{inst['floating_ip']}")

    def destroy_stack(self, prefix: str):
        """Détruit toute l'infrastructure"""
        print(f"\n=== Destroying stack: {prefix} ===")

        # Serveurs
        for server in self.conn.compute.servers():
            if server.name.startswith(prefix):
                print(f"Deleting server: {server.name}")
                # Libérer floating IPs
                for network_name, addresses in server.addresses.items():
                    for addr in addresses:
                        if addr.get('OS-EXT-IPS:type') == 'floating':
                            fip = self.conn.network.find_ip(addr['addr'])
                            if fip:
                                self.conn.network.delete_ip(fip)
                self.conn.compute.delete_server(server, wait=True)

        # Security groups
        for sg in self.conn.network.security_groups():
            if sg.name.startswith(prefix):
                print(f"Deleting security group: {sg.name}")
                self.conn.network.delete_security_group(sg)

        # Routeurs
        for router in self.conn.network.routers():
            if router.name.startswith(prefix):
                print(f"Deleting router: {router.name}")
                for port in self.conn.network.ports(device_id=router.id):
                    if port.device_owner == 'network:router_interface':
                        self.conn.network.remove_interface_from_router(
                            router, port_id=port.id
                        )
                self.conn.network.delete_router(router)

        # Réseaux
        for network in self.conn.network.networks():
            if network.name.startswith(prefix):
                print(f"Deleting network: {network.name}")
                self.conn.network.delete_network(network)

        print("✅ Stack destroyed")

    def list_stacks(self):
        """Liste les stacks existantes (par préfixe de nommage)"""
        print("\n=== Existing Stacks ===")

        # Grouper par préfixe
        prefixes = set()
        for server in self.conn.compute.servers():
            if '-' in server.name:
                prefix = server.name.rsplit('-', 1)[0]
                prefixes.add(prefix)

        for prefix in sorted(prefixes):
            servers = [s for s in self.conn.compute.servers()
                      if s.name.startswith(prefix)]
            print(f"\n{prefix}: {len(servers)} instances")
            for server in servers:
                print(f"  - {server.name}: {server.status}")

def main():
    parser = argparse.ArgumentParser(description='OpenStack Infrastructure Provisioning')
    parser.add_argument('--action', choices=['create', 'destroy', 'list'], required=True)
    parser.add_argument('--prefix', default='myapp', help='Resource prefix')
    parser.add_argument('--count', type=int, default=1, help='Number of instances')
    parser.add_argument('--cloud', default='mycloud', help='Cloud name from clouds.yaml')
    parser.add_argument('--user-data', help='Cloud-init user data file')
    args = parser.parse_args()

    provisioner = OpenStackProvisioner(cloud=args.cloud)

    try:
        if args.action == 'create':
            provisioner.provision_full_stack(args.prefix, args.count, args.user_data)
        elif args.action == 'destroy':
            confirm = input(f"Destroy stack '{args.prefix}'? (yes/no): ")
            if confirm.lower() == 'yes':
                provisioner.destroy_stack(args.prefix)
            else:
                print("Cancelled")
        elif args.action == 'list':
            provisioner.list_stacks()

    except Exception as e:
        print(f"\n❌ Error: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == '__main__':
    main()
```

### Exemple de fichier user-data pour provisioning

```yaml
#cloud-config
# user-data-web.yaml

package_update: true
packages:
  - nginx
  - curl

write_files:
  - path: /var/www/html/index.html
    content: |
      <!DOCTYPE html>
      <html>
      <head><title>Provisioned by OpenStack SDK</title></head>
      <body>
        <h1>Hello from OpenStack!</h1>
        <p>This instance was provisioned automatically.</p>
      </body>
      </html>

runcmd:
  - systemctl enable nginx
  - systemctl start nginx

final_message: "Web server ready!"
```

### Usage des scripts

```bash
# Installation
pip install openstacksdk

# Créer une stack complète
./openstack-provision.py --action create --prefix webapp --count 3 --user-data user-data-web.yaml

# Lister les stacks
./openstack-provision.py --action list

# Détruire une stack
./openstack-provision.py --action destroy --prefix webapp
```

> **PRA** : Ce script permet de provisionner rapidement une infrastructure complète (réseau, instances, floating IPs) avec cloud-init, idéal pour des environnements de dev/test ou des démos.

## Checkpoint

Avant de passer au module suivant, vérifiez que vous :
- [ ] Avez installé openstacksdk et réussi à vous connecter à OpenStack
- [ ] Savez utiliser l'API de haut niveau pour gérer les ressources de base (servers, networks, volumes)
- [ ] Comprenez la différence entre find, get et list pour récupérer des ressources
- [ ] Avez écrit un script Python complet de provisioning d'infrastructure
- [ ] Maîtrisez la gestion des erreurs et exceptions du SDK

---

**Prochaine étape** : [[openstack-learning/03-utilisation/03-06-images-cloud-init]]
