kubectl exec -it <grafana-pod-name> -n prod-cbops -- \
wget -S -O- http://loki.logging.svc.cluster.local:3100/ready