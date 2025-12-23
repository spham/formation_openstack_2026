# Scaling des Services OpenStack

## Introduction

Le scaling d'OpenStack permet d'adapter la capacité de l'infrastructure à la demande. Le scaling horizontal (ajout de nœuds) est privilégié pour les services stateless comme Nova Compute ou les API servers, tandis que le scaling vertical (plus de ressources) s'applique aux bases de données ou services stateful. Une architecture bien conçue anticipe les besoins de scaling.

Avec Kolla-Ansible, l'ajout de nœuds est simplifié : il suffit de mettre à jour l'inventaire et de relancer le déploiement. Les services sont automatiquement configurés pour intégrer les nouveaux nœuds. Pour les controllers, l'architecture HA avec HAProxy et Galera facilite l'ajout de capacité.

Cette documentation couvre les stratégies de scaling pour chaque type de nœud, les procédures avec Kolla-Ansible, et les considérations de capacité planning.

## Prérequis

- [[openstack-learning/02-deploiement/02-02-deploiement-multinode|Compréhension du déploiement multi-node avec Kolla-Ansible]]
- [[openstack-learning/06-maintenance/06-01-monitoring-prometheus|Monitoring configuré pour identifier les besoins de scaling]]
- Serveurs supplémentaires préparés et accessibles
- Compréhension de l'architecture HA (Galera, RabbitMQ, HAProxy)

## Points à Apprendre

### [[Scaling compute nodes]]
### [[Scaling controllers]]
### [[Scaling storage]]
### [[Capacity planning]]
### [[Auto-scaling]]

## Types de Scaling

```mermaid
graph TD
    subgraph "Scaling Horizontal"
        COMPUTE[Compute Nodes]
        API[API Servers]
        NEUTRON_AGENT[Neutron Agents]
    end

    subgraph "Scaling Vertical"
        DB[(MariaDB/Galera)]
        RABBIT[RabbitMQ]
        MEMCACHE[Memcached]
    end

    subgraph "Scaling Storage"
        CEPH[Ceph Cluster]
        SWIFT[Swift Ring]
        CINDER[Cinder Backends]
    end

    ADD_NODE[Ajouter Nœuds] --> COMPUTE & API & NEUTRON_AGENT
    UPGRADE_RES[Augmenter Ressources] --> DB & RABBIT & MEMCACHE
    ADD_OSD[Ajouter OSD/Devices] --> CEPH & SWIFT & CINDER
```

## Ajout de Compute Nodes

### Mise à jour de l'Inventaire

```ini
# /etc/kolla/inventory

[compute]
compute-01
compute-02
compute-03
compute-04  # Nouveau nœud
compute-05  # Nouveau nœud

[compute:vars]
ansible_user=ubuntu
ansible_become=true
```

### Préparation du Nouveau Nœud

```bash
#!/bin/bash
# prepare-compute-node.sh

NEW_NODE=$1

if [ -z "${NEW_NODE}" ]; then
    echo "Usage: $0 <hostname>"
    exit 1
fi

# Vérifier la connectivité SSH
ssh -o StrictHostKeyChecking=no ubuntu@${NEW_NODE} "hostname"

# Installer les prérequis
ssh ubuntu@${NEW_NODE} << 'EOF'
sudo apt-get update
sudo apt-get install -y python3 python3-pip docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ubuntu

# Configuration réseau (si VLAN)
# sudo modprobe 8021q
# echo "8021q" | sudo tee -a /etc/modules

# Optimisations kernel
cat << 'SYSCTL' | sudo tee /etc/sysctl.d/99-openstack.conf
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
vm.swappiness = 0
SYSCTL
sudo sysctl -p /etc/sysctl.d/99-openstack.conf
EOF

echo "Node ${NEW_NODE} prepared"
```

### Déploiement

```bash
# Bootstrap du nouveau nœud
kolla-ansible -i /etc/kolla/inventory bootstrap-servers --limit compute-04,compute-05

# Préchecks
kolla-ansible -i /etc/kolla/inventory prechecks --limit compute-04,compute-05

# Déploiement
kolla-ansible -i /etc/kolla/inventory deploy --limit compute-04,compute-05

# Vérification
source /etc/kolla/admin-openrc.sh
openstack hypervisor list
openstack compute service list
```

## Ajout de Controllers

### Considérations HA

```mermaid
graph TD
    subgraph "Avant (3 controllers)"
        C1[Controller 1]
        C2[Controller 2]
        C3[Controller 3]
        VIP1[VIP]
    end

    subgraph "Après (5 controllers)"
        C1N[Controller 1]
        C2N[Controller 2]
        C3N[Controller 3]
        C4N[Controller 4]
        C5N[Controller 5]
        VIP2[VIP]
    end

    VIP1 --> C1 & C2 & C3
    VIP2 --> C1N & C2N & C3N & C4N & C5N
```

### Procédure

```bash
# Mise à jour inventaire
cat >> /etc/kolla/inventory << EOF
[control]
controller-01
controller-02
controller-03
controller-04
controller-05
EOF

# Préparer les nouveaux nœuds
./prepare-controller-node.sh controller-04
./prepare-controller-node.sh controller-05

# Bootstrap
kolla-ansible -i /etc/kolla/inventory bootstrap-servers --limit controller-04,controller-05

# Attention : les controllers nécessitent un déploiement complet
# car ils partagent l'état (Galera, RabbitMQ)

# Ajouter au cluster Galera
kolla-ansible -i /etc/kolla/inventory deploy --tags mariadb

# Ajouter au cluster RabbitMQ
kolla-ansible -i /etc/kolla/inventory deploy --tags rabbitmq

# Déployer les services
kolla-ansible -i /etc/kolla/inventory deploy

# Vérifier HAProxy
docker exec haproxy cat /etc/haproxy/haproxy.cfg | grep "server controller"
```

## Scaling Ceph

### Ajout d'OSDs

```bash
# Nouveau nœud storage
cat >> /etc/kolla/inventory << EOF
[storage]
storage-01
storage-02
storage-03
storage-04  # Nouveau
EOF

# Préparer les disques sur le nouveau nœud
ssh ubuntu@storage-04 << 'EOF'
# Lister les disques disponibles
lsblk

# Préparer les disques pour Ceph (ils seront formatés)
sudo wipefs -a /dev/sdb
sudo wipefs -a /dev/sdc
sudo wipefs -a /dev/sdd
EOF

# Déployer Ceph sur le nouveau nœud
kolla-ansible -i /etc/kolla/inventory deploy --tags ceph --limit storage-04

# Vérifier le cluster
docker exec ceph_mon ceph status
docker exec ceph_mon ceph osd tree
```

### Ajouter des Disques à un Nœud Existant

```bash
# Sur le nœud storage existant
ssh ubuntu@storage-01 << 'EOF'
# Préparer le nouveau disque
sudo wipefs -a /dev/sde
EOF

# Mettre à jour la configuration Kolla
# Ajouter le disque dans /etc/kolla/config/ceph.yml

# Redéployer Ceph sur ce nœud
kolla-ansible -i /etc/kolla/inventory deploy --tags ceph --limit storage-01
```

## Capacity Planning

### Métriques à Surveiller

```promql
# Utilisation CPU des hyperviseurs
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Mémoire disponible
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100

# Utilisation des vCPUs Nova
sum(openstack_nova_vcpus_used) / sum(openstack_nova_vcpus_total) * 100

# Instances par hyperviseur
count by (hypervisor) (openstack_nova_server_status == 1)

# Espace Cinder disponible
(openstack_cinder_pool_capacity_free_gb / openstack_cinder_pool_capacity_total_gb) * 100
```

### Règles de Scaling

```yaml
# scaling-rules.yml

compute_scaling:
  triggers:
    - metric: cpu_utilization_avg
      threshold: 80%
      duration: 30m
      action: add_compute_node

    - metric: vcpu_utilization
      threshold: 85%
      duration: 1h
      action: add_compute_node

    - metric: memory_utilization_avg
      threshold: 85%
      duration: 30m
      action: add_compute_node

storage_scaling:
  triggers:
    - metric: ceph_osd_utilization_avg
      threshold: 75%
      duration: 1h
      action: add_osd

    - metric: cinder_pool_free_pct
      threshold: 20%
      duration: 1d
      action: add_cinder_backend

controller_scaling:
  triggers:
    - metric: api_latency_p99
      threshold: 2s
      duration: 15m
      action: add_api_worker

    - metric: rabbitmq_queue_depth
      threshold: 10000
      duration: 10m
      action: scale_rabbitmq
```

### Script de Capacity Report

```bash
#!/bin/bash
# capacity-report.sh

source /etc/kolla/admin-openrc.sh

echo "=== OpenStack Capacity Report ==="
echo "Date: $(date)"
echo ""

# Compute capacity
echo "=== Compute Capacity ==="
TOTAL_VCPU=$(openstack hypervisor stats show -f value -c vcpus)
USED_VCPU=$(openstack hypervisor stats show -f value -c vcpus_used)
TOTAL_RAM=$(openstack hypervisor stats show -f value -c memory_mb)
USED_RAM=$(openstack hypervisor stats show -f value -c memory_mb_used)

echo "vCPUs: ${USED_VCPU}/${TOTAL_VCPU} ($(echo "scale=1; ${USED_VCPU}*100/${TOTAL_VCPU}" | bc)%)"
echo "RAM: ${USED_RAM}MB/${TOTAL_RAM}MB ($(echo "scale=1; ${USED_RAM}*100/${TOTAL_RAM}" | bc)%)"
echo "Instances: $(openstack server list --all-projects -f value | wc -l)"
echo ""

# Storage capacity
echo "=== Storage Capacity ==="
openstack volume service list -f table
echo ""
echo "Volume usage:"
TOTAL_VOLUMES=$(openstack volume list --all-projects -f value | wc -l)
TOTAL_SIZE=$(openstack volume list --all-projects -f value -c Size | paste -sd+ | bc)
echo "Volumes: ${TOTAL_VOLUMES}"
echo "Total size: ${TOTAL_SIZE}GB"
echo ""

# Network capacity
echo "=== Network Capacity ==="
echo "Networks: $(openstack network list -f value | wc -l)"
echo "Routers: $(openstack router list -f value | wc -l)"
echo "Floating IPs used: $(openstack floating ip list -f value | wc -l)"
echo ""

# Per-hypervisor details
echo "=== Per-Hypervisor Details ==="
openstack hypervisor list -f table -c "Hypervisor Hostname" -c "vCPUs Used" -c "vCPUs" -c "Memory MB Used" -c "Memory MB"
```

## Auto-Scaling des Workers

```yaml
# Scaling des workers Nova/Neutron via configuration

# /etc/kolla/config/nova/nova.conf
[DEFAULT]
osapi_compute_workers = 8  # Augmenter selon CPU
metadata_workers = 4

# /etc/kolla/config/neutron/neutron.conf
[DEFAULT]
api_workers = 8
rpc_workers = 4

# Appliquer
kolla-ansible -i /etc/kolla/inventory reconfigure --tags nova,neutron
```

## Diagramme Scaling Decision

```mermaid
flowchart TD
    MONITOR[Monitoring] --> ALERT{Seuil Dépassé?}
    ALERT --> |Non| MONITOR
    ALERT --> |Oui| ANALYZE[Analyser Métriques]

    ANALYZE --> TYPE{Type de Bottleneck?}

    TYPE --> |CPU/RAM Compute| SCALE_COMPUTE[Ajouter Compute Node]
    TYPE --> |API Latency| SCALE_API[Ajouter Workers ou Controllers]
    TYPE --> |Storage| SCALE_STORAGE[Ajouter OSD/Backend]
    TYPE --> |Network| SCALE_NETWORK[Ajouter Network Node]

    SCALE_COMPUTE --> UPDATE_INV[Mettre à jour Inventaire]
    SCALE_API --> UPDATE_INV
    SCALE_STORAGE --> UPDATE_INV
    SCALE_NETWORK --> UPDATE_INV

    UPDATE_INV --> DEPLOY[Déployer avec Kolla]
    DEPLOY --> VERIFY[Vérifier Intégration]
    VERIFY --> MONITOR
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "New node not discovered" | Découverte pas exécutée | `nova-manage cell_v2 discover_hosts` |
| "Galera sync failed" | Cluster désynchronisé | Forcer resync |
| "RabbitMQ split-brain" | Network partition | Résoudre partition, reset un nœud |
| "Ceph rebalancing slow" | Trop de données | Ajuster recovery settings |
| "HAProxy not updated" | Config pas régénérée | Reconfigure HAProxy |

## Checkpoint

- [ ] Je comprends les différences entre scaling horizontal et vertical
- [ ] J'ai ajouté avec succès un compute node au cluster
- [ ] J'ai vérifié le capacity planning et identifié les seuils de scaling
- [ ] Je sais scaler les services stateful (MariaDB, RabbitMQ, Ceph)
- [ ] J'ai mis en place des règles de monitoring pour anticiper les besoins de scaling

## Ressources

- [OpenStack Scaling Guide](https://docs.openstack.org/arch-design/design-compute.html)
- [Kolla-Ansible Multi-node](https://docs.openstack.org/kolla-ansible/latest/user/multinode.html)
- [Ceph Scaling](https://docs.ceph.com/en/latest/rados/operations/add-or-rm-osds/)

## Automatisation

### Playbook Ansible - Ajout Compute Node

```yaml
---
# add-compute-node.yml - Playbook pour ajouter un compute node automatiquement

- name: Ajout d'un nouveau compute node OpenStack
  hosts: localhost
  gather_facts: no
  vars:
    new_compute_host: "{{ compute_hostname }}"
    new_compute_ip: "{{ compute_ip }}"
    inventory_file: "/etc/kolla/inventory"
    ssh_user: "ubuntu"

  tasks:
    - name: Vérifier les paramètres
      fail:
        msg: "Usage: ansible-playbook add-compute-node.yml -e compute_hostname=compute-04 -e compute_ip=10.0.0.14"
      when: new_compute_host is not defined or new_compute_ip is not defined

    - name: Tester la connectivité SSH
      command: ssh -o StrictHostKeyChecking=no {{ ssh_user }}@{{ new_compute_ip }} hostname
      register: ssh_test
      failed_when: ssh_test.rc != 0

    - name: Ajouter l'hôte à l'inventaire Kolla
      blockinfile:
        path: "{{ inventory_file }}"
        marker: "# {mark} ANSIBLE MANAGED BLOCK - {{ new_compute_host }}"
        block: |
          {{ new_compute_host }} ansible_host={{ new_compute_ip }} ansible_user={{ ssh_user }}
        insertafter: '^\[compute\]'
      register: inventory_updated

    - name: Installer les prérequis sur le nouveau nœud
      shell: |
        ssh {{ ssh_user }}@{{ new_compute_ip }} << 'EOF'
        sudo apt-get update
        sudo apt-get install -y python3 python3-pip docker.io
        sudo systemctl enable docker
        sudo systemctl start docker
        sudo usermod -aG docker {{ ssh_user }}

        # Configuration réseau
        sudo modprobe 8021q
        echo "8021q" | sudo tee -a /etc/modules

        # Optimisations kernel
        cat << 'SYSCTL' | sudo tee /etc/sysctl.d/99-openstack.conf
        net.ipv4.ip_forward = 1
        net.bridge.bridge-nf-call-iptables = 1
        net.bridge.bridge-nf-call-ip6tables = 1
        vm.swappiness = 0
        SYSCTL
        sudo sysctl -p /etc/sysctl.d/99-openstack.conf
        EOF
      when: inventory_updated.changed

    - name: Bootstrap du nouveau nœud avec Kolla-Ansible
      command: kolla-ansible -i {{ inventory_file }} bootstrap-servers --limit {{ new_compute_host }}
      register: bootstrap_result

    - name: Prechecks Kolla-Ansible
      command: kolla-ansible -i {{ inventory_file }} prechecks --limit {{ new_compute_host }}
      register: precheck_result

    - name: Déployer OpenStack sur le nouveau nœud
      command: kolla-ansible -i {{ inventory_file }} deploy --limit {{ new_compute_host }}
      register: deploy_result

    - name: Attendre que le service Nova soit prêt
      pause:
        seconds: 30

    - name: Découvrir le nouveau hyperviseur dans Nova
      shell: |
        source /etc/kolla/admin-openrc.sh
        docker exec nova_conductor nova-manage cell_v2 discover_hosts --verbose
      register: discover_result

    - name: Vérifier l'ajout du compute node
      shell: |
        source /etc/kolla/admin-openrc.sh
        openstack compute service list --host {{ new_compute_host }}
        openstack hypervisor show {{ new_compute_host }}
      register: verify_result

    - name: Afficher le résumé
      debug:
        msg:
          - "==========================================="
          - "Compute node ajouté avec succès!"
          - "Hostname: {{ new_compute_host }}"
          - "IP: {{ new_compute_ip }}"
          - "Services: {{ verify_result.stdout_lines }}"
          - "==========================================="

- name: Test de création d'instance sur le nouveau nœud
  hosts: localhost
  gather_facts: no
  tasks:
    - name: Créer une instance de test
      shell: |
        source /etc/kolla/admin-openrc.sh
        TEST_NET=$(openstack network list -f value -c ID | head -1)
        openstack server create \
          --image cirros \
          --flavor m1.tiny \
          --network ${TEST_NET} \
          --availability-zone nova:{{ new_compute_host }} \
          test-{{ new_compute_host }}-$(date +%s) \
          --wait
      register: test_instance

    - name: Vérifier l'instance
      debug:
        msg: "Instance de test créée: {{ test_instance.stdout }}"
```

```bash
#!/bin/bash
# Wrapper script pour utiliser le playbook

COMPUTE_HOSTNAME=$1
COMPUTE_IP=$2

if [ -z "${COMPUTE_HOSTNAME}" ] || [ -z "${COMPUTE_IP}" ]; then
    echo "Usage: $0 <compute-hostname> <compute-ip>"
    echo "Example: $0 compute-04 10.0.0.14"
    exit 1
fi

# Exécuter le playbook
ansible-playbook /opt/playbooks/add-compute-node.yml \
    -e compute_hostname=${COMPUTE_HOSTNAME} \
    -e compute_ip=${COMPUTE_IP} \
    -v

echo "Compute node ${COMPUTE_HOSTNAME} ajouté!"
```

> **PRA** : Ce playbook Ansible automatise complètement l'ajout d'un compute node, de la préparation à la vérification. Il permet de scaler rapidement le cluster en cas de besoin de capacité supplémentaire ou de remplacement d'un nœud défaillant.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-06-troubleshooting-reseau]]
