[root@fcuatgateway ENV-Microservice]# k describe pod fc-ha-0
Name:             fc-ha-0
Namespace:        uat-cbops1
Priority:         0
Service Account:  default
Node:             h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-s9z7m/10.244.7.181
Start Time:       Tue, 29 Dec 2026 17:13:14 +0530
Labels:           apps.kubernetes.io/pod-index=0
                  controller-revision-hash=fc-ha-6958864b4c
                  fincore-redis=ha-v1
                  statefulset.kubernetes.io/pod-name=fc-ha-0
                  topology.kubernetes.io/zone=domain-c45777
Annotations:      <none>
Status:           Running
SeccompProfile:   RuntimeDefault
IP:               192.168.2.42
IPs:
  IP:           192.168.2.42
Controlled By:  StatefulSet/fc-ha
Containers:
  redis:
    Container ID:  containerd://4f77ec50029e281b53b1266b659e67724b9fabfe4e58a4f6ca9c97e21ed3e0da
    Image:         h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Port:          6379/TCP (redis)
    Host Port:     0/TCP (redis)
    Command:
      /bin/sh
      /scripts/start.sh
      redis
    State:          Running
      Started:      Tue, 29 Dec 2026 17:13:25 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     750m
      memory:  768Mi
    Requests:
      cpu:      200m
      memory:   256Mi
    Readiness:  exec [/bin/sh /scripts/probe.sh redis] delay=0s timeout=6s period=10s #success=1 #failure=2
    Environment Variables from:
      fc-ha-settings  ConfigMap  Optional: false
    Environment:
      PASS:           <set to the key 'password' in secret 'fc-ha-auth'>  Optional: false
      APP:            <set to the key 'password' in secret 'fc-ha-app'>   Optional: false
      POD_NAMESPACE:  uat-cbops1 (v1:metadata.namespace)
    Mounts:
      /data from data (rw)
      /scripts from scripts (ro)
  sentinel:
    Container ID:  containerd://b92a605e3cedd6aa19378a2bd01107d473855a6545b453200a2cabc96259ca5a
    Image:         h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Port:          26379/TCP (sentinel)
    Host Port:     0/TCP (sentinel)
    Command:
      /bin/sh
      /scripts/start.sh
      sentinel
    State:          Running
      Started:      Tue, 29 Dec 2026 17:13:25 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     100m
      memory:  128Mi
    Requests:
      cpu:      50m
      memory:   64Mi
    Readiness:  exec [/bin/sh /scripts/probe.sh sentinel] delay=0s timeout=6s period=10s #success=1 #failure=2
    Environment Variables from:
      fc-ha-settings  ConfigMap  Optional: false
    Environment:
      PASS:           <set to the key 'password' in secret 'fc-ha-auth'>  Optional: false
      APP:            <set to the key 'password' in secret 'fc-ha-app'>   Optional: false
      POD_NAMESPACE:  uat-cbops1 (v1:metadata.namespace)
    Mounts:
      /data from data (rw)
      /scripts from scripts (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  data:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  data-fc-ha-0
    ReadOnly:   false
  scripts:
    Type:        ConfigMap (a volume populated by a ConfigMap)
    Name:        fc-ha
    Optional:    false
QoS Class:       Burstable
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:          <none>
[root@fcuatgateway ENV-Microservice]# k describe pod fc-ha-1
Name:             fc-ha-1
Namespace:        uat-cbops1
Priority:         0
Service Account:  default
Node:             h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-7qtph/10.244.7.186
Start Time:       Tue, 29 Dec 2026 17:13:13 +0530
Labels:           apps.kubernetes.io/pod-index=1
                  controller-revision-hash=fc-ha-6958864b4c
                  fincore-redis=ha-v1
                  statefulset.kubernetes.io/pod-name=fc-ha-1
                  topology.kubernetes.io/zone=domain-c45777
Annotations:      <none>
Status:           Running
SeccompProfile:   RuntimeDefault
IP:               192.168.3.39
IPs:
  IP:           192.168.3.39
Controlled By:  StatefulSet/fc-ha
Containers:
  redis:
    Container ID:  containerd://380b89a1c9b80385189be2d15f5e75bb4656002dd6e18a0c695ef5b1af8b112f
    Image:         h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Port:          6379/TCP (redis)
    Host Port:     0/TCP (redis)
    Command:
      /bin/sh
      /scripts/start.sh
      redis
    State:          Running
      Started:      Tue, 29 Dec 2026 17:13:23 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     750m
      memory:  768Mi
    Requests:
      cpu:      200m
      memory:   256Mi
    Readiness:  exec [/bin/sh /scripts/probe.sh redis] delay=0s timeout=6s period=10s #success=1 #failure=2
    Environment Variables from:
      fc-ha-settings  ConfigMap  Optional: false
    Environment:
      PASS:           <set to the key 'password' in secret 'fc-ha-auth'>  Optional: false
      APP:            <set to the key 'password' in secret 'fc-ha-app'>   Optional: false
      POD_NAMESPACE:  uat-cbops1 (v1:metadata.namespace)
    Mounts:
      /data from data (rw)
      /scripts from scripts (ro)
  sentinel:
    Container ID:  containerd://bb6e305137f069e4622b4e03303370b8b4ef96765a7f34b867f58be61efa862f
    Image:         h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Port:          26379/TCP (sentinel)
    Host Port:     0/TCP (sentinel)
    Command:
      /bin/sh
      /scripts/start.sh
      sentinel
    State:          Running
      Started:      Tue, 29 Dec 2026 17:13:24 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     100m
      memory:  128Mi
    Requests:
      cpu:      50m
      memory:   64Mi
    Readiness:  exec [/bin/sh /scripts/probe.sh sentinel] delay=0s timeout=6s period=10s #success=1 #failure=2
    Environment Variables from:
      fc-ha-settings  ConfigMap  Optional: false
    Environment:
      PASS:           <set to the key 'password' in secret 'fc-ha-auth'>  Optional: false
      APP:            <set to the key 'password' in secret 'fc-ha-app'>   Optional: false
      POD_NAMESPACE:  uat-cbops1 (v1:metadata.namespace)
    Mounts:
      /data from data (rw)
      /scripts from scripts (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  data:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  data-fc-ha-1
    ReadOnly:   false
  scripts:
    Type:        ConfigMap (a volume populated by a ConfigMap)
    Name:        fc-ha
    Optional:    false
QoS Class:       Burstable
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:          <none>
[root@fcuatgateway ENV-Microservice]# k describe pod fc-ha-2
Name:             fc-ha-2
Namespace:        uat-cbops1
Priority:         0
Service Account:  default
Node:             h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9/10.244.7.185
Start Time:       Tue, 29 Dec 2026 17:13:14 +0530
Labels:           apps.kubernetes.io/pod-index=2
                  controller-revision-hash=fc-ha-6958864b4c
                  fincore-redis=ha-v1
                  statefulset.kubernetes.io/pod-name=fc-ha-2
                  topology.kubernetes.io/zone=domain-c45777
Annotations:      <none>
Status:           Running
SeccompProfile:   RuntimeDefault
IP:               192.168.1.20
IPs:
  IP:           192.168.1.20
Controlled By:  StatefulSet/fc-ha
Containers:
  redis:
    Container ID:  containerd://e00545c4f18bc12d8328f2f2fbb5514d3acce99a12dc1c9665b456f94fb5cdf7
    Image:         h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Port:          6379/TCP (redis)
    Host Port:     0/TCP (redis)
    Command:
      /bin/sh
      /scripts/start.sh
      redis
    State:          Running
      Started:      Tue, 29 Dec 2026 17:13:21 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     750m
      memory:  768Mi
    Requests:
      cpu:      200m
      memory:   256Mi
    Readiness:  exec [/bin/sh /scripts/probe.sh redis] delay=0s timeout=6s period=10s #success=1 #failure=2
    Environment Variables from:
      fc-ha-settings  ConfigMap  Optional: false
    Environment:
      PASS:           <set to the key 'password' in secret 'fc-ha-auth'>  Optional: false
      APP:            <set to the key 'password' in secret 'fc-ha-app'>   Optional: false
      POD_NAMESPACE:  uat-cbops1 (v1:metadata.namespace)
    Mounts:
      /data from data (rw)
      /scripts from scripts (ro)
  sentinel:
    Container ID:  containerd://e09ace47ea1a11fa266e9338cef747b626189e4e43a80fabb9cc787c44f0f5af
    Image:         h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/redis-server@sha256:39adcbb083b240642cd5738a75c4959c0393ef2a40fa545f2e1c7b55798eeda4
    Port:          26379/TCP (sentinel)
    Host Port:     0/TCP (sentinel)
    Command:
      /bin/sh
      /scripts/start.sh
      sentinel
    State:          Running
      Started:      Tue, 29 Dec 2026 17:13:21 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     100m
      memory:  128Mi
    Requests:
      cpu:      50m
      memory:   64Mi
    Readiness:  exec [/bin/sh /scripts/probe.sh sentinel] delay=0s timeout=6s period=10s #success=1 #failure=2
    Environment Variables from:
      fc-ha-settings  ConfigMap  Optional: false
    Environment:
      PASS:           <set to the key 'password' in secret 'fc-ha-auth'>  Optional: false
      APP:            <set to the key 'password' in secret 'fc-ha-app'>   Optional: false
      POD_NAMESPACE:  uat-cbops1 (v1:metadata.namespace)
    Mounts:
      /data from data (rw)
      /scripts from scripts (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  data:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  data-fc-ha-2
    ReadOnly:   false
  scripts:
    Type:        ConfigMap (a volume populated by a ConfigMap)
    Name:        fc-ha
    Optional:    false
QoS Class:       Burstable
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:          <none>




i wanted to know which is master and worker pod from the above redis -configuration
