# Heat - Service d'Orchestration

## Introduction

Heat est le service d'orchestration natif d'OpenStack, permettant de définir une infrastructure complète (instances, réseaux, volumes, security groups) dans des templates déclaratifs appelés HOT (Heat Orchestration Template). Heat gère le cycle de vie complet de ces "stacks" : création, mise à jour, et suppression coordonnée des ressources.

Heat est l'équivalent OpenStack de AWS CloudFormation. Ses templates YAML décrivent l'état désiré de l'infrastructure, et Heat s'occupe de créer les ressources dans le bon ordre en respectant les dépendances. Il supporte également les paramètres, conditions, et outputs pour créer des templates réutilisables.

Pour un profil DevOps senior maîtrisant Terraform, Heat peut sembler redondant. Terraform est effectivement plus mature, mieux documenté, et supporte le multi-cloud. Cependant, Heat reste pertinent dans certains contextes : intégration native avec les autres services OpenStack (Magnum, Sahara), auto-scaling via Aodh/Ceilometer, et environnements où seul OpenStack est utilisé. Cette section couvre les bases de Heat pour comprendre les templates existants et évaluer son utilité dans votre contexte.

## Prérequis

- [[01-concepts/01-03-keystone-identite|Keystone]] - Authentification et contexte de projet pour les stacks

## Points à Apprendre

### [[Templates HOT]]
- Structure YAML
- Sections (parameters, resources, outputs)
- Types de ressources

### [[Stacks]]
- Création et mise à jour
- Nested stacks
- Stack events et status

### [[Fonctions intrinsèques]]
- get_param, get_attr, get_resource
- str_replace, list_join
- Conditions

### [[Heat vs Terraform]]
- Comparaison des approches
- Avantages et inconvénients
- Cas d'usage appropriés

## Architecture Heat

```mermaid
graph TB
    subgraph "Clients"
        CLI[OpenStack CLI]
        HORIZON[Horizon]
    end

    subgraph "Heat Service"
        API[Heat API<br>:8004]
        ENGINE[Heat Engine]
    end

    subgraph "Services Orchestrés"
        NOVA[Nova]
        NEUTRON[Neutron]
        CINDER[Cinder]
        GLANCE[Glance]
    end

    subgraph "Database"
        DB[(MariaDB)]
    end

    CLI --> API
    HORIZON --> API
    API --> ENGINE
    ENGINE --> DB

    ENGINE --> NOVA
    ENGINE --> NEUTRON
    ENGINE --> CINDER
    ENGINE --> GLANCE
```

## Structure d'un Template HOT

```yaml
heat_template_version: wallaby  # ou rocky, stein, train, etc.

description: >
  Description du template et de ce qu'il déploie.

parameters:
  # Paramètres d'entrée
  instance_name:
    type: string
    description: Nom de l'instance
    default: my-instance

  flavor:
    type: string
    description: Flavor à utiliser
    default: m1.small
    constraints:
      - allowed_values: [m1.tiny, m1.small, m1.medium]

  image:
    type: string
    description: Image ID ou nom

  network:
    type: string
    description: Network ID

resources:
  # Ressources à créer
  my_security_group:
    type: OS::Neutron::SecurityGroup
    properties:
      name: { get_param: instance_name }
      rules:
        - protocol: tcp
          port_range_min: 22
          port_range_max: 22
        - protocol: icmp

  my_port:
    type: OS::Neutron::Port
    properties:
      network: { get_param: network }
      security_groups:
        - { get_resource: my_security_group }

  my_instance:
    type: OS::Nova::Server
    properties:
      name: { get_param: instance_name }
      image: { get_param: image }
      flavor: { get_param: flavor }
      networks:
        - port: { get_resource: my_port }
      user_data_format: RAW
      user_data: |
        #!/bin/bash
        echo "Hello from Heat!"

outputs:
  instance_ip:
    description: IP de l'instance
    value: { get_attr: [my_port, fixed_ips, 0, ip_address] }

  instance_id:
    description: ID de l'instance
    value: { get_resource: my_instance }
```

## Commandes Essentielles

### Gestion des Stacks

```bash
# Créer une stack
openstack stack create \
  --template my-template.yaml \
  --parameter "instance_name=web-server" \
  --parameter "image=ubuntu-22.04" \
  --parameter "network=private-net" \
  my-stack

# Lister les stacks
openstack stack list

# Détails d'une stack
openstack stack show my-stack

# Événements (pour debug)
openstack stack event list my-stack

# Ressources de la stack
openstack stack resource list my-stack

# Outputs
openstack stack output list my-stack
openstack stack output show my-stack instance_ip

# Mettre à jour
openstack stack update \
  --template my-template-v2.yaml \
  my-stack

# Supprimer
openstack stack delete my-stack
```

### Validation

```bash
# Valider un template
openstack orchestration template validate \
  --template-file my-template.yaml

# Voir les types de ressources disponibles
openstack orchestration resource type list

# Documentation d'un type
openstack orchestration resource type show OS::Nova::Server
```

## Flux de Création de Stack

```mermaid
sequenceDiagram
    participant User
    participant Heat API
    participant Engine
    participant Nova
    participant Neutron

    User->>Heat API: POST /stacks (template)
    Heat API->>Engine: create_stack

    Engine->>Engine: Parser template
    Engine->>Engine: Résoudre dépendances

    Note over Engine: Ordre: SG → Port → Instance

    Engine->>Neutron: Create Security Group
    Neutron-->>Engine: SG created

    Engine->>Neutron: Create Port
    Neutron-->>Engine: Port created

    Engine->>Nova: Create Instance
    Nova-->>Engine: Instance creating...

    loop Poll status
        Engine->>Nova: Get instance status
        Nova-->>Engine: BUILDING / ACTIVE
    end

    Engine-->>User: Stack CREATE_COMPLETE
```

## Types de Ressources Courants

| Type | Description |
|------|-------------|
| OS::Nova::Server | Instance de calcul |
| OS::Nova::KeyPair | Paire de clés SSH |
| OS::Neutron::Net | Réseau |
| OS::Neutron::Subnet | Sous-réseau |
| OS::Neutron::Router | Routeur virtuel |
| OS::Neutron::RouterInterface | Interface routeur |
| OS::Neutron::Port | Port réseau |
| OS::Neutron::SecurityGroup | Groupe de sécurité |
| OS::Neutron::FloatingIP | IP flottante |
| OS::Cinder::Volume | Volume bloc |
| OS::Cinder::VolumeAttachment | Attachement volume |
| OS::Heat::ResourceGroup | Groupe de ressources (scaling) |
| OS::Heat::WaitCondition | Attente de signal |

## Fonctions Intrinsèques

```yaml
resources:
  instance:
    type: OS::Nova::Server
    properties:
      # Récupérer un paramètre
      name: { get_param: instance_name }

      # Référencer une autre ressource
      networks:
        - port: { get_resource: my_port }

      # Formater une chaîne
      user_data:
        str_replace:
          template: |
            #!/bin/bash
            echo "Server: $name"
            echo "IP: $ip"
          params:
            $name: { get_param: instance_name }
            $ip: { get_attr: [my_port, fixed_ips, 0, ip_address] }

      # Joindre des éléments
      metadata:
        tags: { list_join: [",", { get_param: tags }] }

# Attribut d'une ressource
outputs:
  private_ip:
    value: { get_attr: [instance, networks, private-net, 0] }

  # Concaténation
  ssh_command:
    value:
      str_replace:
        template: "ssh ubuntu@$ip"
        params:
          $ip: { get_attr: [floating_ip, floating_ip_address] }
```

## Template Complet Exemple

```yaml
heat_template_version: wallaby

description: >
  Template pour déployer un serveur web avec réseau complet.

parameters:
  public_network:
    type: string
    default: external-net
  private_cidr:
    type: string
    default: 192.168.100.0/24
  image:
    type: string
    default: ubuntu-22.04
  flavor:
    type: string
    default: m1.small
  key_name:
    type: string

resources:
  # Réseau privé
  private_network:
    type: OS::Neutron::Net
    properties:
      name: web-private-net

  private_subnet:
    type: OS::Neutron::Subnet
    properties:
      network: { get_resource: private_network }
      cidr: { get_param: private_cidr }
      dns_nameservers:
        - 8.8.8.8
        - 8.8.4.4

  # Routeur
  router:
    type: OS::Neutron::Router
    properties:
      external_gateway_info:
        network: { get_param: public_network }

  router_interface:
    type: OS::Neutron::RouterInterface
    properties:
      router: { get_resource: router }
      subnet: { get_resource: private_subnet }

  # Security Group
  web_security_group:
    type: OS::Neutron::SecurityGroup
    properties:
      rules:
        - protocol: tcp
          port_range_min: 22
          port_range_max: 22
        - protocol: tcp
          port_range_min: 80
          port_range_max: 80
        - protocol: tcp
          port_range_min: 443
          port_range_max: 443
        - protocol: icmp

  # Instance
  web_server:
    type: OS::Nova::Server
    depends_on: router_interface
    properties:
      name: web-server
      image: { get_param: image }
      flavor: { get_param: flavor }
      key_name: { get_param: key_name }
      networks:
        - network: { get_resource: private_network }
      security_groups:
        - { get_resource: web_security_group }
      user_data: |
        #!/bin/bash
        apt-get update
        apt-get install -y nginx
        systemctl enable nginx
        systemctl start nginx

  # Floating IP
  floating_ip:
    type: OS::Neutron::FloatingIP
    properties:
      floating_network: { get_param: public_network }

  floating_ip_association:
    type: OS::Neutron::FloatingIPAssociation
    properties:
      floatingip_id: { get_resource: floating_ip }
      port_id: { get_attr: [web_server, addresses, { get_resource: private_network }, 0, port] }

outputs:
  public_ip:
    description: IP publique du serveur web
    value: { get_attr: [floating_ip, floating_ip_address] }

  website_url:
    description: URL du site web
    value:
      str_replace:
        template: "http://$ip"
        params:
          $ip: { get_attr: [floating_ip, floating_ip_address] }
```

## Heat vs Terraform

```mermaid
graph TB
    subgraph "Heat"
        H1[✓ Intégration native OpenStack]
        H2[✓ Auto-scaling Ceilometer]
        H3[✓ Nested stacks]
        H4[✗ OpenStack only]
        H5[✗ Moins de docs/community]
    end

    subgraph "Terraform"
        T1[✓ Multi-cloud]
        T2[✓ State management avancé]
        T3[✓ Modules registry]
        T4[✓ Grande communauté]
        T5[✗ Dépendance externe]
    end

    CHOICE{Votre choix ?}

    H1 --> CHOICE
    T1 --> CHOICE

    CHOICE -->|OpenStack only + auto-scale| HEAT[Utiliser Heat]
    CHOICE -->|Multi-cloud + équipe Terraform| TERRAFORM[Utiliser Terraform]
```

## Activation dans Kolla

```yaml
# /etc/kolla/globals.yml
enable_heat: "yes"

# Si vous n'utilisez pas Heat (Terraform préféré)
enable_heat: "no"
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| CREATE_FAILED | Ressource dépendante échoue | Vérifier events, corriger |
| Missing required | Paramètre obligatoire absent | Fournir --parameter |
| Circular dependency | Ressources se référencent mutuellement | Revoir architecture |
| UPDATE_FAILED | Ressource ne peut être modifiée | Certaines props sont immutables |
| Stack stuck | Engine bloqué | Vérifier heat-engine, rabbitmq |

## Ressources

- [Heat Documentation](https://docs.openstack.org/heat/latest/)
- [HOT Template Guide](https://docs.openstack.org/heat/latest/template_guide/)
- [Resource Types Reference](https://docs.openstack.org/heat/latest/template_guide/openstack.html)
- [Heat vs Terraform Discussion](https://superuser.openstack.org/articles/openstack-orchestration-in-depth-part-1-introduction-to-heat/)

## Automatisation

### Script de vérification Heat

```bash
#!/bin/bash
set -euo pipefail

echo "==> Vérification de Heat (Orchestration)"

# Source credentials
source /etc/kolla/admin-openrc.sh

# Vérifier si Heat est activé
echo ""
echo "1. Vérification du service Heat:"
HEAT_ENABLED=$(openstack service list -f value -c Name | grep -c "heat" || echo "0")

if [ "$HEAT_ENABLED" -eq 0 ]; then
  echo "⚠ Heat n'est pas activé dans ce déploiement"
  echo "  Pour activer Heat: enable_heat: \"yes\" dans /etc/kolla/globals.yml"
  exit 0
fi

echo "✓ Service Heat activé"

# Lister les stacks
echo ""
echo "2. Stacks Heat déployées:"
STACK_COUNT=$(openstack stack list -f value 2>/dev/null | wc -l)
echo "✓ ${STACK_COUNT} stack(s)"

if [ "$STACK_COUNT" -gt 0 ]; then
  openstack stack list -f table

  # Détails des stacks
  echo ""
  echo "3. État des stacks:"
  for stack_id in $(openstack stack list -f value -c ID 2>/dev/null); do
    stack_name=$(openstack stack show "$stack_id" -f value -c stack_name 2>/dev/null)
    stack_status=$(openstack stack show "$stack_id" -f value -c stack_status 2>/dev/null)
    echo "  - $stack_name: $stack_status"
  done
fi

# Lister les types de ressources disponibles
echo ""
echo "4. Types de ressources Heat disponibles:"
RESOURCE_TYPES=$(openstack orchestration resource type list -f value 2>/dev/null | wc -l)
echo "✓ ${RESOURCE_TYPES} types de ressources disponibles"

# Exemples de types courants
echo ""
echo "5. Vérification de quelques types importants:"
for rtype in "OS::Nova::Server" "OS::Neutron::Net" "OS::Cinder::Volume"; do
  if openstack orchestration resource type show "$rtype" &>/dev/null; then
    echo "  ✓ $rtype disponible"
  else
    echo "  ✗ $rtype non disponible"
  fi
done

# Test de validation d'un template simple
echo ""
echo "6. Test de validation d'un template minimal:"

cat > /tmp/test-heat-template.yaml <<'EOF'
heat_template_version: wallaby
description: Template de test minimal
parameters:
  test_param:
    type: string
    default: test
resources: {}
outputs: {}
EOF

if openstack orchestration template validate -t /tmp/test-heat-template.yaml &>/dev/null; then
  echo "✓ Validation de template fonctionnelle"
  rm -f /tmp/test-heat-template.yaml
else
  echo "⚠ Erreur de validation de template"
fi

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Heat: ${STACK_COUNT} stack(s), ${RESOURCE_TYPES} types de ressources"
```

> **Note** : Ce script vérifie si Heat est activé, liste les stacks déployées et valide qu'un template minimal peut être parsé correctement.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je comprends la structure d'un template HOT (parameters, resources, outputs)
- [ ] J'ai créé et déployé au moins une stack Heat complète
- [ ] Je sais utiliser les fonctions intrinsèques (get_param, get_resource, get_attr)
- [ ] Je comprends les avantages et inconvénients de Heat par rapport à Terraform
- [ ] J'ai décidé si j'utiliserai Heat ou Terraform pour mon déploiement

---

**Prochaine étape** : [[02-deploiement/02-01-kolla-ansible-introduction|Kolla-Ansible - Introduction au Déploiement]]
