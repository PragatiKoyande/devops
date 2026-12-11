[root@fcppjump PRE-PROD-Secret-CM]# k get deployment redis-deployment -n backend -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"redis-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"redis-server"}},"template":{"metadata":{"labels":{"app":"redis-server"}},"spec":{"containers":[{"env":[{"name":"ALLOW_EMPTY_PASSWORD","value":"yes"}],"image":"h06vksharbor.corp.ad.sbi/cbops/redis-server:latest","imagePullPolicy":"Always","name":"redis-container","ports":[{"containerPort":6379}]}]}}}}
  creationTimestamp: "2026-08-18T11:16:13Z"
  generation: 1
  name: redis-deployment
  namespace: backend
  resourceVersion: "120245661"
  uid: ad92b624-3052-40ae-ac44-4d4121500dd3
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: redis-server
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: redis-server
    spec:
      containers:
      - env:
        - name: ALLOW_EMPTY_PASSWORD
          value: "yes"
        image: h06vksharbor.corp.ad.sbi/cbops/redis-server:latest
        imagePullPolicy: Always
        name: redis-container
        ports:
        - containerPort: 6379
          protocol: TCP
        resources: {}
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
status:
  availableReplicas: 1
  conditions:
  - lastTransitionTime: "2026-08-18T11:16:13Z"
    lastUpdateTime: "2026-08-18T11:16:15Z"
    message: ReplicaSet "redis-deployment-79656696b7" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  - lastTransitionTime: "2026-11-22T16:30:59Z"
    lastUpdateTime: "2026-11-22T16:30:59Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  observedGeneration: 1
  readyReplicas: 1
  replicas: 1
  updatedReplicas: 1
[root@fcppjump PRE-PROD-Secret-CM]# k get pvc -n backend
NAME                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
debezium-pvc         Bound    pvc-b97367d4-a913-405d-a8b9-a9ca8cb34a16   5Gi        RWO            h06-vks-sp-5   <unset>                 177d
kafka-data-kafka-0   Bound    pvc-2195f6d4-59f0-4f8d-8a07-9f560116070c   100Gi      RWO            h06-vks-sp-5   <unset>                 177d
[root@fcppjump PRE-PROD-Secret-CM]# k get svc redis-service -n backend -o yaml
apiVersion: v1
kind: Service
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"redis-service","namespace":"backend"},"spec":{"ports":[{"port":6379,"protocol":"TCP","targetPort":6379}],"selector":{"app":"redis-server"},"type":"ClusterIP"}}
  creationTimestamp: "2026-06-22T07:17:56Z"
  name: redis-service
  namespace: backend
  resourceVersion: "60914968"
  uid: 3bd15453-1af8-4df6-8d27-dcf0d1b29be0
spec:
  clusterIP: 10.105.64.13
  clusterIPs:
  - 10.105.64.13
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - port: 6379
    protocol: TCP
    targetPort: 6379
  selector:
    app: redis-server
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli INFO keyspace
# Keyspace
db0:keys=66,expires=0,avg_ttl=0,subexpiry=0
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli CONFIG GET dir
1) "dir"
2) "/data"
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli CONFIG GET dbfilename
1) "dbfilename"
2) "dump.rdb"
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli CONFIG GET appendonly
1) "appendonly"
2) "no"
[root@fcppjump PRE-PROD-Secret-CM]# k exec -it redis-deployment-79656696b7-kjjkc -n backend -- redis-cli CONFIG GET save
1) "save"
2) "3600 1 300 100 60 10000"
