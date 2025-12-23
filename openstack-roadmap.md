# Feuille de Route OpenStack - Devenir Opérationnel

> **Objectif** : Déployer, utiliser et maintenir une infrastructure OpenStack pour provisionner des VMs et clusters Kubernetes via Terraform/Ansible.
>
> **Contexte** : Déploiement sur serveur dédié Hetzner, profil DevOps/MLOps senior avec expertise Terraform, Ansible, GitLab CI/CD.
>
> **Version cible** : OpenStack 2025.1 Epoxy (stable) ou 2025.2 Flamingo

---

## Phase 0 : Infrastructure et Prérequis
*Durée estimée : 1-2 jours*

### Choix du serveur Hetzner
- [[openstack-learning/00-prerequis/00-01-choix-serveur-hetzner]] - Comparatif AX41/AX52/AX102, dimensionnement RAM/CPU/stockage
- [[openstack-learning/00-prerequis/00-02-configuration-reseau-hetzner]] - vSwitch, IP failover, sous-réseaux privés
- [[openstack-learning/00-prerequis/00-03-preparation-os-base]] - Ubuntu 22.04/24.04 LTS, partitionnement, LVM

### Prérequis techniques
- [[openstack-learning/00-prerequis/00-04-virtualisation-nested]] - Activation nested KVM si nécessaire
- [[openstack-learning/00-prerequis/00-05-docker-registry-local]] - Registry pour images Kolla (optionnel mais recommandé)

**Checkpoint** : Serveur prêt avec réseau configuré, SSH sécurisé, Docker installé.

---

## Phase 1 : Concepts Fondamentaux OpenStack
*Durée estimée : 2-3 jours*

### Architecture globale
- [[openstack-learning/01-concepts/01-01-architecture-openstack]] - Vue d'ensemble, interactions entre services
- [[openstack-learning/01-concepts/01-02-api-rest-principes]] - Endpoints, authentification, microversions

### Services core (à maîtriser absolument)
- [[openstack-learning/01-concepts/01-03-keystone-identite]] - Projets, utilisateurs, rôles, tokens, catalogue de services
- [[openstack-learning/01-concepts/01-04-nova-compute]] - Instances, flavors, hyperviseurs, scheduler
- [[openstack-learning/01-concepts/01-05-neutron-reseau]] - Réseaux, sous-réseaux, routeurs, security groups, floating IPs
- [[openstack-learning/01-concepts/01-06-glance-images]] - Formats d'images, upload, propriétés
- [[openstack-learning/01-concepts/01-07-cinder-volumes]] - Volumes persistants, backends (LVM, Ceph), snapshots

### Services complémentaires (à connaître)
- [[openstack-learning/01-concepts/01-08-horizon-dashboard]] - Interface web, customisation
- [[openstack-learning/01-concepts/01-09-placement-ressources]] - Inventaire des ressources, traits
- [[openstack-learning/01-concepts/01-10-heat-orchestration]] - Templates HOT, stacks (optionnel si Terraform)

**Checkpoint** : Capable d'expliquer le flux de création d'une VM avec réseau et volume.

---

## Phase 2 : Déploiement avec Kolla-Ansible
*Durée estimée : 3-5 jours*

### Préparation
- [[openstack-learning/02-deploiement/02-01-kolla-ansible-introduction]] - Philosophie, conteneurs Docker, structure du projet
- [[openstack-learning/02-deploiement/02-02-inventaire-all-in-one]] - Configuration pour déploiement mono-nœud
- [[openstack-learning/02-deploiement/02-03-globals-yml-configuration]] - Paramètres essentiels, choix des backends

### Déploiement initial
- [[openstack-learning/02-deploiement/02-04-bootstrap-servers]] - Préparation des hôtes cibles
- [[openstack-learning/02-deploiement/02-05-deploiement-premiere-fois]] - kolla-ansible deploy, résolution des erreurs courantes
- [[openstack-learning/02-deploiement/02-06-post-deploy-init]] - Script init-runonce, création réseau/flavor de base

### Configuration réseau
- [[openstack-learning/02-deploiement/02-07-neutron-openvswitch]] - Configuration OVS, bridges, provider networks
- [[openstack-learning/02-deploiement/02-08-floating-ip-setup]] - Pool d'IPs publiques, NAT, accès externe

### Validation
- [[openstack-learning/02-deploiement/02-09-verification-services]] - Healthchecks, logs, endpoints
- [[openstack-learning/02-deploiement/02-10-premiere-instance]] - Création manuelle via Horizon et CLI

**Checkpoint** : OpenStack fonctionnel, capable de créer une VM accessible depuis l'extérieur.

---

## Phase 3 : Utilisation Quotidienne
*Durée estimée : 2-3 jours*

### CLI OpenStack
- [[openstack-learning/03-utilisation/03-01-openstackclient-installation]] - Installation, clouds.yaml, autocomplétion
- [[openstack-learning/03-utilisation/03-02-commandes-essentielles]] - server, network, volume, image, flavor
- [[openstack-learning/03-utilisation/03-03-filtrage-formatage]] - Formats de sortie, jq, automatisation bash

### API et SDK
- [[openstack-learning/03-utilisation/03-04-api-rest-curl]] - Authentification, requêtes directes
- [[openstack-learning/03-utilisation/03-05-sdk-python-openstacksdk]] - Connexion, ressources, exemples pratiques

### Gestion des images
- [[openstack-learning/03-utilisation/03-06-images-cloud-init]] - Ubuntu, Debian, CentOS cloud images
- [[openstack-learning/03-utilisation/03-07-creation-images-custom]] - Packer + QEMU, personnalisation

**Checkpoint** : Autonome en CLI, capable de scripter des opérations courantes.

---

## Phase 4 : Infrastructure as Code avec Terraform
*Durée estimée : 3-4 jours*

### Provider OpenStack
- [[openstack-learning/04-terraform/04-01-terraform-provider-config]] - Configuration provider, authentification
- [[openstack-learning/04-terraform/04-02-ressources-compute]] - openstack_compute_instance_v2, metadata, user_data
- [[openstack-learning/04-terraform/04-03-ressources-reseau]] - Networks, subnets, routers, security groups, floating IPs
- [[openstack-learning/04-terraform/04-04-ressources-stockage]] - Volumes, attachments

### Patterns et modules
- [[openstack-learning/04-terraform/04-05-module-instance-standard]] - Module réutilisable pour VM standard
- [[openstack-learning/04-terraform/04-06-module-reseau-projet]] - Module pour setup réseau complet par projet
- [[openstack-learning/04-terraform/04-07-data-sources]] - Récupération d'infos existantes (images, flavors, networks)

### Intégration CI/CD
- [[openstack-learning/04-terraform/04-08-gitlab-ci-terraform]] - Pipeline de déploiement, state backend
- [[openstack-learning/04-terraform/04-09-secrets-management]] - Gestion des credentials OpenStack

**Checkpoint** : Capable de déployer une infrastructure complète via Terraform.

---

## Phase 5 : Provisioning Avancé
*Durée estimée : 3-5 jours*

### Ansible sur OpenStack
- [[openstack-learning/05-provisioning/05-01-ansible-avec-openstack]] - Configuration Ansible, modules OpenStack
- [[openstack-learning/05-provisioning/05-02-inventaire-dynamique]] - Plugin d'inventaire OpenStack
- [[openstack-learning/05-provisioning/05-03-modules-openstack-ansible]] - Modules openstack.cloud détaillés

### Provisioning avancé
- [[openstack-learning/05-provisioning/05-04-cloud-init-avance]] - Templates cloud-init, multi-part MIME
- [[openstack-learning/05-provisioning/05-05-packer-images-openstack]] - Création d'images avec Packer
- [[openstack-learning/05-provisioning/05-06-integration-terraform-ansible]] - Workflow combiné Terraform + Ansible

### CI/CD et Kubernetes
- [[openstack-learning/05-provisioning/05-07-gitlab-ci-provisioning]] - Pipeline complet de provisioning
- [[openstack-learning/05-provisioning/05-08-deploiement-kubernetes]] - Déploiement K8s via Kubespray

**Checkpoint** : Capable de déployer un cluster K8s complet de manière reproductible.

---

## Phase 6 : Maintenance et Opérations
*Durée estimée : 2-3 jours (ongoing)*

### Monitoring et Logging
- [[openstack-learning/06-maintenance/06-01-monitoring-prometheus]] - Prometheus, Grafana, exporters OpenStack
- [[openstack-learning/06-maintenance/06-02-logging-centralise]] - ELK/Loki, collecte logs services

### Maintenance courante
- [[openstack-learning/06-maintenance/06-03-backup-restoration]] - Backup base de données, volumes, configuration
- [[openstack-learning/06-maintenance/06-04-upgrade-openstack]] - Mises à jour et upgrades de version
- [[openstack-learning/06-maintenance/06-05-scaling-services]] - Extension compute nodes, scaling horizontal

### Troubleshooting
- [[openstack-learning/06-maintenance/06-06-troubleshooting-reseau]] - Debug Neutron, OVS, connectivité
- [[openstack-learning/06-maintenance/06-07-troubleshooting-compute]] - Debug Nova, scheduling, libvirt
- [[openstack-learning/06-maintenance/06-08-troubleshooting-stockage]] - Debug Cinder, LVM, Ceph

### Sécurité et DR
- [[openstack-learning/06-maintenance/06-09-securite-hardening]] - TLS, RBAC, hardening
- [[openstack-learning/06-maintenance/06-10-disaster-recovery]] - Plan de reprise, backup offsite
- [[openstack-learning/06-maintenance/06-11-documentation-runbooks]] - Documentation opérationnelle

**Checkpoint** : Capable de maintenir l'infrastructure en condition opérationnelle.

---

## Ressources Complémentaires

### Documentation officielle
- [OpenStack Docs 2025.2](https://docs.openstack.org/2025.2/)
- [Kolla-Ansible Docs](https://docs.openstack.org/kolla-ansible/latest/)
- [Terraform Provider OpenStack](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs)

### Ressources du projet
- [[openstack-learning/99-ressources/99-01-liens-documentation]] - Liens documentation officielle et API
- [[openstack-learning/99-ressources/99-02-communaute]] - Communauté, IRC, mailing lists, événements
- [[openstack-learning/99-ressources/99-03-certifications]] - Certification COA, préparation
- [[openstack-learning/99-ressources/99-04-outils-utiles]] - Outils par catégorie (déploiement, monitoring, IaC)
- [[openstack-learning/99-ressources/99-05-glossaire]] - Glossaire terminologie OpenStack
- [[openstack-learning/99-ressources/99-06-faq]] - Questions fréquentes et réponses

---

## Progression Suggérée

| Semaine | Phases | Objectif |
|---------|--------|----------|
| 1 | 0 + 1 | Comprendre l'architecture, serveur prêt |
| 2 | 2 | OpenStack déployé et fonctionnel |
| 3 | 3 + 4 | Maîtrise CLI + Terraform opérationnel |
| 4 | 5 | Clusters K8s déployables |
| Ongoing | 6 | Maintenance et amélioration continue |

---

## Notes Techniques

### Dimensionnement minimum recommandé (all-in-one)
- **CPU** : 8+ cores (16 recommandé)
- **RAM** : 32 GB minimum (64 GB recommandé)
- **Stockage** : 500 GB NVMe (SSD minimum)
- **Réseau** : 1 Gbps minimum

### Serveurs Hetzner recommandés
- **Lab/Dev** : AX41-NVMe (~45€/mois) - 64GB RAM, 6 cores, 2x512GB NVMe
- **Production light** : AX52 (~75€/mois) - 64GB RAM, 8 cores, 2x1TB NVMe
- **Production** : AX102 (~130€/mois) - 128GB RAM, 12 cores, 2x1.92TB NVMe

### Services OpenStack à activer (configuration minimale)
```yaml
# globals.yml - Services essentiels
enable_keystone: "yes"
enable_nova: "yes"
enable_neutron: "yes"
enable_glance: "yes"
enable_cinder: "yes"
enable_horizon: "yes"
enable_placement: "yes"

# Optionnels mais utiles
enable_heat: "no"  # Si tu utilises Terraform
enable_octavia: "no"  # LoadBalancer, utile pour K8s
enable_magnum: "no"  # Container orchestration natif
```
