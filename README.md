wget -O- http://loki.logging.svc.cluster.local:3100/loki/api/v1/labels



wget -O- "http://loki.logging.svc.cluster.local:3100/loki/api/v1/query_range?query=%7Bjob%3D~%22.%2B%22%7D&limit=5"



kubectl get pods -A | grep -Ei 'fluent|promtail|alloy'