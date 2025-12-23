# Keystone - Service d'Identité

## Introduction

Keystone est le service d'identité d'OpenStack, souvent décrit comme le "gardien" de la plateforme. Il remplit trois fonctions essentielles : l'authentification (qui êtes-vous ?), l'autorisation (que pouvez-vous faire ?), et le catalogue de services (où sont les services ?). Tout appel à OpenStack passe d'abord par Keystone pour obtenir un token d'authentification.

Le modèle d'identité de Keystone repose sur plusieurs concepts clés : les domaines (conteneurs logiques pour organiser projets et utilisateurs), les projets (anciennement "tenants", représentant un espace isolé avec ses propres ressources), les utilisateurs, les groupes, et les rôles. Cette hiérarchie permet une gestion fine des permissions dans des environnements multi-tenant.

Keystone supporte plusieurs backends d'authentification : base de données locale (SQL), LDAP/Active Directory, et fédération d'identité (SAML, OpenID Connect). Pour un déploiement simple, le backend SQL suffit. Les tokens Fernet, chiffrés et sans état côté serveur, sont le format recommandé pour leur performance et sécurité.

## Prérequis

- [[01-concepts/01-01-architecture-openstack|Architecture OpenStack]] - Rôle de Keystone dans l'architecture
- [[01-concepts/01-02-api-rest-principes|API REST OpenStack]] - Authentification et tokens

## Points à Apprendre

### [[Domaines et projets]]
- Hiérarchie domain > project > user
- Projet admin vs projets tenant
- Quotas par projet

### [[Utilisateurs et groupes]]
- Création et gestion des utilisateurs
- Groupes et appartenance
- Service accounts

### [[Rôles et politiques]]
- Rôles prédéfinis (admin, member, reader)
- Fichiers policy.yaml
- RBAC personnalisé

### [[Tokens Keystone]]
- Formats Fernet vs JWT
- Durée de vie et révocation
- Scoped vs unscoped

### [[Catalogue de services]]
- Types de services
- Endpoints et régions
- Service discovery

## Architecture Keystone

```mermaid
graph TB
    subgraph "Clients"
        CLI[OpenStack CLI]
        SDK[Python SDK]
        TERRAFORM[Terraform]
    end

    subgraph "Keystone Service"
        API[Keystone API<br>:5000]

        subgraph "Backends"
            SQL[(SQL Backend<br>Users, Projects)]
            LDAP[(LDAP/AD<br>External Users)]
            FERNET[Fernet Keys<br>Token Encryption]
        end

        subgraph "Components"
            AUTH[Authentication]
            AUTHZ[Authorization]
            CATALOG[Service Catalog]
            TOKEN[Token Provider]
        end
    end

    subgraph "Services"
        NOVA[Nova]
        NEUTRON[Neutron]
        GLANCE[Glance]
        CINDER[Cinder]
    end

    CLI --> API
    SDK --> API
    TERRAFORM --> API

    API --> AUTH
    API --> AUTHZ
    API --> CATALOG
    API --> TOKEN

    AUTH --> SQL
    AUTH --> LDAP
    TOKEN --> FERNET

    NOVA -->|Validate Token| API
    NEUTRON -->|Validate Token| API
    GLANCE -->|Validate Token| API
    CINDER -->|Validate Token| API
```

## Hiérarchie des Ressources

```mermaid
graph TB
    subgraph "Domain: Default"
        subgraph "Project: admin"
            ADMIN_USER[User: admin<br>Role: admin]
        end

        subgraph "Project: production"
            PROD_USER1[User: devops1<br>Role: member]
            PROD_USER2[User: devops2<br>Role: member]
            PROD_ADMIN[User: prod-admin<br>Role: admin]
        end

        subgraph "Project: development"
            DEV_USER[User: developer1<br>Role: member]
        end
    end

    subgraph "Domain: external-company"
        subgraph "Project: client-a"
            EXT_USER[User: client-user<br>Role: member]
        end
    end
```

## Commandes de Gestion

### Domaines

```bash
# Lister les domaines
openstack domain list

# Créer un domaine
openstack domain create --description "Clients externes" external-clients

# Détails d'un domaine
openstack domain show Default
```

### Projets

```bash
# Lister les projets
openstack project list

# Créer un projet
openstack project create \
  --domain Default \
  --description "Environnement de production" \
  production

# Définir des quotas
openstack quota set \
  --cores 50 \
  --ram 102400 \
  --instances 20 \
  --volumes 50 \
  --gigabytes 1000 \
  production

# Voir les quotas
openstack quota show production
```

### Utilisateurs

```bash
# Lister les utilisateurs
openstack user list

# Créer un utilisateur
openstack user create \
  --domain Default \
  --project production \
  --password "SecurePassword123" \
  --email "devops@example.com" \
  --description "DevOps Engineer" \
  devops1

# Modifier un utilisateur
openstack user set --password "NewPassword456" devops1

# Désactiver un utilisateur
openstack user set --disable devops1

# Supprimer un utilisateur
openstack user delete devops1
```

### Groupes

```bash
# Créer un groupe
openstack group create --domain Default devops-team

# Ajouter des utilisateurs au groupe
openstack group add user devops-team devops1
openstack group add user devops-team devops2

# Lister les membres
openstack group contains user devops-team devops1
```

### Rôles

```bash
# Lister les rôles disponibles
openstack role list
# +----------------------------------+--------+
# | ID                               | Name   |
# +----------------------------------+--------+
# | xxx                              | admin  |
# | yyy                              | member |
# | zzz                              | reader |
# +----------------------------------+--------+

# Assigner un rôle à un utilisateur sur un projet
openstack role add \
  --project production \
  --user devops1 \
  member

# Assigner un rôle à un groupe
openstack role add \
  --project production \
  --group devops-team \
  member

# Vérifier les assignations
openstack role assignment list \
  --user devops1 \
  --project production
```

## Catalogue de Services

```bash
# Lister les services
openstack service list

# Lister les endpoints
openstack endpoint list

# Créer un service (rarement fait manuellement)
openstack service create \
  --name nova \
  --description "OpenStack Compute" \
  compute

# Créer un endpoint
openstack endpoint create \
  --region RegionOne \
  compute public https://nova.example.com:8774/v2.1
```

### Structure du Catalogue

```mermaid
graph TB
    subgraph "Service Catalog"
        subgraph "compute (Nova)"
            NOVA_PUB[public<br>https://nova:8774/v2.1]
            NOVA_INT[internal<br>https://nova-int:8774/v2.1]
            NOVA_ADM[admin<br>https://nova-adm:8774/v2.1]
        end

        subgraph "network (Neutron)"
            NEUTRON_PUB[public<br>https://neutron:9696/v2.0]
            NEUTRON_INT[internal<br>...]
        end

        subgraph "identity (Keystone)"
            KEY_PUB[public<br>https://keystone:5000/v3]
        end
    end
```

## Flux d'Authentification Détaillé

```mermaid
sequenceDiagram
    participant User
    participant Keystone
    participant SQL
    participant Fernet

    User->>Keystone: POST /v3/auth/tokens<br>(username, password, project)

    Keystone->>SQL: Vérifier credentials
    SQL-->>Keystone: User valide

    Keystone->>SQL: Vérifier appartenance projet
    SQL-->>Keystone: Projet OK

    Keystone->>SQL: Récupérer rôles
    SQL-->>Keystone: Roles: [member]

    Keystone->>Fernet: Générer token
    Note over Fernet: Encrypt(user_id, project_id,<br>roles, expires)
    Fernet-->>Keystone: Token chiffré

    Keystone-->>User: 201 Created<br>X-Subject-Token: gAAAAA...<br>Body: catalog, roles, expires_at
```

## Configuration clouds.yaml

```yaml
# ~/.config/openstack/clouds.yaml
clouds:
  # Connexion admin
  openstack-admin:
    auth:
      auth_url: https://keystone.example.com:5000/v3
      username: admin
      password: AdminPassword
      project_name: admin
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne
    interface: public
    identity_api_version: 3

  # Connexion projet production
  production:
    auth:
      auth_url: https://keystone.example.com:5000/v3
      username: devops1
      password: DevOpsPassword
      project_name: production
      user_domain_name: Default
      project_domain_name: Default
    region_name: RegionOne

# Utilisation:
# export OS_CLOUD=openstack-admin
# openstack server list
```

## Politiques RBAC

```yaml
# /etc/kolla/config/keystone/policy.yaml
# Exemple de politique personnalisée

# Seuls les admins peuvent créer des projets
"identity:create_project": "role:admin"

# Les membres peuvent voir leur projet
"identity:get_project": "role:admin or project_id:%(target.project.id)s"

# Politique personnalisée pour un rôle "operator"
"custom:manage_instances": "role:admin or role:operator"
```

## Erreurs Courantes à Éviter

| Erreur | Message | Solution |
|--------|---------|----------|
| Mauvais scope | "You are not authorized" | Vérifier project dans auth |
| Token expiré | "Token has expired" | Renouveler (1h par défaut) |
| Utilisateur désactivé | "Account disabled" | openstack user set --enable |
| Mauvais domaine | "User not found" | Spécifier --domain |
| Rôle non assigné | "Policy doesn't allow" | Assigner le rôle nécessaire |
| Endpoint manquant | "Service unavailable" | Vérifier endpoint list |

## Bonnes Pratiques

```mermaid
graph LR
    subgraph "À faire"
        A1[Utiliser des projets séparés]
        A2[Principe du moindre privilège]
        A3[Service accounts dédiés]
        A4[Rotation régulière des mots de passe]
    end

    subgraph "À éviter"
        B1[Partager le compte admin]
        B2[Tous les users en admin]
        B3[Mots de passe faibles]
        B4[Un seul projet pour tout]
    end
```

## Vérification de Santé

```bash
# Vérifier que Keystone répond
openstack token issue

# Vérifier le catalogue
openstack catalog list

# Vérifier les endpoints
openstack endpoint list --service identity

# Test d'authentification complet
openstack project list
```

## Ressources

- [Keystone Documentation](https://docs.openstack.org/keystone/latest/)
- [Identity API v3](https://docs.openstack.org/api-ref/identity/v3/)
- [Policy Configuration](https://docs.openstack.org/oslo.policy/latest/)
- [Fernet Tokens](https://docs.openstack.org/keystone/latest/admin/fernet-token-faq.html)

## Automatisation

### Script de vérification Keystone

```bash
#!/bin/bash
set -euo pipefail

echo "==> Vérification de Keystone (Identity)"

# Source credentials
source /etc/kolla/admin-openrc.sh

# Vérifier les domaines
echo ""
echo "1. Domaines disponibles:"
openstack domain list -f table
DOMAIN_COUNT=$(openstack domain list -f value | wc -l)
echo "✓ ${DOMAIN_COUNT} domaine(s) configuré(s)"

# Vérifier les projets
echo ""
echo "2. Projets configurés:"
openstack project list -f table
PROJECT_COUNT=$(openstack project list -f value | wc -l)
echo "✓ ${PROJECT_COUNT} projet(s) créé(s)"

# Vérifier les utilisateurs
echo ""
echo "3. Utilisateurs:"
openstack user list -f table
USER_COUNT=$(openstack user list -f value | wc -l)
echo "✓ ${USER_COUNT} utilisateur(s)"

# Vérifier les rôles
echo ""
echo "4. Rôles disponibles:"
openstack role list -f table

# Tester l'obtention d'un token
echo ""
echo "5. Test d'authentification (token):"
TOKEN_INFO=$(openstack token issue -f json)
EXPIRES=$(echo "$TOKEN_INFO" | jq -r '.expires')
echo "✓ Token obtenu, expire le: $EXPIRES"

# Vérifier le catalogue
echo ""
echo "6. Catalogue de services:"
openstack catalog list -f table

# Résumé
echo ""
echo "==> Vérification terminée"
echo "Keystone: ${DOMAIN_COUNT} domaine(s), ${PROJECT_COUNT} projet(s), ${USER_COUNT} utilisateur(s)"
```

> **Note** : Ce script vérifie que Keystone est correctement configuré en listant les domaines, projets, utilisateurs et rôles, puis teste l'authentification.

## Checkpoint

Avant de passer à la suite, vérifiez que vous :
- [ ] Je comprends la hiérarchie domaine > projet > utilisateur
- [ ] Je sais créer des utilisateurs, projets, et assigner des rôles
- [ ] Je connais la différence entre les rôles admin, member, et reader
- [ ] J'ai testé l'authentification via clouds.yaml
- [ ] Je comprends le fonctionnement des tokens Fernet et leur durée de vie

---

**Prochaine étape** : [[01-concepts/01-04-nova-compute|Nova - Service Compute]]
