D:\pragati\HELM_LATEST_26082026>k get pods -n backend -o wide
NAME                                          READY   STATUS    RESTARTS          AGE     IP             NODE                                              NOMINATED NODE   READINESS GATES
apache-druid-5f8495d976-4455l                 2/2     Running   0                 2d23h   192.168.9.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
common-master-deployment-5d4f7fb7d6-ztd4c     1/1     Running   0                 2d23h   192.168.0.17   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
common-request-deployment-68fc5b7657-jdl86    1/1     Running   0                 2d23h   192.168.4.30   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
communication-deployment-5f8f9d777f-prs8z     1/1     Running   0                 2d23h   192.168.8.14   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
dashboard-deployment-856bcb4d6d-rskcv         1/1     Running   0                 2d23h   192.168.4.8    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
debezium-server-d997cb988-52mfs               0/1     Error     820 (5m53s ago)   2d23h   192.168.0.12   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
enquiry-deployment-857d7865cb-g8p42           1/1     Running   0                 2d23h   192.168.0.14   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
kafka-0                                       1/1     Running   0                 2d23h   192.168.0.13   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
login-deployment-84c7c944b7-hlc2j             1/1     Running   0                 2d23h   192.168.4.29   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
process-status-deployment-b79d4f8cc-sk62m     1/1     Running   0                 2d23h   192.168.0.2    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
redis-deployment-5679fdc97d-r2bl7             1/1     Running   0                 2d23h   192.168.8.15   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
report-builder-deployment-7b5d4fd6c-t6584     1/1     Running   0                 2d23h   192.168.8.9    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
report-deployment-748c5d5fc4-zszfw            1/1     Running   1 (2d23h ago)     2d23h   192.168.0.3    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
template-config-deployment-7cfd5f6999-dg6wc   1/1     Running   0                 2d23h   192.168.8.11   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
transactions-deployment-648bcff98c-sm9mh      1/1     Running   0                 2d23h   192.168.0.4    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
user-deployment-5cf9c897b8-nwwr6              1/1     Running   0                 2d23h   192.168.0.5    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
voucher-deployment-59dd4f496d-f4khz           1/1     Running   0                 2d23h   192.168.0.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
voucher-enquiry-deployment-7f9c6ff855-jbg4s   1/1     Running   0                 2d23h   192.168.0.21   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>

D:\pragati\HELM_LATEST_26082026>k get deployment -n backend
NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
apache-druid                 1/1     1            1           10d
common-master-deployment     1/1     1            1           101d
common-request-deployment    1/1     1            1           101d
communication-deployment     1/1     1            1           55d
dashboard-deployment         1/1     1            1           101d
debezium-server              0/1     1            0           101d
enquiry-deployment           1/1     1            1           101d
login-deployment             1/1     1            1           56d
process-status-deployment    1/1     1            1           100d
redis-deployment             1/1     1            1           97d
report-builder-deployment    1/1     1            1           18d
report-deployment            1/1     1            1           100d
template-config-deployment   1/1     1            1           100d
transactions-deployment      1/1     1            1           100d
user-deployment              1/1     1            1           97d
voucher-deployment           1/1     1            1           100d
voucher-enquiry-deployment   1/1     1            1           100d

D:\pragati\HELM_LATEST_26082026>k get cm -n backend
NAME                     DATA   AGE
config-airflow           1      149d
config-druid             1      149d
config-hdfs              6      147d
config-kafka             3      143d
config-ldap              5      149d
config-oracle            4      143d
config-postgres          4      101d
config-redis             2      144d
config-sftp              3      132d
debezium-server-config   1      164d
druid-nginx-conf         1      10d
kube-root-ca.crt         1      215d

D:\pragati\HELM_LATEST_26082026>k describe pod debezium-server-d997cb988-52mfs -n backend
Name:             debezium-server-d997cb988-52mfs
Namespace:        backend
Priority:         0
Service Account:  default
Node:             h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b/10.244.5.104
Start Time:       Fri, 25 Dec 2026 11:10:51 +0530
Labels:           app=debezium-server
                  pod-template-hash=d997cb988
                  topology.kubernetes.io/zone=domain-c45777
Annotations:      kubectl.kubernetes.io/restartedAt: 2026-11-24T11:56:30+05:30
Status:           Running
IP:               192.168.0.12
IPs:
  IP:           192.168.0.12
Controlled By:  ReplicaSet/debezium-server-d997cb988
Containers:
  debezium-server:
    Container ID:   containerd://610f3510643d3d626655c8db52ce79494bd4c4dded523c76f1238a738c844fb1
    Image:          h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
    Image ID:       h06vksharbor.corp.ad.sbi/cbops/debezium-server@sha256:db96544a508ee71ff174bcf13ce5a02e0b5b57411d8067bafcd916cc0f0025b6
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
      Started:      Mon, 28 Dec 2026 11:03:36 +0530
      Finished:     Mon, 28 Dec 2026 11:03:45 +0530
    Ready:          False
    Restart Count:  820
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
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-mv694 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       False
  ContainersReady             False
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
  kube-api-access-mv694:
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
  Type     Reason   Age                       From     Message
  ----     ------   ----                      ----     -------
  Normal   Created  49m (x812 over 2d23h)     kubelet  Container created
  Warning  BackOff  2m53s (x3610 over 2d23h)  kubelet  Back-off restarting failed container debezium-server in pod debezium-server-d997cb988-52mfs_backend(f796d680-82f2-4817-bd13-db729c66cd74)
  Normal   Pulled   90s (x820 over 2d23h)     kubelet  Container image "h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1" already present on machine and can be accessed by the pod
