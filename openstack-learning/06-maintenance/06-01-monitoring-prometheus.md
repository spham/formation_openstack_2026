# Monitoring OpenStack avec Prometheus

## Introduction

Le monitoring d'une infrastructure OpenStack est crucial pour garantir la disponibilité et les performances. Prometheus s'impose comme la solution de référence : modèle pull-based adapté aux environnements dynamiques, langage de requête puissant (PromQL), intégration native avec Grafana, et alerting via Alertmanager. Son architecture permet de surveiller aussi bien l'infrastructure sous-jacente que les services OpenStack.

Kolla-Ansible déploie optionnellement une stack de monitoring complète (Prometheus, Grafana, Alertmanager) intégrée avec les exporters pour chaque service OpenStack. Pour les déploiements existants, l'ajout de Prometheus reste simple grâce aux nombreux exporters disponibles.

Cette documentation couvre l'architecture de monitoring, la configuration de Prometheus pour OpenStack, les dashboards Grafana essentiels, et la mise en place d'alertes pertinentes.

## Prérequis

- [[openstack-learning/02-deploiement/02-01-kolla-ansible-bases|Déploiement OpenStack fonctionnel avec Kolla-Ansible]]
- Accès SSH aux nœuds du cluster
- Compréhension des concepts de monitoring (métriques, alertes)
- Notions de PromQL et visualisation de données

## Points à Apprendre

### [[Architecture monitoring]]
### [[Exporters OpenStack]]
### [[PromQL pour OpenStack]]
### [[Dashboards Grafana]]
### [[Alerting]]

## Architecture

```mermaid
graph TD
    subgraph "Prometheus Stack"
        PROM[Prometheus]
        AM[Alertmanager]
        GRAFANA[Grafana]
    end

    subgraph "Exporters"
        NODE[Node Exporter<br>Métriques système]
        CADV[cAdvisor<br>Métriques containers]
        OS_EXP[OpenStack Exporter<br>Métriques API]
        LIBVIRT[Libvirt Exporter<br>Métriques VMs]
        RABBITMQ[RabbitMQ Exporter]
        MARIADB[MySQL Exporter]
        HAPROXY[HAProxy Exporter]
    end

    subgraph "OpenStack Services"
        NOVA[Nova]
        NEUTRON[Neutron]
        CINDER[Cinder]
        KEYSTONE[Keystone]
        API[APIs]
    end

    NODE --> PROM
    CADV --> PROM
    OS_EXP --> PROM
    LIBVIRT --> PROM
    RABBITMQ --> PROM
    MARIADB --> PROM
    HAPROXY --> PROM

    OS_EXP --> API
    API --> NOVA & NEUTRON & CINDER & KEYSTONE

    PROM --> GRAFANA
    PROM --> AM
    AM --> |Slack/Email/PagerDuty| NOTIF[Notifications]
```

## Déploiement avec Kolla-Ansible

```yaml
# /etc/kolla/globals.yml

# Activer le monitoring
enable_prometheus: "yes"
enable_grafana: "yes"
enable_alertmanager: "yes"

# Exporters
enable_prometheus_node_exporter: "yes"
enable_prometheus_cadvisor: "yes"
enable_prometheus_openstack_exporter: "yes"
enable_prometheus_haproxy_exporter: "yes"
enable_prometheus_mysqld_exporter: "yes"
enable_prometheus_rabbitmq_exporter: "yes"

# Configuration Grafana
grafana_admin_user: "admin"
# grafana_admin_password défini dans passwords.yml

# Rétention Prometheus
prometheus_retention: "30d"
prometheus_storage_size: "100Gi"

# Alertmanager
alertmanager_external_url: "https://alerts.example.com"
```

```bash
# Déployer le monitoring
kolla-ansible -i multinode deploy --tags monitoring
```

## Configuration Prometheus Manuelle

```yaml
# prometheus.yml

global:
  scrape_interval: 15s
  evaluation_interval: 15s

  external_labels:
    cluster: 'openstack-prod'
    environment: 'production'

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  # Prometheus itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node Exporter - métriques système
  - job_name: 'node'
    static_configs:
      - targets:
          - 'controller1:9100'
          - 'controller2:9100'
          - 'controller3:9100'
          - 'compute1:9100'
          - 'compute2:9100'
          - 'compute3:9100'
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
        regex: '([^:]+):\d+'
        replacement: '${1}'

  # OpenStack Exporter
  - job_name: 'openstack'
    static_configs:
      - targets: ['localhost:9180']
    scrape_interval: 60s
    scrape_timeout: 30s

  # Libvirt Exporter - métriques VMs
  - job_name: 'libvirt'
    static_configs:
      - targets:
          - 'compute1:9177'
          - 'compute2:9177'
          - 'compute3:9177'

  # HAProxy
  - job_name: 'haproxy'
    static_configs:
      - targets: ['controller1:9101']

  # MariaDB
  - job_name: 'mysql'
    static_configs:
      - targets: ['controller1:9104']

  # RabbitMQ
  - job_name: 'rabbitmq'
    static_configs:
      - targets: ['controller1:9419']

  # cAdvisor - containers
  - job_name: 'cadvisor'
    static_configs:
      - targets:
          - 'controller1:8080'
          - 'compute1:8080'
```

## OpenStack Exporter

```yaml
# openstack-exporter.yml

# Configuration clouds.yaml
clouds:
  monitoring:
    auth:
      auth_url: https://keystone.example.com:5000/v3
      application_credential_id: "xxx"
      application_credential_secret: "xxx"
    region_name: RegionOne

# Métriques à collecter
metrics:
  # Nova
  - name: openstack_nova_instances
    description: "Number of instances"
  - name: openstack_nova_vcpus_used
    description: "Total vCPUs used"
  - name: openstack_nova_memory_used_mb
    description: "Total memory used (MB)"
  - name: openstack_nova_hypervisor_up
    description: "Hypervisor status"

  # Neutron
  - name: openstack_neutron_networks
    description: "Number of networks"
  - name: openstack_neutron_ports
    description: "Number of ports"
  - name: openstack_neutron_floating_ips
    description: "Number of floating IPs"
  - name: openstack_neutron_agents_up
    description: "Neutron agent status"

  # Cinder
  - name: openstack_cinder_volumes
    description: "Number of volumes"
  - name: openstack_cinder_volumes_size_gb
    description: "Total volume size (GB)"
  - name: openstack_cinder_snapshots
    description: "Number of snapshots"

  # Keystone
  - name: openstack_keystone_tokens
    description: "Active tokens"
  - name: openstack_keystone_services_up
    description: "Service status"
```

## Règles d'Alerte

```yaml
# /etc/prometheus/rules/openstack.yml

groups:
  - name: openstack-alerts
    rules:
      # Service down
      - alert: OpenStackServiceDown
        expr: openstack_identity_service_up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "OpenStack service {{ $labels.service }} is down"
          description: "Service {{ $labels.service }} in region {{ $labels.region }} has been down for more than 5 minutes."

      # Hypervisor down
      - alert: HypervisorDown
        expr: openstack_nova_hypervisor_up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Hypervisor {{ $labels.hypervisor }} is down"
          description: "Hypervisor {{ $labels.hypervisor }} has been unreachable for more than 2 minutes."

      # High CPU on hypervisor
      - alert: HypervisorHighCPU
        expr: (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100 > 90
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}"
          description: "CPU usage is {{ $value | printf \"%.1f\" }}% on {{ $labels.instance }}."

      # Neutron agent down
      - alert: NeutronAgentDown
        expr: openstack_neutron_agent_up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Neutron agent {{ $labels.agent_type }} is down"
          description: "Neutron agent {{ $labels.agent_type }} on {{ $labels.host }} is down."

      # Cinder volume capacity
      - alert: CinderPoolLowSpace
        expr: (openstack_cinder_pool_capacity_free_gb / openstack_cinder_pool_capacity_total_gb) * 100 < 20
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low space in Cinder pool {{ $labels.pool }}"
          description: "Cinder pool {{ $labels.pool }} has only {{ $value | printf \"%.1f\" }}% free space."

      # RabbitMQ
      - alert: RabbitMQHighQueueDepth
        expr: rabbitmq_queue_messages > 10000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High message queue depth"
          description: "Queue {{ $labels.queue }} has {{ $value }} messages."

      # MariaDB
      - alert: MariaDBReplicationLag
        expr: mysql_slave_status_seconds_behind_master > 30
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "MariaDB replication lag"
          description: "MariaDB replication is {{ $value }}s behind master."

  - name: infrastructure-alerts
    rules:
      # Disk space
      - alert: DiskSpaceLow
        expr: (node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100 < 15
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Low disk space on {{ $labels.instance }}"
          description: "Disk {{ $labels.mountpoint }} has only {{ $value | printf \"%.1f\" }}% free."

      # Memory
      - alert: HighMemoryUsage
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 90
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage on {{ $labels.instance }}"
          description: "Memory usage is {{ $value | printf \"%.1f\" }}%."

      # Network
      - alert: HighNetworkErrors
        expr: rate(node_network_receive_errs_total[5m]) > 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Network errors on {{ $labels.instance }}"
          description: "Interface {{ $labels.device }} has {{ $value }} errors/s."
```

## Configuration Alertmanager

```yaml
# alertmanager.yml

global:
  resolve_timeout: 5m
  smtp_smarthost: 'smtp.example.com:587'
  smtp_from: 'alertmanager@example.com'
  smtp_auth_username: 'alertmanager'
  smtp_auth_password: 'password'

route:
  group_by: ['alertname', 'severity']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'default'

  routes:
    - match:
        severity: critical
      receiver: 'critical'
      continue: true

    - match:
        severity: warning
      receiver: 'warning'

receivers:
  - name: 'default'
    email_configs:
      - to: 'ops-team@example.com'

  - name: 'critical'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/xxx'
        channel: '#alerts-critical'
        send_resolved: true
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
    pagerduty_configs:
      - service_key: 'xxx'

  - name: 'warning'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/xxx'
        channel: '#alerts-warning'
        send_resolved: true

inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'instance']
```

## Dashboards Grafana

### Dashboard Nova

```json
{
  "title": "OpenStack Nova Overview",
  "panels": [
    {
      "title": "Total Instances",
      "type": "stat",
      "targets": [
        {
          "expr": "sum(openstack_nova_instances)"
        }
      ]
    },
    {
      "title": "vCPUs Usage",
      "type": "gauge",
      "targets": [
        {
          "expr": "sum(openstack_nova_vcpus_used) / sum(openstack_nova_vcpus_total) * 100"
        }
      ]
    },
    {
      "title": "Memory Usage",
      "type": "gauge",
      "targets": [
        {
          "expr": "sum(openstack_nova_memory_used_mb) / sum(openstack_nova_memory_total_mb) * 100"
        }
      ]
    },
    {
      "title": "Instances by Project",
      "type": "piechart",
      "targets": [
        {
          "expr": "sum by (project) (openstack_nova_instances)"
        }
      ]
    },
    {
      "title": "Hypervisor Status",
      "type": "table",
      "targets": [
        {
          "expr": "openstack_nova_hypervisor_up"
        }
      ]
    }
  ]
}
```

## Requêtes PromQL Utiles

```promql
# Nombre d'instances par état
sum by (vm_state) (openstack_nova_instances)

# Utilisation CPU moyenne des hyperviseurs
avg(1 - rate(node_cpu_seconds_total{mode="idle", job="node"}[5m])) by (instance) * 100

# Top 5 projets par nombre d'instances
topk(5, sum by (project) (openstack_nova_instances))

# Évolution des volumes Cinder sur 24h
delta(openstack_cinder_volumes[24h])

# Taux d'erreurs API Nova
rate(openstack_api_requests_total{service="nova", status=~"5.."}[5m])
/ rate(openstack_api_requests_total{service="nova"}[5m]) * 100

# Latence API p99
histogram_quantile(0.99, rate(openstack_api_request_duration_seconds_bucket[5m]))

# Messages en attente RabbitMQ
sum(rabbitmq_queue_messages) by (queue)

# Connexions MariaDB
mysql_global_status_threads_connected
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Scrape timeout" | Service lent | Augmenter scrape_timeout |
| "No data points" | Exporter down | Vérifier connectivity exporter |
| "High cardinality" | Trop de labels | Limiter les labels |
| "Storage full" | Rétention trop longue | Ajuster prometheus_retention |
| "Alert not firing" | Expression incorrecte | Tester avec PromQL |

## Checkpoint

- [ ] Je comprends l'architecture de monitoring avec Prometheus et Grafana
- [ ] J'ai déployé la stack de monitoring avec Kolla-Ansible
- [ ] J'ai configuré les exporters pour tous les services OpenStack
- [ ] J'ai créé des dashboards Grafana pertinents pour mon infrastructure
- [ ] J'ai testé les règles d'alerte et configuré Alertmanager

## Ressources

- [Prometheus Documentation](https://prometheus.io/docs/)
- [OpenStack Exporter](https://github.com/openstack-exporter/openstack-exporter)
- [Grafana Dashboards](https://grafana.com/grafana/dashboards/)
- [PromQL Cheat Sheet](https://promlabs.com/promql-cheat-sheet/)

## Automatisation

### Stack Prometheus complète avec Docker Compose

```yaml
# docker-compose-monitoring.yml

version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./prometheus/rules:/etc/prometheus/rules
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=30d'
      - '--web.console.libraries=/usr/share/prometheus/console_libraries'
      - '--web.console.templates=/usr/share/prometheus/consoles'
      - '--web.enable-lifecycle'
    ports:
      - "9090:9090"
    restart: unless-stopped
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
      - ./grafana/dashboards:/var/lib/grafana/dashboards
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
      - GF_INSTALL_PLUGINS=grafana-piechart-panel
    ports:
      - "3000:3000"
    restart: unless-stopped
    networks:
      - monitoring
    depends_on:
      - prometheus

  alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    volumes:
      - ./alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml
      - alertmanager_data:/alertmanager
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
      - '--storage.path=/alertmanager'
    ports:
      - "9093:9093"
    restart: unless-stopped
    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    ports:
      - "9100:9100"
    restart: unless-stopped
    networks:
      - monitoring

volumes:
  prometheus_data:
  grafana_data:
  alertmanager_data:

networks:
  monitoring:
    driver: bridge
```

```bash
#!/bin/bash
# deploy-monitoring.sh - Déploiement automatisé de la stack monitoring

set -euo pipefail

MONITORING_DIR="/opt/monitoring"
GRAFANA_PASSWORD=$(openssl rand -base64 16)

# Créer la structure
mkdir -p ${MONITORING_DIR}/{prometheus,grafana,alertmanager}
mkdir -p ${MONITORING_DIR}/prometheus/rules
mkdir -p ${MONITORING_DIR}/grafana/{provisioning/datasources,provisioning/dashboards,dashboards}

# Copier les configs
cp prometheus.yml ${MONITORING_DIR}/prometheus/
cp alertmanager.yml ${MONITORING_DIR}/alertmanager/
cp rules/*.yml ${MONITORING_DIR}/prometheus/rules/

# Provisionner Grafana datasource
cat > ${MONITORING_DIR}/grafana/provisioning/datasources/prometheus.yml << EOF
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
EOF

# Déployer
cd ${MONITORING_DIR}
echo "GRAFANA_PASSWORD=${GRAFANA_PASSWORD}" > .env
docker-compose -f docker-compose-monitoring.yml up -d

echo "Monitoring stack déployée!"
echo "Grafana: http://localhost:3000 (admin/${GRAFANA_PASSWORD})"
echo "Prometheus: http://localhost:9090"
echo "Alertmanager: http://localhost:9093"
```

> **PRA** : Cette stack permet de démarrer le monitoring rapidement en cas de reconstruction du cluster. Les configs sont versionnées et reproductibles.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-02-logging-centralise]]
