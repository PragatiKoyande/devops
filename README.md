kubectl exec -it grafana-78644d4775-b7kxx -n prod-cbops -- \
wget -T 5 -S -O- http://loki.logging.svc.cluster.local:3100/ready