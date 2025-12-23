# Déploiement Kubernetes sur OpenStack

## Introduction

Déployer Kubernetes sur OpenStack offre une plateforme de conteneurs privée et maîtrisée. Plusieurs approches existent : Magnum (le service Kubernetes as a Service d'OpenStack), kubespray/kubeadm pour un déploiement manuel contrôlé, ou des solutions comme Rancher. Le choix dépend du niveau de contrôle souhaité et de la maturité de l'équipe.

Pour un profil DevOps senior, l'approche kubespray offre le meilleur équilibre : automatisation via Ansible, contrôle total sur la configuration, et indépendance du cloud provider. Kubespray supporte nativement OpenStack avec l'intégration du cloud provider pour les LoadBalancers et les volumes persistants.

Cette documentation couvre le déploiement d'un cluster Kubernetes production-ready sur OpenStack avec kubespray, l'intégration du cloud provider OpenStack, et les configurations essentielles.

## Prérequis

Avant de commencer ce chapitre, vous devez :

- Avoir complété [[openstack-learning/05-provisioning/05-06-integration-terraform-ansible|05-06 : Intégration Terraform-Ansible]] OU [[openstack-learning/05-provisioning/05-07-gitlab-ci-provisioning|05-07 : GitLab CI]]
- Comprendre les concepts Kubernetes de base (pods, services, deployments)
- Maîtriser l'orchestration Terraform + Ansible
- Avoir des ressources OpenStack suffisantes (plusieurs instances avec assez de CPU/RAM)

## Points à Apprendre

### [[Options de déploiement]]
### [[Kubespray sur OpenStack]]
### [[Cloud Provider OpenStack]]
### [[Networking CNI]]
### [[Storage Classes]]

## Options de Déploiement

```mermaid
graph TD
    subgraph "OpenStack Managed"
        MAGNUM[Magnum<br>K8s as a Service]
    end

    subgraph "Self-Managed"
        KUBESPRAY[Kubespray<br>Ansible-based]
        KUBEADM[kubeadm<br>Manual]
        RANCHER[Rancher<br>RKE/RKE2]
    end

    OS[OpenStack] --> MAGNUM
    OS --> KUBESPRAY
    OS --> KUBEADM
    OS --> RANCHER

    MAGNUM --> |"Pros: Intégration native<br>Cons: Dépendant OpenStack"| K8S1[Cluster K8s]
    KUBESPRAY --> |"Pros: Flexible, Production-ready<br>Cons: Courbe apprentissage"| K8S2[Cluster K8s]
    KUBEADM --> |"Pros: Contrôle total<br>Cons: Plus de travail manuel"| K8S3[Cluster K8s]
    RANCHER --> |"Pros: UI, Multi-cluster<br>Cons: Overhead"| K8S4[Cluster K8s]
```

## Infrastructure avec Terraform

```hcl
# terraform/kubernetes-cluster/main.tf

variable "cluster_name" {
  default = "k8s-prod"
}

variable "master_count" {
  default = 3
}

variable "worker_count" {
  default = 5
}

variable "master_flavor" {
  default = "m1.medium"
}

variable "worker_flavor" {
  default = "m1.large"
}

# Network
module "network" {
  source = "../modules/project-network"

  project_name = var.cluster_name
  environment  = "kubernetes"
  network_cidr = "10.0.0.0/16"

  common_ports = {
    ssh   = true
    http  = true
    https = true
    icmp  = true
  }

  # Ports Kubernetes
  security_group_rules = [
    # API Server
    {
      name             = "k8s-api"
      description      = "Kubernetes API"
      direction        = "ingress"
      protocol         = "tcp"
      port_range_min   = 6443
      port_range_max   = 6443
      remote_ip_prefix = "0.0.0.0/0"
    },
    # etcd
    {
      name             = "etcd"
      description      = "etcd cluster"
      direction        = "ingress"
      protocol         = "tcp"
      port_range_min   = 2379
      port_range_max   = 2380
      remote_ip_prefix = "10.0.0.0/16"
    },
    # Kubelet
    {
      name             = "kubelet"
      description      = "Kubelet API"
      direction        = "ingress"
      protocol         = "tcp"
      port_range_min   = 10250
      port_range_max   = 10250
      remote_ip_prefix = "10.0.0.0/16"
    },
    # NodePort range
    {
      name             = "nodeport"
      description      = "NodePort Services"
      direction        = "ingress"
      protocol         = "tcp"
      port_range_min   = 30000
      port_range_max   = 32767
      remote_ip_prefix = "0.0.0.0/0"
    },
    # Calico BGP
    {
      name             = "calico-bgp"
      description      = "Calico BGP"
      direction        = "ingress"
      protocol         = "tcp"
      port_range_min   = 179
      port_range_max   = 179
      remote_ip_prefix = "10.0.0.0/16"
    },
    # VXLAN
    {
      name             = "vxlan"
      description      = "VXLAN overlay"
      direction        = "ingress"
      protocol         = "udp"
      port_range_min   = 4789
      port_range_max   = 4789
      remote_ip_prefix = "10.0.0.0/16"
    }
  ]
}

# Masters
module "masters" {
  source   = "../modules/compute-instance"
  count    = var.master_count

  name               = "${var.cluster_name}-master-${count.index + 1}"
  image_name         = "ubuntu-22.04"
  flavor_name        = var.master_flavor
  key_pair           = "k8s-admin"
  network_id         = module.network.network_id
  security_group_ids = [module.network.security_group_ids.base]

  boot_from_volume = true
  boot_volume_size = 50

  metadata = {
    role         = "k8s-master"
    cluster      = var.cluster_name
    k8s_groups   = "kube_control_plane,etcd"
  }
}

# Workers
module "workers" {
  source   = "../modules/compute-instance"
  count    = var.worker_count

  name               = "${var.cluster_name}-worker-${count.index + 1}"
  image_name         = "ubuntu-22.04"
  flavor_name        = var.worker_flavor
  key_pair           = "k8s-admin"
  network_id         = module.network.network_id
  security_group_ids = [module.network.security_group_ids.base]

  boot_from_volume = true
  boot_volume_size = 100

  # Volume data pour containers
  additional_volumes = [
    { name = "docker", size = 100 }
  ]

  metadata = {
    role       = "k8s-worker"
    cluster    = var.cluster_name
    k8s_groups = "kube_node"
  }
}

# Bastion
module "bastion" {
  source = "../modules/compute-instance"

  name               = "${var.cluster_name}-bastion"
  image_name         = "ubuntu-22.04"
  flavor_name        = "m1.small"
  key_pair           = "k8s-admin"
  network_id         = module.network.network_id
  security_group_ids = [module.network.security_group_ids.base]
  floating_ip_pool   = "external-net"

  metadata = {
    role    = "bastion"
    cluster = var.cluster_name
  }
}

# Outputs pour Kubespray
output "kubespray_inventory" {
  value = templatefile("${path.module}/templates/inventory.tpl", {
    masters = [for m in module.masters : {
      name = m.name
      ip   = m.private_ip
    }]
    workers = [for w in module.workers : {
      name = w.name
      ip   = w.private_ip
    }]
    bastion_ip = module.bastion.floating_ip
  })
}
```

## Kubespray

### Installation

```bash
# Cloner Kubespray
git clone https://github.com/kubernetes-sigs/kubespray.git
cd kubespray

# Installer les dépendances
pip install -r requirements.txt

# Copier l'exemple d'inventaire
cp -rfp inventory/sample inventory/mycluster
```

### Configuration Inventaire

```yaml
# inventory/mycluster/hosts.yml

all:
  hosts:
    k8s-master-1:
      ansible_host: 10.0.0.10
      ip: 10.0.0.10
      access_ip: 10.0.0.10
    k8s-master-2:
      ansible_host: 10.0.0.11
      ip: 10.0.0.11
      access_ip: 10.0.0.11
    k8s-master-3:
      ansible_host: 10.0.0.12
      ip: 10.0.0.12
      access_ip: 10.0.0.12
    k8s-worker-1:
      ansible_host: 10.0.0.20
      ip: 10.0.0.20
      access_ip: 10.0.0.20
    k8s-worker-2:
      ansible_host: 10.0.0.21
      ip: 10.0.0.21
      access_ip: 10.0.0.21
    k8s-worker-3:
      ansible_host: 10.0.0.22
      ip: 10.0.0.22
      access_ip: 10.0.0.22
    k8s-worker-4:
      ansible_host: 10.0.0.23
      ip: 10.0.0.23
      access_ip: 10.0.0.23
    k8s-worker-5:
      ansible_host: 10.0.0.24
      ip: 10.0.0.24
      access_ip: 10.0.0.24

  children:
    kube_control_plane:
      hosts:
        k8s-master-1:
        k8s-master-2:
        k8s-master-3:

    kube_node:
      hosts:
        k8s-worker-1:
        k8s-worker-2:
        k8s-worker-3:
        k8s-worker-4:
        k8s-worker-5:

    etcd:
      hosts:
        k8s-master-1:
        k8s-master-2:
        k8s-master-3:

    k8s_cluster:
      children:
        kube_control_plane:
        kube_node:

    calico_rr:
      hosts: {}

  vars:
    ansible_user: ubuntu
    ansible_ssh_private_key_file: ~/.ssh/k8s-admin.pem
    ansible_ssh_common_args: '-o ProxyCommand="ssh -W %h:%p -q ubuntu@203.0.113.50"'
```

### Configuration Cluster

```yaml
# inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml

# Kubernetes version
kube_version: v1.28.4

# Container runtime
container_manager: containerd

# Network plugin
kube_network_plugin: calico
kube_network_plugin_multus: false

# Pod network CIDR
kube_pods_subnet: 10.233.64.0/18
kube_service_addresses: 10.233.0.0/18

# DNS
dns_mode: coredns
resolvconf_mode: docker_dns

# Cluster name
cluster_name: k8s-prod.local

# API Server
kube_apiserver_port: 6443
kube_apiserver_enable_admission_plugins:
  - NodeRestriction
  - PodSecurityPolicy

# Feature gates
kube_feature_gates: []

# Addons
helm_enabled: true
metrics_server_enabled: true
ingress_nginx_enabled: true

# Audit logging
kubernetes_audit: true
audit_log_path: /var/log/kubernetes/audit.log
audit_log_maxage: 30
audit_log_maxbackup: 10
audit_log_maxsize: 100
```

### Cloud Provider OpenStack

```yaml
# inventory/mycluster/group_vars/all/openstack.yml

# Cloud Provider
cloud_provider: external
external_cloud_provider: openstack

# OpenStack credentials
openstack_auth_url: "https://keystone.example.com:5000/v3"
openstack_username: "k8s-cloud-controller"
openstack_password: "{{ vault_openstack_password }}"
openstack_project_id: "abc123..."
openstack_domain_name: "Default"
openstack_region_name: "RegionOne"

# Cinder CSI
cinder_csi_enabled: true
cinder_csi_ignore_volume_az: true

# Octavia LB
openstack_lbaas_enabled: true
openstack_lbaas_subnet_id: "subnet-123..."
openstack_lbaas_floating_network_id: "external-net-123..."
openstack_lbaas_provider: octavia
```

```yaml
# inventory/mycluster/group_vars/all/openstack-cloud-config.yml

# Configuration cloud-config pour OCCM
external_openstack_cloud_controller_extra_args:
  - "--v=2"

# Cloud config template
openstack_cloud_controller_cloud_config:
  global:
    auth-url: "{{ openstack_auth_url }}"
    username: "{{ openstack_username }}"
    password: "{{ openstack_password }}"
    tenant-id: "{{ openstack_project_id }}"
    domain-name: "{{ openstack_domain_name }}"
    region: "{{ openstack_region_name }}"
  loadbalancer:
    use-octavia: true
    subnet-id: "{{ openstack_lbaas_subnet_id }}"
    floating-network-id: "{{ openstack_lbaas_floating_network_id }}"
    lb-provider: "{{ openstack_lbaas_provider }}"
    lb-method: ROUND_ROBIN
    create-monitor: true
    monitor-delay: 10s
    monitor-timeout: 5s
    monitor-max-retries: 3
  block_storage:
    bs-version: v3
    ignore-volume-az: true
```

### Déploiement

```bash
# Vérifier la connectivité
ansible -i inventory/mycluster/hosts.yml all -m ping

# Déployer le cluster
ansible-playbook -i inventory/mycluster/hosts.yml \
  --become --become-user=root \
  cluster.yml

# Ou avec plus de verbosité
ansible-playbook -i inventory/mycluster/hosts.yml \
  --become --become-user=root \
  -vvv \
  cluster.yml
```

### Post-Installation

```bash
# Copier le kubeconfig
ssh ubuntu@bastion-ip "sudo cat /etc/kubernetes/admin.conf" > ~/.kube/config

# Vérifier le cluster
kubectl get nodes
kubectl get pods -A

# Vérifier le cloud provider
kubectl get pods -n kube-system | grep openstack
kubectl describe nodes | grep ProviderID
```

## Storage Class Cinder

```yaml
# storage-class.yaml

apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: cinder-standard
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: cinder.csi.openstack.org
parameters:
  type: standard
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: cinder-ssd
provisioner: cinder.csi.openstack.org
parameters:
  type: ssd
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

```bash
# Appliquer
kubectl apply -f storage-class.yaml

# Test
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: cinder-standard
EOF

kubectl get pvc
```

## LoadBalancer avec Octavia

```yaml
# nginx-lb.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: nginx
  annotations:
    loadbalancer.openstack.org/floating-network-id: "external-net-id"
    loadbalancer.openstack.org/floating-subnet-id: "external-subnet-id"
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: nginx
```

```bash
# Appliquer
kubectl apply -f nginx-lb.yaml

# Vérifier
kubectl get svc nginx -w

# Le LoadBalancer Octavia sera créé automatiquement
openstack loadbalancer list
```

## Diagramme Architecture

```mermaid
graph TB
    subgraph "OpenStack Infrastructure"
        EXT[External Network]
        RTR[Router]
        NET[Private Network<br>10.0.0.0/16]

        subgraph "Control Plane"
            M1[Master 1<br>10.0.0.10]
            M2[Master 2<br>10.0.0.11]
            M3[Master 3<br>10.0.0.12]
        end

        subgraph "Workers"
            W1[Worker 1<br>10.0.0.20]
            W2[Worker 2<br>10.0.0.21]
            W3[Worker 3<br>10.0.0.22]
        end

        BASTION[Bastion<br>FIP: 203.0.113.50]
    end

    subgraph "Kubernetes"
        API[kube-apiserver]
        ETCD[etcd cluster]
        OCCM[OpenStack<br>Cloud Controller]
        CSI[Cinder CSI]
    end

    subgraph "OpenStack Services"
        NOVA[Nova]
        NEUTRON[Neutron]
        CINDER[Cinder]
        OCTAVIA[Octavia]
    end

    EXT --> RTR --> NET
    NET --> M1 & M2 & M3 & W1 & W2 & W3
    EXT --> BASTION --> NET

    M1 & M2 & M3 --> API
    M1 & M2 & M3 --> ETCD
    OCCM --> NOVA
    OCCM --> NEUTRON
    OCCM --> OCTAVIA
    CSI --> CINDER
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Cloud provider not initialized" | Config cloud manquante | Vérifier cloud-config secret |
| "Failed to create LB" | Octavia non configuré | Activer Octavia dans OpenStack |
| "PVC pending" | Cinder CSI problème | Vérifier logs cinder-csi-plugin |
| "Node NotReady" | Réseau/CNI problème | Vérifier Calico pods |
| "etcd unhealthy" | Cluster etcd dégradé | Vérifier les 3 membres etcd |

## Ressources

- [Kubespray](https://kubespray.io/)
- [OpenStack Cloud Provider](https://github.com/kubernetes/cloud-provider-openstack)
- [Cinder CSI Driver](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/cinder-csi-plugin/using-cinder-csi-plugin.md)
- [Octavia Ingress Controller](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/octavia-ingress-controller/using-octavia-ingress-controller.md)

## Automatisation

### Playbook Kubespray Complet pour OpenStack

```yaml
---
# ansible/deploy-k8s-cluster.yml
# Playbook complet pour déployer un cluster Kubernetes production sur OpenStack

- name: Prepare Kubernetes infrastructure on OpenStack
  hosts: localhost
  gather_facts: false
  vars:
    cluster_name: k8s-prod
    openstack_cloud: mycloud
    master_count: 3
    worker_count: 5
    network_cidr: 10.0.0.0/16

  tasks:
    # Provisionner l'infrastructure via Terraform
    - name: Provision infrastructure with Terraform
      terraform:
        project_path: "{{ playbook_dir }}/../terraform/k8s-cluster"
        state: present
        variables:
          cluster_name: "{{ cluster_name }}"
          master_count: "{{ master_count }}"
          worker_count: "{{ worker_count }}"
      register: terraform_output

    - name: Save Terraform outputs
      copy:
        content: "{{ terraform_output.outputs | to_nice_json }}"
        dest: "/tmp/{{ cluster_name }}-terraform-outputs.json"

- name: Generate Kubespray inventory from Terraform
  hosts: localhost
  gather_facts: false
  vars:
    cluster_name: k8s-prod
    kubespray_dir: "{{ playbook_dir }}/../../kubespray"

  tasks:
    - name: Read Terraform outputs
      slurp:
        src: "/tmp/{{ cluster_name }}-terraform-outputs.json"
      register: tf_outputs_raw

    - name: Parse Terraform outputs
      set_fact:
        tf_outputs: "{{ tf_outputs_raw.content | b64decode | from_json }}"

    - name: Generate Kubespray hosts.yml
      template:
        src: templates/kubespray-hosts.yml.j2
        dest: "{{ kubespray_dir }}/inventory/{{ cluster_name }}/hosts.yml"

    - name: Generate Kubespray all.yml
      template:
        src: templates/kubespray-all.yml.j2
        dest: "{{ kubespray_dir }}/inventory/{{ cluster_name }}/group_vars/all/all.yml"

    - name: Generate OpenStack cloud config
      template:
        src: templates/kubespray-openstack.yml.j2
        dest: "{{ kubespray_dir }}/inventory/{{ cluster_name }}/group_vars/all/openstack.yml"

- name: Deploy Kubernetes with Kubespray
  hosts: localhost
  gather_facts: false
  vars:
    cluster_name: k8s-prod
    kubespray_dir: "{{ playbook_dir }}/../../kubespray"

  tasks:
    - name: Run Kubespray cluster deployment
      shell: |
        cd {{ kubespray_dir }}
        ansible-playbook -i inventory/{{ cluster_name }}/hosts.yml \
          --become --become-user=root \
          cluster.yml
      register: kubespray_output
      changed_when: true

    - name: Display Kubespray output
      debug:
        var: kubespray_output.stdout_lines

- name: Post-deployment configuration
  hosts: localhost
  gather_facts: false
  vars:
    cluster_name: k8s-prod
    bastion_ip: "{{ hostvars['localhost'].tf_outputs.bastion_floating_ip.value }}"

  tasks:
    - name: Retrieve kubeconfig from bastion
      shell: |
        ssh -o StrictHostKeyChecking=no ubuntu@{{ bastion_ip }} \
          "sudo cat /etc/kubernetes/admin.conf" > ~/.kube/config-{{ cluster_name }}
        chmod 600 ~/.kube/config-{{ cluster_name }}
      changed_when: true

    - name: Verify cluster access
      k8s_info:
        kind: Node
        kubeconfig: "~/.kube/config-{{ cluster_name }}"
      register: nodes

    - name: Display cluster nodes
      debug:
        msg: |
          Kubernetes cluster {{ cluster_name }} deployed successfully!
          Nodes: {{ nodes.resources | map(attribute='metadata.name') | list | join(', ') }}

    - name: Create Storage Classes
      k8s:
        state: present
        kubeconfig: "~/.kube/config-{{ cluster_name }}"
        definition:
          apiVersion: storage.k8s.io/v1
          kind: StorageClass
          metadata:
            name: "{{ item.name }}"
            annotations:
              storageclass.kubernetes.io/is-default-class: "{{ item.is_default }}"
          provisioner: cinder.csi.openstack.org
          parameters:
            type: "{{ item.volume_type }}"
          reclaimPolicy: Delete
          allowVolumeExpansion: true
          volumeBindingMode: WaitForFirstConsumer
      loop:
        - { name: "cinder-standard", volume_type: "standard", is_default: "true" }
        - { name: "cinder-ssd", volume_type: "ssd", is_default: "false" }

    - name: Deploy sample application with LoadBalancer
      k8s:
        state: present
        kubeconfig: "~/.kube/config-{{ cluster_name }}"
        definition:
          apiVersion: v1
          kind: Namespace
          metadata:
            name: demo
      register: demo_ns

    - name: Deploy Nginx demo
      k8s:
        state: present
        kubeconfig: "~/.kube/config-{{ cluster_name }}"
        definition: "{{ item }}"
      loop:
        - apiVersion: apps/v1
          kind: Deployment
          metadata:
            name: nginx-demo
            namespace: demo
          spec:
            replicas: 3
            selector:
              matchLabels:
                app: nginx
            template:
              metadata:
                labels:
                  app: nginx
              spec:
                containers:
                  - name: nginx
                    image: nginx:alpine
                    ports:
                      - containerPort: 80

        - apiVersion: v1
          kind: Service
          metadata:
            name: nginx-demo
            namespace: demo
            annotations:
              loadbalancer.openstack.org/floating-network-id: "{{ tf_outputs.external_network_id.value }}"
          spec:
            type: LoadBalancer
            ports:
              - port: 80
                targetPort: 80
            selector:
              app: nginx

    - name: Wait for LoadBalancer IP
      k8s_info:
        kind: Service
        name: nginx-demo
        namespace: demo
        kubeconfig: "~/.kube/config-{{ cluster_name }}"
      register: nginx_svc
      until: nginx_svc.resources[0].status.loadBalancer.ingress is defined
      retries: 30
      delay: 10

    - name: Display LoadBalancer IP
      debug:
        msg: |
          Nginx demo deployed successfully!
          LoadBalancer IP: {{ nginx_svc.resources[0].status.loadBalancer.ingress[0].ip }}
          Access: http://{{ nginx_svc.resources[0].status.loadBalancer.ingress[0].ip }}

    - name: Generate cluster summary
      copy:
        content: |
          ============================================
          Kubernetes Cluster: {{ cluster_name }}
          ============================================

          Deployment Date: {{ ansible_date_time.iso8601 }}

          Infrastructure:
          - Masters: {{ master_count }}
          - Workers: {{ worker_count }}
          - Network: {{ network_cidr }}

          Access:
          - Bastion IP: {{ bastion_ip }}
          - Kubeconfig: ~/.kube/config-{{ cluster_name }}

          Nodes:
          {{ nodes.resources | map(attribute='metadata.name') | list | join('\n') }}

          Demo Application:
          - Namespace: demo
          - Service: nginx-demo
          - LoadBalancer: {{ nginx_svc.resources[0].status.loadBalancer.ingress[0].ip }}

          Storage Classes:
          - cinder-standard (default)
          - cinder-ssd

          Next Steps:
          1. Configure kubectl: export KUBECONFIG=~/.kube/config-{{ cluster_name }}
          2. Verify cluster: kubectl get nodes
          3. Access demo: http://{{ nginx_svc.resources[0].status.loadBalancer.ingress[0].ip }}

        dest: "/tmp/{{ cluster_name }}-summary.txt"

    - name: Display summary
      slurp:
        src: "/tmp/{{ cluster_name }}-summary.txt"
      register: summary

    - debug:
        msg: "{{ summary.content | b64decode }}"
```

### Terraform Module pour Kubernetes

```hcl
# terraform/modules/k8s-cluster-openstack/main.tf

terraform {
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.52"
    }
  }
}

variable "cluster_name" {
  type = string
}

variable "master_count" {
  type    = number
  default = 3
}

variable "worker_count" {
  type    = number
  default = 5
}

variable "master_flavor" {
  type    = string
  default = "m1.medium"
}

variable "worker_flavor" {
  type    = string
  default = "m1.large"
}

# Network
resource "openstack_networking_network_v2" "k8s" {
  name           = "${var.cluster_name}-network"
  admin_state_up = true
}

resource "openstack_networking_subnet_v2" "k8s" {
  name            = "${var.cluster_name}-subnet"
  network_id      = openstack_networking_network_v2.k8s.id
  cidr            = "10.0.0.0/16"
  dns_nameservers = ["8.8.8.8", "1.1.1.1"]
}

resource "openstack_networking_router_v2" "k8s" {
  name                = "${var.cluster_name}-router"
  external_network_id = data.openstack_networking_network_v2.external.id
}

resource "openstack_networking_router_interface_v2" "k8s" {
  router_id = openstack_networking_router_v2.k8s.id
  subnet_id = openstack_networking_subnet_v2.k8s.id
}

# Security Groups (complete K8s ports)
resource "openstack_networking_secgroup_v2" "k8s" {
  name        = "${var.cluster_name}-sg"
  description = "Kubernetes cluster security group"
}

# SSH, API, Kubelet, NodePort, Calico, etcd, etc.
locals {
  security_rules = [
    { port_min = 22, port_max = 22, protocol = "tcp", cidr = "0.0.0.0/0" },      # SSH
    { port_min = 6443, port_max = 6443, protocol = "tcp", cidr = "0.0.0.0/0" },  # K8s API
    { port_min = 2379, port_max = 2380, protocol = "tcp", cidr = "10.0.0.0/16" }, # etcd
    { port_min = 10250, port_max = 10250, protocol = "tcp", cidr = "10.0.0.0/16" }, # Kubelet
    { port_min = 30000, port_max = 32767, protocol = "tcp", cidr = "0.0.0.0/0" }, # NodePort
    { port_min = 179, port_max = 179, protocol = "tcp", cidr = "10.0.0.0/16" },  # Calico BGP
    { port_min = 4789, port_max = 4789, protocol = "udp", cidr = "10.0.0.0/16" }, # VXLAN
  ]
}

resource "openstack_networking_secgroup_rule_v2" "k8s" {
  count             = length(local.security_rules)
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = local.security_rules[count.index].protocol
  port_range_min    = local.security_rules[count.index].port_min
  port_range_max    = local.security_rules[count.index].port_max
  remote_ip_prefix  = local.security_rules[count.index].cidr
  security_group_id = openstack_networking_secgroup_v2.k8s.id
}

# Masters
resource "openstack_compute_instance_v2" "masters" {
  count           = var.master_count
  name            = "${var.cluster_name}-master-${count.index + 1}"
  image_name      = "ubuntu-22.04"
  flavor_name     = var.master_flavor
  key_pair        = "k8s-admin"
  security_groups = [openstack_networking_secgroup_v2.k8s.name]

  network {
    uuid = openstack_networking_network_v2.k8s.id
  }

  metadata = {
    role       = "k8s-master"
    cluster    = var.cluster_name
    k8s_groups = "kube_control_plane,etcd"
  }
}

# Workers
resource "openstack_compute_instance_v2" "workers" {
  count           = var.worker_count
  name            = "${var.cluster_name}-worker-${count.index + 1}"
  image_name      = "ubuntu-22.04"
  flavor_name     = var.worker_flavor
  key_pair        = "k8s-admin"
  security_groups = [openstack_networking_secgroup_v2.k8s.name]

  network {
    uuid = openstack_networking_network_v2.k8s.id
  }

  metadata = {
    role       = "k8s-worker"
    cluster    = var.cluster_name
    k8s_groups = "kube_node"
  }
}

# Bastion
resource "openstack_compute_instance_v2" "bastion" {
  name            = "${var.cluster_name}-bastion"
  image_name      = "ubuntu-22.04"
  flavor_name     = "m1.small"
  key_pair        = "k8s-admin"
  security_groups = [openstack_networking_secgroup_v2.k8s.name]

  network {
    uuid = openstack_networking_network_v2.k8s.id
  }
}

resource "openstack_networking_floatingip_v2" "bastion" {
  pool = "external-net"
}

resource "openstack_compute_floatingip_associate_v2" "bastion" {
  floating_ip = openstack_networking_floatingip_v2.bastion.address
  instance_id = openstack_compute_instance_v2.bastion.id
}

# Outputs
output "bastion_floating_ip" {
  value = openstack_networking_floatingip_v2.bastion.address
}

output "master_ips" {
  value = openstack_compute_instance_v2.masters[*].access_ip_v4
}

output "worker_ips" {
  value = openstack_compute_instance_v2.workers[*].access_ip_v4
}

output "kubespray_inventory" {
  value = templatefile("${path.module}/templates/hosts.yml.tpl", {
    masters    = openstack_compute_instance_v2.masters
    workers    = openstack_compute_instance_v2.workers
    bastion_ip = openstack_networking_floatingip_v2.bastion.address
  })
}
```

> **PRA** : Ce playbook Ansible complet orchestre le déploiement end-to-end d'un cluster Kubernetes production sur OpenStack via Terraform + Kubespray, incluant provisioning infrastructure, génération inventaire, déploiement K8s, configuration cloud provider OpenStack (Cinder CSI, Octavia LB), et validation avec application démo, permettant un déploiement automatisé et reproductible.

## Checkpoint

Avant de passer à la suite, assurez-vous de :

- [ ] J'ai provisionné l'infrastructure Kubernetes avec Terraform (masters, workers, réseau)
- [ ] J'ai déployé un cluster Kubernetes avec kubespray
- [ ] J'ai configuré le cloud provider OpenStack pour l'intégration native
- [ ] Je sais créer des PersistentVolumeClaims avec Cinder CSI
- [ ] J'ai testé les LoadBalancers Octavia depuis Kubernetes

---

**Prochaine section** : [[openstack-learning/06-maintenance/06-01-monitoring-openstack|Phase 6 : Maintenance]]
