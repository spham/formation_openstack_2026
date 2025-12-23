# Communauté OpenStack

## Introduction

La communauté OpenStack est l'une des plus grandes communautés open source au monde. Participer à cette communauté offre de nombreux avantages : support technique, networking professionnel, contribution au projet, et veille technologique. Cette page présente les différents canaux de communication et moyens de participation.

## Prérequis

Aucun - ressource consultable à tout moment

## Canaux de Communication

### IRC / Matrix
Les développeurs et opérateurs OpenStack communiquent principalement via IRC (maintenant bridgé vers Matrix).

| Channel | Sujet |
|---------|-------|
| #openstack | Discussion générale |
| #openstack-operators | Opérations et administration |
| #openstack-nova | Service Nova |
| #openstack-neutron | Service Neutron |
| #openstack-kolla | Kolla et Kolla-Ansible |
| #openstack-ansible | Projets Ansible OpenStack |

**Accès**:
- IRC: irc.oftc.net
- Matrix: https://matrix.to/#/#openstack:opendev.org

### Mailing Lists
- **openstack-discuss**: Discussion technique générale
  - Subscribe: http://lists.openstack.org/cgi-bin/mailman/listinfo/openstack-discuss
- **openstack-announce**: Annonces importantes
  - Subscribe: http://lists.openstack.org/cgi-bin/mailman/listinfo/openstack-announce

### Ask OpenStack
Forum de questions/réponses style StackOverflow
- https://ask.openstack.org/

### Discourse
Forum de discussion moderne
- https://discuss.openstack.org/

## Contribution

### Où Contribuer
- **OpenDev**: https://opendev.org/openstack
- **Gerrit** (Code Review): https://review.opendev.org/
- **StoryBoard** (Bug Tracking): https://storyboard.openstack.org/
- **Launchpad** (Legacy): https://launchpad.net/openstack

### Guide du Contributeur
- https://docs.openstack.org/contributors/

### Processus de Contribution
1. Créer un compte sur https://review.opendev.org/
2. Signer le CLA (Contributor License Agreement)
3. Configurer git-review
4. Soumettre des patches via Gerrit

```bash
# Configuration git-review
pip install git-review
git clone https://opendev.org/openstack/nova
cd nova
git review -s
```

## Événements

### OpenInfra Summit
- Principal événement de la communauté
- 2 fois par an
- https://openinfra.dev/summit/

### Project Team Gatherings (PTG)
- Réunions de développeurs par projet
- Focus sur le développement
- https://openinfra.dev/ptg/

### Meetups Locaux
- Groupes locaux dans de nombreuses villes
- https://www.meetup.com/topics/openstack/

### OpenInfra Days
- Événements régionaux
- https://openinfra.dev/days/

## Groupes de Travail

### Special Interest Groups (SIGs)
- **Large Scale SIG**: Déploiements à grande échelle
- **Self-healing SIG**: Auto-réparation et résilience
- **Edge Computing SIG**: Edge computing
- **Security SIG**: Sécurité

### User Groups
- https://groups.openstack.org/

## Ressources Communautaires

### Blogs Communautaires
- Planet OpenStack: https://planet.openstack.org/

### Twitter/X
- @OpenStack: https://twitter.com/OpenStack
- @OpenInfraDev: https://twitter.com/OpenInfraDev

### LinkedIn
- OpenStack Group: https://www.linkedin.com/groups/3239106/

### Reddit
- r/openstack: https://www.reddit.com/r/openstack/

## Devenir un Contributeur Actif

### Niveaux de Participation

```mermaid
graph LR
    USER[Utilisateur] --> CONTRIBUTOR[Contributeur]
    CONTRIBUTOR --> REVIEWER[Reviewer]
    REVIEWER --> CORE[Core Reviewer]
    CORE --> PTL[Project Team Lead]
```

### Comment Commencer
1. **Utiliser OpenStack**: Comprendre le produit
2. **Rapporter des bugs**: Premiers pas dans la contribution
3. **Documentation**: Contribuer à la doc (bon point d'entrée)
4. **Code**: Commencer par des "low-hanging fruit" bugs
5. **Reviews**: Participer aux code reviews

### Labels pour Débutants
- `good-first-bug`: Bugs adaptés aux débutants
- `documentation`: Amélioration de la documentation
- `low-hanging-fruit`: Corrections simples

## Calendrier Communautaire

- **Releases**: Tous les 6 mois (Mars et Octobre)
- **PTG**: 2 fois par an
- **Summit**: 2 fois par an
- **Bug Squash Days**: Réguliers

## Contacts Importants

### Gouvernance
- Technical Committee: https://governance.openstack.org/tc/
- User Committee: https://governance.openstack.org/uc/

### OpenInfra Foundation
- https://openinfra.dev/
- info@openinfra.dev

## Statistiques Communauté

- **Contributeurs**: 100,000+
- **Entreprises**: 500+
- **Pays**: 180+
- **Commits**: 500,000+

## Checkpoint

- [ ] J'ai créé un compte sur Ask OpenStack ou Discourse pour poser mes questions
- [ ] Je me suis inscrit à la mailing list openstack-announce pour les annonces importantes
- [ ] J'ai exploré les canaux IRC/Matrix pertinents pour mes besoins (#openstack, #openstack-kolla)
- [ ] J'ai consulté le calendrier des événements OpenStack et OpenInfra Days
- [ ] Je connais le processus de contribution via Gerrit si je souhaite contribuer

---

**Voir aussi**: [[openstack-learning/99-ressources/99-01-liens-documentation|99-01-liens-documentation]] | [[openstack-learning/99-ressources/99-03-certifications|99-03-certifications]]
