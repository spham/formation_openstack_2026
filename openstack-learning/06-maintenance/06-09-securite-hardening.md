# Sécurité et Hardening OpenStack

## Introduction

La sécurité d'une infrastructure OpenStack est multi-couches : sécurisation des APIs, isolation réseau des tenants, gestion des credentials, hardening des hôtes, et audit des accès. Un déploiement production nécessite une attention particulière à chaque couche pour prévenir les accès non autorisés, l'élévation de privilèges, et les fuites de données.

OpenStack fournit des mécanismes de sécurité natifs (RBAC, security groups, encryption) qu'il faut activer et configurer correctement. Au-delà, le hardening de l'infrastructure sous-jacente (OS, containers, réseau) est essentiel. Cette approche "defense in depth" minimise l'impact d'une compromission.

Cette documentation couvre les bonnes pratiques de sécurité pour OpenStack, les configurations de hardening recommandées, et les audits de sécurité à implémenter.

## Prérequis

- [[openstack-learning/02-deploiement/02-01-kolla-ansible-bases|Déploiement OpenStack complet et fonctionnel]]
- Compréhension des concepts de sécurité (TLS, RBAC, encryption)
- Connaissance de Linux hardening (iptables, SELinux, SSH)
- Notions de PKI et gestion de certificats

## Points à Apprendre

### [[RBAC et policies]]
### [[TLS et encryption]]
### [[Hardening hôtes]]
### [[Audit et logging]]
### [[Compliance]]

## Architecture Sécurité

```mermaid
graph TD
    subgraph "Périmètre"
        FW[Firewall]
        WAF[WAF]
    end

    subgraph "API Layer"
        TLS[TLS Termination]
        AUTH[Keystone Auth]
        RBAC[Policy RBAC]
    end

    subgraph "Network Security"
        SG[Security Groups]
        FW_RULES[FWaaS]
        ISOLATION[Tenant Isolation]
    end

    subgraph "Data Security"
        ENCRYPT_REST[Encryption at Rest]
        ENCRYPT_TRANSIT[Encryption in Transit]
        KEY_MGR[Barbican Key Manager]
    end

    subgraph "Host Security"
        SEL[SELinux/AppArmor]
        CONTAINER[Container Isolation]
        PATCH[Patch Management]
    end

    FW --> TLS --> AUTH --> RBAC
    RBAC --> SG --> ISOLATION
    RBAC --> ENCRYPT_REST --> KEY_MGR
```

## TLS et Encryption

### Configuration TLS Kolla-Ansible

```yaml
# /etc/kolla/globals.yml

# Activer TLS pour les APIs externes
kolla_enable_tls_external: "yes"
kolla_external_fqdn_cert: "/etc/kolla/certificates/haproxy.pem"

# TLS pour les APIs internes
kolla_enable_tls_internal: "yes"
kolla_internal_fqdn_cert: "/etc/kolla/certificates/haproxy-internal.pem"

# Backend TLS (entre HAProxy et services)
kolla_enable_tls_backend: "yes"

# Vérification des certificats
kolla_verify_tls_backend: "yes"
```

### Génération des Certificats

```bash
#!/bin/bash
# generate-certs.sh

DOMAIN="cloud.example.com"
CERT_DIR="/etc/kolla/certificates"

mkdir -p ${CERT_DIR}

# Générer CA
openssl genrsa -out ${CERT_DIR}/ca-key.pem 4096
openssl req -x509 -new -nodes -key ${CERT_DIR}/ca-key.pem \
    -sha256 -days 3650 -out ${CERT_DIR}/ca.pem \
    -subj "/CN=OpenStack CA"

# Générer le certificat HAProxy
cat > ${CERT_DIR}/openssl.cnf << EOF
[req]
distinguished_name = req_distinguished_name
x509_extensions = v3_req
prompt = no

[req_distinguished_name]
CN = ${DOMAIN}

[v3_req]
keyUsage = keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = ${DOMAIN}
DNS.2 = *.${DOMAIN}
IP.1 = 10.0.0.100
EOF

openssl genrsa -out ${CERT_DIR}/haproxy-key.pem 4096
openssl req -new -key ${CERT_DIR}/haproxy-key.pem \
    -out ${CERT_DIR}/haproxy.csr \
    -config ${CERT_DIR}/openssl.cnf

openssl x509 -req -in ${CERT_DIR}/haproxy.csr \
    -CA ${CERT_DIR}/ca.pem -CAkey ${CERT_DIR}/ca-key.pem \
    -CAcreateserial -out ${CERT_DIR}/haproxy-cert.pem \
    -days 365 -sha256 \
    -extensions v3_req -extfile ${CERT_DIR}/openssl.cnf

# Combiner pour HAProxy
cat ${CERT_DIR}/haproxy-cert.pem ${CERT_DIR}/haproxy-key.pem > ${CERT_DIR}/haproxy.pem
```

## RBAC et Policies

### Policy Files

```yaml
# /etc/kolla/config/keystone/policy.yaml

# Restreindre la création de projets aux admins
"identity:create_project": "role:admin"

# Empêcher les utilisateurs de lister tous les projets
"identity:list_projects": "role:admin or project_id:%(target.project.id)s"

# Restreindre la modification des rôles
"identity:create_role": "role:admin"
"identity:delete_role": "role:admin"
```

```yaml
# /etc/kolla/config/nova/policy.yaml

# Restreindre les actions d'administration
"os_compute_api:servers:create:forced_host": "role:admin"
"os_compute_api:servers:migrations:force_complete": "role:admin"
"os_compute_api:servers:migrations:delete": "role:admin"

# Empêcher l'injection de fichiers (sécurité)
"os_compute_api:servers:create:inject_file": "!"
```

### Configuration des Rôles

```bash
source /etc/kolla/admin-openrc.sh

# Créer des rôles personnalisés
openstack role create operator
openstack role create read-only

# Assigner des rôles
openstack role add --project production --user operator-user operator

# Lister les assignations
openstack role assignment list --project production
```

## Hardening des Hôtes

### Sysctl Recommandations

```bash
# /etc/sysctl.d/99-security.conf

# Désactiver IP forwarding sauf si nécessaire
net.ipv4.ip_forward = 0

# Protection contre les attaques SYN flood
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 2048
net.ipv4.tcp_synack_retries = 2

# Ignorer les ICMP redirects
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0

# Ignorer les broadcasts ICMP
net.ipv4.icmp_echo_ignore_broadcasts = 1

# Protection contre les IP spoofing
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Désactiver source routing
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

# Protection ASLR
kernel.randomize_va_space = 2

# Limiter les core dumps
fs.suid_dumpable = 0
```

### SSH Hardening

```bash
# /etc/ssh/sshd_config

# Désactiver root login
PermitRootLogin no

# Authentification par clé uniquement
PasswordAuthentication no
PubkeyAuthentication yes

# Désactiver les protocoles obsolètes
Protocol 2

# Limiter les utilisateurs
AllowGroups ssh-users admin

# Timeout
ClientAliveInterval 300
ClientAliveCountMax 2

# Algorithmes sécurisés
KexAlgorithms curve25519-sha256@libssh.org,ecdh-sha2-nistp521
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
```

### Firewall (iptables/nftables)

```bash
#!/bin/bash
# firewall-controller.sh

# Flush existing rules
iptables -F
iptables -X

# Default policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow loopback
iptables -A INPUT -i lo -j ACCEPT

# Allow established connections
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# SSH (restreindre aux IPs de management)
iptables -A INPUT -p tcp --dport 22 -s 10.0.0.0/24 -j ACCEPT

# OpenStack APIs (via VIP)
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT  # Keystone
iptables -A INPUT -p tcp --dport 8774 -j ACCEPT  # Nova
iptables -A INPUT -p tcp --dport 9292 -j ACCEPT  # Glance
iptables -A INPUT -p tcp --dport 9696 -j ACCEPT  # Neutron
iptables -A INPUT -p tcp --dport 8776 -j ACCEPT  # Cinder

# HAProxy stats (interne uniquement)
iptables -A INPUT -p tcp --dport 1984 -s 10.0.0.0/24 -j ACCEPT

# Cluster communication (interne)
iptables -A INPUT -p tcp --dport 3306 -s 10.0.0.0/24 -j ACCEPT  # MariaDB
iptables -A INPUT -p tcp --dport 4567 -s 10.0.0.0/24 -j ACCEPT  # Galera
iptables -A INPUT -p tcp --dport 5672 -s 10.0.0.0/24 -j ACCEPT  # RabbitMQ

# Save rules
iptables-save > /etc/iptables/rules.v4
```

## Audit et Logging

### Configuration Keystone Audit

```ini
# /etc/kolla/config/keystone/keystone.conf

[DEFAULT]
notification_driver = messagingv2
notification_topics = notifications

[audit]
audit_map_file = /etc/keystone/audit_api_map.json

# Dans keystone-paste.ini, ajouter audit middleware
```

### Centralisation des Logs de Sécurité

```yaml
# /etc/kolla/config/fluentd/filter-security.conf

<filter **>
  @type grep
  <regexp>
    key message
    pattern /(unauthorized|forbidden|authentication failure|invalid token)/i
  </regexp>
</filter>

<match security.**>
  @type elasticsearch
  host elasticsearch
  port 9200
  index_name security-logs
  type_name _doc
</match>
```

### Alertes de Sécurité

```yaml
# Prometheus alerting rules

groups:
  - name: security
    rules:
      - alert: HighAuthenticationFailures
        expr: sum(rate(keystone_auth_failures_total[5m])) > 10
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High authentication failure rate"

      - alert: UnauthorizedAPIAccess
        expr: sum(rate(openstack_api_requests_total{status="401"}[5m])) > 5
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Multiple unauthorized API access attempts"

      - alert: PrivilegedOperations
        expr: sum(rate(keystone_role_assignment_total{role="admin"}[1h])) > 5
        for: 0m
        labels:
          severity: info
        annotations:
          summary: "Multiple admin role assignments"
```

## Scan de Vulnérabilités

### Script de Sécurité Check

```bash
#!/bin/bash
# security-check.sh

echo "=== OpenStack Security Check ==="

# Vérifier TLS
echo ""
echo "=== TLS Configuration ==="
curl -sI https://keystone.example.com:5000/v3 | grep -i "strict-transport"
openssl s_client -connect keystone.example.com:5000 -servername keystone.example.com </dev/null 2>/dev/null | openssl x509 -noout -dates

# Vérifier les ports ouverts
echo ""
echo "=== Open Ports ==="
ss -tlnp | grep -E ":(5000|8774|9292|9696|8776)"

# Vérifier les certificats expirés
echo ""
echo "=== Certificate Expiry ==="
for cert in /etc/kolla/certificates/*.pem; do
    echo -n "${cert}: "
    openssl x509 -in ${cert} -noout -enddate 2>/dev/null || echo "Not a certificate"
done

# Vérifier les security groups par défaut
echo ""
echo "=== Default Security Group Rules ==="
source /etc/kolla/admin-openrc.sh
openstack security group rule list default

# Vérifier les utilisateurs admin
echo ""
echo "=== Admin Users ==="
openstack role assignment list --role admin --names

# Vérifier les tokens non expirés
echo ""
echo "=== Token Configuration ==="
grep -E "expiration|provider" /etc/kolla/config/keystone/keystone.conf 2>/dev/null || echo "Using defaults"
```

## Diagramme Defense in Depth

```mermaid
graph TD
    subgraph "Layer 1: Perimeter"
        A[Firewall]
        B[VPN]
        C[WAF]
    end

    subgraph "Layer 2: Network"
        D[Network Segmentation]
        E[Security Groups]
        F[Encryption in Transit]
    end

    subgraph "Layer 3: Application"
        G[Authentication]
        H[Authorization/RBAC]
        I[Input Validation]
    end

    subgraph "Layer 4: Data"
        J[Encryption at Rest]
        K[Key Management]
        L[Data Classification]
    end

    subgraph "Layer 5: Monitoring"
        M[Audit Logs]
        N[Intrusion Detection]
        O[SIEM]
    end

    A --> D --> G --> J --> M
    B --> E --> H --> K --> N
    C --> F --> I --> L --> O
```

## Checklist Sécurité

```markdown
## Infrastructure
- [ ] TLS activé pour toutes les APIs
- [ ] Certificats valides et non expirés
- [ ] Firewall configuré sur tous les nœuds
- [ ] SSH hardened (clés uniquement, pas de root)
- [ ] Patches de sécurité appliqués

## OpenStack
- [ ] Policies RBAC configurées
- [ ] Security groups par défaut restrictifs
- [ ] Quotas définis par projet
- [ ] Audit logging activé
- [ ] Tokens avec expiration courte

## Credentials
- [ ] Mots de passe forts générés
- [ ] Rotation des credentials planifiée
- [ ] Application credentials utilisés
- [ ] Secrets chiffrés (Barbican ou Vault)

## Monitoring
- [ ] Alertes de sécurité configurées
- [ ] Logs centralisés et retenus
- [ ] Scans de vulnérabilité réguliers
- [ ] Revue des accès périodique
```

## Erreurs Courantes

| Erreur | Risque | Solution |
|--------|--------|----------|
| TLS désactivé | Man-in-the-middle | Activer TLS |
| Policy permissive | Privilege escalation | Restreindre policies |
| Logs non centralisés | Forensics impossible | Configurer logging |
| Pas de rotation secrets | Compromission longue | Automatiser rotation |
| SG default ouvert | Exposition réseau | Restreindre default SG |

## Checkpoint

- [ ] J'ai activé TLS pour toutes les APIs OpenStack (externes et internes)
- [ ] J'ai configuré des policies RBAC restrictives pour limiter les accès
- [ ] J'ai effectué le hardening des hôtes (SSH, firewall, sysctl)
- [ ] J'ai mis en place l'audit logging et les alertes de sécurité
- [ ] J'ai effectué un scan de vulnérabilités et corrigé les problèmes critiques

## Ressources

- [OpenStack Security Guide](https://docs.openstack.org/security-guide/)
- [CIS OpenStack Benchmark](https://www.cisecurity.org/benchmark/openstack)
- [OWASP Cloud Security](https://owasp.org/www-project-cloud-security/)

## Automatisation

### Playbook Ansible - Hardening Sécurité

```yaml
---
# security-hardening.yml - Playbook de hardening sécurité OpenStack

- name: OpenStack Security Hardening
  hosts: all
  become: yes
  vars:
    enable_firewall: true
    enable_selinux: false  # Incompatible avec certains containers
    enable_fail2ban: true

  tasks:
    - name: Mise à jour système
      apt:
        update_cache: yes
        upgrade: dist
        autoremove: yes
        autoclean: yes

    - name: Installation des outils de sécurité
      apt:
        name:
          - fail2ban
          - aide
          - auditd
          - ufw
          - unattended-upgrades
        state: present

    - name: Configuration sysctl sécurité
      sysctl:
        name: "{{ item.key }}"
        value: "{{ item.value }}"
        state: present
        reload: yes
      loop:
        - { key: 'net.ipv4.tcp_syncookies', value: '1' }
        - { key: 'net.ipv4.conf.all.accept_redirects', value: '0' }
        - { key: 'net.ipv4.conf.default.accept_redirects', value: '0' }
        - { key: 'net.ipv4.conf.all.accept_source_route', value: '0' }
        - { key: 'net.ipv4.conf.default.accept_source_route', value: '0' }
        - { key: 'net.ipv4.icmp_echo_ignore_broadcasts', value: '1' }
        - { key: 'net.ipv4.conf.all.rp_filter', value: '1' }
        - { key: 'kernel.randomize_va_space', value: '2' }
        - { key: 'fs.suid_dumpable', value: '0' }

    - name: Configuration SSH hardening
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
        state: present
      loop:
        - { regexp: '^PermitRootLogin', line: 'PermitRootLogin no' }
        - { regexp: '^PasswordAuthentication', line: 'PasswordAuthentication no' }
        - { regexp: '^PubkeyAuthentication', line: 'PubkeyAuthentication yes' }
        - { regexp: '^Protocol', line: 'Protocol 2' }
        - { regexp: '^ClientAliveInterval', line: 'ClientAliveInterval 300' }
        - { regexp: '^ClientAliveCountMax', line: 'ClientAliveCountMax 2' }
      notify: restart sshd

    - name: Désactiver les services inutiles
      systemd:
        name: "{{ item }}"
        state: stopped
        enabled: no
      loop:
        - avahi-daemon
        - cups
      ignore_errors: yes

    - name: Configuration fail2ban
      copy:
        dest: /etc/fail2ban/jail.local
        content: |
          [DEFAULT]
          bantime = 3600
          findtime = 600
          maxretry = 3

          [sshd]
          enabled = true
          port = 22
          logpath = /var/log/auth.log

          [keystone-auth]
          enabled = true
          filter = keystone
          port = 5000
          logpath = /var/log/kolla/keystone/keystone.log
          maxretry = 5
      when: enable_fail2ban

    - name: Créer filtre fail2ban pour Keystone
      copy:
        dest: /etc/fail2ban/filter.d/keystone.conf
        content: |
          [Definition]
          failregex = .*Authorization failed.*from <HOST>
                      .*Invalid user.*from <HOST>
      when: enable_fail2ban

    - name: Démarrer fail2ban
      systemd:
        name: fail2ban
        state: started
        enabled: yes
      when: enable_fail2ban

    - name: Configuration UFW (firewall)
      block:
        - name: Autoriser SSH
          ufw:
            rule: allow
            port: '22'
            proto: tcp

        - name: Autoriser APIs OpenStack (controllers only)
          ufw:
            rule: allow
            port: "{{ item }}"
            proto: tcp
          loop:
            - '5000'   # Keystone
            - '8774'   # Nova
            - '9292'   # Glance
            - '9696'   # Neutron
            - '8776'   # Cinder
          when: "'control' in group_names"

        - name: Activer UFW
          ufw:
            state: enabled
            policy: deny
      when: enable_firewall

    - name: Configuration mises à jour automatiques
      copy:
        dest: /etc/apt/apt.conf.d/50unattended-upgrades
        content: |
          Unattended-Upgrade::Allowed-Origins {
              "${distro_id}:${distro_codename}-security";
          };
          Unattended-Upgrade::AutoFixInterruptedDpkg "true";
          Unattended-Upgrade::Remove-Unused-Dependencies "true";

    - name: Permissions fichiers sensibles
      file:
        path: "{{ item }}"
        mode: '0600'
        owner: root
        group: root
      loop:
        - /etc/kolla/passwords.yml
        - /etc/kolla/admin-openrc.sh
      ignore_errors: yes

    - name: Audit des permissions
      command: find /etc/kolla -type f -perm /go+w
      register: world_writable
      changed_when: false

    - name: Avertissement fichiers world-writable
      debug:
        msg: "WARNING: World-writable files found: {{ world_writable.stdout_lines }}"
      when: world_writable.stdout_lines | length > 0

  handlers:
    - name: restart sshd
      systemd:
        name: sshd
        state: restarted

- name: OpenStack Security Policies
  hosts: localhost
  tasks:
    - name: Vérifier les security groups par défaut
      shell: |
        source /etc/kolla/admin-openrc.sh
        openstack security group rule list default -f json
      register: default_sg

    - name: Avertissement si default SG trop permissif
      debug:
        msg: "WARNING: Default security group allows all traffic. Review and restrict."
      when: "'0.0.0.0/0' in default_sg.stdout"

    - name: Forcer l'expiration des tokens Keystone
      shell: |
        docker exec keystone crudini --set /etc/keystone/keystone.conf token expiration 3600
        docker restart keystone
      when: false  # Désactivé par défaut, activer si nécessaire
```

```bash
#!/bin/bash
# Wrapper pour exécuter le playbook de hardening

ansible-playbook /opt/playbooks/security-hardening.yml \
    -i /etc/kolla/inventory \
    -v \
    --extra-vars "enable_firewall=true enable_fail2ban=true"

echo "Security hardening completed!"
echo "Next steps:"
echo "  1. Review UFW rules: ufw status"
echo "  2. Review fail2ban status: fail2ban-client status"
echo "  3. Test SSH access before closing current session"
echo "  4. Review security group policies in OpenStack"
```

> **PRA** : Ce playbook automatise le hardening sécurité sur tous les nœuds OpenStack : SSH, firewall, fail2ban, sysctl, et permissions. Il permet de renforcer rapidement la sécurité après un déploiement ou lors d'un audit.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-10-disaster-recovery]]
