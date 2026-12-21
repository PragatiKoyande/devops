[root@fcprodkubjump ~]# k get pods -A | grep -i analytics
backend                        analytics-deployment-6f9f689fd8-4nsds                  1/1     Running     0               3d18h
backend                        analytics-deployment-6f9f689fd8-vcjbw                  1/1     Running     0               3d18h
[root@fcprodkubjump ~]# k get svc -A | grep -i analytics
backend                   analytics-service                                ClusterIP      10.96.31.88    <none>          80/TCP                       74d
[root@fcprodkubjump ~]# k get deployment  analytics-deployment -n backend -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "8"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"analytics-deployment","namespace":"backend"},"spec":{"replicas":1,"revisionHistoryLimit":5,"selector":{"matchLabels":{"app":"analytics-backend"}},"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0},"type":"RollingUpdate"},"template":{"metadata":{"annotations":{"prometheus.io/port":"9020","prometheus.io/scrape":"true"},"labels":{"app":"analytics-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"prod"}],"envFrom":[{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-druid"}},{"secretRef":{"name":"secret-oracle"}},{"secretRef":{"name":"secret-druid"}},{"secretRef":{"name":"jwt-secret"}}],"image":"a2p05vksharbor.corp.ad.sbi/cbops/analytics-service:PR-01","imagePullPolicy":"Always","lifecycle":{"preStop":{"exec":{"command":["/bin/sh","-c","sleep 10"]}}},"livenessProbe":{"failureThreshold":5,"initialDelaySeconds":90,"periodSeconds":15,"tcpSocket":{"port":9020},"timeoutSeconds":5},"name":"analytics-container","ports":[{"containerPort":9020}],"readinessProbe":{"failureThreshold":5,"initialDelaySeconds":30,"periodSeconds":10,"tcpSocket":{"port":9020},"timeoutSeconds":5},"resources":{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"200m","memory":"256Mi"}},"startupProbe":{"failureThreshold":60,"periodSeconds":10,"tcpSocket":{"port":9020}}}],"enableServiceLinks":false,"serviceAccountName":"analytics-sa","terminationGracePeriodSeconds":30,"topologySpreadConstraints":[{"labelSelector":{"matchLabels":{"app":"analytics-backend"}},"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"ScheduleAnyway"}]}}}}
  creationTimestamp: "2026-10-07T08:55:39Z"
  generation: 15
  name: analytics-deployment
  namespace: backend
  resourceVersion: "177014841"
  uid: ead74f95-7e7f-489e-96f8-3cbb149c5199
spec:
  progressDeadlineSeconds: 600
  replicas: 2
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: analytics-backend
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
    type: RollingUpdate
  template:
    metadata:
      annotations:
        kubectl.kubernetes.io/restartedAt: "2026-12-17T17:18:20+05:30"
        prometheus.io/port: "9020"
        prometheus.io/scrape: "true"
      creationTimestamp: null
      labels:
        app: analytics-backend
    spec:
      containers:
      - env:
        - name: SPRING_PROFILES_ACTIVE
          value: prod
        envFrom:
        - configMapRef:
            name: config-redis
        - configMapRef:
            name: config-oracle
        - configMapRef:
            name: config-druid
        - secretRef:
            name: secret-oracle
        - secretRef:
            name: secret-druid
        - secretRef:
            name: jwt-secret
        image: a2p05vksharbor.corp.ad.sbi/cbops/analytics-service:PR-01
        imagePullPolicy: Always
        lifecycle:
          preStop:
            exec:
              command:
              - /bin/sh
              - -c
              - sleep 10
        livenessProbe:
          failureThreshold: 5
          initialDelaySeconds: 90
          periodSeconds: 15
          successThreshold: 1
          tcpSocket:
            port: 9020
          timeoutSeconds: 5
        name: analytics-container
        ports:
        - containerPort: 9020
          protocol: TCP
        readinessProbe:
          failureThreshold: 5
          initialDelaySeconds: 30
          periodSeconds: 10
          successThreshold: 1
          tcpSocket:
            port: 9020
          timeoutSeconds: 5
        resources:
          limits:
            cpu: 500m
            memory: 512Mi
          requests:
            cpu: 200m
            memory: 256Mi
        startupProbe:
          failureThreshold: 60
          periodSeconds: 10
          successThreshold: 1
          tcpSocket:
            port: 9020
          timeoutSeconds: 1
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      enableServiceLinks: false
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      serviceAccount: analytics-sa
      serviceAccountName: analytics-sa
      terminationGracePeriodSeconds: 30
      topologySpreadConstraints:
      - labelSelector:
          matchLabels:
            app: analytics-backend
        maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
status:
  availableReplicas: 2
  conditions:
  - lastTransitionTime: "2026-12-16T18:23:42Z"
    lastUpdateTime: "2026-12-16T18:23:42Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: "2026-10-07T08:55:39Z"
    lastUpdateTime: "2026-12-17T11:49:51Z"
    message: ReplicaSet "analytics-deployment-6f9f689fd8" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 15
  readyReplicas: 2
  replicas: 2
  updatedReplicas: 2
[root@fcprodkubjump ~]# kgp
NAME                                               READY   STATUS      RESTARTS        AGE
airflow-api-server-5897787457-d9p2h                1/1     Running     0               10d
airflow-api-server-5897787457-k5z7x                1/1     Running     0               4d12h
airflow-dag-processor-56dbc7db5b-d9gj9             2/2     Running     3 (4d12h ago)   4d13h
airflow-redis-0                                    1/1     Running     0               10d
airflow-scheduler-64658f6648-hswwv                 2/2     Running     7 (4d12h ago)   13d
airflow-statsd-7848885b59-5zn9g                    1/1     Running     0               4d12h
airflow-triggerer-0                                2/2     Running     5 (4d12h ago)   13d
airflow-worker-0                                   2/2     Running     0               4d13h
akhq-85775dbd94-87v2c                              1/1     Running     0               4d13h
analytics-deployment-6f9f689fd8-4nsds              1/1     Running     0               3d18h
analytics-deployment-6f9f689fd8-vcjbw              1/1     Running     0               3d18h
ascii-generation-deployment-5867459d9b-8l9vz       1/1     Running     0               2d17h
ascii-generation-deployment-5867459d9b-w5bgj       1/1     Running     0               2d17h
common-master-deployment-5566cd95c-cfcrp           1/1     Running     0               14d
common-master-deployment-5566cd95c-tbhf4           1/1     Running     0               10d
common-request-deployment-598bfcd749-6dl9h         1/1     Running     0               11d
common-request-deployment-598bfcd749-j58bt         1/1     Running     0               10d
debezium-server-65d5956789-zl8jj                   1/1     Running     0               3d23h
gl-bal-tkts-driver                                 0/1     Completed   0               2d20h
grafana-78644d4775-cgdpg                           1/1     Running     0               2d17h
kafka-0                                            1/1     Running     0               18d
login-deployment-6d9559576b-7n92k                  1/1     Running     0               10d
login-deployment-6d9559576b-jq9d9                  1/1     Running     0               10d
notification-deployment-9c74c479f-6vl7p            1/1     Running     0               4d13h
notification-deployment-9c74c479f-w72w9            1/1     Running     0               10d
nwsa-variance-deployment-84b996c46b-brdvl          1/1     Running     0               2d17h
process-status-deployment-cd54fb7f-jgdpw           1/1     Running     1 (4d13h ago)   4d13h
redis-deployment-579b7b5d98-d2fbz                  1/1     Running     0               2d20h
report-builder-deployment-d89c9b8cf-mq94p          1/1     Running     0               2d17h
report-deployment-56568fb48d-2rt88                 1/1     Running     0               4d12h
report-deployment-56568fb48d-kxkjp                 1/1     Running     0               10d
spark-operator-controller-768c54db8d-n6v72         1/1     Running     0               4d13h
spark-operator-webhook-6486b48d5c-s9qgr            1/1     Running     0               4d13h
template-config-deployment-79978bcc65-bzsmr        1/1     Running     0               5d
template-config-deployment-79978bcc65-xhxfp        1/1     Running     0               4d13h
transactions-service-deployment-66d4f47b76-9brxk   1/1     Running     0               4d17h
transactions-service-deployment-66d4f47b76-gtwlh   1/1     Running     0               4d12h
user-deployment-6c87c494b-b5vbt                    1/1     Running     0               2d20h
user-deployment-6c87c494b-kgstn                    1/1     Running     0               2d20h
[root@fcprodkubjump ~]# k logs analytics-deployment-6f9f689fd8-4nsds -n backend | grep -i actuator
