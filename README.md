kubectl run loki-debug \
  -n pp-cbops \
  --image=curlimages/curl:8.12.1 \
  --restart=Never \
  --command -- sleep 3600


kubectl exec -it loki-debug -n pp-cbops -- \
curl -v http://loki.logging.svc.cluster.local:3100/ready



kubectl exec -it loki-debug -n pp-cbops -- \
curl -s http://loki.logging.svc.cluster.local:3100/loki/api/v1/labels