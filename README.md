[root@fcprodkubjump Kafka]# k get deployments.apps debezium-server -n backend -o yaml | grep -A15 -B5 -i offset
[root@fcprodkubjump Kafka]# k describe pod debezium-server-65d5956789-c6cs8 -n backend
Name:             debezium-server-65d5956789-c6cs8
Namespace:        backend
Priority:         0
Service Account:  default
Node:             a2p05vkscbopscls-node-pool-0-48lq6-98525-79c2w/10.247.0.57
Start Time:       Fri, 01 Jan 2027 15:44:57 +0530
Labels:           app=debezium-server
                  pod-template-hash=65d5956789
Annotations:      <none>
Status:           Running
IP:               192.168.33.21
IPs:
  IP:           192.168.33.21
Controlled By:  ReplicaSet/debezium-server-65d5956789
Containers:
  debezium-server:
    Container ID:   containerd://4443e2735bacbeaa6daf8fcb333d570a09f743ea92cb0dd8ec350a51f2d138fc
    Image:          a2p05vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
    Image ID:       a2p05vksharbor.corp.ad.sbi/cbops/debezium-server@sha256:db96544a508ee71ff174bcf13ce5a02e0b5b57411d8067bafcd916cc0f0025b6
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
      Started:      Fri, 01 Jan 2027 15:56:49 +0530
      Finished:     Fri, 01 Jan 2027 15:56:58 +0530
    Ready:          False
    Restart Count:  7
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
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-c4xr9 (ro)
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
  kube-api-access-c4xr9:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   Burstable
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason                  Age                   From                     Message
  ----     ------                  ----                  ----                     -------
  Normal   Scheduled               13m                   default-scheduler        Successfully assigned backend/debezium-server-65d5956789-c6cs8 to a2p05vkscbopscls-node-pool-0-48lq6-98525-79c2w
  Normal   SuccessfulAttachVolume  13m                   attachdetach-controller  AttachVolume.Attach succeeded for volume "pvc-1edb6685-49ba-4f86-aa9b-b085f95807e1"
  Warning  BackOff                 3m28s (x44 over 13m)  kubelet                  spec.containers{debezium-server}: Back-off restarting failed container debezium-server in pod debezium-server-65d5956789-c6cs8_backend(55ef257e-7506-43a7-80c0-983bbe8b76b7)
  Normal   Pulled                  2m11s (x8 over 13m)   kubelet                  spec.containers{debezium-server}: Container image "a2p05vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1" already present on machine
  Normal   Created                 2m11s (x8 over 13m)   kubelet                  spec.containers{debezium-server}: Created container: debezium-server
  Normal   Started                 2m11s (x8 over 13m)   kubelet                  spec.containers{debezium-server}: Started container debezium-server
[root@fcprodkubjump Kafka]# ll
total 36
-rwxrwxrwx 1 root root 2998 Apr  2  2026 apache-kafka.yaml
-rw-r----- 1 root root 4063 Sep 30 12:46 backup-30-09-2023-kafka-debezium-server.yaml
-rw-r----- 1 root root 4245 Dec 17 12:12 kafka-debezium-server.yaml
drwxr-x--- 2 root root 4096 Sep 28 12:14 kafka-keys
drwxr-x--- 2 root root 4096 Jul 16 11:58 OLD_YAML
-rw-r----- 1 root root  598 Dec 17 11:15 pvc-check.yml
-rwxrwxrwx 1 root root 5195 Mar 18  2026 UI-Kafka.yaml
[root@fcprodkubjump Kafka]# cat kafka-debezium-server.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: debezium-server-config
  namespace: backend
data:
  application.properties: |
    debezium.source.connector.class=io.debezium.connector.oracle.OracleConnector
    debezium.source.tasks.max=1

    debezium.source.database.hostname=10.190.224.79
    debezium.source.database.port=1523
    debezium.source.database.user=c##debezium
    debezium.source.database.password=Debe#123
    debezium.source.database.dbname=fincorepdb1
    debezium.source.database.pdb.name=fincorepdb1
    debezium.source.database.server.name=fincorepdb1

    debezium.source.topic.prefix=fincore
    debezium.source.table.include.list=fincore.NOTIFICATIONS,fincore.USER_ROLES,fincore.PROCESS_STATUS,fincore.PERMISSIONS,fincore.ROLE_PERMISSIONS

    debezium.source.decimal.handling.mode=string
    debezium.source.database.connection.adapter=logminer

    debezium.source.schema.history.internal.kafka.bootstrap.servers=kafka.backend.svc.cluster.local:9092
    debezium.source.schema.history.internal.kafka.topic=schema-changes.oracle.fresh1

    debezium.source.log.mining.strategy=online_catalog
    debezium.source.log.mining.continuous.mine=false
    debezium.source.log.mining.batch.size.default=50000
    debezium.source.log.mining.batch.size.max=100000
    debezium.source.log.mining.sleep.time.default=50
    debezium.source.log.mining.sleep.time.max=2000

    debezium.source.heartbeat.interval.ms=10000
    debezium.source.heartbeat.topics.prefix=heartbeat

    debezium.sink.type=kafka
    debezium.sink.kafka.producer.bootstrap.servers=kafka.backend.svc.cluster.local:9092
    debezium.sink.kafka.key.serializer=org.apache.kafka.common.serialization.StringSerializer
    debezium.sink.kafka.value.serializer=org.apache.kafka.common.serialization.StringSerializer
    debezium.sink.kafka.producer.key.serializer=org.apache.kafka.common.serialization.StringSerializer
    debezium.sink.kafka.producer.value.serializer=org.apache.kafka.common.serialization.StringSerializer

    debezium.format.key=json
    debezium.format.value=json

    debezium.source.log.mining.transaction.retention.hours=48
    debezium.source.log.mining.archive.log.hours=360
    #debezium.source.snapshot.mode=when_needed


    debezium.source.offset.storage.file.filename=/debezium/data/offsets_fresh1_reseed_20261217.dat
    debezium.source.offset.flush.interval.ms=30000
    debezium.source.snapshot.mode=initial

    quarkus.log.level=INFO
    quarkus.log.console.json=false
    quarkus.log.console.format=%d{yyyy-MM-dd HH:mm:ss} %-5p [%c] (%t) %s%e%n

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: debezium-pvc
  namespace: backend
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: a2p05-vksapp-sp09
  resources:
    requests:
      storage: 25Gi

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: debezium-server
  namespace: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: debezium-server
  template:
    metadata:
      labels:
        app: debezium-server
    spec:
      securityContext:
        fsGroup: 1000
      containers:
        - name: debezium-server
          image: a2p05vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
          imagePullPolicy: IfNotPresent

          securityContext:
            runAsUser: 1000
            runAsGroup: 1000

          env:
            - name: JAVA_OPTS
              value: "-Xms512m -Xmx2g"

          ports:
            - containerPort: 8080

          volumeMounts:
            - name: config-volume
              mountPath: /debezium/conf
            - name: data-volume
              mountPath: /debezium/data

          resources:
            requests:
              cpu: "1"
              memory: "2Gi"
            limits:
              cpu: "2"
              memory: "4Gi"

      volumes:
        - name: config-volume
          configMap:
            name: debezium-server-config

        - name: data-volume
          persistentVolumeClaim:
            claimName: debezium-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: debezium-server
  namespace: backend
spec:
  selector:
    app: debezium-server
  ports:
    - name: http
      port: 8080
      targetPort: 8080
  type: ClusterIP




i have attached my configuration file also..please tell me where to chynage the offsets i dont require any backup
