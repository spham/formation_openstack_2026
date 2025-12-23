# Glossaire OpenStack

## Introduction

OpenStack utilise une terminologie spécifique qu'il est essentiel de maîtriser. Ce glossaire définit les termes les plus courants rencontrés dans la documentation et l'administration quotidienne.

## Prérequis

Aucun - ressource consultable à tout moment

## A

**Affinity / Anti-Affinity**
: Règles de placement des instances. L'affinité place les instances ensemble sur le même hyperviseur, l'anti-affinité les sépare sur des hyperviseurs différents.

**Aggregate**
: Groupement logique d'hyperviseurs partageant des caractéristiques communes (ex: type de CPU, localisation). Utilisé pour le scheduling.

**API (Application Programming Interface)**
: Interface de programmation permettant d'interagir avec les services OpenStack. Toutes les opérations passent par les APIs REST.

**Availability Zone (AZ)**
: Zone de disponibilité isolée, généralement un rack, une salle, ou un datacenter distinct. Permet la haute disponibilité.

## B

**Barbican**
: Service de gestion des secrets et clés (Key Management Service). Stocke certificats, clés de chiffrement, et secrets.

**Block Storage**
: Stockage en mode bloc attaché aux instances comme un disque dur. Géré par Cinder dans OpenStack.

**Boot from Volume**
: Démarrage d'une instance depuis un volume Cinder plutôt qu'une image Glance. Permet la persistance du disque root.

## C

**Cell**
: Unité de déploiement Nova permettant de scaler horizontalement. Chaque cell a sa propre base de données et file de messages.

**Ceph**
: Système de stockage distribué souvent utilisé comme backend pour Cinder, Glance et Nova.

**Cinder**
: Service de Block Storage. Gère les volumes, snapshots, et backups de volumes.

**Cloud-init**
: Outil d'initialisation des instances au premier démarrage. Configure hostname, users, packages, etc.

**Conductor**
: Composant Nova qui gère les opérations longues et l'accès à la base de données depuis les compute nodes.

## D

**DHCP Agent**
: Agent Neutron qui fournit les services DHCP aux instances via dnsmasq.

**Domain**
: Conteneur Keystone regroupant des projets et utilisateurs. Permet le multi-tenancy hiérarchique.

## E

**Endpoint**
: URL d'accès à un service OpenStack. Peut être public, internal, ou admin.

**Ephemeral Disk**
: Stockage temporaire d'une instance, perdu à la suppression. Contrairement aux volumes, non persistant.

## F

**Flavor**
: Gabarit définissant les ressources d'une instance (vCPUs, RAM, disk). Équivalent aux "instance types" AWS.

**Floating IP**
: Adresse IP publique associable/dissociable dynamiquement à une instance. Permet l'accès externe.

**FWaaS (Firewall as a Service)**
: Service Neutron de firewall au niveau routeur, plus avancé que les security groups.

## G

**Galera**
: Cluster MariaDB/MySQL synchrone utilisé pour la haute disponibilité des bases OpenStack.

**Glance**
: Service de gestion des images (Image Service). Stocke et distribue les images de VMs.

## H

**HAProxy**
: Load balancer utilisé par Kolla pour la haute disponibilité des APIs.

**Heat**
: Service d'orchestration (Orchestration Service). Permet le déploiement d'infrastructure via templates YAML.

**Horizon**
: Dashboard web d'OpenStack (Dashboard Service). Interface graphique pour les utilisateurs.

**Hypervisor**
: Serveur physique exécutant les machines virtuelles. Nova supporte KVM, QEMU, VMware, Hyper-V.

## I

**Instance**
: Machine virtuelle dans OpenStack. Créée à partir d'une image avec un flavor spécifique.

**Ironic**
: Service de provisioning bare-metal. Gère des serveurs physiques comme des instances.

## K

**Keystone**
: Service d'identité (Identity Service). Gère l'authentification, l'autorisation, et le catalogue de services.

**Kolla**
: Projet fournissant des containers Docker pour les services OpenStack.

**Kolla-Ansible**
: Outil de déploiement OpenStack utilisant Ansible et les containers Kolla.

## L

**L2 Agent**
: Agent Neutron gérant la connectivité de niveau 2 (switching) sur les nœuds.

**L3 Agent**
: Agent Neutron gérant la connectivité de niveau 3 (routing) et les NAT/floating IPs.

**LBaaS (Load Balancer as a Service)**
: Service de load balancing, maintenant remplacé par Octavia.

## M

**Magnum**
: Service de Container Orchestration Engine (COE). Déploie des clusters Kubernetes, Docker Swarm.

**Manila**
: Service de File Share. Fournit du stockage partagé (NFS, CIFS).

**Metadata Service**
: Service accessible depuis les instances (169.254.169.254) fournissant des informations sur l'instance.

**Microversion**
: Versioning fin des APIs permettant d'introduire des changements incrémentaux sans casser la compatibilité.

## N

**Namespace**
: Isolation réseau Linux utilisée par Neutron pour les routers et DHCP (qrouter-*, qdhcp-*).

**Neutron**
: Service réseau (Networking Service). Gère réseaux, sous-réseaux, routeurs, security groups.

**Nova**
: Service de compute (Compute Service). Gère les instances (VMs).

## O

**Object Storage**
: Stockage d'objets accessible via API. Géré par Swift dans OpenStack.

**Octavia**
: Service de Load Balancing. Remplace le LBaaS v2 de Neutron.

**OVN (Open Virtual Network)**
: Backend réseau moderne pour Neutron, successeur d'OVS+Neutron agents.

**OVS (Open vSwitch)**
: Switch virtuel utilisé par Neutron pour la connectivité réseau des instances.

## P

**Placement**
: Service de gestion des ressources. Suit les ressources disponibles et les allocations.

**Port**
: Connexion réseau virtuelle d'une instance. A une adresse MAC et potentiellement une IP.

**Project (Tenant)**
: Conteneur de ressources dans OpenStack. Isolé des autres projets. Anciennement appelé "tenant".

**Provider Network**
: Réseau directement mappé sur un réseau physique (VLAN, flat). Contrairement aux self-service networks.

## Q

**Quota**
: Limites de ressources par projet (instances, vCPUs, volumes, etc.). Prévient la surconsommation.

**QEMU**
: Émulateur de machine virtuelle utilisé avec KVM.

## R

**RabbitMQ**
: Message broker utilisé pour la communication entre services OpenStack.

**Role**
: Ensemble de permissions dans Keystone. Associe un utilisateur à un projet avec des droits spécifiques.

**Router**
: Composant Neutron fournissant le routage entre réseaux et vers l'extérieur (SNAT, DNAT).

## S

**Scheduler**
: Composant décidant du placement des ressources (instances sur hyperviseurs, volumes sur backends).

**Security Group**
: Règles de firewall au niveau port appliquées aux instances. Filtre le trafic entrant/sortant.

**Self-Service Network**
: Réseau créé par les utilisateurs, isolé par VXLAN/GRE. Contrairement aux provider networks.

**Server Group**
: Groupe d'instances avec des règles d'affinité/anti-affinité.

**Snapshot**
: Image d'un disque (volume ou root disk) à un instant T. Permet les sauvegardes et la restauration.

**Swift**
: Service de stockage objet (Object Storage Service).

## T

**Tenant**
: Ancien terme pour Project. Conteneur de ressources isolé.

**Token**
: Jeton d'authentification temporaire émis par Keystone après authentification.

**TripleO**
: Projet "OpenStack on OpenStack" pour le déploiement d'overcloud depuis un undercloud.

## U

**User Data**
: Script ou cloud-config passé à une instance au démarrage via cloud-init.

## V

**VIP (Virtual IP)**
: Adresse IP virtuelle partagée entre plusieurs serveurs pour la haute disponibilité.

**Volume**
: Disque bloc persistant géré par Cinder, attachable aux instances.

**VXLAN**
: Protocole de tunneling utilisé pour les overlay networks dans Neutron.

## Z

**Zaqar**
: Service de messaging (Messaging Service). File de messages as a Service.

**Zun**
: Service de containers (Container Service). Exécute des containers sans orchestrateur.

---

## Acronymes Courants

| Acronyme | Signification |
|----------|---------------|
| AZ | Availability Zone |
| COA | Certified OpenStack Administrator |
| DHCP | Dynamic Host Configuration Protocol |
| FIP | Floating IP |
| HA | High Availability |
| IaaS | Infrastructure as a Service |
| KVM | Kernel-based Virtual Machine |
| LB | Load Balancer |
| NAT | Network Address Translation |
| RBAC | Role-Based Access Control |
| REST | Representational State Transfer |
| RPC | Remote Procedure Call |
| SG | Security Group |
| SNAT | Source NAT |
| DNAT | Destination NAT |
| VM | Virtual Machine |
| VPC | Virtual Private Cloud |

## Checkpoint

- [ ] Je comprends la différence entre Project, Domain, User et Role dans Keystone
- [ ] Je sais distinguer Block Storage (Cinder), Object Storage (Swift) et Ephemeral Disk
- [ ] Je connais la différence entre Floating IP, Port et Security Group dans Neutron
- [ ] Je maîtrise les termes Flavor, Instance, Image et Snapshot
- [ ] J'ai consulté les acronymes courants et peux les utiliser correctement

---

**Voir aussi**: [[openstack-learning/99-ressources/99-01-liens-documentation|99-01-liens-documentation]] | [[openstack-learning/99-ressources/99-06-faq|99-06-faq]]
