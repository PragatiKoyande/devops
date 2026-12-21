kubectl exec -it <grafana-pod-name> -n prod-cbops -- \
wget -T 5 -S -O- http://loki.logging.svc.cluster.local:3100/ready



kubectl exec -it <grafana-pod-name> -n prod-cbops -- \
wget -T 10 -O- http://loki.logging.svc.cluster.local:3100/loki/api/v1/labels



kubectl exec -it loki-$(kubectl get pods -n logging -l app=loki -o jsonpath='{.items[0].metadata.name}' | sed 's/^loki-//') -n logging -- \
wget -qO- http://localhost:3100/loki/api/v1/labels




kubectl exec -it <loki-pod-name> -n logging -- \
wget -qO- http://localhost:3100/loki/api/v1/labels