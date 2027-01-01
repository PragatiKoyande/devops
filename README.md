[root@fcsitgateway ENV-Microservice]# k get pods -n backend | grep debezium
debezium-server-84d6fd77d7-kqmbb                      1/1     Running    25 (7m43s ago)   2d23h
[root@fcsitgateway ENV-Microservice]# k describe pod debezium-server-84d6fd77d7-kqmbb -n backend
Name:             debezium-server-84d6fd77d7-kqmbb
Namespace:        backend
Priority:         0
Service Account:  default
Node:             h06vkssitcbopscls-node-pool-1-2nb6d-h9vhv-47tfz/10.244.7.89
Start Time:       Tue, 29 Dec 2026 12:47:37 +0530
Labels:           app=debezium-server
                  pod-template-hash=84d6fd77d7
                  topology.kubernetes.io/zone=domain-c45777
Annotations:      kubectl.kubernetes.io/restartedAt: 2026-11-25T15:28:53+05:30
Status:           Running
IP:               192.168.4.33
IPs:
  IP:           192.168.4.33
Controlled By:  ReplicaSet/debezium-server-84d6fd77d7
Containers:
  debezium-server:
    Container ID:   containerd://1cb4aae8f0c44d4b3aef5feab4d86642b51a891525355afcbf643caa2101bb6c
    Image:          h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
    Image ID:       h06vksharbor.corp.ad.sbi/cbops/debezium-server@sha256:db96544a508ee71ff174bcf13ce5a02e0b5b57411d8067bafcd916cc0f0025b6
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Fri, 01 Jan 2027 12:36:24 +0530
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
      Started:      Fri, 01 Jan 2027 12:31:20 +0530
      Finished:     Fri, 01 Jan 2027 12:31:23 +0530
    Ready:          True
    Restart Count:  25
    Limits:
      cpu:     2
      memory:  3Gi
    Requests:
      cpu:     500m
      memory:  1Gi
    Environment:
      JAVA_OPTS:  -Xms512m -Xmx2g
    Mounts:
      /debezium/conf from config-volume (rw)
      /debezium/data from data-volume (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-4bx9q (ro)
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
    Name:      debezium-server-config
    Optional:  false
  data-volume:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  debezium-pvc
    ReadOnly:   false
  kube-api-access-4bx9q:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   Burstable
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason   Age                    From     Message
  ----     ------   ----                   ----     -------
  Normal   Created  13m (x24 over 2d23h)   kubelet  Container created
  Warning  BackOff  4m13s (x92 over 109m)  kubelet  Back-off restarting failed container debezium-server in pod debezium-server-84d6fd77d7-kqmbb_backend(0e0774fd-275b-4bfb-96f9-ef38d74ceb08)
  Normal   Pulled   2m59s (x25 over 109m)  kubelet  Container image "h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1" already present on machine and can be accessed by the pod
[root@fcsitgateway ENV-Microservice]# k exec -it -n backend debezium-server-84d6fd77d7-kqmbb -- sh
sh-4.4$ nc -vz 10.177.179.46 1523
sh: nc: command not found
sh-4.4$ telnet 10.177.179.46 1523
sh: telnet: command not found
sh-4.4$ python -c "import socket; s=socket.create_connection(('10.177.179.46',1523),5); print('PORT OPEN'); s.close()"
sh: python: command not found
sh-4.4$ exit
exit
command terminated with exit code 127
[root@fcsitgateway ENV-Microservice]# python -c "import socket; s=socket.create_connection(('10.177.179.46',1523),5); print('PORT OPEN'); s.close()"
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/usr/lib64/python3.9/socket.py", line 856, in create_connection
    raise err
  File "/usr/lib64/python3.9/socket.py", line 844, in create_connection
    sock.connect(sa)
socket.timeout: timed out
