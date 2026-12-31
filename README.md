
D:\pragati\HELM_LATEST_26082026>k exec -n logging loki-58886b45cd-fhpdj -- df -h /var/loki
Filesystem                Size      Used Available Use% Mounted on
/dev/sdf                 97.9G     92.9G         0 100% /var/loki

D:\pragati\HELM_LATEST_26082026>k exec -n logging loki-58886b45cd-fhpdj -- df -i /var/loki
Filesystem              Inodes      Used Available Use% Mounted on
/dev/sdf               6553600    242571   6311029   4% /var/loki

D:\pragati\HELM_LATEST_26082026>k exec -n logging loki-58886b45cd-fhpdj -- sh -c "cat /proc/mounts"
overlay / overlay ro,relatime,lowerdir=/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/276/fs:/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/274/fs:/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/273/fs:/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/272/fs:/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/271/fs:/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/270/fs,upperdir=/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/4772/fs,workdir=/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/4772/work 0 0
proc /proc proc rw,nosuid,nodev,noexec,relatime 0 0
tmpfs /dev tmpfs rw,nosuid,size=65536k,mode=755 0 0
devpts /dev/pts devpts rw,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=666 0 0
mqueue /dev/mqueue mqueue rw,nosuid,nodev,noexec,relatime 0 0
sysfs /sys sysfs ro,nosuid,nodev,noexec,relatime 0 0
cgroup /sys/fs/cgroup cgroup2 ro,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot 0 0
/dev/sdc1 /etc/loki ext4 ro,relatime 0 0
/dev/sdf /var/loki ext4 rw,relatime 0 0
/dev/sdc1 /etc/hosts ext4 rw,relatime 0 0
/dev/sdc1 /dev/termination-log ext4 rw,relatime 0 0
/dev/sdb1 /etc/hostname ext4 ro,relatime 0 0
/dev/sdb1 /etc/resolv.conf ext4 ro,relatime 0 0
shm /dev/shm tmpfs rw,relatime,size=65536k 0 0
proc /proc/bus proc ro,nosuid,nodev,noexec,relatime 0 0
proc /proc/fs proc ro,nosuid,nodev,noexec,relatime 0 0
proc /proc/irq proc ro,nosuid,nodev,noexec,relatime 0 0
proc /proc/sys proc ro,nosuid,nodev,noexec,relatime 0 0
proc /proc/sysrq-trigger proc ro,nosuid,nodev,noexec,relatime 0 0
tmpfs /proc/acpi tmpfs ro,relatime,size=4k,nr_inodes=1 0 0
tmpfs /proc/interrupts tmpfs rw,nosuid,size=65536k,mode=755 0 0
tmpfs /proc/kcore tmpfs rw,nosuid,size=65536k,mode=755 0 0
tmpfs /proc/keys tmpfs rw,nosuid,size=65536k,mode=755 0 0
tmpfs /proc/latency_stats tmpfs rw,nosuid,size=65536k,mode=755 0 0
tmpfs /proc/timer_list tmpfs rw,nosuid,size=65536k,mode=755 0 0
tmpfs /proc/scsi tmpfs ro,relatime,size=4k,nr_inodes=1 0 0
tmpfs /sys/firmware tmpfs ro,relatime,size=4k,nr_inodes=1 0 0

D:\pragati\HELM_LATEST_26082026>k describe pod -n logging loki-58886b45cd-fhpdj
Name:             loki-58886b45cd-fhpdj
Namespace:        logging
Priority:         0
Service Account:  loki-sa
Node:             h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b/10.244.5.104
Start Time:       Fri, 25 Dec 2026 11:10:52 +0530
Labels:           app=loki
                  pod-template-hash=58886b45cd
                  topology.kubernetes.io/zone=domain-c45777
Annotations:      <none>
Status:           Running
IP:               192.168.0.23
IPs:
  IP:           192.168.0.23
Controlled By:  ReplicaSet/loki-58886b45cd
Containers:
  loki:
    Container ID:  containerd://e58e219b50c4ede640b0a1e1d6130b64fb424ca3d7646dfe12d1a97ea613a71a
    Image:         h06vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/grafana/loki@sha256:4a825ed37cf574f9cfeda62bd50c00fa1020b0aca8202aaa42cd0c0e5bfe0f63
    Port:          3100/TCP
    Host Port:     0/TCP
    Args:
      -config.file=/etc/loki/loki.yaml
    State:          Running
      Started:      Thu, 31 Dec 2026 16:59:01 +0530
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Thu, 31 Dec 2026 13:49:54 +0530
      Finished:     Thu, 31 Dec 2026 16:59:01 +0530
    Ready:          True
    Restart Count:  24
    Limits:
      cpu:     1
      memory:  1Gi
    Requests:
      cpu:        250m
      memory:     512Mi
    Liveness:     http-get http://:3100/ready delay=30s timeout=1s period=20s #success=1 #failure=5
    Readiness:    http-get http://:3100/ready delay=10s timeout=1s period=10s #success=1 #failure=5
    Startup:      http-get http://:3100/ready delay=0s timeout=1s period=10s #success=1 #failure=30
    Environment:  <none>
    Mounts:
      /etc/loki from config (ro)
      /var/loki from storage (rw)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  config:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      loki-config
    Optional:  false
  storage:
    Type:                     PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:                loki-pvc
    ReadOnly:                 false
QoS Class:                    Burstable
Node-Selectors:               <none>
Tolerations:                  node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                              node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Topology Spread Constraints:  kubernetes.io/hostname:ScheduleAnyway when max skew 1 is exceeded for selector app=loki
Events:
  Type     Reason     Age                    From     Message
  ----     ------     ----                   ----     -------
  Normal   Created    9m58s (x25 over 6d5h)  kubelet  Container created
  Normal   Started    9m58s (x25 over 6d5h)  kubelet  Container started
  Normal   Pulled     9m58s (x24 over 3d2h)  kubelet  Container image "h06vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4" already present on machine and can be accessed by the pod
  Warning  Unhealthy  9m42s (x59 over 6d5h)  kubelet  Startup probe failed: HTTP probe failed with statuscode: 503

D:\pragati\HELM_LATEST_26082026>k logs -n logging loki-58886b45cd-fhpdj --previous --tail=100
level=warn ts=2026-12-31T11:28:59.958357637Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798381961961755074 err="open /tmp/marker-view-1181339814: read-only file system"
level=warn ts=2026-12-31T11:28:59.958370929Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798382561874521970 err="open /tmp/marker-view-4194718761: read-only file system"
level=warn ts=2026-12-31T11:28:59.958385267Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798383161903084303 err="open /tmp/marker-view-1685492518: read-only file system"
level=warn ts=2026-12-31T11:28:59.95839945Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798383761945588911 err="open /tmp/marker-view-3027071814: read-only file system"
level=warn ts=2026-12-31T11:28:59.958413059Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798384361874721681 err="open /tmp/marker-view-394473182: read-only file system"
level=warn ts=2026-12-31T11:28:59.95842782Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798384961949765710 err="open /tmp/marker-view-2874507671: read-only file system"
level=warn ts=2026-12-31T11:28:59.958440492Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798385561899209246 err="open /tmp/marker-view-402383793: read-only file system"
level=warn ts=2026-12-31T11:28:59.958455334Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798386161882390519 err="open /tmp/marker-view-1612812195: read-only file system"
level=warn ts=2026-12-31T11:28:59.958468724Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798386761963549397 err="open /tmp/marker-view-39185339: read-only file system"
level=warn ts=2026-12-31T11:28:59.958490471Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798387361962247968 err="open /tmp/marker-view-920566421: read-only file system"
level=warn ts=2026-12-31T11:28:59.958504262Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798387961874288425 err="open /tmp/marker-view-3426562244: read-only file system"
level=warn ts=2026-12-31T11:28:59.958517939Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798388561903997687 err="open /tmp/marker-view-3908123276: read-only file system"
level=warn ts=2026-12-31T11:28:59.95853075Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798389161901901125 err="open /tmp/marker-view-1313341706: read-only file system"
level=warn ts=2026-12-31T11:28:59.958540424Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798389761873393492 err="open /tmp/marker-view-3124073089: read-only file system"
level=warn ts=2026-12-31T11:28:59.958551845Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798390361946408873 err="open /tmp/marker-view-3615101056: read-only file system"
level=warn ts=2026-12-31T11:28:59.958561905Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798390961952797696 err="open /tmp/marker-view-590205947: read-only file system"
level=warn ts=2026-12-31T11:28:59.958571163Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798391561874231039 err="open /tmp/marker-view-2116110223: read-only file system"
level=warn ts=2026-12-31T11:28:59.958580818Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798392161945272177 err="open /tmp/marker-view-1320628034: read-only file system"
level=warn ts=2026-12-31T11:28:59.958589664Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798392761947566192 err="open /tmp/marker-view-3091107218: read-only file system"
level=warn ts=2026-12-31T11:28:59.958598148Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798393361874598757 err="open /tmp/marker-view-3212306833: read-only file system"
level=warn ts=2026-12-31T11:28:59.958607128Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798393961950708683 err="open /tmp/marker-view-1821294917: read-only file system"
level=warn ts=2026-12-31T11:28:59.958615839Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798394561911717925 err="open /tmp/marker-view-3982673543: read-only file system"
level=warn ts=2026-12-31T11:28:59.958625456Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798395161874353874 err="open /tmp/marker-view-2601855801: read-only file system"
level=warn ts=2026-12-31T11:28:59.958640901Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798395761950544123 err="open /tmp/marker-view-269994914: read-only file system"
level=warn ts=2026-12-31T11:28:59.958650359Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798396361947191378 err="open /tmp/marker-view-2305150157: read-only file system"
level=warn ts=2026-12-31T11:28:59.958658861Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798396961874410085 err="open /tmp/marker-view-1714383293: read-only file system"
level=warn ts=2026-12-31T11:28:59.958667064Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798397561949486593 err="open /tmp/marker-view-3905912571: read-only file system"
level=warn ts=2026-12-31T11:28:59.958675267Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798398161909798263 err="open /tmp/marker-view-915551159: read-only file system"
level=warn ts=2026-12-31T11:28:59.958683705Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798398761875051143 err="open /tmp/marker-view-2937870981: read-only file system"
level=warn ts=2026-12-31T11:28:59.958692754Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798399361949159428 err="open /tmp/marker-view-4100886220: read-only file system"
level=warn ts=2026-12-31T11:28:59.958701047Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798399961946744010 err="open /tmp/marker-view-800038153: read-only file system"
level=warn ts=2026-12-31T11:28:59.958713613Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798400561874584405 err="open /tmp/marker-view-915924384: read-only file system"
level=warn ts=2026-12-31T11:28:59.958723209Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798401161915594383 err="open /tmp/marker-view-2590708400: read-only file system"
level=warn ts=2026-12-31T11:28:59.958731155Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798401761950717135 err="open /tmp/marker-view-1462766800: read-only file system"
level=warn ts=2026-12-31T11:28:59.958739914Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798402361874212686 err="open /tmp/marker-view-2283904140: read-only file system"
level=warn ts=2026-12-31T11:28:59.958749429Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798402961944567151 err="open /tmp/marker-view-215480754: read-only file system"
level=warn ts=2026-12-31T11:28:59.958760145Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798403561945059588 err="open /tmp/marker-view-784968939: read-only file system"
level=warn ts=2026-12-31T11:28:59.958768801Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798404161874830553 err="open /tmp/marker-view-932238559: read-only file system"
level=warn ts=2026-12-31T11:28:59.95877737Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798404761904062300 err="open /tmp/marker-view-1443244540: read-only file system"
level=warn ts=2026-12-31T11:28:59.958785348Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798405361950995560 err="open /tmp/marker-view-744802607: read-only file system"
level=warn ts=2026-12-31T11:28:59.958793993Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798405961876295461 err="open /tmp/marker-view-1098312326: read-only file system"
level=warn ts=2026-12-31T11:28:59.95880272Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798406561949846291 err="open /tmp/marker-view-334161677: read-only file system"
level=warn ts=2026-12-31T11:28:59.958812313Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798407161963552156 err="open /tmp/marker-view-2224155713: read-only file system"
level=warn ts=2026-12-31T11:28:59.958820598Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798407761874321688 err="open /tmp/marker-view-480779546: read-only file system"
level=warn ts=2026-12-31T11:28:59.958828789Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798408361948510323 err="open /tmp/marker-view-3137473268: read-only file system"
level=warn ts=2026-12-31T11:28:59.958836318Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798408961962789197 err="open /tmp/marker-view-784833195: read-only file system"
level=warn ts=2026-12-31T11:28:59.958844283Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798409561873694684 err="open /tmp/marker-view-2773090355: read-only file system"
level=warn ts=2026-12-31T11:28:59.958851675Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798410161958919247 err="open /tmp/marker-view-2839090676: read-only file system"
level=warn ts=2026-12-31T11:28:59.958859992Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798410761902668968 err="open /tmp/marker-view-78653095: read-only file system"
level=warn ts=2026-12-31T11:28:59.958868364Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798411361873683030 err="open /tmp/marker-view-3039673599: read-only file system"
level=warn ts=2026-12-31T11:28:59.95887821Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798411961950203413 err="open /tmp/marker-view-1497446730: read-only file system"
level=warn ts=2026-12-31T11:28:59.958886738Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798412561903417633 err="open /tmp/marker-view-3944893693: read-only file system"
level=warn ts=2026-12-31T11:28:59.9588955Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798413161874143739 err="open /tmp/marker-view-2996982539: read-only file system"
level=warn ts=2026-12-31T11:28:59.958903924Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798413761944994774 err="open /tmp/marker-view-3773159672: read-only file system"
level=warn ts=2026-12-31T11:28:59.958912472Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798414361948979681 err="open /tmp/marker-view-2595787612: read-only file system"
level=warn ts=2026-12-31T11:28:59.958920582Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798414961873991436 err="open /tmp/marker-view-1460496632: read-only file system"
level=warn ts=2026-12-31T11:28:59.958929959Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798415561904403322 err="open /tmp/marker-view-2603843279: read-only file system"
level=warn ts=2026-12-31T11:28:59.958938097Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798416161965991694 err="open /tmp/marker-view-1690292867: read-only file system"
level=warn ts=2026-12-31T11:28:59.958947912Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798416161992006789 err="open /tmp/marker-view-3212613842: read-only file system"
level=warn ts=2026-12-31T11:28:59.958956883Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798416761877500972 err="open /tmp/marker-view-2835800522: read-only file system"
level=warn ts=2026-12-31T11:28:59.958966177Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798417361968713928 err="open /tmp/marker-view-1763622763: read-only file system"
level=warn ts=2026-12-31T11:28:59.958975832Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798417961965965448 err="open /tmp/marker-view-4030375299: read-only file system"
level=warn ts=2026-12-31T11:28:59.958985293Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798418561882089547 err="open /tmp/marker-view-1255404179: read-only file system"
level=warn ts=2026-12-31T11:28:59.958994106Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798419161977967840 err="open /tmp/marker-view-2728891045: read-only file system"
level=warn ts=2026-12-31T11:28:59.959002383Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798419761965580627 err="open /tmp/marker-view-3250616595: read-only file system"
level=warn ts=2026-12-31T11:28:59.959010887Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798420361873855000 err="open /tmp/marker-view-4003884823: read-only file system"
level=warn ts=2026-12-31T11:28:59.959020131Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798420961958306355 err="open /tmp/marker-view-2021249343: read-only file system"
level=warn ts=2026-12-31T11:28:59.959028386Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798421561896868474 err="open /tmp/marker-view-2248026817: read-only file system"
level=warn ts=2026-12-31T11:28:59.959037781Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798422161877136908 err="open /tmp/marker-view-3124865793: read-only file system"
level=warn ts=2026-12-31T11:28:59.959046787Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798422761964744661 err="open /tmp/marker-view-4104181428: read-only file system"
level=warn ts=2026-12-31T11:28:59.959055202Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798423361972436539 err="open /tmp/marker-view-4252157160: read-only file system"
level=warn ts=2026-12-31T11:28:59.959063341Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798423961875675709 err="open /tmp/marker-view-1559970403: read-only file system"
level=warn ts=2026-12-31T11:28:59.959072314Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798424561895593930 err="open /tmp/marker-view-1882261702: read-only file system"
level=warn ts=2026-12-31T11:28:59.959080636Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798425161947225234 err="open /tmp/marker-view-2432805017: read-only file system"
level=warn ts=2026-12-31T11:28:59.959089966Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798425761877169423 err="open /tmp/marker-view-2972908813: read-only file system"
level=warn ts=2026-12-31T11:28:59.959098714Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798426361898181709 err="open /tmp/marker-view-1162861659: read-only file system"
level=warn ts=2026-12-31T11:28:59.959107528Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798426961897520871 err="open /tmp/marker-view-1017689976: read-only file system"
level=warn ts=2026-12-31T11:28:59.959116381Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798427561880231085 err="open /tmp/marker-view-1662489898: read-only file system"
level=warn ts=2026-12-31T11:28:59.95912486Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798428161895948184 err="open /tmp/marker-view-4287130028: read-only file system"
level=warn ts=2026-12-31T11:28:59.959133913Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798428761902462869 err="open /tmp/marker-view-125898076: read-only file system"
level=warn ts=2026-12-31T11:28:59.959142704Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798429361875115310 err="open /tmp/marker-view-330771435: read-only file system"
level=warn ts=2026-12-31T11:28:59.959150629Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798429961899059984 err="open /tmp/marker-view-3553816971: read-only file system"
level=warn ts=2026-12-31T11:28:59.9591596Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798430561955781132 err="open /tmp/marker-view-2450340354: read-only file system"
level=warn ts=2026-12-31T11:28:59.959167263Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798431161873746426 err="open /tmp/marker-view-1777496386: read-only file system"
level=warn ts=2026-12-31T11:28:59.959175973Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798431761897596223 err="open /tmp/marker-view-183432060: read-only file system"
level=warn ts=2026-12-31T11:28:59.959184342Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798432361945840686 err="open /tmp/marker-view-2095847539: read-only file system"
level=warn ts=2026-12-31T11:28:59.959192985Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798432961874516389 err="open /tmp/marker-view-92962333: read-only file system"
level=warn ts=2026-12-31T11:28:59.959200672Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798433561901694595 err="open /tmp/marker-view-2524201946: read-only file system"
level=warn ts=2026-12-31T11:28:59.959209353Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798434161946954095 err="open /tmp/marker-view-3697779812: read-only file system"
level=warn ts=2026-12-31T11:28:59.95922008Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798434761873951943 err="open /tmp/marker-view-3555533733: read-only file system"
level=warn ts=2026-12-31T11:28:59.959229384Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798435361899842738 err="open /tmp/marker-view-1712707604: read-only file system"
level=warn ts=2026-12-31T11:28:59.959237587Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798435961903117011 err="open /tmp/marker-view-2550280999: read-only file system"
level=warn ts=2026-12-31T11:28:59.959246725Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798436561874540334 err="open /tmp/marker-view-1946402603: read-only file system"
level=warn ts=2026-12-31T11:28:59.95925717Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798437161900368084 err="open /tmp/marker-view-2732533047: read-only file system"
level=warn ts=2026-12-31T11:28:59.959266108Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798437761949001324 err="open /tmp/marker-view-503276834: read-only file system"
level=warn ts=2026-12-31T11:28:59.959274441Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798438361880058304 err="open /tmp/marker-view-803097390: read-only file system"
level=warn ts=2026-12-31T11:28:59.959282857Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798438961904923386 err="open /tmp/marker-view-1905843047: read-only file system"
level=warn ts=2026-12-31T11:28:59.959290722Z caller=marker.go:213 msg="failed to process marks" path=/var/loki/boltdb-shipper-compactor/retention/filesystem/markers/1798439561904893236 err="open /tmp/marker-view-2827385572: read-only file system"
level=info ts=2026-12-31T11:29:00.11296837Z caller=reporter.go:305 msg="failed to send usage report" retries=4 err="Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
level=info ts=2026-12-31T11:29:00.113008922Z caller=reporter.go:281 msg="failed to report usage" err="5 errors: Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host; Post \"https://stats.grafana.org/loki-usage-report\": dial tcp: lookup stats.grafana.org on 10.96.0.10:53: no such host"
