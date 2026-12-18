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
level=info ts=2026-12-18T09:37:29.993518684Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:37:29.993555269Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:37:29.9935625Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:37:29.993567788Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:37:29.997715882Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:37:29.997799467Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:37:29.997809713Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:37:30.679189642Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:37:30.679270323Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:37:35.285324316Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:38:10.029251535Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:38:11.084638599Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:38:13.201668713Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:38:19.369886172Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:38:29.993466376Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:38:29.993510111Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:38:29.993516591Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:38:29.993521678Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:38:29.997859607Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:38:29.997923192Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:38:29.997929792Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:38:34.027102296Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:38:34.027173152Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:38:35.284398396Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:39:10.034249503Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:39:11.60523057Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:39:14.13003267Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:39:20.780901845Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:39:29.993133025Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:39:29.993175809Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:39:29.993182058Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:39:29.993187316Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:39:29.99833479Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:39:29.998398565Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:39:29.998406417Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:39:34.752534261Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:39:34.752584557Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:39:35.284399497Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:40:06.267826862Z caller=checkpoint.go:498 msg="atomic checkpoint finished" old=/var/loki/wal/checkpoint.074432.tmp new=/var/loki/wal/checkpoint.074432
level=info ts=2026-12-18T09:40:06.273754897Z caller=checkpoint.go:569 msg="checkpoint done" time=4m30.008663016s
level=info ts=2026-12-18T09:40:10.037624827Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:40:11.751682297Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:40:13.757175981Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:40:18.984312763Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:40:27.363926365Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:40:27.363976901Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:40:29.993442979Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:40:29.993499424Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:40:29.993509179Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:40:29.99351653Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:40:29.993530761Z caller=table_manager.go:228 index-store=boltdb-shipper-2024-01-01 msg="syncing tables"
level=info ts=2026-12-18T09:40:29.993552734Z caller=table_manager.go:271 index-store=boltdb-shipper-2024-01-01 msg="query readiness setup completed" duration=2.954µs distinct_users_len=0 distinct_users=
level=info ts=2026-12-18T09:40:29.99768223Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:40:29.997742841Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:40:29.997751284Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:40:35.285050043Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:40:35.324461576Z caller=compactor.go:517 msg="applying retention with compaction"
level=info ts=2026-12-18T09:40:35.324526213Z caller=expiration.go:78 msg="overall smallest retention period 1796982035.324, default smallest retention period 1796982035.324"
ts=2026-12-18T09:40:35.32459715Z caller=spanlogger.go:86 level=info msg="building table names cache"
ts=2026-12-18T09:40:35.32500384Z caller=spanlogger.go:86 level=info msg="table names cache built" duration=396.725µs
level=info ts=2026-12-18T09:40:35.325033965Z caller=compactor.go:683 msg="compacting table" table-name=index_20805
ts=2026-12-18T09:40:35.325296589Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.325336479Z caller=spanlogger.go:86 level=info msg="table cache built" duration=34.652µs
level=info ts=2026-12-18T09:40:35.325341376Z caller=table.go:132 table-name=index_20805 msg="listed files" count=2
level=info ts=2026-12-18T09:40:35.325359794Z caller=table_compactor.go:325 table-name=index_20805 msg="using compactor-1797585635.gz as seed file"
level=info ts=2026-12-18T09:40:35.326512774Z caller=util.go:94 table-name=index_20805 file-name=compactor-1797585635.gz size="459 kB" msg="downloaded file" total_time=1.141503ms
level=info ts=2026-12-18T09:40:35.327079825Z caller=util.go:94 table-name=index_20805 file-name=loki-787fcb6fdf-28ct6-1775554531775052389-1797585300.gz size="74 kB" msg="downloaded file" total_time=432.198µs
level=info ts=2026-12-18T09:40:35.344360593Z caller=index_set.go:269 table-name=index_20805 msg="removing source db files from storage" count=2
level=info ts=2026-12-18T09:40:35.344515475Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20805
level=info ts=2026-12-18T09:40:35.34453828Z caller=compactor.go:683 msg="compacting table" table-name=index_20804
ts=2026-12-18T09:40:35.344593843Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.344630338Z caller=spanlogger.go:86 level=info msg="table cache built" duration=29.715µs
level=info ts=2026-12-18T09:40:35.344636217Z caller=table.go:132 table-name=index_20804 msg="listed files" count=1
level=info ts=2026-12-18T09:40:35.344669887Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20804
level=info ts=2026-12-18T09:40:35.344681665Z caller=compactor.go:683 msg="compacting table" table-name=index_20803
ts=2026-12-18T09:40:35.344714754Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.34474531Z caller=spanlogger.go:86 level=info msg="table cache built" duration=27.521µs
level=info ts=2026-12-18T09:40:35.344748705Z caller=table.go:132 table-name=index_20803 msg="listed files" count=1
level=info ts=2026-12-18T09:40:35.344774394Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20803
level=info ts=2026-12-18T09:40:35.344779662Z caller=compactor.go:683 msg="compacting table" table-name=index_20802
ts=2026-12-18T09:40:35.344808185Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.344836447Z caller=spanlogger.go:86 level=info msg="table cache built" duration=25.578µs
level=info ts=2026-12-18T09:40:35.344839992Z caller=table.go:132 table-name=index_20802 msg="listed files" count=1
level=info ts=2026-12-18T09:40:35.344866953Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20802
level=info ts=2026-12-18T09:40:35.344876026Z caller=compactor.go:683 msg="compacting table" table-name=index_20801
ts=2026-12-18T09:40:35.344912842Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.344942396Z caller=spanlogger.go:86 level=info msg="table cache built" duration=26.68µs
level=info ts=2026-12-18T09:40:35.344945411Z caller=table.go:132 table-name=index_20801 msg="listed files" count=1
level=info ts=2026-12-18T09:40:35.34497188Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20801
level=info ts=2026-12-18T09:40:35.344981765Z caller=compactor.go:683 msg="compacting table" table-name=index_20800
ts=2026-12-18T09:40:35.345017298Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.3450515Z caller=spanlogger.go:86 level=info msg="table cache built" duration=29.765µs
level=info ts=2026-12-18T09:40:35.345055906Z caller=table.go:132 table-name=index_20800 msg="listed files" count=1
level=info ts=2026-12-18T09:40:35.345082566Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20800
level=info ts=2026-12-18T09:40:35.345090949Z caller=compactor.go:683 msg="compacting table" table-name=index_20799
ts=2026-12-18T09:40:35.345120383Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.3451515Z caller=spanlogger.go:86 level=info msg="table cache built" duration=28.293µs
level=info ts=2026-12-18T09:40:35.345156617Z caller=table.go:132 table-name=index_20799 msg="listed files" count=1
level=info ts=2026-12-18T09:40:35.345187093Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20799
level=info ts=2026-12-18T09:40:35.345196507Z caller=compactor.go:683 msg="compacting table" table-name=index_20798
ts=2026-12-18T09:40:35.345227494Z caller=spanlogger.go:86 level=info msg="building table cache"
ts=2026-12-18T09:40:35.345257739Z caller=spanlogger.go:86 level=info msg="table cache built" duration=27.972µs
level=info ts=2026-12-18T09:40:35.345260774Z caller=table.go:132 table-name=index_20798 msg="listed files" count=1
level=info ts=2026-12-18T09:40:35.34549174Z caller=util.go:94 table-name=index_20798 file-name=compactor-1797586235.gz size="82 kB" msg="downloaded file" total_time=220.471µs
level=info ts=2026-12-18T09:40:35.34679106Z caller=marker.go:77 msg="mark file created" file=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1797586835345585982
level=info ts=2026-12-18T09:40:35.352088448Z caller=index_set.go:269 table-name=index_20798 msg="removing source db files from storage" count=1
level=info ts=2026-12-18T09:40:35.35217616Z caller=compactor.go:688 msg="finished compacting table" table-name=index_20798
level=info ts=2026-12-18T09:40:36.264430316Z caller=checkpoint.go:611 msg="starting checkpoint"
level=info ts=2026-12-18T09:40:36.264631447Z caller=checkpoint.go:336 msg="attempting checkpoint for" dir=/var/loki/wal/checkpoint.074433
level=info ts=2026-12-18T09:41:10.035069713Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:41:11.960896754Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:41:15.899839406Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:41:21.704510777Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:41:29.993442338Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:41:29.993487165Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:41:29.993494156Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:41:29.993498873Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:41:29.997680307Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:41:29.997734728Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:41:29.99774284Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:41:34.082119883Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:41:34.082166363Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:42:10.015212138Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:42:11.633220605Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:42:15.163646013Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:42:19.873250193Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:42:29.994034085Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:42:29.994134005Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:42:29.994144421Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:42:29.994151592Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:42:29.998383131Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:42:29.998453657Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:42:29.998462099Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:42:35.285089301Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:42:35.493212221Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:42:35.493268826Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:43:10.034197543Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:43:11.600164246Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:43:13.956172556Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:43:18.986712683Z caller=flush.go:167 msg="flushing stream" user=fake fp=cc71ff4d56235901 immediate=false num_chunks=1 labels="{job=\"fluentbit\"}"
level=info ts=2026-12-18T09:43:21.184058223Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:43:29.993211721Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:43:29.993270429Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:43:29.993278591Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:43:29.99328439Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:43:29.998402239Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:43:29.998462319Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:43:29.998472314Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:43:33.722672373Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:43:33.72271709Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:43:35.284618033Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:44:10.038002061Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:44:11.874099401Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:44:15.595538208Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:44:21.821252606Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:44:29.99407139Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:44:29.994116989Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:44:29.994125121Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:44:29.99413141Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:44:29.998233435Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:44:29.998305213Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:44:29.998311993Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:44:32.154035413Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:44:32.154080792Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:44:35.284733626Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:45:06.266961391Z caller=checkpoint.go:498 msg="atomic checkpoint finished" old=/var/loki/wal/checkpoint.074433.tmp new=/var/loki/wal/checkpoint.074433
level=info ts=2026-12-18T09:45:06.271299019Z caller=checkpoint.go:569 msg="checkpoint done" time=4m30.006495574s
level=info ts=2026-12-18T09:45:10.034788008Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:45:11.355023814Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:45:14.165212511Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:45:21.508956643Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:45:29.993979402Z caller=table_manager.go:228 index-store=boltdb-shipper-2024-01-01 msg="syncing tables"
level=info ts=2026-12-18T09:45:29.993954645Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:45:29.994014995Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:45:29.99402497Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:45:29.994031129Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:45:29.994013002Z caller=table_manager.go:271 index-store=boltdb-shipper-2024-01-01 msg="query readiness setup completed" duration=2.264µs distinct_users_len=0 distinct_users=
level=info ts=2026-12-18T09:45:29.998265713Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:45:29.998360946Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:45:29.998380285Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:45:35.284373596Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:45:36.264295892Z caller=checkpoint.go:611 msg="starting checkpoint"
level=info ts=2026-12-18T09:45:36.264576312Z caller=checkpoint.go:336 msg="attempting checkpoint for" dir=/var/loki/wal/checkpoint.074434
level=info ts=2026-12-18T09:45:37.280853796Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:45:37.280915859Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:46:10.035554268Z caller=reporter.go:305 msg="failed to send usage report" retries=0 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:46:11.735676449Z caller=reporter.go:305 msg="failed to send usage report" retries=1 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:46:14.429959029Z caller=reporter.go:305 msg="failed to send usage report" retries=2 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:46:20.526175988Z caller=reporter.go:305 msg="failed to send usage report" retries=3 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:46:29.993137248Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-18T09:46:29.993204218Z caller=index_set.go:86 msg="uploading table index_20805"
level=info ts=2026-12-18T09:46:29.993214974Z caller=index_set.go:107 msg="finished uploading table index_20805"
level=info ts=2026-12-18T09:46:29.993220282Z caller=index_set.go:185 msg="cleaning up unwanted indexes from table index_20805"
level=info ts=2026-12-18T09:46:29.998404451Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-18T09:46:29.998481727Z caller=table.go:318 msg="handing over indexes to shipper index_20805"
level=info ts=2026-12-18T09:46:29.998495277Z caller=table.go:334 msg="finished handing over table index_20805"
level=info ts=2026-12-18T09:46:35.284718663Z caller=marker.go:202 msg="no marks file found"
level=info ts=2026-12-18T09:46:35.562183184Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-18T09:46:35.562239548Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
