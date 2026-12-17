[root@fcprodkubjump ~]# k get pvc debezium-pvc -n backend
NAME           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS        VOLUMEATTRIBUTESCLASS   AGE
debezium-pvc   Bound    pvc-1edb6685-49ba-4f86-aa9b-b085f95807e1   25Gi       RWO            a2p05-vksapp-sp09   <unset>                 252d
[root@fcprodkubjump ~]# k get pods -n backend -o wide | grep debezium
debezium-server-65d5956789-vxssh                   0/1     CrashLoopBackOff   9 (76s ago)   23m     192.168.33.5     a2p05vkscbopscls-node-pool-0-48lq6-98525-79c2w   <none>           <none>
[root@fcprodkubjump ~]# k describe deployment debezium-server -n backend
Name:                   debezium-server
Namespace:              backend
CreationTimestamp:      Thu, 17 Dec 2026 10:26:03 +0530
Labels:                 <none>
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=debezium-server
Replicas:               1 desired | 1 updated | 1 total | 0 available | 1 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=debezium-server
  Containers:
   debezium-server:
    Image:      a2p05vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
    Port:       8080/TCP
    Host Port:  0/TCP
    Limits:
      cpu:     2
      memory:  4Gi
    Requests:
      cpu:     1
      memory:  2Gi
    Environment:
      JAVA_OPTS:  -Xms512m -Xmx2g
    Mounts:
      /debezium/conf from config-volume (rw)
      /debezium/data from data-volume (rw)
  Volumes:
   config-volume:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      debezium-server-config
    Optional:  false
   data-volume:
    Type:          PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:     debezium-pvc
    ReadOnly:      false
  Node-Selectors:  <none>
  Tolerations:     <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Progressing    True    NewReplicaSetAvailable
  Available      False   MinimumReplicasUnavailable
OldReplicaSets:  <none>
NewReplicaSet:   debezium-server-65d5956789 (1/1 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  24m   deployment-controller  Scaled up replica set debezium-server-65d5956789 from 0 to 1
