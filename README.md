
D:\pragati\HELM_LATEST_26082026>k scale deployment loki -n logging --replicas=1
deployment.apps/loki scaled

D:\pragati\HELM_LATEST_26082026>k get pods -n logging -l app=loki -w
NAME                    READY   STATUS    RESTARTS   AGE
loki-57659c9779-xwlfm   0/1     Running   0          23s
loki-57659c9779-xwlfm   0/1     Running   0          42s
loki-57659c9779-xwlfm   1/1     Running   0          42s

D:\pragati\HELM_LATEST_26082026>k logs -n logging deployment/loki --tail=100
level=warn ts=2026-12-31T13:53:18.320300056Z caller=store.go:56 msg="running with DEPRECATED flag -store.max-look-back-period, use -querier.max-query-lookback instead."
level=warn ts=2026-12-31T13:53:18.320379899Z caller=loki.go:288 msg="global timeout not configured, using default engine timeout (\"5m0s\"). This behavior will change in the next major to always use the default global timeout (\"5m\")."
level=info ts=2026-12-31T13:53:18.321627892Z caller=main.go:108 msg="Starting Loki" version="(version=2.9.4, branch=HEAD, revision=f599ebc535)"
level=info ts=2026-12-31T13:53:18.322472707Z caller=server.go:322 http=[::]:3100 grpc=[::]:9095 msg="server listening on addresses"
level=warn ts=2026-12-31T13:53:18.324696198Z caller=cache.go:127 msg="fifocache config is deprecated. use embedded-cache instead"
level=warn ts=2026-12-31T13:53:18.324711737Z caller=experimental.go:20 msg="experimental feature in use" feature="In-memory (FIFO) cache - chunksembedded-cache"
level=info ts=2026-12-31T13:53:18.325120705Z caller=table_manager.go:271 index-store=boltdb-shipper-2024-01-01 msg="query readiness setup completed" duration=1.256µs distinct_users_len=0 distinct_users=
level=info ts=2026-12-31T13:53:18.32513765Z caller=shipper.go:165 index-store=boltdb-shipper-2024-01-01 msg="starting index shipper in RW mode"
level=info ts=2026-12-31T13:53:18.32540315Z caller=shipper_index_client.go:76 index-store=boltdb-shipper-2024-01-01 msg="starting boltdb shipper in RW mode"
level=info ts=2026-12-31T13:53:18.325470778Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"
level=info ts=2026-12-31T13:53:18.325498512Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-31T13:53:18.325691669Z caller=mapper.go:47 msg="cleaning up mapped rules directory" path=/var/loki/rules-temp
level=info ts=2026-12-31T13:53:18.328447932Z caller=worker.go:112 msg="Starting querier worker using query-scheduler and scheduler ring for addresses"
level=info ts=2026-12-31T13:53:18.336330095Z caller=module_service.go:82 msg=initialising module=cache-generation-loader
level=info ts=2026-12-31T13:53:18.336564539Z caller=module_service.go:82 msg=initialising module=server
level=info ts=2026-12-31T13:53:18.337000301Z caller=module_service.go:82 msg=initialising module=memberlist-kv
level=info ts=2026-12-31T13:53:18.337030417Z caller=module_service.go:82 msg=initialising module=query-frontend-tripperware
level=info ts=2026-12-31T13:53:18.337044593Z caller=module_service.go:82 msg=initialising module=store
level=info ts=2026-12-31T13:53:18.337061611Z caller=module_service.go:82 msg=initialising module=ring
level=info ts=2026-12-31T13:53:18.337112072Z caller=module_service.go:82 msg=initialising module=query-scheduler-ring
level=info ts=2026-12-31T13:53:18.337124543Z caller=ring.go:273 msg="ring doesn't exist in KV store yet"
level=info ts=2026-12-31T13:53:18.337178835Z caller=ring.go:273 msg="ring doesn't exist in KV store yet"
level=info ts=2026-12-31T13:53:18.337180724Z caller=module_service.go:82 msg=initialising module=ingester-querier
level=info ts=2026-12-31T13:53:18.337195641Z caller=module_service.go:82 msg=initialising module=analytics
level=info ts=2026-12-31T13:53:18.337260791Z caller=basic_lifecycler.go:297 msg="instance not found in the ring" instance=loki-57659c9779-xwlfm ring=scheduler
level=info ts=2026-12-31T13:53:18.337280249Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
level=info ts=2026-12-31T13:53:18.337348631Z caller=module_service.go:82 msg=initialising module=compactor
level=info ts=2026-12-31T13:53:18.337370024Z caller=module_service.go:82 msg=initialising module=ruler
level=info ts=2026-12-31T13:53:18.337400972Z caller=ruler.go:528 msg="ruler up and running"
level=info ts=2026-12-31T13:53:18.337435366Z caller=ring.go:273 msg="ring doesn't exist in KV store yet"
level=info ts=2026-12-31T13:53:18.337446905Z caller=ringmanager.go:201 msg="waiting until scheduler is JOINING in the ring"
level=info ts=2026-12-31T13:53:18.337457656Z caller=ringmanager.go:205 msg="scheduler is JOINING in the ring"
level=info ts=2026-12-31T13:53:18.337473649Z caller=module_service.go:82 msg=initialising module=distributor
level=info ts=2026-12-31T13:53:18.337396829Z caller=module_service.go:82 msg=initialising module=ingester
level=info ts=2026-12-31T13:53:18.337483832Z caller=ringmanager.go:214 msg="waiting until scheduler is ACTIVE in the ring"
level=info ts=2026-12-31T13:53:18.337514979Z caller=basic_lifecycler.go:297 msg="instance not found in the ring" instance=loki-57659c9779-xwlfm ring=distributor
level=info ts=2026-12-31T13:53:18.337519882Z caller=ingester.go:431 msg="recovering from checkpoint"
level=info ts=2026-12-31T13:53:18.337541445Z caller=ring.go:273 msg="ring doesn't exist in KV store yet"
level=info ts=2026-12-31T13:53:18.337580963Z caller=recovery.go:40 msg="no checkpoint found, treating as no-op"
level=info ts=2026-12-31T13:53:18.337612622Z caller=ingester.go:447 msg="recovered WAL checkpoint recovery finished" elapsed=118.251µs errors=false
level=info ts=2026-12-31T13:53:18.337638829Z caller=ingester.go:453 msg="recovering from WAL"
level=info ts=2026-12-31T13:53:18.337729545Z caller=ingester.go:469 msg="WAL segment recovery finished" elapsed=235.398µs errors=false
level=info ts=2026-12-31T13:53:18.337735423Z caller=ingester.go:417 msg="closing recoverer"
level=info ts=2026-12-31T13:53:18.337740108Z caller=ingester.go:425 msg="WAL recovery finished" time=245.927µs
level=info ts=2026-12-31T13:53:18.337753212Z caller=wal.go:156 msg=started component=wal
level=info ts=2026-12-31T13:53:18.337765781Z caller=lifecycler.go:614 msg="not loading tokens from file, tokens file path is empty"
level=info ts=2026-12-31T13:53:18.337805469Z caller=lifecycler.go:643 msg="instance not found in ring, adding with no tokens" ring=ingester
level=info ts=2026-12-31T13:53:18.337902332Z caller=lifecycler.go:483 msg="auto-joining cluster after timeout" ring=ingester
level=info ts=2026-12-31T13:53:18.337926711Z caller=basic_lifecycler.go:297 msg="instance not found in the ring" instance=loki-57659c9779-xwlfm ring=compactor
level=info ts=2026-12-31T13:53:18.33793957Z caller=basic_lifecycler_delegates.go:63 msg="not loading tokens from file, tokens file path is empty"
level=info ts=2026-12-31T13:53:18.338000141Z caller=compactor.go:395 msg="waiting until compactor is JOINING in the ring"
level=info ts=2026-12-31T13:53:18.470242888Z caller=ringmanager.go:218 msg="scheduler is ACTIVE in the ring"
level=info ts=2026-12-31T13:53:18.470300882Z caller=module_service.go:82 msg=initialising module=query-scheduler
level=info ts=2026-12-31T13:53:18.470441968Z caller=module_service.go:82 msg=initialising module=querier
level=info ts=2026-12-31T13:53:18.470492463Z caller=module_service.go:82 msg=initialising module=query-frontend
level=info ts=2026-12-31T13:53:18.530674361Z caller=compactor.go:399 msg="compactor is JOINING in the ring"
level=info ts=2026-12-31T13:53:18.530803603Z caller=compactor.go:409 msg="waiting until compactor is ACTIVE in the ring"
level=info ts=2026-12-31T13:53:18.714155928Z caller=compactor.go:413 msg="compactor is ACTIVE in the ring"
level=info ts=2026-12-31T13:53:18.714227727Z caller=loki.go:505 msg="Loki started"
level=info ts=2026-12-31T13:53:21.470535054Z caller=scheduler.go:615 msg="this scheduler is in the ReplicationSet, will now accept requests."
level=info ts=2026-12-31T13:53:21.470551472Z caller=worker.go:209 msg="adding connection" addr=127.0.0.1:9095
level=info ts=2026-12-31T13:53:23.71491824Z caller=compactor.go:474 msg="this instance has been chosen to run the compactor, starting compactor"
level=info ts=2026-12-31T13:53:23.714995332Z caller=compactor.go:503 msg="waiting 10m0s for ring to stay stable and previous compactions to finish before starting compactor"
level=info ts=2026-12-31T13:53:28.471377819Z caller=frontend_scheduler_worker.go:107 msg="adding connection to scheduler" addr=127.0.0.1:9095
level=info ts=2026-12-31T13:54:18.326438651Z caller=table_manager.go:171 index-store=boltdb-shipper-2024-01-01 msg="handing over indexes to shipper"
level=info ts=2026-12-31T13:54:18.326460965Z caller=table_manager.go:136 index-store=boltdb-shipper-2024-01-01 msg="uploading tables"

D:\pragati\HELM_LATEST_26082026>k exec -n logging deployment/loki -- df -h /var/loki /tmp
Filesystem                Size      Used Available Use% Mounted on
/dev/sdf                 97.9G      6.4M     92.8G   0% /var/loki
/dev/sdc1                78.2G      2.8M     74.2G   0% /tmp
