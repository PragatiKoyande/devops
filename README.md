
D:\pragati\HELM_LATEST_26082026>k exec -n logging loki-58886b45cd-fhpdj -- sh -c "du -h -d 2 /var/loki 2>/dev/null | sort -h"
4.0K    /var/loki/boltdb-shipper-cache
4.0K    /var/loki/rules
8.0K    /var/loki/boltdb-shipper-active/uploader
16.0K   /var/loki/lost+found
24.0K   /var/loki/boltdb-shipper-compactor/deletion
464.0K  /var/loki/boltdb-shipper-active/index_20815
476.0K  /var/loki/boltdb-shipper-active
1016.0K /var/loki/chunks/index
8.5M    /var/loki/wal/checkpoint.027028
8.8M    /var/loki/wal/checkpoint.027029.tmp
331.6M  /var/loki/boltdb-shipper-compactor
331.6M  /var/loki/boltdb-shipper-compactor/retention
554.3M  /var/loki/wal
92.0G   /var/loki/chunks
92.9G   /var/loki

D:\pragati\HELM_LATEST_26082026>k exec -n logging loki-58886b45cd-fhpdj -- sh -c "du -h /var/loki 2>/dev/null | sort -h | tail -40"
4.0K    /var/loki/boltdb-shipper-cache
4.0K    /var/loki/rules
8.0K    /var/loki/boltdb-shipper-active/uploader
8.0K    /var/loki/chunks/index/delete_requests
16.0K   /var/loki/lost+found
20.0K   /var/loki/boltdb-shipper-compactor/deletion/delete_requests
24.0K   /var/loki/boltdb-shipper-compactor/deletion
68.0K   /var/loki/chunks/index/index_20815
108.0K  /var/loki/chunks/index/index_20813
112.0K  /var/loki/chunks/index/index_20808
116.0K  /var/loki/chunks/index/index_20809
120.0K  /var/loki/chunks/index/index_20810
140.0K  /var/loki/chunks/index/index_20812
160.0K  /var/loki/chunks/index/index_20814
180.0K  /var/loki/chunks/index/index_20811
464.0K  /var/loki/boltdb-shipper-active/index_20815
476.0K  /var/loki/boltdb-shipper-active
1016.0K /var/loki/chunks/index
8.5M    /var/loki/wal/checkpoint.027028
8.8M    /var/loki/wal/checkpoint.027029.tmp
331.5M  /var/loki/boltdb-shipper-compactor/retention/filesystem/markers
331.6M  /var/loki/boltdb-shipper-compactor
331.6M  /var/loki/boltdb-shipper-compactor/retention
331.6M  /var/loki/boltdb-shipper-compactor/retention/filesystem
554.3M  /var/loki/wal
92.0G   /var/loki/chunks
92.9G   /var/loki

D:\pragati\HELM_LATEST_26082026>k get cm loki-config -n logging -o yaml
apiVersion: v1
data:
  loki.yaml: |
    # ============================================
    # Authentication
    # ============================================
    auth_enabled: false

    # ============================================
    # Server Configuration
    # ============================================
    server:
      http_listen_port: 3100

      # Graceful shutdown support (aligned with 60s terminationGracePeriod)
      graceful_shutdown_timeout: 60s

      # Prevent slow client abuse
      http_server_read_timeout: 30s
      http_server_write_timeout: 30s
      http_server_idle_timeout: 120s

    # ============================================
    # Common Configuration
    # ============================================
    common:
      instance_addr: 127.0.0.1
      path_prefix: /var/loki

      storage:
        filesystem:
          chunks_directory: /var/loki/chunks
          rules_directory: /var/loki/rules

      replication_factor: 1  # Unchanged (single replica deployment)

      ring:
        kvstore:
          store: inmemory    # Unchanged as required

    # ============================================
    # Schema Configuration
    # ============================================
    schema_config:
      configs:
        - from: 2024-01-01
          store: boltdb-shipper
          object_store: filesystem
          schema: v11
          index:
            prefix: index_
            period: 24h

    # ============================================
    # Limits Configuration
    # ============================================
    limits_config:
      retention_period: 168h   # 7 days

      # Enterprise safety controls (added)
      ingestion_rate_mb: 8
      ingestion_burst_size_mb: 16
      max_streams_per_user: 10000
      max_global_streams_per_user: 0

    # ============================================
    # Chunk Store Configuration
    # ============================================
    chunk_store_config:
      max_look_back_period: 168h

    # ============================================
    # Compactor Configuration
    # Required for boltdb-shipper in production
    # ============================================
    compactor:
      working_directory: /var/loki/boltdb-shipper-compactor
      shared_store: filesystem
      retention_enabled: true

    # ============================================
    # Table Manager (Retention Enforcement)
    # ============================================
    table_manager:
      retention_deletes_enabled: true
      retention_period: 168h

    # ============================================
    # Ingester Configuration
    # Prevent data loss on restart
    # ============================================
    ingester:
      chunk_idle_period: 5m
      chunk_retain_period: 30s
      wal:
        enabled: true
        dir: /var/loki/wal

    # ============================================
    # Query Range Optimization
    # Protect from heavy queries
    # ============================================
    query_range:
      align_queries_with_step: true
      max_retries: 5

    # ============================================
    # Frontend (Stability tuning)
    # ============================================
    frontend:
      log_queries_longer_than: 5s
immutable: true
kind: ConfigMap
metadata:
  annotations:
    config.kubernetes.io/local-config: "true"
    description: Loki main configuration - non-production environment
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","data":{"loki.yaml":"# ============================================\n# Authentication\n# ============================================\nauth_enabled: false\n\n# ============================================\n# Server Configuration\n# ============================================\nserver:\n  http_listen_port: 3100\n\n  # Graceful shutdown support (aligned with 60s terminationGracePeriod)\n  graceful_shutdown_timeout: 60s\n\n  # Prevent slow client abuse\n  http_server_read_timeout: 30s\n  http_server_write_timeout: 30s\n  http_server_idle_timeout: 120s\n\n# ============================================\n# Common Configuration\n# ============================================\ncommon:\n  instance_addr: 127.0.0.1\n  path_prefix: /var/loki\n\n  storage:\n    filesystem:\n      chunks_directory: /var/loki/chunks\n      rules_directory: /var/loki/rules\n\n  replication_factor: 1  # Unchanged (single replica deployment)\n\n  ring:\n    kvstore:\n      store: inmemory    # Unchanged as required\n\n# ============================================\n# Schema Configuration\n# ============================================\nschema_config:\n  configs:\n    - from: 2024-01-01\n      store: boltdb-shipper\n      object_store: filesystem\n      schema: v11\n      index:\n        prefix: index_\n        period: 24h\n\n# ============================================\n# Limits Configuration\n# ============================================\nlimits_config:\n  retention_period: 168h   # 7 days\n\n  # Enterprise safety controls (added)\n  ingestion_rate_mb: 8\n  ingestion_burst_size_mb: 16\n  max_streams_per_user: 10000\n  max_global_streams_per_user: 0\n\n# ============================================\n# Chunk Store Configuration\n# ============================================\nchunk_store_config:\n  max_look_back_period: 168h\n\n# ============================================\n# Compactor Configuration\n# Required for boltdb-shipper in production\n# ============================================\ncompactor:\n  working_directory: /var/loki/boltdb-shipper-compactor\n  shared_store: filesystem\n  retention_enabled: true\n\n# ============================================\n# Table Manager (Retention Enforcement)\n# ============================================\ntable_manager:\n  retention_deletes_enabled: true\n  retention_period: 168h\n\n# ============================================\n# Ingester Configuration\n# Prevent data loss on restart\n# ============================================\ningester:\n  chunk_idle_period: 5m\n  chunk_retain_period: 30s\n  wal:\n    enabled: true\n    dir: /var/loki/wal\n\n# ============================================\n# Query Range Optimization\n# Protect from heavy queries\n# ============================================\nquery_range:\n  align_queries_with_step: true\n  max_retries: 5\n\n# ============================================\n# Frontend (Stability tuning)\n# ============================================\nfrontend:\n  log_queries_longer_than: 5s\n"},"immutable":true,"kind":"ConfigMap","metadata":{"annotations":{"config.kubernetes.io/local-config":"true","description":"Loki main configuration - non-production environment"},"labels":{"app":"loki","component":"logging","managed-by":"kubernetes"},"name":"loki-config","namespace":"logging"}}
  creationTimestamp: "2026-04-06T10:25:20Z"
  labels:
    app: loki
    component: logging
    managed-by: kubernetes
  name: loki-config
  namespace: logging
  resourceVersion: "174051422"
  uid: 28f09e68-f91d-4d48-9532-e1f1fbc6633b
