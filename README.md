[root@fcsitgateway ~]# k get deployments.apps voucher-enquiry-service-deployment  -n backend -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "5"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"voucher-enquiry-service-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"voucher-enquiry-service-backend"}},"template":{"metadata":{"labels":{"app":"voucher-enquiry-service-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"st"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"secretRef":{"name":"oracle-secret"}},{"secretRef":{"name":"jwt-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/voucher-enquiry-service:SIT-03","imagePullPolicy":"Always","name":"voucher-enquiry-service-container","ports":[{"containerPort":9025}]}]}}}}
  creationTimestamp: "2026-08-18T07:18:46Z"
  generation: 5
  name: voucher-enquiry-service-deployment
  namespace: backend
  resourceVersion: "151938172"
  uid: 9db00b3d-edf0-42a6-9478-5178008aa235
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: voucher-enquiry-service-backend
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: voucher-enquiry-service-backend
    spec:
      containers:
      - env:
        - name: SPRING_PROFILES_ACTIVE
          value: st
        envFrom:
        - configMapRef:
            name: config-oracle
        - configMapRef:
            name: config-redis
        - secretRef:
            name: oracle-secret
        - secretRef:
            name: jwt-secret
        image: h06vksharbor.corp.ad.sbi/cbops/voucher-enquiry-service:SIT-03
        imagePullPolicy: Always
        name: voucher-enquiry-service-container
        ports:
        - containerPort: 9025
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
  - lastTransitionTime: "2026-12-11T20:38:35Z"
    lastUpdateTime: "2026-12-11T20:38:35Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: "2026-08-18T07:18:47Z"
    lastUpdateTime: "2026-12-15T06:36:55Z"
    message: ReplicaSet "voucher-enquiry-service-deployment-597b6cd94b" has successfully
      progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 5
  readyReplicas: 1
  replicas: 1
  updatedReplicas: 1
[root@fcsitgateway ~]# k get cm config-redis -n backend -o yaml
apiVersion: v1
data:
  REDIS_HOST: redis-service
  REDIS_PORT: "6379"
kind: ConfigMap
metadata:
  creationTimestamp: "2026-08-14T09:41:16Z"
  name: config-redis
  namespace: backend
  resourceVersion: "103830238"
  uid: 1958deed-44eb-491c-8764-c681e1df4513
[root@fcsitgateway ~]# k exec -it voucher-enquiry-service-deployment-597b6cd94b-n5fhh -n backend -- printenv | grep -i redis
REDIS_PORT=6379
REDIS_HOST=redis-service
REDIS_SERVICE_SERVICE_PORT=6379
REDIS_SERVICE_PORT_6379_TCP_PORT=6379
AIRFLOW_REDIS_SERVICE_PORT=6379
AIRFLOW_REDIS_SERVICE_PORT_REDIS_DB=6379
AIRFLOW_REDIS_PORT=tcp://10.96.244.20:6379
REDIS_SERVICE_PORT_6379_TCP=tcp://10.101.80.22:6379
REDIS_SERVICE_PORT_6379_TCP_ADDR=10.101.80.22
AIRFLOW_REDIS_SERVICE_HOST=10.96.244.20
REDIS_SERVICE_SERVICE_HOST=10.101.80.22
AIRFLOW_REDIS_PORT_6379_TCP_PROTO=tcp
AIRFLOW_REDIS_PORT_6379_TCP=tcp://10.96.244.20:6379
AIRFLOW_REDIS_PORT_6379_TCP_PORT=6379
REDIS_SERVICE_PORT_6379_TCP_PROTO=tcp
AIRFLOW_REDIS_PORT_6379_TCP_ADDR=10.96.244.20
REDIS_SERVICE_PORT=tcp://10.101.80.22:6379
