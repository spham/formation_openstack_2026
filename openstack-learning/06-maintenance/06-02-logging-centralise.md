# Logging Centralisé OpenStack

## Introduction

OpenStack génère des volumes considérables de logs répartis sur de nombreux services et nœuds. Sans centralisation, le troubleshooting devient un cauchemar : il faut se connecter à chaque serveur, chercher dans différents fichiers, corréler les timestamps. Un système de logging centralisé (ELK/EFK ou Loki) agrège tous les logs en un point unique avec recherche, filtrage et visualisation.

Pour un déploiement Kolla-Ansible, la stack ELK (Elasticsearch, Logstash/Fluentd, Kibana) est disponible en option. Alternativement, Loki offre une solution plus légère avec stockage orienté labels, idéale pour s'intégrer avec Prometheus et Grafana déjà en place.

Cette documentation couvre l'architecture de logging centralisé, la configuration pour OpenStack, les patterns de recherche efficaces, et les bonnes pratiques de rétention.

## Prérequis

- [[openstack-learning/06-maintenance/06-01-monitoring-prometheus|Monitoring avec Prometheus déployé]]
- Compréhension des architectures ELK ou Loki
- Connaissance des regex pour le parsing de logs
- Notions de requêtes Lucene ou LogQL

## Points à Apprendre

### [[Architecture ELK/EFK]]
### [[Loki et Promtail]]
### [[Configuration Fluentd]]
### [[Recherche et filtrage]]
### [[Rétention et archivage]]

## Architecture Logging

```mermaid
graph TD
    subgraph "Sources de Logs"
        OS_NOVA[Nova Logs]
        OS_NEUTRON[Neutron Logs]
        OS_CINDER[Cinder Logs]
        OS_KEYSTONE[Keystone Logs]
        SYSLOG[Syslog]
        DOCKER[Container Logs]
    end

    subgraph "Collection"
        FLUENTD[Fluentd/Fluent Bit]
        PROMTAIL[Promtail]
    end

    subgraph "Stack ELK"
        ES[Elasticsearch]
        LOGSTASH[Logstash]
        KIBANA[Kibana]
    end

    subgraph "Stack Loki"
        LOKI[Loki]
        GRAFANA[Grafana]
    end

    OS_NOVA & OS_NEUTRON & OS_CINDER & OS_KEYSTONE --> FLUENTD
    SYSLOG & DOCKER --> FLUENTD
    FLUENTD --> LOGSTASH --> ES --> KIBANA

    OS_NOVA & OS_NEUTRON & OS_CINDER & OS_KEYSTONE --> PROMTAIL
    SYSLOG & DOCKER --> PROMTAIL
    PROMTAIL --> LOKI --> GRAFANA
```

## Déploiement ELK avec Kolla-Ansible

```yaml
# /etc/kolla/globals.yml

# Activer le logging centralisé
enable_central_logging: "yes"

# Elasticsearch
enable_elasticsearch: "yes"
elasticsearch_heap_size: "4g"
elasticsearch_data_path: "/var/lib/elasticsearch"

# Kibana
enable_kibana: "yes"
kibana_external_vip: "kibana.example.com"

# Logstash ou Fluentd
enable_fluentd: "yes"
# ou
# enable_logstash: "yes"

# Rétention
elasticsearch_retention_days: 30
```

```bash
# Déployer
kolla-ansible -i multinode deploy --tags logging
```

## Configuration Fluentd

```xml
<!-- /etc/fluentd/fluent.conf -->

<!-- Sources -->
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>

<source>
  @type tail
  path /var/log/kolla/*/*.log
  pos_file /var/log/fluentd/kolla.pos
  tag kolla.*
  <parse>
    @type multiline
    format_firstline /^\d{4}-\d{2}-\d{2}/
    format1 /^(?<time>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}.\d{3}) (?<pid>\d+) (?<level>\w+) (?<logger>\S+) \[(?<request_id>[^\]]*)\] (?<message>.*)/
  </parse>
</source>

<!-- Filters -->
<filter kolla.**>
  @type record_transformer
  <record>
    hostname "#{Socket.gethostname}"
    environment "production"
  </record>
</filter>

<filter kolla.nova.**>
  @type record_transformer
  <record>
    service "nova"
  </record>
</filter>

<filter kolla.neutron.**>
  @type record_transformer
  <record>
    service "neutron"
  </record>
</filter>

<!-- Output vers Elasticsearch -->
<match kolla.**>
  @type elasticsearch
  host elasticsearch
  port 9200
  index_name openstack-logs
  type_name _doc
  include_timestamp true
  <buffer>
    @type file
    path /var/log/fluentd/buffer/elasticsearch
    flush_mode interval
    flush_interval 5s
    retry_max_interval 30
    retry_forever true
  </buffer>
</match>
```

## Configuration Loki

```yaml
# loki-config.yaml

auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2024-01-01
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  boltdb_shipper:
    active_index_directory: /loki/boltdb-shipper-active
    cache_location: /loki/boltdb-shipper-cache
    shared_store: filesystem
  filesystem:
    directory: /loki/chunks

limits_config:
  enforce_metric_name: false
  reject_old_samples: true
  reject_old_samples_max_age: 168h
  max_entries_limit_per_query: 5000

chunk_store_config:
  max_look_back_period: 0s

table_manager:
  retention_deletes_enabled: true
  retention_period: 720h  # 30 jours
```

### Promtail Configuration

```yaml
# promtail-config.yaml

server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  # OpenStack logs
  - job_name: openstack
    static_configs:
      - targets:
          - localhost
        labels:
          job: openstack
          __path__: /var/log/kolla/*/*.log
    pipeline_stages:
      - multiline:
          firstline: '^\d{4}-\d{2}-\d{2}'
          max_wait_time: 3s
      - regex:
          expression: '^(?P<timestamp>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3}) (?P<pid>\d+) (?P<level>\w+) (?P<logger>\S+) \[(?P<request_id>[^\]]*)\] (?P<message>.*)'
      - labels:
          level:
          logger:
      - timestamp:
          source: timestamp
          format: '2006-01-02 15:04:05.000'

  # Syslog
  - job_name: syslog
    static_configs:
      - targets:
          - localhost
        labels:
          job: syslog
          __path__: /var/log/syslog

  # Docker containers
  - job_name: containers
    static_configs:
      - targets:
          - localhost
        labels:
          job: containers
          __path__: /var/lib/docker/containers/*/*.log
    pipeline_stages:
      - json:
          expressions:
            output: log
            stream: stream
            attrs:
      - json:
          expressions:
            tag:
          source: attrs
      - regex:
          expression: '^/var/lib/docker/containers/(?P<container_id>[^/]+)/.*'
          source: filename
      - labels:
          container_id:
          tag:
          stream:
      - output:
          source: output
```

## Recherche dans Kibana

### Requêtes Lucene Utiles

```
# Erreurs Nova des dernières 24h
service:nova AND level:ERROR

# Erreurs liées à une instance spécifique
instance_uuid:"abc123-def456-..."

# Erreurs réseau Neutron
service:neutron AND (message:*error* OR message:*failed*)

# Requêtes d'un utilisateur spécifique
user_id:"user123" AND timestamp:[now-1h TO now]

# Timeouts API
message:*timeout* AND service:(nova OR neutron OR cinder)

# Erreurs d'authentification
service:keystone AND (message:*unauthorized* OR message:*forbidden*)

# Problèmes RabbitMQ
service:* AND message:*amqp* AND level:ERROR

# Erreurs spécifiques à un nœud compute
hostname:compute-01 AND level:ERROR
```

### Requêtes LogQL (Loki)

```logql
# Erreurs Nova
{service="nova"} |= "ERROR"

# Logs avec request_id spécifique
{job="openstack"} |~ "req-abc123.*"

# Parsing et filtrage
{service="nova"} | logfmt | level="ERROR" | line_format "{{.message}}"

# Comptage d'erreurs par service
sum(rate({job="openstack"} |= "ERROR" [5m])) by (service)

# Latence des requêtes API (si logué)
{service="nova"} | regexp `took (?P<duration>\d+\.\d+)s` | duration > 1.0

# Top 10 des messages d'erreur
topk(10, sum by (message) (count_over_time({level="ERROR"}[1h])))
```

## Dashboard Grafana pour Loki

```json
{
  "title": "OpenStack Logs Overview",
  "panels": [
    {
      "title": "Error Rate by Service",
      "type": "timeseries",
      "targets": [
        {
          "expr": "sum(rate({job=\"openstack\"} |= \"ERROR\" [5m])) by (service)",
          "legendFormat": "{{service}}"
        }
      ]
    },
    {
      "title": "Recent Errors",
      "type": "logs",
      "targets": [
        {
          "expr": "{job=\"openstack\"} |= \"ERROR\" | line_format \"{{.service}}: {{.message}}\""
        }
      ]
    },
    {
      "title": "Log Volume",
      "type": "stat",
      "targets": [
        {
          "expr": "sum(rate({job=\"openstack\"}[5m]))"
        }
      ]
    },
    {
      "title": "Logs by Level",
      "type": "piechart",
      "targets": [
        {
          "expr": "sum by (level) (count_over_time({job=\"openstack\"}[1h]))"
        }
      ]
    }
  ]
}
```

## Index Patterns Elasticsearch

```json
// Index template pour OpenStack
PUT _index_template/openstack-logs
{
  "index_patterns": ["openstack-logs-*"],
  "template": {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1,
      "index.lifecycle.name": "openstack-logs-policy"
    },
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" },
        "message": { "type": "text" },
        "level": { "type": "keyword" },
        "service": { "type": "keyword" },
        "hostname": { "type": "keyword" },
        "request_id": { "type": "keyword" },
        "instance_uuid": { "type": "keyword" },
        "user_id": { "type": "keyword" },
        "project_id": { "type": "keyword" }
      }
    }
  }
}

// ILM Policy
PUT _ilm/policy/openstack-logs-policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "50gb",
            "max_age": "1d"
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "shrink": {
            "number_of_shards": 1
          },
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

## Alerting sur Logs

```yaml
# Alertmanager rules basées sur logs (via Loki)

groups:
  - name: log-alerts
    rules:
      - alert: HighErrorRate
        expr: sum(rate({job="openstack"} |= "ERROR" [5m])) by (service) > 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High error rate in {{ $labels.service }}"

      - alert: AuthenticationFailures
        expr: sum(rate({service="keystone"} |= "unauthorized" [5m])) > 5
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Multiple authentication failures detected"

      - alert: DatabaseConnectionErrors
        expr: sum(rate({job="openstack"} |~ "database|mysql|mariadb" |= "error" [5m])) > 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Database connection errors detected"
```

## Diagramme Flux de Logs

```mermaid
sequenceDiagram
    participant Service as OpenStack Service
    participant File as Log File
    participant Agent as Fluentd/Promtail
    participant Store as ES/Loki
    participant UI as Kibana/Grafana

    Service->>File: Write log
    Agent->>File: Tail file
    Agent->>Agent: Parse & Enrich
    Agent->>Store: Send logs
    Store->>Store: Index & Store
    UI->>Store: Query
    Store->>UI: Results
```

## Erreurs Courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| "Elasticsearch OOM" | Heap trop petit | Augmenter elasticsearch_heap_size |
| "Log parsing failed" | Format non reconnu | Ajuster le pattern regex |
| "Buffer overflow" | Trop de logs | Augmenter buffer, réduire log level |
| "Index read-only" | Disk full | Libérer espace, ajuster watermarks |
| "Query timeout" | Requête trop large | Réduire la plage temporelle |

## Checkpoint

- [ ] Je comprends les différences entre ELK et Loki pour le logging centralisé
- [ ] J'ai déployé une stack de logging (ELK ou Loki) avec Kolla-Ansible
- [ ] J'ai configuré Fluentd ou Promtail pour collecter les logs OpenStack
- [ ] Je sais effectuer des recherches efficaces dans Kibana ou Grafana
- [ ] J'ai configuré la rétention et l'archivage des logs

## Ressources

- [Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Fluentd Documentation](https://docs.fluentd.org/)
- [OpenStack Logging Guide](https://docs.openstack.org/operations-guide/ops-logging.html)

## Automatisation

### Stack Loki + Promtail avec Docker Compose

```yaml
# docker-compose-logging.yml

version: '3.8'

services:
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yaml:/etc/loki/loki-config.yaml
      - loki_data:/loki
    command: -config.file=/etc/loki/loki-config.yaml
    restart: unless-stopped
    networks:
      - logging

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ./promtail/promtail-config.yaml:/etc/promtail/promtail-config.yaml
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
    command: -config.file=/etc/promtail/promtail-config.yaml
    restart: unless-stopped
    networks:
      - logging
    depends_on:
      - loki

  grafana:
    image: grafana/grafana:latest
    container_name: grafana-logging
    ports:
      - "3001:3000"
    volumes:
      - grafana_logging_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
    restart: unless-stopped
    networks:
      - logging
    depends_on:
      - loki

volumes:
  loki_data:
  grafana_logging_data:

networks:
  logging:
    driver: bridge
```

```bash
#!/bin/bash
# deploy-logging.sh - Déploiement automatisé de la stack logging

set -euo pipefail

LOGGING_DIR="/opt/logging"
GRAFANA_PASSWORD=$(openssl rand -base64 16)

# Créer la structure
mkdir -p ${LOGGING_DIR}/{loki,promtail,grafana/provisioning/datasources}

# Configuration Loki
cat > ${LOGGING_DIR}/loki/loki-config.yaml << 'EOF'
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2024-01-01
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

limits_config:
  retention_period: 720h  # 30 jours
EOF

# Configuration Promtail
cat > ${LOGGING_DIR}/promtail/promtail-config.yaml << 'EOF'
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: openstack
    static_configs:
      - targets:
          - localhost
        labels:
          job: openstack
          __path__: /var/log/kolla/*/*.log
    pipeline_stages:
      - multiline:
          firstline: '^\d{4}-\d{2}-\d{2}'
          max_wait_time: 3s
      - regex:
          expression: '^(?P<timestamp>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3}) (?P<pid>\d+) (?P<level>\w+) (?P<logger>\S+) \[(?P<request_id>[^\]]*)\] (?P<message>.*)'
      - labels:
          level:
          logger:
      - timestamp:
          source: timestamp
          format: '2006-01-02 15:04:05.000'
EOF

# Provisionner Grafana datasource
cat > ${LOGGING_DIR}/grafana/provisioning/datasources/loki.yml << EOF
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
    isDefault: true
EOF

# Déployer
cd ${LOGGING_DIR}
echo "GRAFANA_PASSWORD=${GRAFANA_PASSWORD}" > .env
docker-compose -f docker-compose-logging.yml up -d

echo "Logging stack déployée!"
echo "Grafana: http://localhost:3001 (admin/${GRAFANA_PASSWORD})"
echo "Loki: http://localhost:3100"
```

> **PRA** : Cette stack de logging centralisé permet de collecter rapidement tous les logs OpenStack en cas d'incident. Promtail collecte automatiquement les logs de Kolla-Ansible et les envoie à Loki pour l'analyse dans Grafana.

---

**Prochaine étape** : [[openstack-learning/06-maintenance/06-03-backup-restoration]]
