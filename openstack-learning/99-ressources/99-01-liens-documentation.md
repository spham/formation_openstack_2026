# Liens et Documentation OpenStack

## Introduction

La documentation officielle OpenStack est vaste et en constante évolution. Savoir où chercher l'information pertinente fait gagner un temps précieux. Cette page centralise les liens essentiels vers la documentation officielle, les guides d'administration, les références API, et les ressources communautaires.

## Prérequis

Aucun - ressource consultable à tout moment

## Documentation Officielle

### Portail Principal
- **OpenStack Docs**: https://docs.openstack.org/
- **Release Notes**: https://releases.openstack.org/
- **Security Advisories**: https://security.openstack.org/

### Par Service

| Service | Documentation | API Reference |
|---------|---------------|---------------|
| **Keystone** | [Admin Guide](https://docs.openstack.org/keystone/latest/admin/) | [API](https://docs.openstack.org/api-ref/identity/) |
| **Nova** | [Admin Guide](https://docs.openstack.org/nova/latest/admin/) | [API](https://docs.openstack.org/api-ref/compute/) |
| **Neutron** | [Admin Guide](https://docs.openstack.org/neutron/latest/admin/) | [API](https://docs.openstack.org/api-ref/network/) |
| **Cinder** | [Admin Guide](https://docs.openstack.org/cinder/latest/admin/) | [API](https://docs.openstack.org/api-ref/block-storage/) |
| **Glance** | [Admin Guide](https://docs.openstack.org/glance/latest/admin/) | [API](https://docs.openstack.org/api-ref/image/) |
| **Horizon** | [Admin Guide](https://docs.openstack.org/horizon/latest/admin/) | N/A |
| **Heat** | [User Guide](https://docs.openstack.org/heat/latest/) | [API](https://docs.openstack.org/api-ref/orchestration/) |
| **Placement** | [Admin Guide](https://docs.openstack.org/placement/latest/admin/) | [API](https://docs.openstack.org/api-ref/placement/) |
| **Octavia** | [Admin Guide](https://docs.openstack.org/octavia/latest/admin/) | [API](https://docs.openstack.org/api-ref/load-balancer/) |
| **Barbican** | [Admin Guide](https://docs.openstack.org/barbican/latest/admin/) | [API](https://docs.openstack.org/api-ref/key-manager/) |

### Guides Transversaux
- [Installation Guide](https://docs.openstack.org/install-guide/)
- [Admin Guide](https://docs.openstack.org/admin-guide/)
- [Operations Guide](https://docs.openstack.org/operations-guide/)
- [Security Guide](https://docs.openstack.org/security-guide/)
- [High Availability Guide](https://docs.openstack.org/ha-guide/)
- [Architecture Design Guide](https://docs.openstack.org/arch-design/)

## Kolla-Ansible

- **Documentation**: https://docs.openstack.org/kolla-ansible/latest/
- **Quick Start**: https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html
- **Configuration Reference**: https://docs.openstack.org/kolla-ansible/latest/reference/
- **GitHub**: https://github.com/openstack/kolla-ansible

### Guides Kolla Essentiels
- [All-in-One Deployment](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)
- [Multinode Deployment](https://docs.openstack.org/kolla-ansible/latest/user/multinode.html)
- [Production Best Practices](https://docs.openstack.org/kolla-ansible/latest/user/production.html)
- [Upgrade Procedure](https://docs.openstack.org/kolla-ansible/latest/user/operating-kolla.html)

## SDK et Clients

### Python SDK
- **openstacksdk**: https://docs.openstack.org/openstacksdk/latest/
- **Examples**: https://docs.openstack.org/openstacksdk/latest/user/examples.html

### CLI
- **python-openstackclient**: https://docs.openstack.org/python-openstackclient/latest/
- **Command Reference**: https://docs.openstack.org/python-openstackclient/latest/cli/command-list.html

### Terraform
- **Terraform Provider**: https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs
- **GitHub**: https://github.com/terraform-provider-openstack/terraform-provider-openstack

### Ansible
- **openstack.cloud Collection**: https://docs.ansible.com/ansible/latest/collections/openstack/cloud/index.html
- **Galaxy**: https://galaxy.ansible.com/openstack/cloud

## Blogs et Articles

### Blogs Officiels
- **OpenStack Blog**: https://www.openstack.org/blog/
- **Superuser Magazine**: https://superuser.openstack.org/

### Blogs Techniques
- **RDO Project**: https://blogs.rdoproject.org/
- **Mirantis Blog**: https://www.mirantis.com/blog/
- **Red Hat OpenStack**: https://www.redhat.com/en/blog/channel/red-hat-openstack-platform

## Vidéos et Présentations

### Chaînes YouTube
- **OpenStack Foundation**: https://www.youtube.com/openstack
- **OpenInfra Foundation**: https://www.youtube.com/c/OpenInfraFoundation

### Conférences
- **OpenInfra Summit**: https://openinfra.dev/summit/
- **Previous Summits**: https://www.openstack.org/videos/

## Livres

### Recommandés
- "OpenStack in Action" - Cody Bumgardner
- "OpenStack Cloud Computing Cookbook" - Kevin Jackson
- "Learning OpenStack Networking" - James Denton
- "Mastering OpenStack" - Omar Khedher

## Référence Rapide

### Versions OpenStack
| Release | Date | Status |
|---------|------|--------|
| 2024.2 (Dalmatian) | Oct 2024 | Current |
| 2024.1 (Caracal) | Apr 2024 | Maintained |
| 2023.2 (Bobcat) | Oct 2023 | Maintained |
| 2023.1 (Antelope) | Mar 2023 | Extended |

### Ports Standards

| Service | Port |
|---------|------|
| Keystone | 5000 |
| Nova API | 8774 |
| Glance | 9292 |
| Neutron | 9696 |
| Cinder | 8776 |
| Horizon | 80/443 |
| Placement | 8778 |
| Heat | 8004 |

## Outils en Ligne

- **API Explorer**: https://developer.openstack.org/
- **Service Types Authority**: https://service-types.openstack.org/
- **Releases Calendar**: https://releases.openstack.org/schedule.html

## Checkpoint

- [ ] J'ai mis en favoris les liens de documentation officielle OpenStack
- [ ] Je connais la différence entre Admin Guide, Operations Guide et Security Guide
- [ ] J'ai exploré la documentation Kolla-Ansible et son Quick Start
- [ ] Je sais où trouver les références API pour chaque service
- [ ] J'ai consulté le calendrier des releases et les notes de version

---

**Voir aussi**: [[openstack-learning/99-ressources/99-02-communaute|99-02-communaute]] | [[openstack-learning/99-ressources/99-04-outils-utiles|99-04-outils-utiles]]
