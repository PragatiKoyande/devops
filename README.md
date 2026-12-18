kubectl exec -it grafana-78644d4775-b7kxx -n prod-cbops -- \
wget -T 5 -S -O- http://192.168.32.22:3100/ready