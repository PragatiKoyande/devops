[root@fcprodkubjump PROD-Deployment]# k get svc loki -n logging -o wide
NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE    SELECTOR
loki   ClusterIP   10.96.22.116   <none>        3100/TCP   260d   app=loki
[root@fcprodkubjump PROD-Deployment]# k get endpoints loki -n logging -o yaml
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
apiVersion: v1
kind: Endpoints
metadata:
  annotations:
    endpoints.kubernetes.io/last-change-trigger-time: "2026-12-18T09:11:29Z"
  creationTimestamp: "2026-04-01T10:59:08Z"
  labels:
    endpoints.kubernetes.io/managed-by: endpoint-controller
  name: loki
  namespace: logging
  resourceVersion: "177570634"
  uid: b7a0d48f-461f-4b11-babd-98682b64e3cd
subsets:
- addresses:
  - ip: 192.168.32.22
    nodeName: a2p05vkscbopscls-node-pool-0-48lq6-98525-hmscw
    targetRef:
      kind: Pod
      name: loki-c74d6c988-d5nbm
      namespace: logging
      uid: aad0bb75-1e59-409e-ab9e-c96153ae9b18
  ports:
  - port: 3100
    protocol: TCP
[root@fcprodkubjump PROD-Deployment]# k get pods -n loggign -l app=loki -o wide
No resources found in loggign namespace.
[root@fcprodkubjump PROD-Deployment]# k get pods -n logging -l app=loki -o wide
NAME                   READY   STATUS    RESTARTS   AGE   IP              NODE                                             NOMINATED NODE   READINESS GATES
loki-c74d6c988-d5nbm   1/1     Running   0          32m   192.168.32.22   a2p05vkscbopscls-node-pool-0-48lq6-98525-hmscw   <none>           <none>
[root@fcprodkubjump PROD-Deployment]# kubectl exec -it loki-5cd6b94bc8-xp56m -n logging -- \
wget -T 5 -S -O- http://127.0.0.1:3100/ready
Error from server (NotFound): pods "loki-5cd6b94bc8-xp56m" not found
[root@fcprodkubjump PROD-Deployment]# kubectl exec -it loki-c74d6c988-d5nbm -n logging -- wget -T 5 -S -O- http://127.0.0.1:3100/ready
Connecting to 127.0.0.1:3100 (127.0.0.1:3100)
  HTTP/1.1 200 OK
  Content-Type: text/plain; charset=utf-8
  X-Content-Type-Options: nosniff
  Date: Fri, 18 Dec 2026 09:44:42 GMT
  Content-Length: 6
  Connection: close

writing to stdout
ready
-                    100% |********************************|     6  0:00:00 ETA
written to stdout
[root@fcprodkubjump PROD-Deployment]# k get pods -n cbops
No resources found in cbops namespace.
[root@fcprodkubjump PROD-Deployment]# k get pods -n prod-cbops
NAME                                   READY   STATUS    RESTARTS   AGE
grafana-78644d4775-b7kxx               1/1     Running   0          25m
react-app-deployment-ff9c97f75-bscf9   1/1     Running   0          7d19h
react-app-deployment-ff9c97f75-d8d6n   1/1     Running   0          40h
[root@fcprodkubjump PROD-Deployment]# kubectl exec -it grafana-78644d4775-b7kxx -n prod-cbops -- \
wget -T 5 -S -O- http://loki.logging.svc.cluster.local:3100/ready
Connecting to loki.logging.svc.cluster.local:3100 (10.96.22.116:3100)
wget: download timed out
command terminated with exit code 1
[root@fcprodkubjump PROD-Deployment]# k get networkpolicy -n prod-cbops
NAME                          POD-SELECTOR        AGE
airflow-postgress-db-egress   <none>              266d
allow-druid-lb                <none>              196d
allow-egress-to-backend       <none>              267d
allow-ldap-egress             app=login-backend   268d
allow-oracle-db-egress        <none>              268d
allow-redis-egress            app=login-backend   268d
[root@fcprodkubjump PROD-Deployment]# k get networkpolicy -n logging
No resources found in logging namespace.
[root@fcprodkubjump PROD-Deployment]# k logs de
debezium-server-65d5956789-zl8jj  deployments/
[root@fcprodkubjump PROD-Deployment]# k logs deployments/loki -n logging --since=15m
level=info ts=2026-12-18T09:32:29.993240169Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:32:29.99329425Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:32:29.997508143Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:32:29.997536405Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:32:29.997556635Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:32:29.997632058Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:32:29.997638408Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:32:35.284486421Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:33:29.993077444Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:33:29.993129002Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:33:29.993137484Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:33:29.993143343Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:33:29.998344146Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:33:29.998397236Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:33:29.998402354Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:33:35.285297998Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:34:29.99337514Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:34:29.993439026Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:34:29.99344855Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:34:29.993454229Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:34:29.997647571Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:34:29.997734521Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:34:29.997740661Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:34:35.284599029Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:35:06.267240775Z caller=checkpoint.go:498 msg="atomic checkpoint finished" old=/var/loki/wal/checkpoint.074431.tmp new=/var/loki/wal/checkpoint.074431
level=info ts=2026-12-18T09:35:06.336768886Z caller=checkpoint.go:569 msg="checkpoint done" time=4m30.07182219s
level=info ts=2026-12-18T09:35:29.993151474Z caller=table_manager.go:228 index-store=boltdb-shipper-2024-01-01 msg="syncing tables"
level=info ts=2026-12-18T09:35:29.993141039Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:35:29.99318866Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:35:29.993221389Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:35:29.993188901Z caller=table_manager.go:271 index-store=boltdb-shipper-2024-01-01 msg="query readiness setup completed" duration=2.914µs distinct_users_len=0 distinct_users=
level=info ts=2026-12-18T09:35:29.993227138Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:35:29.998410495Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:35:29.998451296Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:35:29.998458247Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:35:35.284329014Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:35:36.264654274Z caller=checkpoint.go:611 msg="starting checkpoint"
level=info ts=2026-12-18T09:35:36.264906653Z caller=checkpoint.go:336 msg="attempting checkpoint for" dir=/var/loki/wal/checkpoint.074432
level=info ts=2026-12-18T09:36:10.033204827Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:36:11.148435752Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:36:14.5818879Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:36:18.929106473Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:36:19.507515293Z caller=flush.go:167 msg="flushing stream" user=fake fp=cc71ff4d56235901 immediate=false num_chunks=1 labels="{job=\"fluentbit\"}"
level=info ts=2026-12-18T09:36:28.784602594Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:36:28.784673811Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:36:29.993166216Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:36:29.993205956Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:36:29.993214549Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:36:29.993220077Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:36:29.998478477Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:36:29.998542423Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:36:29.998549814Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:36:35.28460047Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:37:10.029808911Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:37:11.851438774Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:37:14.130683317Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:37:19.014163703Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"

