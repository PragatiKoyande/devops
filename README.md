[root@fcprodkubjump PROD-Granafa]# kubectl exec -it grafana-78644d4775-b7kxx -n prod-cbops -- wget -S -O- http://loki.logging.svc.cluster.local:3100/ready
Connecting to loki.logging.svc.cluster.local:3100 (10.96.22.116:3100)
[root@fcprodkubjump PROD-Granafa]# kubectl exec -it grafana-78644d4775-b7kxx -n prod-cbops -- wget -S -O- http://loki.logging.svc.cluster.local:3100/ready
Connecting to loki.logging.svc.cluster.local:3100 (10.96.22.116:3100)
