[root@fcppjump PRE-PROD-Microservices]# helm version
version.BuildInfo{Version:"v4.1.1", GitCommit:"5caf0044d4ef3d62a955440272999e139aafbbed", GitTreeState:"clean", GoVersion:"go1.25.5 (Red Hat 1.25.5-2.el9_7)", KubeClientVersion:"v1.35"}
[root@fcppjump PRE-PROD-Microservices]# helm repo list
no repositories to show
[root@fcppjump PRE-PROD-Microservices]# helm list -A
NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
ako-1765379000  avi-system      3               2026-12-01 19:27:38.990178049 +0530 IST deployed        ako-2.2.3       2.2.3
[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-server --version
Redis server v=7.4.7 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=7ff529a4e8a149e0
[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-cli INFO server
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
server_time_usec:1796981827885753
uptime_in_seconds:1616768
uptime_in_days:18
hz:10
configured_hz:10
lru_clock:1819715
executable:/opt/redis-stack/bin/redis-server
config_file:
io_threads_active:0
listener0:name=tcp,bind=*,bind=-::*,port=6379
[root@fcppjump PRE-PROD-Microservices]# k get nodes -o wide
NAME                                                  STATUS   ROLES           AGE   VERSION                 INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                 KERNEL-VERSION   CONTAINER-RUNTIME
h06vkspreprodcbopscls-9jx4s-5cl9p                     Ready    control-plane   18d   v1.33.6+vmware.1-fips   10.244.7.214   <none>        VMware Photon OS/Linux   6.1.159-9.ph5    containerd://2.0.7+vmware.4-fips
h06vkspreprodcbopscls-9jx4s-6d97x                     Ready    control-plane   18d   v1.33.6+vmware.1-fips   10.244.7.217   <none>        VMware Photon OS/Linux   6.1.159-9.ph5    containerd://2.0.7+vmware.4-fips
h06vkspreprodcbopscls-9jx4s-vwcd7                     Ready    control-plane   18d   v1.33.6+vmware.1-fips   10.244.7.216   <none>        VMware Photon OS/Linux   6.1.159-9.ph5    containerd://2.0.7+vmware.4-fips
h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-9gq7g   Ready    <none>          18d   v1.33.6+vmware.1-fips   10.244.7.219   <none>        VMware Photon OS/Linux   6.1.159-9.ph5    containerd://2.0.7+vmware.4-fips
h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-m4vcx   Ready    <none>          18d   v1.33.6+vmware.1-fips   10.244.7.218   <none>        VMware Photon OS/Linux   6.1.159-9.ph5    containerd://2.0.7+vmware.4-fips
[root@fcppjump PRE-PROD-Microservices]# k describe nodes | grep -E 'Name:|Allocatable:|cpu:|memory:'
Name:               h06vkspreprodcbopscls-9jx4s-5cl9p
  cpu:                8
  memory:             16371212Ki
Allocatable:
  cpu:                7915m
  memory:             13583884Ki
Name:               h06vkspreprodcbopscls-9jx4s-6d97x
  cpu:                8
  memory:             16371212Ki
Allocatable:
  cpu:                7915m
  memory:             13583884Ki
Name:               h06vkspreprodcbopscls-9jx4s-vwcd7
  cpu:                8
  memory:             16371204Ki
Allocatable:
  cpu:                7915m
  memory:             13583876Ki
Name:               h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-9gq7g
  cpu:                16
  memory:             32908652Ki
Allocatable:
  cpu:                15915m
  memory:             29112684Ki
Name:               h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-m4vcx
  cpu:                16
  memory:             32908644Ki
Allocatable:
  cpu:                15915m
  memory:             29112676Ki
[root@fcppjump PRE-PROD-Microservices]# k get sc h06-vks-sp-5-latebinding -o yaml
allowVolumeExpansion: true
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  creationTimestamp: "2025-12-10T14:56:38Z"
  labels:
    isSyncedFromSupervisor: "yes"
  name: h06-vks-sp-5-latebinding
  resourceVersion: "225"
  uid: 630be9cf-fbf2-4259-acb5-db87c1e8c1d0
parameters:
  svStorageClass: h06-vks-sp-5
provisioner: csi.vsphere.vmware.com
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
