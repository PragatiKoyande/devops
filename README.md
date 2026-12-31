[root@fcuatgateway UAT-Grafana]# k get nodes
NAME                                               STATUS   ROLES           AGE     VERSION
h06vksuat1cbopscls-9mgb5-dn6n8                     Ready    control-plane   6d21h   v1.36.6+vmware.2
h06vksuat1cbopscls-9mgb5-fckks                     Ready    control-plane   6d21h   v1.36.6+vmware.2
h06vksuat1cbopscls-9mgb5-zp95c                     Ready    control-plane   6d21h   v1.36.6+vmware.2
h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9   Ready    <none>          6d21h   v1.36.6+vmware.2
h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-7qtph   Ready    <none>          6d20h   v1.36.6+vmware.2
h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-s9z7m   Ready    <none>          6d20h   v1.36.6+vmware.2
[root@fcuatgateway UAT-Grafana]# k get events -A --sort-by='.lastTimestamp' | grep -iE 'diskpressure|ephemeral-storage|evict|imagefs|nodefs' | tail -30
uat-cbops1                4m10s       Warning   Evicted                   pod/coredns-node-dns-check                              The node was low on resource: ephemeral-storage. Threshold quantity: 1606508977, available: 1127080Ki.
default                   4m5s        Normal    NodeHasDiskPressure       node/h06vksuat1cbopscls-9mgb5-dn6n8                     Node h06vksuat1cbopscls-9mgb5-dn6n8 status is now: NodeHasDiskPressure
uat-cbops1                3m30s       Warning   Evicted                   pod/coredns-node-dns-check                              The node was low on resource: ephemeral-storage. Threshold quantity: 1606508977, available: 0.
tanzu-system-logging      3m29s       Warning   Evicted                   pod/fluent-bit-fxql8                                    The node was low on resource: ephemeral-storage. Threshold quantity: 1606508977, available: 0. Container fluent-bit was using 21852Ki, request is 0, has larger consumption of ephemeral-storage.
tanzu-system-logging      3m28s       Warning   Evicted                   pod/fluent-bit-p86wz                                    The node had condition: [DiskPressure].
tanzu-system-logging      3m27s       Warning   Evicted                   pod/fluent-bit-xqkwp                                    The node had condition: [DiskPressure].
default                   3m27s       Warning   EvictionThresholdMet      node/h06vksuat1cbopscls-9mgb5-dn6n8                     Attempting to reclaim ephemeral-storage
tanzu-system-logging      3m26s       Warning   Evicted                   pod/fluent-bit-rkmc8                                    The node had condition: [DiskPressure].
tanzu-system-logging      3m24s       Warning   Evicted                   pod/fluent-bit-lmvk9                                    The node had condition: [DiskPressure].
tanzu-system-logging      3m19s       Warning   Evicted                   pod/fluent-bit-5dsjc                                    The node had condition: [DiskPressure].
tanzu-system-logging      3m11s       Warning   Evicted                   pod/fluent-bit-7jzpl                                    The node had condition: [DiskPressure].
tanzu-system-logging      2m54s       Warning   Evicted                   pod/fluent-bit-vsch4                                    The node had condition: [DiskPressure].
tanzu-system-logging      2m22s       Warning   Evicted                   pod/fluent-bit-vhvr4                                    The node had condition: [DiskPressure].
tanzu-system-logging      78s         Warning   Evicted                   pod/fluent-bit-9rc4d                                    The node had condition: [DiskPressure].
[root@fcuatgateway UAT-Grafana]# kgp
