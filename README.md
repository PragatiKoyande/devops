[root@fcuatgateway UAT-Grafana]# k describe node h06vksuat1cbopscls-9mgb5-dn6n8 | grep -A8 -E "Conditions:|Allocated resources:"
Conditions:
  Type                     Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----                     ------  -----------------                 ------------------                ------                       -------
  MemoryPressure           False   Thu, 31 Dec 2026 16:09:10 +0530   Thu, 24 Dec 2026 18:53:16 +0530   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure             True    Thu, 31 Dec 2026 16:09:10 +0530   Thu, 31 Dec 2026 16:08:08 +0530   KubeletHasDiskPressure       kubelet has disk pressure
  PIDPressure              False   Thu, 31 Dec 2026 16:09:10 +0530   Thu, 24 Dec 2026 18:53:16 +0530   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready                    True    Thu, 31 Dec 2026 16:09:10 +0530   Thu, 24 Dec 2026 18:55:49 +0530   KubeletReady                 kubelet is posting ready status
  MachineConfigOutOfDate   False   Mon, 01 Jan 0001 00:00:00 +0000   Thu, 24 Dec 2026 18:57:21 +0530   Success                      Configuration applied successfully
Addresses:
--
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests      Limits
  --------           --------      ------
  cpu                1800m (22%)   2700m (34%)
  memory             1639Mi (12%)  2388Mi (18%)
  ephemeral-storage  0 (0%)        0 (0%)
  hugepages-1Gi      0 (0%)        0 (0%)
  hugepages-2Mi      0 (0%)        0 (0%)
[root@fcuatgateway UAT-Grafana]# k get node h06vksuat1cbopscls-9mgb5-dn6n8
NAME                             STATUS   ROLES           AGE     VERSION
h06vksuat1cbopscls-9mgb5-dn6n8   Ready    control-plane   6d21h   v1.36.6+vmware.2


i have deleted that pod core-dns
