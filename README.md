[root@fcuatgateway UAT-Grafana]# k describe pod coredns-65c7c5fcb4-bn9wk -n kube-system
Name:                 coredns-65c7c5fcb4-bn9wk
Namespace:            kube-system
Priority:             2000000000
Priority Class Name:  system-cluster-critical
Service Account:      coredns
Node:                 h06vksuat1cbopscls-9mgb5-dn6n8/10.244.7.182
Start Time:           Thu, 24 Dec 2026 18:55:49 +0530
Labels:               k8s-app=kube-dns
                      pod-template-hash=65c7c5fcb4
                      topology.kubernetes.io/zone=domain-c45777
Annotations:          <none>
Status:               Running
IP:                   192.168.5.3
IPs:
  IP:           192.168.5.3
Controlled By:  ReplicaSet/coredns-65c7c5fcb4
Containers:
  coredns:
    Container ID:  containerd://d32a150a8121a623a56385899f907dd0350e95d8fd4b5ca3a95a63f02d5325f6
    Image:         localhost:5000/vmware.io/coredns:v1.14.7_vmware.13-fips
    Image ID:      localhost:5000/vmware.io/coredns@sha256:19f44815bf5ec050ea5e45ab03d860900436503b570adc64a6f49e98771eb776
    Ports:         53/UDP (dns), 53/TCP (dns-tcp), 9153/TCP (metrics)
    Host Ports:    0/UDP (dns), 0/TCP (dns-tcp), 0/TCP (metrics)
    Args:
      -conf
      /etc/coredns/Corefile
    State:          Running
      Started:      Thu, 24 Dec 2026 18:55:49 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      memory:  170Mi
    Requests:
      cpu:        100m
      memory:     70Mi
    Liveness:     http-get http://:8080/health delay=60s timeout=5s period=10s #success=1 #failure=5
    Readiness:    http-get http://:8181/ready delay=0s timeout=1s period=10s #success=1 #failure=3
    Environment:  <none>
    Mounts:
      /etc/coredns from config-volume (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-5b5ps (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  config-volume:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      coredns
    Optional:  false
  kube-api-access-5b5ps:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   Burstable
Node-Selectors:              kubernetes.io/os=linux
                             run.tanzu.vmware.com/kubernetesDistributionVersion=v1.36.6---vmware.2-vkr.3
Tolerations:                 CriticalAddonsOnly op=Exists
                             node-role.kubernetes.io/control-plane:NoSchedule
                             node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:                      <none>
