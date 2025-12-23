# Certifications OpenStack

## Introduction

Les certifications OpenStack valident les compétences techniques et sont valorisées par les employeurs. L'OpenInfra Foundation propose le programme Certified OpenStack Administrator (COA), la certification de référence pour les administrateurs OpenStack. D'autres certifications tierces existent également.

## Prérequis

Aucun - ressource consultable à tout moment

## Certified OpenStack Administrator (COA)

### Présentation
- **Organisme**: OpenInfra Foundation
- **Format**: Examen pratique en ligne
- **Durée**: 2.5 heures
- **Environnement**: Lab OpenStack réel
- **Prix**: ~$400 USD
- **Validité**: 3 ans

### Compétences Évaluées

| Domaine | Poids |
|---------|-------|
| Getting Started with OpenStack | 3% |
| Identity Management | 12% |
| Dashboard | 3% |
| Compute | 15% |
| Object Storage | 10% |
| Block Storage | 10% |
| Networking | 16% |
| Heat Orchestration | 8% |
| Troubleshooting | 13% |
| Image Management | 10% |

### Prérequis Recommandés
- 6-12 mois d'expérience OpenStack
- Connaissance de Linux administration
- Familiarité avec la CLI OpenStack
- Compréhension des concepts cloud

### Préparation

#### Ressources Officielles
- [COA Exam Guide](https://www.openstack.org/coa/)
- [Training Partners](https://www.openstack.org/marketplace/training/)

#### Environnement de Pratique
```bash
# Déployer un lab avec DevStack
git clone https://opendev.org/openstack/devstack
cd devstack
cp samples/local.conf local.conf
./stack.sh

# Ou avec Microstack (plus simple)
sudo snap install microstack --beta
sudo microstack init --auto
```

#### Domaines à Maîtriser

**Identity (Keystone)**
```bash
# Créer projet, utilisateur, rôle
openstack project create --domain default myproject
openstack user create --project myproject --password secret myuser
openstack role add --project myproject --user myuser member
```

**Compute (Nova)**
```bash
# Gérer instances, flavors, quotas
openstack server create --image cirros --flavor m1.small --network private test-vm
openstack flavor create --ram 2048 --disk 20 --vcpus 2 custom
openstack quota set --instances 50 myproject
```

**Network (Neutron)**
```bash
# Créer réseaux, routeurs, security groups
openstack network create private-net
openstack subnet create --network private-net --subnet-range 192.168.1.0/24 private-subnet
openstack router create main-router
openstack router add subnet main-router private-subnet
```

**Block Storage (Cinder)**
```bash
# Gérer volumes, snapshots
openstack volume create --size 10 data-vol
openstack volume snapshot create --volume data-vol snapshot1
openstack server add volume myvm data-vol
```

**Object Storage (Swift)**
```bash
# Gérer containers, objets
openstack container create mycontainer
openstack object create mycontainer myfile.txt
openstack object list mycontainer
```

**Orchestration (Heat)**
```yaml
# Template basique Heat
heat_template_version: 2018-08-31

resources:
  server:
    type: OS::Nova::Server
    properties:
      image: cirros
      flavor: m1.small
      networks:
        - network: private-net
```

### Conseils pour l'Examen

1. **Maîtriser la CLI**: L'examen est entièrement en ligne de commande
2. **Pratiquer les tâches courantes**: Création, modification, suppression de ressources
3. **Connaître les logs**: Savoir où chercher pour le troubleshooting
4. **Gérer le temps**: 2.5h pour ~20 tâches

### Après l'Examen
- Résultats sous 3 jours ouvrables
- Badge numérique Credly
- Inscription au répertoire des certifiés
- Accès au logo COA

## Autres Certifications

### Red Hat Certified Specialist in OpenStack Administration
- **Code**: EX210
- **Prérequis**: RHCSA recommandé
- **Focus**: Red Hat OpenStack Platform

### Mirantis Certified Administrator
- **Organisme**: Mirantis
- **Focus**: Mirantis OpenStack distributions

### Cloud Certifications Générales
Complémentaires à la COA:
- AWS Solutions Architect
- Google Cloud Professional
- Azure Administrator
- Kubernetes (CKA, CKAD)

## Parcours de Certification

```mermaid
graph TD
    START[Débutant] --> LINUX[Linux Basics<br>LPIC-1 / RHCSA]
    LINUX --> CLOUD[Cloud Concepts<br>CompTIA Cloud+]
    CLOUD --> COA[OpenStack COA]
    COA --> ADVANCED[Spécialisation]

    ADVANCED --> K8S[Kubernetes<br>CKA/CKAD]
    ADVANCED --> RHCSP[RHCSP OpenStack]
    ADVANCED --> DEVOPS[DevOps<br>Terraform/Ansible]
```

## Ressources de Formation

### Formations Officielles
- [OpenInfra Training Partners](https://www.openstack.org/marketplace/training/)
- [Red Hat Training](https://www.redhat.com/en/services/training/cl210-red-hat-openstack-administration-i)

### Cours en Ligne
- **edX**: Introduction to OpenStack (gratuit)
- **Linux Foundation**: OpenStack Administration
- **Udemy**: Divers cours OpenStack

### Labs en Ligne
- **Katacoda** (archived): Scénarios interactifs
- **DevStack**: Lab local
- **PackStack**: Déploiement rapide (CentOS/RHEL)

## Maintenir sa Certification

### Recertification COA
- Valide 3 ans
- Repasser l'examen avant expiration
- Ou prouver une activité continue (contributions, conférences)

### Développement Continu
- Participer aux meetups
- Contribuer au projet
- Présenter à des conférences
- Suivre les nouvelles releases

## ROI de la Certification

### Salaires Moyens (France)
| Rôle | Junior | Senior |
|------|--------|--------|
| Admin OpenStack | 40-50k€ | 55-70k€ |
| Cloud Architect | 50-65k€ | 70-90k€ |
| DevOps Engineer | 45-55k€ | 60-80k€ |

### Employabilité
- Demande croissante pour les clouds privés
- Secteurs: Banque, Télécom, Gouvernement, Recherche
- Complémentaire aux certifications public cloud

## Checkpoint

- [ ] Je connais le format et le contenu de l'examen COA (Certified OpenStack Administrator)
- [ ] J'ai évalué mon niveau actuel par rapport aux prérequis recommandés (6-12 mois d'expérience)
- [ ] J'ai consulté les domaines à maîtriser et identifié mes points faibles
- [ ] Je sais comment créer un environnement de pratique (DevStack ou Microstack)
- [ ] J'ai défini un plan de formation pour atteindre mes objectifs de certification

---

**Voir aussi**: [[openstack-learning/99-ressources/99-02-communaute|99-02-communaute]] | [[openstack-learning/99-ressources/99-04-outils-utiles|99-04-outils-utiles]]
