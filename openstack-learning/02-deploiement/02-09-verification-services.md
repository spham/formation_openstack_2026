# Vérification des Services OpenStack

## Introduction

Après le déploiement, il est crucial de vérifier que tous les services OpenStack fonctionnent correctement avant de commencer à l'utiliser en production. Cette phase de validation permet de détecter les problèmes de configuration, les services défaillants, et les erreurs de connectivité qui pourraient causer des problèmes ultérieurs.

La vérification comprend plusieurs niveaux : l'état des conteneurs Docker, les endpoints des services, la communication inter-services, et les healthchecks fonctionnels. Un déploiement peut paraître réussi (tous les conteneurs running) mais avoir des problèmes subtils de configuration qui n'apparaîtront que lors de l'utilisation.

Cette documentation fournit une checklist complète et des scripts de validation pour s'assurer que votre OpenStack est vraiment opérationnel.

## Prérequis

Avant de commencer ce module, vous devez avoir :

- Terminé le module [[openstack-learning/02-deploiement/02-05-deploiement-premiere-fois|Premier déploiement]]
- Un déploiement OpenStack complet avec tous les conteneurs running
- Les credentials admin configurés (`/etc/kolla/admin-openrc.sh`)
- Accès au CLI OpenStack et aux commandes Docker

## Points à Apprendre

### [[État des conteneurs]]
- Docker ps et status
- Logs et healthchecks
- Redémarrage et recovery

### [[Endpoints et API]]
- Catalogue de services
- Test des endpoints
- Authentification

### [[Services compute et network]]
- Nova compute services
- Neutron agents
- Scheduler et placement

### [[Healthchecks avancés]]
- Tests fonctionnels
- Métriques
- Monitoring

## Checklist de Vérification

```mermaid
flowchart TD
    A[Démarrer Vérification] --> B[Conteneurs Docker]
    B --> C{Tous running ?}

    C -->|Non| D[Analyser logs]
    C -->|Oui| E[Services Keystone]

    D --> D1[docker logs <container>]
    D --> D2[Redémarrer si nécessaire]
    D2 --> B

    E --> F{Token OK ?}
    F -->|Non| G[Vérifier Keystone config]
    F -->|Oui| H[Endpoints]

    H --> I{Tous listés ?}
    I -->|Non| J[Vérifier catalogue]
    I -->|Oui| K[Services Compute]

    K --> L{Nova services up ?}
    L -->|Non| M[Vérifier nova-compute]
    L -->|Oui| N[Services Network]

    N --> O{Agents up ?}
    O -->|Non| P[Vérifier Neutron]
    O -->|Oui| Q[Test Fonctionnel]

    Q --> R{Instance créable ?}
    R -->|Non| S[Debug création]
    R -->|Oui| T[✅ OpenStack OK]
```

## 1. Vérification des Conteneurs

```bash
# Lister tous les conteneurs Kolla
docker ps -a --filter "label=kolla_service" --format "table {{.Names}}\t{{.Status}}\t{{.RunningFor}}"

# Conteneurs qui ne sont pas "Up"
docker ps -a --filter "label=kolla_service" --filter "status=exited" --format "{{.Names}}"

# Healthchecks
docker ps --format "{{.Names}}\t{{.Status}}" | grep -v healthy

# Conteneurs en restart loop
docker ps --filter "label=kolla_service" --format "{{.Names}}\t{{.Status}}" | grep -i restart
```

### Conteneurs Attendus (All-in-One)

```bash
# Liste minimale des conteneurs qui doivent être "Up"
EXPECTED_CONTAINERS=(
  "mariadb"
  "rabbitmq"
  "memcached"
  "keystone"
  "keystone_fernet"
  "glance_api"
  "placement_api"
  "nova_api"
  "nova_conductor"
  "nova_scheduler"
  "nova_novncproxy"
  "nova_compute"
  "nova_libvirt"
  "neutron_server"
  "neutron_openvswitch_agent"
  "neutron_l3_agent"
  "neutron_dhcp_agent"
  "neutron_metadata_agent"
  "openvswitch_db"
  "openvswitch_vswitchd"
  "cinder_api"
  "cinder_scheduler"
  "cinder_volume"
  "horizon"
)

echo "=== Vérification des conteneurs ==="
for container in "${EXPECTED_CONTAINERS[@]}"; do
    status=$(docker inspect -f '{{.State.Status}}' $container 2>/dev/null)
    if [ "$status" == "running" ]; then
        echo "✅ $container: running"
    else
        echo "❌ $container: $status"
    fi
done
```

## 2. Vérification des Services Keystone

```bash
source /etc/kolla/admin-openrc.sh

# Test d'authentification
echo "=== Test authentification ==="
openstack token issue

# Catalogue de services
echo -e "\n=== Catalogue de services ==="
openstack catalog list

# Endpoints
echo -e "\n=== Endpoints ==="
openstack endpoint list --interface public -f table -c "Service Name" -c "URL"
```

### Test API Direct

```bash
# Test direct de l'API Keystone
curl -s http://localhost:5000/v3/ | jq .

# Test avec token
TOKEN=$(openstack token issue -f value -c id)
curl -s -H "X-Auth-Token: $TOKEN" http://localhost:5000/v3/projects | jq .
```

## 3. Vérification Nova

```bash
# Services compute
echo "=== Services Nova ==="
openstack compute service list

# État attendu: tous les services "up" et "enabled"

# Vérifier le scheduler
openstack compute service list --service nova-scheduler

# Vérifier les hyperviseurs
openstack hypervisor list
openstack hypervisor show $(hostname)
```

### Test Placement

```bash
# Resource providers
echo -e "\n=== Resource Providers ==="
openstack resource provider list

# Inventaire
PROVIDER_UUID=$(openstack resource provider list -f value -c uuid | head -1)
openstack resource provider inventory list $PROVIDER_UUID

# Traits
openstack resource provider trait list $PROVIDER_UUID
```

## 4. Vérification Neutron

```bash
# Agents Neutron
echo "=== Agents Neutron ==="
openstack network agent list

# Agents attendus (all-in-one):
# - Open vSwitch agent
# - DHCP agent
# - L3 agent
# - Metadata agent

# Détails d'un agent
openstack network agent show <agent-id>
```

### Test OVS

```bash
# Bridges OVS
echo -e "\n=== OVS Bridges ==="
ovs-vsctl show

# Ports
echo -e "\n=== Ports br-int ==="
ovs-vsctl list-ports br-int
```

## 5. Vérification Cinder

```bash
# Services Cinder
echo "=== Services Cinder ==="
openstack volume service list

# Backends disponibles
openstack volume backend pool list

# Test création volume (si VG existe)
openstack volume create --size 1 test-vol
openstack volume list
openstack volume delete test-vol
```

## 6. Test Fonctionnel Complet

```bash
#!/bin/bash
# full-functional-test.sh

source /etc/kolla/admin-openrc.sh

echo "=== Test Fonctionnel OpenStack ==="

# Variables
TEST_IMAGE="cirros-test"
TEST_FLAVOR="m1.tiny"
TEST_NET="private-net"
TEST_INSTANCE="functional-test-vm"

cleanup() {
    echo "[Cleanup] Suppression des ressources de test..."
    openstack server delete $TEST_INSTANCE --wait 2>/dev/null
    openstack floating ip delete $FLOAT_IP 2>/dev/null
    openstack image delete $TEST_IMAGE 2>/dev/null
}
trap cleanup EXIT

# 1. Image
echo -e "\n[1/6] Test Image (Glance)"
if ! openstack image show $TEST_IMAGE &>/dev/null; then
    wget -q -O /tmp/cirros.img https://download.cirros-cloud.net/0.6.2/cirros-0.6.2-x86_64-disk.img
    openstack image create --file /tmp/cirros.img --disk-format qcow2 --container-format bare $TEST_IMAGE
fi
openstack image show $TEST_IMAGE -c status
echo "✅ Glance OK"

# 2. Flavor
echo -e "\n[2/6] Test Flavor (Nova)"
openstack flavor show $TEST_FLAVOR &>/dev/null || openstack flavor create --vcpus 1 --ram 512 --disk 1 $TEST_FLAVOR
openstack flavor show $TEST_FLAVOR -c name
echo "✅ Flavor OK"

# 3. Network
echo -e "\n[3/6] Test Network (Neutron)"
openstack network show $TEST_NET -c status
openstack router list
echo "✅ Neutron OK"

# 4. Instance
echo -e "\n[4/6] Test Instance (Nova)"
openstack server create \
    --image $TEST_IMAGE \
    --flavor $TEST_FLAVOR \
    --network $TEST_NET \
    --wait \
    $TEST_INSTANCE

STATUS=$(openstack server show $TEST_INSTANCE -f value -c status)
if [ "$STATUS" != "ACTIVE" ]; then
    echo "❌ Instance non ACTIVE: $STATUS"
    openstack server show $TEST_INSTANCE -c fault
    exit 1
fi
echo "✅ Instance créée: $STATUS"

# 5. Floating IP
echo -e "\n[5/6] Test Floating IP"
FLOAT_IP=$(openstack floating ip create external-net -f value -c floating_ip_address)
openstack server add floating ip $TEST_INSTANCE $FLOAT_IP
echo "Floating IP: $FLOAT_IP"
echo "✅ Floating IP associée"

# 6. Connectivité
echo -e "\n[6/6] Test Connectivité"
sleep 10  # Attendre propagation
ping -c 3 $FLOAT_IP && echo "✅ Ping OK" || echo "⚠️  Ping échoué (peut être normal avec security groups)"

echo -e "\n=== Test Fonctionnel Terminé ==="
echo "Instance: $TEST_INSTANCE"
echo "Floating IP: $FLOAT_IP"
echo "Console: openstack console url show $TEST_INSTANCE"
```

## 7. Script de Validation Complet

```bash
#!/bin/bash
# validate-openstack.sh

source /etc/kolla/admin-openrc.sh

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

pass() { echo -e "${GREEN}✅ $1${NC}"; }
fail() { echo -e "${RED}❌ $1${NC}"; }
warn() { echo -e "${YELLOW}⚠️  $1${NC}"; }

echo "╔════════════════════════════════════════╗"
echo "║   Validation OpenStack Deployment      ║"
echo "╚════════════════════════════════════════╝"

# 1. Conteneurs
echo -e "\n[1] Conteneurs Docker"
TOTAL=$(docker ps -q --filter "label=kolla_service" | wc -l)
RUNNING=$(docker ps -q --filter "label=kolla_service" --filter "status=running" | wc -l)
if [ $TOTAL -eq $RUNNING ]; then
    pass "Tous les conteneurs running ($RUNNING/$TOTAL)"
else
    fail "Conteneurs non running: $((TOTAL-RUNNING))/$TOTAL"
fi

# 2. Authentification
echo -e "\n[2] Authentification Keystone"
if openstack token issue &>/dev/null; then
    pass "Token émis avec succès"
else
    fail "Échec émission token"
fi

# 3. Services
echo -e "\n[3] Services enregistrés"
SERVICES=$(openstack service list -f value -c Name | wc -l)
if [ $SERVICES -ge 6 ]; then
    pass "$SERVICES services enregistrés"
else
    warn "Seulement $SERVICES services"
fi

# 4. Compute
echo -e "\n[4] Services Compute (Nova)"
COMPUTE_UP=$(openstack compute service list -f value -c State | grep -c "up")
COMPUTE_TOTAL=$(openstack compute service list -f value | wc -l)
if [ $COMPUTE_UP -eq $COMPUTE_TOTAL ]; then
    pass "Tous les services up ($COMPUTE_UP/$COMPUTE_TOTAL)"
else
    fail "Services down: $((COMPUTE_TOTAL-COMPUTE_UP))/$COMPUTE_TOTAL"
fi

# 5. Network
echo -e "\n[5] Agents Neutron"
AGENTS_UP=$(openstack network agent list -f value -c Alive | grep -c ":-)")
AGENTS_TOTAL=$(openstack network agent list -f value | wc -l)
if [ $AGENTS_UP -eq $AGENTS_TOTAL ]; then
    pass "Tous les agents up ($AGENTS_UP/$AGENTS_TOTAL)"
else
    fail "Agents down: $((AGENTS_TOTAL-AGENTS_UP))/$AGENTS_TOTAL"
fi

# 6. Placement
echo -e "\n[6] Resource Providers (Placement)"
RP_COUNT=$(openstack resource provider list -f value | wc -l)
if [ $RP_COUNT -ge 1 ]; then
    pass "$RP_COUNT resource provider(s)"
else
    fail "Aucun resource provider"
fi

# 7. Cinder
echo -e "\n[7] Services Cinder"
CINDER_UP=$(openstack volume service list -f value -c State | grep -c "up")
CINDER_TOTAL=$(openstack volume service list -f value | wc -l)
if [ $CINDER_UP -eq $CINDER_TOTAL ]; then
    pass "Tous les services up ($CINDER_UP/$CINDER_TOTAL)"
else
    warn "Services down: $((CINDER_TOTAL-CINDER_UP))/$CINDER_TOTAL"
fi

# 8. Horizon
echo -e "\n[8] Dashboard Horizon"
VIP=$(grep kolla_internal_vip_address /etc/kolla/globals.yml | awk '{print $2}' | tr -d '"')
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://${VIP}/ 2>/dev/null)
if [ "$HTTP_CODE" == "200" ] || [ "$HTTP_CODE" == "302" ]; then
    pass "Horizon accessible (HTTP $HTTP_CODE)"
else
    fail "Horizon non accessible (HTTP $HTTP_CODE)"
fi

echo -e "\n╔════════════════════════════════════════╗"
echo "║         Validation Terminée            ║"
echo "╚════════════════════════════════════════╝"
```

## Erreurs Courantes à Éviter

| Service | Symptôme | Vérification | Solution |
|---------|----------|--------------|----------|
| Keystone | 401 Unauthorized | docker logs keystone | Vérifier credentials, Fernet keys |
| Nova | No valid host | compute service list | Vérifier Placement, resources |
| Neutron | Agents XXX | network agent list | Redémarrer agents |
| Cinder | Service down | volume service list | Vérifier VG, driver |
| Horizon | 500 Error | docker logs horizon | Vérifier memcached, keystone |

## Ressources

- [OpenStack Health Check](https://docs.openstack.org/operations-guide/ops-maintenance-determine-cloud-health.html)
- [Kolla-Ansible Troubleshooting](https://docs.openstack.org/kolla-ansible/latest/user/troubleshooting.html)
- [OpenStack Service Status](https://docs.openstack.org/api-ref/)

## Automatisation

### Script Healthcheck Complet Tous Services

```bash
#!/bin/bash
# healthcheck-all-services.sh
set -euo pipefail

source /etc/kolla/admin-openrc.sh 2>/dev/null || {
    echo "❌ Impossible de charger admin-openrc.sh"
    exit 1
}

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

pass() { echo -e "${GREEN}✅ $1${NC}"; }
fail() { echo -e "${RED}❌ $1${NC}"; }
warn() { echo -e "${YELLOW}⚠️  $1${NC}"; }

echo "╔════════════════════════════════════════╗"
echo "║   OpenStack Healthcheck Complet         ║"
echo "╚════════════════════════════════════════╝"

SCORE=0
TOTAL=0

# 1. Conteneurs
echo -e "\n[1/10] Conteneurs Docker"
((TOTAL++))
CONT_TOTAL=$(docker ps -q --filter "label=kolla_service" | wc -l)
CONT_RUN=$(docker ps -q --filter "label=kolla_service" --filter "status=running" | wc -l)
if [ "$CONT_TOTAL" -eq "$CONT_RUN" ] && [ "$CONT_RUN" -gt 20 ]; then
    pass "Tous les conteneurs running ($CONT_RUN/$CONT_TOTAL)"
    ((SCORE++))
else
    fail "Conteneurs problématiques: $((CONT_TOTAL-CONT_RUN))/$CONT_TOTAL"
fi

# 2. Keystone
echo -e "\n[2/10] Keystone (Identity)"
((TOTAL++))
if openstack token issue &>/dev/null; then
    TOKEN_EXPIRES=$(openstack token issue -f value -c expires)
    pass "Token émis (expire: $TOKEN_EXPIRES)"
    ((SCORE++))
else
    fail "Échec émission token"
fi

# 3. Catalogue
echo -e "\n[3/10] Catalogue de services"
((TOTAL++))
SERVICES=$(openstack service list -f value | wc -l)
if [ "$SERVICES" -ge 6 ]; then
    pass "$SERVICES services enregistrés"
    ((SCORE++))
else
    warn "Seulement $SERVICES services (minimum attendu: 6)"
fi

# 4. Nova
echo -e "\n[4/10] Nova (Compute)"
((TOTAL++))
NOVA_UP=$(openstack compute service list -f value -c State 2>/dev/null | grep -c "up" || echo 0)
NOVA_TOTAL=$(openstack compute service list -f value 2>/dev/null | wc -l)
if [ "$NOVA_UP" -eq "$NOVA_TOTAL" ] && [ "$NOVA_TOTAL" -gt 0 ]; then
    pass "Tous les services up ($NOVA_UP/$NOVA_TOTAL)"
    ((SCORE++))
else
    fail "Services down: $((NOVA_TOTAL-NOVA_UP))/$NOVA_TOTAL"
fi

# 5. Neutron
echo -e "\n[5/10] Neutron (Network)"
((TOTAL++))
NEUTRON_UP=$(openstack network agent list -f value -c Alive 2>/dev/null | grep -c ":-)" || echo 0)
NEUTRON_TOTAL=$(openstack network agent list -f value 2>/dev/null | wc -l)
if [ "$NEUTRON_UP" -eq "$NEUTRON_TOTAL" ] && [ "$NEUTRON_TOTAL" -gt 0 ]; then
    pass "Tous les agents up ($NEUTRON_UP/$NEUTRON_TOTAL)"
    ((SCORE++))
else
    fail "Agents down: $((NEUTRON_TOTAL-NEUTRON_UP))/$NEUTRON_TOTAL"
fi

# 6. Placement
echo -e "\n[6/10] Placement"
((TOTAL++))
RP_COUNT=$(openstack resource provider list -f value 2>/dev/null | wc -l)
if [ "$RP_COUNT" -ge 1 ]; then
    pass "$RP_COUNT resource provider(s)"
    ((SCORE++))
else
    fail "Aucun resource provider"
fi

# 7. Glance
echo -e "\n[7/10] Glance (Image)"
((TOTAL++))
if openstack image list &>/dev/null; then
    IMG_COUNT=$(openstack image list -f value | wc -l)
    pass "API fonctionnelle ($IMG_COUNT image(s))"
    ((SCORE++))
else
    fail "API Glance non accessible"
fi

# 8. Cinder
echo -e "\n[8/10] Cinder (Volume)"
((TOTAL++))
CINDER_UP=$(openstack volume service list -f value -c State 2>/dev/null | grep -c "up" || echo 0)
CINDER_TOTAL=$(openstack volume service list -f value 2>/dev/null | wc -l)
if [ "$CINDER_TOTAL" -eq 0 ]; then
    warn "Cinder non activé"
elif [ "$CINDER_UP" -eq "$CINDER_TOTAL" ]; then
    pass "Tous les services up ($CINDER_UP/$CINDER_TOTAL)"
    ((SCORE++))
else
    fail "Services down: $((CINDER_TOTAL-CINDER_UP))/$CINDER_TOTAL"
fi

# 9. Horizon
echo -e "\n[9/10] Horizon (Dashboard)"
((TOTAL++))
VIP=$(grep kolla_internal_vip_address /etc/kolla/globals.yml 2>/dev/null | awk '{print $2}' | tr -d '"' || echo "localhost")
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "http://${VIP}/" 2>/dev/null || echo "000")
if [ "$HTTP_CODE" == "200" ] || [ "$HTTP_CODE" == "302" ]; then
    pass "Dashboard accessible (HTTP $HTTP_CODE)"
    ((SCORE++))
else
    fail "Dashboard non accessible (HTTP $HTTP_CODE)"
fi

# 10. Réseau OVS
echo -e "\n[10/10] Open vSwitch"
((TOTAL++))
if ovs-vsctl br-exists br-int && ovs-vsctl br-exists br-ex; then
    pass "Bridges OVS configurés"
    ((SCORE++))
else
    fail "Bridges OVS manquants"
fi

# Score final
echo -e "\n╔════════════════════════════════════════╗"
PERCENT=$((SCORE * 100 / TOTAL))
echo "║         Score: $SCORE/$TOTAL ($PERCENT%)             ║"

if [ "$SCORE" -eq "$TOTAL" ]; then
    echo "║         🎉 Système 100% opérationnel    ║"
    EXIT_CODE=0
elif [ "$SCORE" -ge $((TOTAL * 8 / 10)) ]; then
    echo "║         ✅ Système opérationnel          ║"
    EXIT_CODE=0
else
    echo "║         ⚠️  Problèmes détectés           ║"
    EXIT_CODE=1
fi

echo "╚════════════════════════════════════════╝"

exit $EXIT_CODE
```

> **PRA** : Ce script healthcheck complet permet de valider rapidement l'état de tous les services OpenStack après un redémarrage.

### Monitoring Continu

```bash
#!/bin/bash
# monitor-services.sh
# Monitoring en continu des services critiques

INTERVAL="${1:-30}"

watch -n "$INTERVAL" '
source /etc/kolla/admin-openrc.sh 2>/dev/null

echo "=== OpenStack Services Monitor ==="
echo "Mis à jour: $(date)"
echo ""

echo "[Conteneurs]"
docker ps --filter "label=kolla_service" --format "{{.Names}}: {{.Status}}" | \
    grep -v "Up" | head -5 || echo "  Tous OK"

echo ""
echo "[Nova Services]"
openstack compute service list --format value -c Binary -c State -c Status 2>/dev/null | \
    grep -v "up.*enabled" | head -5 || echo "  Tous up"

echo ""
echo "[Neutron Agents]"
openstack network agent list --format value -c "Agent Type" -c Alive 2>/dev/null | \
    grep -v ":-)" | head -5 || echo "  Tous alive"

echo ""
echo "[Ressources]"
echo "  CPU: $(top -bn1 | grep "Cpu(s)" | awk "{print \$2}" | cut -d% -f1)%"
echo "  RAM: $(free -h | awk "/^Mem:/{printf \"%s/%s (%.1f%%)\", \$3, \$2, \$3/\$2*100}")"
echo "  Disque: $(df -h / | awk "NR==2{print \$5}")"
'
```

## Checkpoint

Avant de passer au module suivant, assurez-vous que vous :

- [ ] Tous les conteneurs Kolla sont en état "running" avec `docker ps`
- [ ] Tous les services Nova sont "up" avec `openstack compute service list`
- [ ] Tous les agents Neutron sont "alive" avec `openstack network agent list`
- [ ] Au moins un resource provider existe dans Placement
- [ ] Horizon est accessible via navigateur avec les credentials admin

---

**Prochaine étape** : [[openstack-learning/02-deploiement/02-10-premiere-instance|Création de la première instance]]
