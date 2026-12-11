[root@fcppjump PRE-PROD-Microservices]# helm show chart oci://registry-1.docker.io/bitnamicharts/redis
Error: Get "https://registry-1.docker.io/v2/bitnamicharts/redis/tags/list": dial tcp: lookup registry-1.docker.io on 10.176.126.200:53: server misbehaving
[root@fcppjump PRE-PROD-Microservices]# k get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints'
NAME                                                  TAINTS
h06vkspreprodcbopscls-9jx4s-5cl9p                     [map[effect:NoSchedule key:node-role.kubernetes.io/control-plane]]
h06vkspreprodcbopscls-9jx4s-6d97x                     [map[effect:NoSchedule key:node-role.kubernetes.io/control-plane]]
h06vkspreprodcbopscls-9jx4s-vwcd7                     [map[effect:NoSchedule key:node-role.kubernetes.io/control-plane]]
h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-9gq7g   <none>
h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-m4vcx   <none>
[root@fcppjump PRE-PROD-Microservices]# helm show values oci://registry-1.docker.io/bitnamicharts/redis | grep -n -E '^(architecture:|auth:|master:|replica:|sentinel:|  enabled:|  replicaCount:|  storageClass:|  size:|  resources:)'
Error: Get "https://registry-1.docker.io/v2/bitnamicharts/redis/tags/list": dial tcp: lookup registry-1.docker.io on 10.176.126.200:53: server misbehaving
