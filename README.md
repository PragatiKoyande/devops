[root@fcppjump PRE-PROD-Secret-CM]# k get cm config-redis -n backend -o yaml
apiVersion: v1
data:
  REDIS_HOST: redis-service
  REDIS_PORT: "6379"
kind: ConfigMap
metadata:
  creationTimestamp: "2026-08-18T05:52:19Z"
  name: config-redis
  namespace: backend
  resourceVersion: "82187192"
  uid: 93f8f14e-029b-44ff-bff4-05f77e8c247e
[root@fcppjump PRE-PROD-Secret-CM]# k describe pod re
redis-deployment-79656696b7-kjjkc           report-builder-deployment-744994cc67-s59g9  report-deployment-685559b4db-dpzgr
[root@fcppjump PRE-PROD-Secret-CM]# k describe pod re
redis-deployment-79656696b7-kjjkc           report-builder-deployment-744994cc67-s59g9  report-deployment-685559b4db-dpzgr
[root@fcppjump PRE-PROD-Secret-CM]# k describe pod re
redis-deployment-79656696b7-kjjkc           report-builder-deployment-744994cc67-s59g9  report-deployment-685559b4db-dpzgr
[root@fcppjump PRE-PROD-Secret-CM]# k describe pod redis-deployment-79656696b7-kjjkc -n backend
Name:             redis-deployment-79656696b7-kjjkc
Namespace:        backend
Priority:         0
Service Account:  default
Node:             h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-m4vcx/10.244.7.218
Start Time:       Sun, 22 Nov 2026 22:00:41 +0530
Labels:           app=redis-server
                  pod-template-hash=79656696b7
Annotations:      <none>
Status:           Running
IP:               192.168.1.12
IPs:
  IP:           192.168.1.12
Controlled By:  ReplicaSet/redis-deployment-79656696b7
Containers:
  redis-container:
    Container ID:   containerd://70e9b26208cdf8383da4837a7fa1b77a4843dbf6fed561f217e4566a6dc0bea7
    Image:          h06vksharbor.corp.ad.sbi/cbops/redis-server:latest
    Image ID:       h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Port:           6379/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Sun, 22 Nov 2026 22:00:59 +0530
    Ready:          True
    Restart Count:  0
    Environment:
      ALLOW_EMPTY_PASSWORD:  yes
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-9tlfn (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  kube-api-access-9tlfn:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:                      <none>
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli INFO server
# Server
redis_version:7.4.7
redis_git_sha1:00000000
redis_git_dirty:0
redis_build_id:7ff529a4e8a149e0
redis_mode:standalone
os:Linux 6.1.159-9.ph5 x86_64
arch_bits:64
monotonic_clock:POSIX clock_gettime
multiplexing_api:epoll
atomicvar_api:c11-builtin
gcc_version:11.4.0
process_id:8
process_supervised:no
run_id:2ebbb265ef41da3380b7c7aa82c16069aadf1b4a
tcp_port:6379
server_time_usec:1796972086741190
uptime_in_seconds:1607027
uptime_in_days:18
hz:10
configured_hz:10
lru_clock:1809974
executable:/opt/redis-stack/bin/redis-server
config_file:
io_threads_active:0
listener0:name=tcp,bind=*,bind=-::*,port=6379
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli INFO replication
# Replication
role:master
connected_slaves:0
master_failover_state:no-failover
master_replid:ca5bccf9ae5031f38e5a0606f030910b1f42f160
master_replid2:0000000000000000000000000000000000000000
master_repl_offset:0
second_repl_offset:-1
repl_backlog_active:0
repl_backlog_size:1048576
repl_backlog_first_byte_offset:0
repl_backlog_histlen:0
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli INFO persistence
# Persistence
loading:0
async_loading:0
current_cow_peak:0
current_cow_size:0
current_cow_size_age:0
current_fork_perc:0.00
current_save_keys_processed:0
current_save_keys_total:0
rdb_changes_since_last_save:90
rdb_bgsave_in_progress:0
rdb_last_save_time:1796969911
rdb_last_bgsave_status:ok
rdb_last_bgsave_time_sec:1
rdb_current_bgsave_time_sec:-1
rdb_saves:543
rdb_last_cow_size:970752
rdb_last_load_keys_expired:0
rdb_last_load_keys_loaded:0
aof_enabled:0
aof_rewrite_in_progress:0
aof_rewrite_scheduled:0
aof_last_rewrite_time_sec:-1
aof_current_rewrite_time_sec:-1
aof_last_bgrewrite_status:ok
aof_rewrites:0
aof_rewrites_consecutive_failures:0
aof_last_write_status:ok
aof_last_cow_size:0
module_fork_in_progress:0
module_fork_last_cow_size:0
[root@fcppjump PRE-PROD-Secret-CM]# k logs redis-deployment-79656696b7-kjjkc -n backend --tail=100
8:M 10 Dec 2026 18:06:30.923 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 18:06:30.923 * Background saving started by pid 538
538:C 10 Dec 2026 18:06:30.928 * DB saved on disk
538:C 10 Dec 2026 18:06:30.928 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 18:06:31.024 * Background saving terminated with success
8:M 10 Dec 2026 18:48:30.987 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 18:48:30.987 * Background saving started by pid 539
539:C 10 Dec 2026 18:48:30.995 * DB saved on disk
539:C 10 Dec 2026 18:48:30.996 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 18:48:31.088 * Background saving terminated with success
8:M 10 Dec 2026 19:29:50.524 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 19:29:50.524 * Background saving started by pid 540
540:C 10 Dec 2026 19:29:50.529 * DB saved on disk
540:C 10 Dec 2026 19:29:50.530 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 19:29:50.625 * Background saving terminated with success
8:M 10 Dec 2026 20:11:30.913 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 20:11:30.914 * Background saving started by pid 541
541:C 10 Dec 2026 20:11:30.919 * DB saved on disk
541:C 10 Dec 2026 20:11:30.920 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 20:11:31.014 * Background saving terminated with success
8:M 10 Dec 2026 20:30:00.062 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 20:30:00.062 * Background saving started by pid 542
542:C 10 Dec 2026 20:30:00.066 * DB saved on disk
542:C 10 Dec 2026 20:30:00.067 * Fork CoW for RDB: current 1 MB, peak 1 MB, average 0 MB
8:M 10 Dec 2026 20:30:00.164 * Background saving terminated with success
8:M 10 Dec 2026 20:35:01.081 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 20:35:01.082 * Background saving started by pid 543
543:C 10 Dec 2026 20:35:01.086 * DB saved on disk
543:C 10 Dec 2026 20:35:01.086 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 20:35:01.182 * Background saving terminated with success
8:M 10 Dec 2026 21:16:30.988 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 21:16:30.989 * Background saving started by pid 544
544:C 10 Dec 2026 21:16:30.997 * DB saved on disk
544:C 10 Dec 2026 21:16:30.997 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 21:16:31.089 * Background saving terminated with success
8:M 10 Dec 2026 21:58:30.950 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 21:58:30.951 * Background saving started by pid 545
545:C 10 Dec 2026 21:58:30.956 * DB saved on disk
545:C 10 Dec 2026 21:58:30.956 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 21:58:31.051 * Background saving terminated with success
8:M 10 Dec 2026 22:39:50.681 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 22:39:50.681 * Background saving started by pid 546
546:C 10 Dec 2026 22:39:50.686 * DB saved on disk
546:C 10 Dec 2026 22:39:50.686 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 22:39:50.782 * Background saving terminated with success
8:M 10 Dec 2026 23:21:30.988 * 100 changes in 300 seconds. Saving...
8:M 10 Dec 2026 23:21:30.989 * Background saving started by pid 547
547:C 10 Dec 2026 23:21:30.993 * DB saved on disk
547:C 10 Dec 2026 23:21:30.993 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 10 Dec 2026 23:21:31.089 * Background saving terminated with success
8:M 11 Dec 2026 00:03:30.964 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 00:03:30.965 * Background saving started by pid 548
548:C 11 Dec 2026 00:03:30.969 * DB saved on disk
548:C 11 Dec 2026 00:03:30.969 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 00:03:31.065 * Background saving terminated with success
8:M 11 Dec 2026 00:44:50.957 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 00:44:50.957 * Background saving started by pid 549
549:C 11 Dec 2026 00:44:50.961 * DB saved on disk
549:C 11 Dec 2026 00:44:50.962 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 00:44:51.058 * Background saving terminated with success
8:M 11 Dec 2026 01:26:30.919 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 01:26:30.920 * Background saving started by pid 550
550:C 11 Dec 2026 01:26:30.928 * DB saved on disk
550:C 11 Dec 2026 01:26:30.928 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 01:26:31.021 * Background saving terminated with success
8:M 11 Dec 2026 02:08:30.969 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 02:08:30.969 * Background saving started by pid 551
551:C 11 Dec 2026 02:08:30.974 * DB saved on disk
551:C 11 Dec 2026 02:08:30.974 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 02:08:31.070 * Background saving terminated with success
8:M 11 Dec 2026 02:49:51.050 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 02:49:51.051 * Background saving started by pid 552
552:C 11 Dec 2026 02:49:51.055 * DB saved on disk
552:C 11 Dec 2026 02:49:51.055 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 02:49:51.151 * Background saving terminated with success
8:M 11 Dec 2026 03:31:30.935 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 03:31:30.935 * Background saving started by pid 553
553:C 11 Dec 2026 03:31:30.939 * DB saved on disk
553:C 11 Dec 2026 03:31:30.940 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 03:31:31.036 * Background saving terminated with success
8:M 11 Dec 2026 04:13:30.952 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 04:13:30.953 * Background saving started by pid 554
554:C 11 Dec 2026 04:13:30.957 * DB saved on disk
554:C 11 Dec 2026 04:13:30.957 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 04:13:31.053 * Background saving terminated with success
8:M 11 Dec 2026 04:54:51.193 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 04:54:51.194 * Background saving started by pid 555
555:C 11 Dec 2026 04:54:51.198 * DB saved on disk
555:C 11 Dec 2026 04:54:51.199 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 04:54:51.294 * Background saving terminated with success
8:M 11 Dec 2026 05:36:30.966 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 05:36:30.968 * Background saving started by pid 556
556:C 11 Dec 2026 05:36:30.976 * DB saved on disk
556:C 11 Dec 2026 05:36:30.976 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 05:36:31.068 * Background saving terminated with success
8:M 11 Dec 2026 06:18:30.934 * 100 changes in 300 seconds. Saving...
8:M 11 Dec 2026 06:18:30.934 * Background saving started by pid 557
557:C 11 Dec 2026 06:18:30.939 * DB saved on disk
557:C 11 Dec 2026 06:18:30.939 * Fork CoW for RDB: current 0 MB, peak 0 MB, average 0 MB
8:M 11 Dec 2026 06:18:31.034 * Background saving terminated with success
