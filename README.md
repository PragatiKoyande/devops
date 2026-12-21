[root@fcprodkubjump Microservices_old]# kubectl get cm prometheus-server -n tanzu-system-monitoring -o yaml
apiVersion: v1
data:
  alerting_rules.yml: |
    {}
  alerts: |
    {}
  prometheus.yml: |
    global:
      evaluation_interval: 1m
      scrape_interval: 1m
      scrape_timeout: 10s
    rule_files:
    - /etc/config/alerting_rules.yml
    - /etc/config/recording_rules.yml
    - /etc/config/alerts
    - /etc/config/rules
    scrape_configs:
    - job_name: prometheus
      scrape_interval: 5s
      static_configs:
      - targets:
        - localhost:9090
    - job_name: prometheus-pushgateway
      honor_labels: true
      kubernetes_sd_configs:
      - role: service
      relabel_configs:
      - source_labels:
        - __meta_kubernetes_service_annotation_prometheus_io_probe
        action: keep
        regex: pushgateway
    - job_name: kube-state-metrics
      static_configs:
      - targets:
        - prometheus-kube-state-metrics.tanzu-system-monitoring.svc.cluster.local:8080
    - job_name: node-exporter
      static_configs:
      - targets:
        - prometheus-node-exporter.tanzu-system-monitoring.svc.cluster.local:9100
    - job_name: kubernetes-pods
      kubernetes_sd_configs:
      - role: pod
      relabel_configs:
      - source_labels:
        - __meta_kubernetes_pod_annotation_prometheus_io_scrape
        action: keep
        regex: true
      - source_labels:
        - __meta_kubernetes_pod_annotation_prometheus_io_scheme
        action: replace
        target_label: __scheme__
        regex: (https?)
      - source_labels:
        - __meta_kubernetes_pod_annotation_prometheus_io_path
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels:
        - __address__
        - __meta_kubernetes_pod_annotation_prometheus_io_port
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
      - action: labelmap
        regex: __meta_kubernetes_pod_label_(.+)
      - source_labels:
        - __meta_kubernetes_namespace
        action: replace
        target_label: kubernetes_namespace
      - source_labels:
        - __meta_kubernetes_pod_name
        action: replace
        target_label: kubernetes_pod_name
      tls_config:
        ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        insecure_skip_verify: true
      bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    - job_name: kubernetes-nodes-cadvisor
      kubernetes_sd_configs:
      - role: node
      relabel_configs:
      - action: labelmap
        regex: __meta_kubernetes_node_label_(.+)
      - replacement: kubernetes.default.svc:443
        target_label: __address__
      - regex: (.+)
        replacement: /api/v1/nodes/$1/proxy/metrics/cadvisor
        source_labels:
        - __meta_kubernetes_node_name
        target_label: __metrics_path__
      scheme: https
      tls_config:
        ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        insecure_skip_verify: true
      bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    - job_name: kubernetes-apiservers
      kubernetes_sd_configs:
      - role: endpoints
      relabel_configs:
      - action: keep
        regex: default;kubernetes;https
        source_labels:
        - __meta_kubernetes_namespace
        - __meta_kubernetes_service_name
        - __meta_kubernetes_endpoint_port_name
      scheme: https
      tls_config:
        ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        insecure_skip_verify: true
      bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    alerting:
      alertmanagers:
      - scheme: http
        static_configs:
        - targets:
          - alertmanager.tanzu-system-monitoring.svc:80
      - kubernetes_sd_configs:
        - role: pod
        relabel_configs:
        - source_labels:
          - __meta_kubernetes_namespace
          regex: default
          action: keep
        - source_labels:
          - __meta_kubernetes_pod_label_app
          regex: prometheus
          action: keep
        - source_labels:
          - __meta_kubernetes_pod_label_component
          regex: alertmanager
          action: keep
        - source_labels:
          - __meta_kubernetes_pod_annotation_prometheus_io_probe
          regex: .*
          action: keep
        - source_labels:
          - __meta_kubernetes_pod_container_port_number
          regex: null
          action: drop
  recording_rules.yml: |
    groups:
      - name: kube-apiserver.rules
        interval: 3m
        rules:
        - expr: |2
            (
              (
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[1d]))
                -
                (
                  (
                    sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[1d]))
                    or
                    vector(0)
                  )
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[1d]))
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[1d]))
                )
              )
              +
              ## errors
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET",code=~"5.."}[1d]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[1d]))
          labels:
            verb: read
          record: apiserver_request:burnrate1d
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[1h]))
                -
                (
                  (
                    sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[1h]))
                    or
                    vector(0)
                  )
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[1h]))
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[1h]))
                )
              )
              +
              ## errors
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET",code=~"5.."}[1h]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[1h]))
          labels:
            verb: read
          record: apiserver_request:burnrate1h
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[2h]))
                -
                (
                  (
                    sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[2h]))
                    or
                    vector(0)
                  )
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[2h]))
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[2h]))
                )
              )
              +
              ## errors
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET",code=~"5.."}[2h]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[2h]))
          labels:
            verb: read
          record: apiserver_request:burnrate2h
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[30m]))
                -
                (
                  (
                    sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[30m]))
                    or
                    vector(0)
                  )
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[30m]))
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[30m]))
                )
              )
              +
              ## errors
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET",code=~"5.."}[30m]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[30m]))
          labels:
            verb: read
          record: apiserver_request:burnrate30m
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[3d]))
                -
                (
                  (
                    sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[3d]))
                    or
                    vector(0)
                  )
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[3d]))
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[3d]))
                )
              )
              +
              ## errors
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET",code=~"5.."}[3d]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[3d]))
          labels:
            verb: read
          record: apiserver_request:burnrate3d
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[5m]))
                -
                (
                  (
                    sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[5m]))
                    or
                    vector(0)
                  )
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[5m]))
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[5m]))
                )
              )
              +
              ## errors
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET",code=~"5.."}[5m]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[5m]))
          labels:
            verb: read
          record: apiserver_request:burnrate5m
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[6h]))
                -
                (
                  (
                    sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[6h]))
                    or
                    vector(0)
                  )
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[6h]))
                  +
                  sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[6h]))
                )
              )
              +
              ## errors
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET",code=~"5.."}[6h]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[6h]))
          labels:
            verb: read
          record: apiserver_request:burnrate6h
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[1d]))
                -
                sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",le="1"}[1d]))
              )
              +
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",code=~"5.."}[1d]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[1d]))
          labels:
            verb: write
          record: apiserver_request:burnrate1d
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[1h]))
                -
                sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",le="1"}[1h]))
              )
              +
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",code=~"5.."}[1h]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[1h]))
          labels:
            verb: write
          record: apiserver_request:burnrate1h
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[2h]))
                -
                sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",le="1"}[2h]))
              )
              +
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",code=~"5.."}[2h]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[2h]))
          labels:
            verb: write
          record: apiserver_request:burnrate2h
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[30m]))
                -
                sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",le="1"}[30m]))
              )
              +
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",code=~"5.."}[30m]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[30m]))
          labels:
            verb: write
          record: apiserver_request:burnrate30m
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[3d]))
                -
                sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",le="1"}[3d]))
              )
              +
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",code=~"5.."}[3d]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[3d]))
          labels:
            verb: write
          record: apiserver_request:burnrate3d
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[5m]))
                -
                sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",le="1"}[5m]))
              )
              +
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",code=~"5.."}[5m]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[5m]))
          labels:
            verb: write
          record: apiserver_request:burnrate5m
        - expr: |2
            (
              (
                ## too slow
                sum(rate(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[6h]))
                -
                sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",le="1"}[6h]))
              )
              +
              sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE",code=~"5.."}[6h]))
            )
            /
            sum(rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[6h]))
          labels:
            verb: write
          record: apiserver_request:burnrate6h
        - expr: |
            sum by (code,resource) (rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"LIST|GET"}[5m]))
          labels:
            verb: read
          record: code_resource:apiserver_request_total:rate5m
        - expr: |
            sum by (code,resource) (rate(apiserver_request_total{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[5m]))
          labels:
            verb: write
          record: code_resource:apiserver_request_total:rate5m
        - expr: |
            histogram_quantile(0.99, sum by (le, resource) (rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET"}[5m]))) > 0
          labels:
            quantile: "0.99"
            verb: read
          record: cluster_quantile:apiserver_request_duration_seconds:histogram_quantile
        - expr: |
            histogram_quantile(0.99, sum by (le, resource) (rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"POST|PUT|PATCH|DELETE"}[5m]))) > 0
          labels:
            quantile: "0.99"
            verb: write
          record: cluster_quantile:apiserver_request_duration_seconds:histogram_quantile
        - expr: |2
            sum(rate(apiserver_request_duration_seconds_sum{subresource!="log",verb!~"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT"}[5m])) without(instance, pod)
            /
            sum(rate(apiserver_request_duration_seconds_count{subresource!="log",verb!~"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT"}[5m])) without(instance, pod)
          record: cluster:apiserver_request_duration_seconds:mean5m
        - expr: |
            histogram_quantile(0.99, sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",subresource!="log",verb!~"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT"}[5m])) without(instance, pod))
          labels:
            quantile: "0.99"
          record: cluster_quantile:apiserver_request_duration_seconds:histogram_quantile
        - expr: |
            histogram_quantile(0.9, sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",subresource!="log",verb!~"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT"}[5m])) without(instance, pod))
          labels:
            quantile: "0.9"
          record: cluster_quantile:apiserver_request_duration_seconds:histogram_quantile
        - expr: |
            histogram_quantile(0.5, sum(rate(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",subresource!="log",verb!~"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT"}[5m])) without(instance, pod))
          labels:
            quantile: "0.5"
          record: cluster_quantile:apiserver_request_duration_seconds:histogram_quantile
      - interval: 3m
        name: kube-apiserver-availability.rules
        rules:
        - expr: |2
            1 - (
              (
                ## write too slow
                sum(increase(apiserver_request_duration_seconds_count{verb=~"POST|PUT|PATCH|DELETE"}[30d]))
                -
                sum(increase(apiserver_request_duration_seconds_bucket{verb=~"POST|PUT|PATCH|DELETE",le="1"}[30d]))
              ) +
              (
                ## read too slow
                sum(increase(apiserver_request_duration_seconds_count{verb=~"LIST|GET"}[30d]))
                -
                (
                  (
                    sum(increase(apiserver_request_duration_seconds_bucket{verb=~"LIST|GET",scope=~"resource|",le="0.1"}[30d]))
                    or
                    vector(0)
                  )
                  +
                  sum(increase(apiserver_request_duration_seconds_bucket{verb=~"LIST|GET",scope="namespace",le="0.5"}[30d]))
                  +
                  sum(increase(apiserver_request_duration_seconds_bucket{verb=~"LIST|GET",scope="cluster",le="5"}[30d]))
                )
              ) +
              ## errors
              sum(code:apiserver_request_total:increase30d{code=~"5.."} or vector(0))
            )
            /
            sum(code:apiserver_request_total:increase30d)
          labels:
            verb: all
          record: apiserver_request:availability30d
        - expr: |2
            1 - (
              sum(increase(apiserver_request_duration_seconds_count{job="kubernetes-apiservers",verb=~"LIST|GET"}[30d]))
              -
              (
                ## too slow
                (
                  sum(increase(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope=~"resource|",le="0.1"}[30d]))
                  or
                  vector(0)
                )
                +
                sum(increase(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="namespace",le="0.5"}[30d]))
                +
                sum(increase(apiserver_request_duration_seconds_bucket{job="kubernetes-apiservers",verb=~"LIST|GET",scope="cluster",le="5"}[30d]))
              )
              +
              ## errors
              sum(code:apiserver_request_total:increase30d{verb="read",code=~"5.."} or vector(0))
            )
            /
            sum(code:apiserver_request_total:increase30d{verb="read"})
          labels:
            verb: read
          record: apiserver_request:availability30d
        - expr: |2
            1 - (
              (
                ## too slow
                sum(increase(apiserver_request_duration_seconds_count{verb=~"POST|PUT|PATCH|DELETE"}[30d]))
                -
                sum(increase(apiserver_request_duration_seconds_bucket{verb=~"POST|PUT|PATCH|DELETE",le="1"}[30d]))
              )
              +
              ## errors
              sum(code:apiserver_request_total:increase30d{verb="write",code=~"5.."} or vector(0))
            )
            /
            sum(code:apiserver_request_total:increase30d{verb="write"})
          labels:
            verb: write
          record: apiserver_request:availability30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="LIST",code=~"2.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="GET",code=~"2.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="POST",code=~"2.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PUT",code=~"2.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PATCH",code=~"2.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="DELETE",code=~"2.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="LIST",code=~"3.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="GET",code=~"3.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="POST",code=~"3.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PUT",code=~"3.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PATCH",code=~"3.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="DELETE",code=~"3.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="LIST",code=~"4.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="GET",code=~"4.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="POST",code=~"4.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PUT",code=~"4.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PATCH",code=~"4.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="DELETE",code=~"4.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="LIST",code=~"5.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="GET",code=~"5.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="POST",code=~"5.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PUT",code=~"5.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="PATCH",code=~"5.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code, verb) (increase(apiserver_request_total{job="kubernetes-apiservers",verb="DELETE",code=~"5.."}[30d]))
          record: code_verb:apiserver_request_total:increase30d
        - expr: |
            sum by (code) (code_verb:apiserver_request_total:increase30d{verb=~"LIST|GET"})
          labels:
            verb: read
          record: code:apiserver_request_total:increase30d
        - expr: |
            sum by (code) (code_verb:apiserver_request_total:increase30d{verb=~"POST|PUT|PATCH|DELETE"})
          labels:
            verb: write
          record: code:apiserver_request_total:increase30d
  rules: |
    {}
  web_config.yml: |
    {}
kind: ConfigMap
metadata:
  annotations:
    kapp.k14s.io/identity: v1;tanzu-system-monitoring//ConfigMap/prometheus-server;v1
    kapp.k14s.io/original: '{"apiVersion":"v1","data":{"alerting_rules.yml":"{}\n","alerts":"{}\n","prometheus.yml":"global:\n  evaluation_interval:
      1m\n  scrape_interval: 1m\n  scrape_timeout: 10s\nrule_files:\n- /etc/config/alerting_rules.yml\n-
      /etc/config/recording_rules.yml\n- /etc/config/alerts\n- /etc/config/rules\nscrape_configs:\n-
      job_name: prometheus\n  scrape_interval: 5s\n  static_configs:\n  - targets:\n    -
      localhost:9090\n- job_name: prometheus-pushgateway\n  honor_labels: true\n  kubernetes_sd_configs:\n  -
      role: service\n  relabel_configs:\n  - source_labels:\n    - __meta_kubernetes_service_annotation_prometheus_io_probe\n    action:
      keep\n    regex: pushgateway\n- job_name: kube-state-metrics\n  static_configs:\n  -
      targets:\n    - prometheus-kube-state-metrics.tanzu-system-monitoring.svc.cluster.local:8080\n-
      job_name: node-exporter\n  static_configs:\n  - targets:\n    - prometheus-node-exporter.tanzu-system-monitoring.svc.cluster.local:9100\n-
      job_name: kubernetes-pods\n  kubernetes_sd_configs:\n  - role: pod\n  relabel_configs:\n  -
      source_labels:\n    - __meta_kubernetes_pod_annotation_prometheus_io_scrape\n    action:
      keep\n    regex: true\n  - source_labels:\n    - __meta_kubernetes_pod_annotation_prometheus_io_scheme\n    action:
      replace\n    target_label: __scheme__\n    regex: (https?)\n  - source_labels:\n    -
      __meta_kubernetes_pod_annotation_prometheus_io_path\n    action: replace\n    target_label:
      __metrics_path__\n    regex: (.+)\n  - source_labels:\n    - __address__\n    -
      __meta_kubernetes_pod_annotation_prometheus_io_port\n    action: replace\n    regex:
      ([^:]+)(?::\\d+)?;(\\d+)\n    replacement: $1:$2\n    target_label: __address__\n  -
      action: labelmap\n    regex: __meta_kubernetes_pod_label_(.+)\n  - source_labels:\n    -
      __meta_kubernetes_namespace\n    action: replace\n    target_label: kubernetes_namespace\n  -
      source_labels:\n    - __meta_kubernetes_pod_name\n    action: replace\n    target_label:
      kubernetes_pod_name\n  tls_config:\n    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt\n    insecure_skip_verify:
      true\n  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token\n-
      job_name: kubernetes-nodes-cadvisor\n  kubernetes_sd_configs:\n  - role: node\n  relabel_configs:\n  -
      action: labelmap\n    regex: __meta_kubernetes_node_label_(.+)\n  - replacement:
      kubernetes.default.svc:443\n    target_label: __address__\n  - regex: (.+)\n    replacement:
      /api/v1/nodes/$1/proxy/metrics/cadvisor\n    source_labels:\n    - __meta_kubernetes_node_name\n    target_label:
      __metrics_path__\n  scheme: https\n  tls_config:\n    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt\n    insecure_skip_verify:
      true\n  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token\n-
      job_name: kubernetes-apiservers\n  kubernetes_sd_configs:\n  - role: endpoints\n  relabel_configs:\n  -
      action: keep\n    regex: default;kubernetes;https\n    source_labels:\n    -
      __meta_kubernetes_namespace\n    - __meta_kubernetes_service_name\n    - __meta_kubernetes_endpoint_port_name\n  scheme:
      https\n  tls_config:\n    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt\n    insecure_skip_verify:
      true\n  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token\nalerting:\n  alertmanagers:\n  -
      scheme: http\n    static_configs:\n    - targets:\n      - alertmanager.tanzu-system-monitoring.svc:80\n  -
      kubernetes_sd_configs:\n    - role: pod\n    relabel_configs:\n    - source_labels:\n      -
      __meta_kubernetes_namespace\n      regex: default\n      action: keep\n    -
      source_labels:\n      - __meta_kubernetes_pod_label_app\n      regex: prometheus\n      action:
      keep\n    - source_labels:\n      - __meta_kubernetes_pod_label_component\n      regex:
      alertmanager\n      action: keep\n    - source_labels:\n      - __meta_kubernetes_pod_annotation_prometheus_io_probe\n      regex:
      .*\n      action: keep\n    - source_labels:\n      - __meta_kubernetes_pod_container_port_number\n      regex:
      null\n      action: drop\n","recording_rules.yml":"groups:\n  - name: kube-apiserver.rules\n    interval:
      3m\n    rules:\n    - expr: |2\n        (\n          (\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[1d]))\n            -\n            (\n              (\n                sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[1d]))\n                or\n                vector(0)\n              )\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[1d]))\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[1d]))\n            )\n          )\n          +\n          ##
      errors\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",code=~\"5..\"}[1d]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[1d]))\n      labels:\n        verb:
      read\n      record: apiserver_request:burnrate1d\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[1h]))\n            -\n            (\n              (\n                sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[1h]))\n                or\n                vector(0)\n              )\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[1h]))\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[1h]))\n            )\n          )\n          +\n          ##
      errors\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",code=~\"5..\"}[1h]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[1h]))\n      labels:\n        verb:
      read\n      record: apiserver_request:burnrate1h\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[2h]))\n            -\n            (\n              (\n                sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[2h]))\n                or\n                vector(0)\n              )\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[2h]))\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[2h]))\n            )\n          )\n          +\n          ##
      errors\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",code=~\"5..\"}[2h]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[2h]))\n      labels:\n        verb:
      read\n      record: apiserver_request:burnrate2h\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[30m]))\n            -\n            (\n              (\n                sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[30m]))\n                or\n                vector(0)\n              )\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[30m]))\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[30m]))\n            )\n          )\n          +\n          ##
      errors\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",code=~\"5..\"}[30m]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[30m]))\n      labels:\n        verb:
      read\n      record: apiserver_request:burnrate30m\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[3d]))\n            -\n            (\n              (\n                sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[3d]))\n                or\n                vector(0)\n              )\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[3d]))\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[3d]))\n            )\n          )\n          +\n          ##
      errors\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",code=~\"5..\"}[3d]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[3d]))\n      labels:\n        verb:
      read\n      record: apiserver_request:burnrate3d\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[5m]))\n            -\n            (\n              (\n                sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[5m]))\n                or\n                vector(0)\n              )\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[5m]))\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[5m]))\n            )\n          )\n          +\n          ##
      errors\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",code=~\"5..\"}[5m]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[5m]))\n      labels:\n        verb:
      read\n      record: apiserver_request:burnrate5m\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[6h]))\n            -\n            (\n              (\n                sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[6h]))\n                or\n                vector(0)\n              )\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[6h]))\n              +\n              sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[6h]))\n            )\n          )\n          +\n          ##
      errors\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",code=~\"5..\"}[6h]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[6h]))\n      labels:\n        verb:
      read\n      record: apiserver_request:burnrate6h\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[1d]))\n            -\n            sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[1d]))\n          )\n          +\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",code=~\"5..\"}[1d]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[1d]))\n      labels:\n        verb:
      write\n      record: apiserver_request:burnrate1d\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[1h]))\n            -\n            sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[1h]))\n          )\n          +\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",code=~\"5..\"}[1h]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[1h]))\n      labels:\n        verb:
      write\n      record: apiserver_request:burnrate1h\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[2h]))\n            -\n            sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[2h]))\n          )\n          +\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",code=~\"5..\"}[2h]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[2h]))\n      labels:\n        verb:
      write\n      record: apiserver_request:burnrate2h\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[30m]))\n            -\n            sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[30m]))\n          )\n          +\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",code=~\"5..\"}[30m]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[30m]))\n      labels:\n        verb:
      write\n      record: apiserver_request:burnrate30m\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[3d]))\n            -\n            sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[3d]))\n          )\n          +\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",code=~\"5..\"}[3d]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[3d]))\n      labels:\n        verb:
      write\n      record: apiserver_request:burnrate3d\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[5m]))\n            -\n            sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[5m]))\n          )\n          +\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",code=~\"5..\"}[5m]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[5m]))\n      labels:\n        verb:
      write\n      record: apiserver_request:burnrate5m\n    - expr: |2\n        (\n          (\n            ##
      too slow\n            sum(rate(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[6h]))\n            -\n            sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[6h]))\n          )\n          +\n          sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\",code=~\"5..\"}[6h]))\n        )\n        /\n        sum(rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[6h]))\n      labels:\n        verb:
      write\n      record: apiserver_request:burnrate6h\n    - expr: |\n        sum
      by (code,resource) (rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[5m]))\n      labels:\n        verb:
      read\n      record: code_resource:apiserver_request_total:rate5m\n    - expr:
      |\n        sum by (code,resource) (rate(apiserver_request_total{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[5m]))\n      labels:\n        verb:
      write\n      record: code_resource:apiserver_request_total:rate5m\n    - expr:
      |\n        histogram_quantile(0.99, sum by (le, resource) (rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[5m])))
      \u003e 0\n      labels:\n        quantile: \"0.99\"\n        verb: read\n      record:
      cluster_quantile:apiserver_request_duration_seconds:histogram_quantile\n    -
      expr: |\n        histogram_quantile(0.99, sum by (le, resource) (rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"POST|PUT|PATCH|DELETE\"}[5m])))
      \u003e 0\n      labels:\n        quantile: \"0.99\"\n        verb: write\n      record:
      cluster_quantile:apiserver_request_duration_seconds:histogram_quantile\n    -
      expr: |2\n        sum(rate(apiserver_request_duration_seconds_sum{subresource!=\"log\",verb!~\"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT\"}[5m]))
      without(instance, pod)\n        /\n        sum(rate(apiserver_request_duration_seconds_count{subresource!=\"log\",verb!~\"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT\"}[5m]))
      without(instance, pod)\n      record: cluster:apiserver_request_duration_seconds:mean5m\n    -
      expr: |\n        histogram_quantile(0.99, sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",subresource!=\"log\",verb!~\"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT\"}[5m]))
      without(instance, pod))\n      labels:\n        quantile: \"0.99\"\n      record:
      cluster_quantile:apiserver_request_duration_seconds:histogram_quantile\n    -
      expr: |\n        histogram_quantile(0.9, sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",subresource!=\"log\",verb!~\"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT\"}[5m]))
      without(instance, pod))\n      labels:\n        quantile: \"0.9\"\n      record:
      cluster_quantile:apiserver_request_duration_seconds:histogram_quantile\n    -
      expr: |\n        histogram_quantile(0.5, sum(rate(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",subresource!=\"log\",verb!~\"LIST|WATCH|WATCHLIST|DELETECOLLECTION|PROXY|CONNECT\"}[5m]))
      without(instance, pod))\n      labels:\n        quantile: \"0.5\"\n      record:
      cluster_quantile:apiserver_request_duration_seconds:histogram_quantile\n  -
      interval: 3m\n    name: kube-apiserver-availability.rules\n    rules:\n    -
      expr: |2\n        1 - (\n          (\n            ## write too slow\n            sum(increase(apiserver_request_duration_seconds_count{verb=~\"POST|PUT|PATCH|DELETE\"}[30d]))\n            -\n            sum(increase(apiserver_request_duration_seconds_bucket{verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[30d]))\n          )
      +\n          (\n            ## read too slow\n            sum(increase(apiserver_request_duration_seconds_count{verb=~\"LIST|GET\"}[30d]))\n            -\n            (\n              (\n                sum(increase(apiserver_request_duration_seconds_bucket{verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[30d]))\n                or\n                vector(0)\n              )\n              +\n              sum(increase(apiserver_request_duration_seconds_bucket{verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[30d]))\n              +\n              sum(increase(apiserver_request_duration_seconds_bucket{verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[30d]))\n            )\n          )
      +\n          ## errors\n          sum(code:apiserver_request_total:increase30d{code=~\"5..\"}
      or vector(0))\n        )\n        /\n        sum(code:apiserver_request_total:increase30d)\n      labels:\n        verb:
      all\n      record: apiserver_request:availability30d\n    - expr: |2\n        1
      - (\n          sum(increase(apiserver_request_duration_seconds_count{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\"}[30d]))\n          -\n          (\n            ##
      too slow\n            (\n              sum(increase(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=~\"resource|\",le=\"0.1\"}[30d]))\n              or\n              vector(0)\n            )\n            +\n            sum(increase(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"namespace\",le=\"0.5\"}[30d]))\n            +\n            sum(increase(apiserver_request_duration_seconds_bucket{job=\"kubernetes-apiservers\",verb=~\"LIST|GET\",scope=\"cluster\",le=\"5\"}[30d]))\n          )\n          +\n          ##
      errors\n          sum(code:apiserver_request_total:increase30d{verb=\"read\",code=~\"5..\"}
      or vector(0))\n        )\n        /\n        sum(code:apiserver_request_total:increase30d{verb=\"read\"})\n      labels:\n        verb:
      read\n      record: apiserver_request:availability30d\n    - expr: |2\n        1
      - (\n          (\n            ## too slow\n            sum(increase(apiserver_request_duration_seconds_count{verb=~\"POST|PUT|PATCH|DELETE\"}[30d]))\n            -\n            sum(increase(apiserver_request_duration_seconds_bucket{verb=~\"POST|PUT|PATCH|DELETE\",le=\"1\"}[30d]))\n          )\n          +\n          ##
      errors\n          sum(code:apiserver_request_total:increase30d{verb=\"write\",code=~\"5..\"}
      or vector(0))\n        )\n        /\n        sum(code:apiserver_request_total:increase30d{verb=\"write\"})\n      labels:\n        verb:
      write\n      record: apiserver_request:availability30d\n    - expr: |\n        sum
      by (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"LIST\",code=~\"2..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"GET\",code=~\"2..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"POST\",code=~\"2..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PUT\",code=~\"2..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PATCH\",code=~\"2..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"DELETE\",code=~\"2..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"LIST\",code=~\"3..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"GET\",code=~\"3..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"POST\",code=~\"3..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PUT\",code=~\"3..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PATCH\",code=~\"3..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"DELETE\",code=~\"3..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"LIST\",code=~\"4..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"GET\",code=~\"4..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"POST\",code=~\"4..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PUT\",code=~\"4..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PATCH\",code=~\"4..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"DELETE\",code=~\"4..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"LIST\",code=~\"5..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"GET\",code=~\"5..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"POST\",code=~\"5..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PUT\",code=~\"5..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"PATCH\",code=~\"5..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code, verb) (increase(apiserver_request_total{job=\"kubernetes-apiservers\",verb=\"DELETE\",code=~\"5..\"}[30d]))\n      record:
      code_verb:apiserver_request_total:increase30d\n    - expr: |\n        sum by
      (code) (code_verb:apiserver_request_total:increase30d{verb=~\"LIST|GET\"})\n      labels:\n        verb:
      read\n      record: code:apiserver_request_total:increase30d\n    - expr: |\n        sum
      by (code) (code_verb:apiserver_request_total:increase30d{verb=~\"POST|PUT|PATCH|DELETE\"})\n      labels:\n        verb:
      write\n      record: code:apiserver_request_total:increase30d\n","rules":"{}\n","web_config.yml":"{}\n"},"kind":"ConfigMap","metadata":{"labels":{"app":"prometheus","component":"server","kapp.k14s.io/app":"1776361478823014124","kapp.k14s.io/association":"v1.0a3e452b9ccb4cb6e1cdc96ec04e5eb7"},"name":"prometheus-server","namespace":"tanzu-system-monitoring"}}'
    kapp.k14s.io/original-diff-md5: c6e94dc94aed3401b5d0f26ed6c0bff3
  creationTimestamp: "2026-04-16T17:44:38Z"
  labels:
    app: prometheus
    component: server
    kapp.k14s.io/app: "1776361478823014124"
    kapp.k14s.io/association: v1.0a3e452b9ccb4cb6e1cdc96ec04e5eb7
  name: prometheus-server
  namespace: tanzu-system-monitoring
  resourceVersion: "25782560"
  uid: 05a340cf-eb85-4f8f-a48a-ac0a19b8d6b5
[root@fcprodkubjump Microservices_old]# kubectl logs prometheus-server-55ff794f7-7hbv4 -n tanzu-system-monitoring --all-containers=true --since=2h | grep -i analytics
[root@fcprodkubjump Microservices_old]# kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/actuator/health
Connecting to 127.0.0.1:9020 (127.0.0.1:9020)
  HTTP/1.1 200
  Vary: Origin
  Vary: Access-Control-Request-Method
  Vary: Access-Control-Request-Headers
  X-Content-Type-Options: nosniff
  X-XSS-Protection: 0
  Cache-Control: no-cache, no-store, max-age=0, must-revalidate
  Pragma: no-cache
  Expires: 0
  X-Frame-Options: DENY
  Content-Type: application/vnd.spring-boot.actuator.v3+json
  Transfer-Encoding: chunked
  Date: Mon, 21 Dec 2026 07:06:53 GMT
  Connection: close

writing to stdout
-                    100% |*********************************************************************************************************************************************************************************************|    49  0:00:00 ETA
written to stdout
[root@fcprodkubjump Microservices_old]# kubectl logs analytics-deployment-6f9f689fd8-4nsds -n backend --since=30m | grep -B 5 -A 10 '/metrics'
2026-12-21T06:37:24.460Z ERROR 1 --- [AnalyticsService] [-handler-125312] c.f.a.exception.GlobalExceptionHandler   : Unhandled Exception occurred:

org.springframework.web.servlet.resource.NoResourceFoundException: No static resource metrics for request '/metrics'.
        at org.springframework.web.servlet.resource.ResourceHttpRequestHandler.handleRequest(ResourceHttpRequestHandler.java:527) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.mvc.HttpRequestHandlerAdapter.handle(HttpRequestHandlerAdapter.java:50) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:963) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:866) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1000) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:892) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:622) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:874) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:710) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:132) ~[tomcat-embed-core-11.0.26.jar!/:na]
--
        at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:74) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at java.base/java.lang.VirtualThread.run(VirtualThread.java:329) ~[na:na]

2026-12-21T06:38:24.460Z ERROR 1 --- [AnalyticsService] [-handler-125335] c.f.a.exception.GlobalExceptionHandler   : Unhandled Exception occurred:

org.springframework.web.servlet.resource.NoResourceFoundException: No static resource metrics for request '/metrics'.
        at org.springframework.web.servlet.resource.ResourceHttpRequestHandler.handleRequest(ResourceHttpRequestHandler.java:527) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.mvc.HttpRequestHandlerAdapter.handle(HttpRequestHandlerAdapter.java:50) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:963) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:866) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1000) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:892) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:622) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:874) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:710) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:132) ~[tomcat-embed-core-11.0.26.jar!/:na]
--
        at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:74) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at java.base/java.lang.VirtualThread.run(VirtualThread.java:329) ~[na:na]

2026-12-21T06:39:24.460Z ERROR 1 --- [AnalyticsService] [-handler-125358] c.f.a.exception.GlobalExceptionHandler   : Unhandled Exception occurred:

org.springframework.web.servlet.resource.NoResourceFoundException: No static resource metrics for request '/metrics'.
        at org.springframework.web.servlet.resource.ResourceHttpRequestHandler.handleRequest(ResourceHttpRequestHandler.java:527) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.mvc.HttpRequestHandlerAdapter.handle(HttpRequestHandlerAdapter.java:50) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:963) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:866) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:1000) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:892) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:622) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:874) ~[spring-webmvc-7.0.9.jar!/:7.0.9]
        at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:710) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:132) ~[tomcat-embed-core-11.0.26.jar!/:na]
--
        at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:74) ~[tomcat-embed-core-11.0.26.jar!/:na]
        at java.base/java.lang.VirtualThread.run(VirtualThread.java:329) ~[na:na]
