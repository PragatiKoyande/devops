[root@fcppjump ~]# k get deploy,sts,svc,hpa,pvc,pods -n backend | grep -i redis
deployment.apps/redis-deployment                     1/1     1            1           114d
service/redis-service             ClusterIP   10.105.64.13     <none>        6379/TCP            171d
horizontalpodautoscaler.autoscaling/redis-hpa             Deployment/redis-deployment             cpu: <unknown>/70%   1         3         1          171d
pod/redis-deployment-79656696b7-kjjkc                     1/1     Running   0          18d
[root@fcppjump ~]# kubectl get deployment redis-deployment -n backend -o yaml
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
[root@fcppjump ~]# k get svc -n backend -o yaml
apiVersion: v1
items:
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"analytics-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9020}],"selector":{"app":"analytics-backend"},"type":"ClusterIP"}}
    creationTimestamp: "2026-08-18T06:01:35Z"
    name: analytics-service
    namespace: backend
    resourceVersion: "82189549"
    uid: 234b7f0d-93e1-4d6e-9088-50bc5be2e03f
  spec:
    clusterIP: 10.110.44.90
    clusterIPs:
    - 10.110.44.90
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 9020
    selector:
      app: analytics-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"common-master-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":2000}],"selector":{"app":"common-master-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T06:34:15Z"
    name: common-master-service
    namespace: backend
    resourceVersion: "67092789"
    uid: 0fcc6bd7-1cf9-40fc-955d-5925f1919078
  spec:
    clusterIP: 10.104.29.14
    clusterIPs:
    - 10.104.29.14
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 2000
    selector:
      app: common-master-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"common-request-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9000}],"selector":{"app":"common-request-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T06:37:16Z"
    name: common-request-service
    namespace: backend
    resourceVersion: "67092786"
    uid: f41493f8-f4f1-42be-aff2-7c4e0127cd7a
  spec:
    clusterIP: 10.106.206.254
    clusterIPs:
    - 10.106.206.254
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 9000
    selector:
      app: common-request-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"dashboard-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9015}],"selector":{"app":"dashboard-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T07:05:55Z"
    name: dashboard-service
    namespace: backend
    resourceVersion: "67092785"
    uid: e999e469-ea55-4450-844e-38e4c59c509a
  spec:
    clusterIP: 10.106.131.207
    clusterIPs:
    - 10.106.131.207
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 9015
    selector:
      app: dashboard-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"debezium-server","namespace":"backend"},"spec":{"ports":[{"name":"http","port":8080,"targetPort":8080}],"selector":{"app":"debezium-server"},"type":"ClusterIP"}}
    creationTimestamp: "2026-06-17T06:49:59Z"
    name: debezium-server
    namespace: backend
    resourceVersion: "59098756"
    uid: b72ae3d7-6332-4f07-91aa-76f314135082
  spec:
    clusterIP: 10.102.80.35
    clusterIPs:
    - 10.102.80.35
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 8080
      protocol: TCP
      targetPort: 8080
    selector:
      app: debezium-server
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"enquiry-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":4001}],"selector":{"app":"enquiry-service-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-23T06:17:43Z"
    name: enquiry-service
    namespace: backend
    resourceVersion: "67092808"
    uid: 4df96dce-198f-475c-b1e7-6de9fcbc0584
  spec:
    clusterIP: 10.106.141.17
    clusterIPs:
    - 10.106.141.17
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 4001
    selector:
      app: enquiry-service-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"labels":{"app":"kafka"},"name":"kafka","namespace":"backend"},"spec":{"clusterIP":"None","ports":[{"name":"broker","port":9092},{"name":"controller","port":9093}],"selector":{"app":"kafka"}}}
    creationTimestamp: "2026-06-17T06:50:37Z"
    labels:
      app: kafka
    name: kafka
    namespace: backend
    resourceVersion: "59098923"
    uid: 0f7698dd-86ec-4c1f-aa0c-2c74b68fedc7
  spec:
    clusterIP: None
    clusterIPs:
    - None
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: broker
      port: 9092
      protocol: TCP
      targetPort: 9092
    - name: controller
      port: 9093
      protocol: TCP
      targetPort: 9093
    selector:
      app: kafka
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"login-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":8085}],"selector":{"app":"login-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T07:09:05Z"
    name: login-service
    namespace: backend
    resourceVersion: "67092787"
    uid: 713e0288-5516-40c4-b28e-20e7c266533d
  spec:
    clusterIP: 10.99.154.171
    clusterIPs:
    - 10.99.154.171
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 8085
    selector:
      app: login-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"notification-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9010}],"selector":{"app":"notification-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T09:34:31Z"
    name: notification-service
    namespace: backend
    resourceVersion: "82189655"
    uid: 35ff287e-efb8-49f8-81b3-1dc61b1d5445
  spec:
    clusterIP: 10.98.224.92
    clusterIPs:
    - 10.98.224.92
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 9010
    selector:
      app: notification-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"nwsa-variance-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":8093}],"selector":{"app":"nwsa-variance-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T09:46:49Z"
    name: nwsa-variance-service
    namespace: backend
    resourceVersion: "67092794"
    uid: 351226c7-270c-46ab-b5f5-d24d3e7daaa9
  spec:
    clusterIP: 10.103.205.116
    clusterIPs:
    - 10.103.205.116
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 8093
    selector:
      app: nwsa-variance-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"process-status-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":3000}],"selector":{"app":"process-status-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T07:11:57Z"
    name: process-status-service
    namespace: backend
    resourceVersion: "67092782"
    uid: 46b1e4d6-bb90-432c-9414-78eaa6e979b2
  spec:
    clusterIP: 10.104.105.63
    clusterIPs:
    - 10.104.105.63
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 3000
    selector:
      app: process-status-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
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
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"report-builder-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":8091}],"selector":{"app":"report-builder-app"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T07:21:50Z"
    name: report-builder-service
    namespace: backend
    resourceVersion: "67092788"
    uid: 5725f25a-ff2c-4b95-9cb6-3eacde6d92ae
  spec:
    clusterIP: 10.101.253.111
    clusterIPs:
    - 10.101.253.111
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 8091
    selector:
      app: report-builder-app
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"report-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9005}],"selector":{"app":"report-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T07:22:04Z"
    name: report-service
    namespace: backend
    resourceVersion: "67092792"
    uid: 4ff931c2-eff0-40b7-8c95-4e1aaed4c8eb
  spec:
    clusterIP: 10.108.71.71
    clusterIPs:
    - 10.108.71.71
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 9005
    selector:
      app: report-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"template-config-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":8090}],"selector":{"app":"template-app"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T09:30:24Z"
    name: template-config-service
    namespace: backend
    resourceVersion: "67092791"
    uid: 8f39fdcd-9de9-437d-b92c-facb4f93b502
  spec:
    clusterIP: 10.103.39.55
    clusterIPs:
    - 10.103.39.55
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 8090
    selector:
      app: template-app
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"transactions-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":4000}],"selector":{"app":"transactions-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T09:30:34Z"
    name: transactions-service
    namespace: backend
    resourceVersion: "67092783"
    uid: f5b40522-3352-4894-9d56-90767e096bc4
  spec:
    clusterIP: 10.97.77.38
    clusterIPs:
    - 10.97.77.38
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 4000
    selector:
      app: transactions-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"user-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":8087}],"selector":{"app":"user-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-22T09:27:20Z"
    name: user-service
    namespace: backend
    resourceVersion: "67092790"
    uid: ad8d8194-f11c-4271-9707-2ff9950d5769
  spec:
    clusterIP: 10.102.246.232
    clusterIPs:
    - 10.102.246.232
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 8087
    selector:
      app: user-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"voucher-enquiry-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9025}],"selector":{"app":"voucher-enquiry-service-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-06-23T05:57:18Z"
    name: voucher-enquiry-service
    namespace: backend
    resourceVersion: "82189850"
    uid: 1f9085aa-1f6f-4883-8f53-a66fb266ca45
  spec:
    clusterIP: 10.111.130.230
    clusterIPs:
    - 10.111.130.230
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 9025
    selector:
      app: voucher-enquiry-service-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: v1
  kind: Service
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"voucher-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9999}],"selector":{"app":"voucher-service-backend"},"type":"ClusterIP"}}
      nodeportlocal.antrea.io/enabled: "true"
    creationTimestamp: "2026-08-18T06:01:38Z"
    name: voucher-service
    namespace: backend
    resourceVersion: "82189869"
    uid: 92f1bc5c-2861-402f-bc23-64aef6222f72
  spec:
    clusterIP: 10.106.32.224
    clusterIPs:
    - 10.106.32.224
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 9999
    selector:
      app: voucher-service-backend
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
kind: List
metadata:
  resourceVersion: ""
[root@fcppjump ~]# k get hpa -n backend -o yaml
apiVersion: v1
items:
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"common-master-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"common-master-deployment"}}}
    creationTimestamp: "2026-06-22T06:34:15Z"
    name: common-master-hpa
    namespace: backend
    resourceVersion: "126291480"
    uid: cc266022-b736-4b2e-857c-8cad6a8b579f
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: common-master-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:23Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:41Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container common-master-container
        of Pod common-master-deployment-76468cb479-96hnb'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-08-17T10:39:35Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:03:20Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"common-request-hpa","namespace":"backend"},"spec":{"maxReplicas":3,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"common-request-deployment"}}}
    creationTimestamp: "2026-06-22T06:37:16Z"
    name: common-request-hpa
    namespace: backend
    resourceVersion: "121718072"
    uid: 30a119c6-2222-4481-a796-8276d0178798
  spec:
    maxReplicas: 3
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: common-request-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:17Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:36Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container common-request-container
        of Pod common-request-deployment-7f767ccccf-f9kjl'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-06-22T06:38:46Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:09:51Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"dashboard-hpa","namespace":"backend"},"spec":{"maxReplicas":3,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"dashboard-deployment"}}}
    creationTimestamp: "2026-06-22T07:05:55Z"
    name: dashboard-hpa
    namespace: backend
    resourceVersion: "126291483"
    uid: b69308c4-2494-4ee9-960d-227cba35326c
  spec:
    maxReplicas: 3
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: dashboard-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:14Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:48Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container dashboard-container of Pod
        dashboard-deployment-8499fc9bd-cftf5'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-08-18T05:35:33Z"
      message: the desired replica count is less than the minimum replica count
      reason: TooFewReplicas
      status: "True"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:00:50Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"enquiry-service-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"policies":[{"periodSeconds":60,"type":"Percent","value":50}],"stabilizationWindowSeconds":300},"scaleUp":{"policies":[{"periodSeconds":60,"type":"Percent","value":100}],"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"enquiry-service-deployment"}}}
    creationTimestamp: "2026-06-23T06:17:43Z"
    name: enquiry-service-hpa
    namespace: backend
    resourceVersion: "126291481"
    uid: d5244c13-45e4-4c2b-919b-2e10fff7acb9
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 60
          type: Percent
          value: 50
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 60
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: enquiry-service-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:14Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:48Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container enquiry-service-container
        of Pod enquiry-service-deployment-6c5b84d5b9-w56r4'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-08-18T05:29:18Z"
      message: the desired replica count is less than the minimum replica count
      reason: TooFewReplicas
      status: "True"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"login-hpa","namespace":"backend"},"spec":{"maxReplicas":3,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"login-deployment"}}}
    creationTimestamp: "2026-06-22T07:09:05Z"
    name: login-hpa
    namespace: backend
    resourceVersion: "126291482"
    uid: 880c4807-0bb0-4c60-aaad-a0cc0bed332d
  spec:
    maxReplicas: 3
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: login-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:16Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:50Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container login-backend-container
        of Pod login-deployment-f7f94f647-6n5br'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-08-17T22:56:35Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:01:50Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"notification-hpa","namespace":"backend"},"spec":{"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"notification-deployment"}}}
    creationTimestamp: "2026-06-22T09:34:31Z"
    name: notification-hpa
    namespace: backend
    resourceVersion: "121729139"
    uid: 09abe406-55aa-4304-af2e-aa587db59bb3
  spec:
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: notification-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-11-26T12:38:44Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:47Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container notification-container of
        Pod notification-deployment-7664b6f57b-79d8s'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-06-22T09:36:47Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-07-26T23:27:30Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"nwsa-variance-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"nwsa-variance-deployment"}}}
    creationTimestamp: "2026-06-22T09:46:49Z"
    name: nwsa-variance-hpa
    namespace: backend
    resourceVersion: "82184753"
    uid: 73a3d033-e996-49cc-9d72-39fa226bf93c
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: nwsa-variance-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T05:44:18Z"
      message: 'the HPA controller was unable to get the target''s current scale:
        deployments.apps "nwsa-variance-deployment" not found'
      reason: FailedGetScale
      status: "False"
      type: AbleToScale
    - lastTransitionTime: "2026-08-05T00:04:21Z"
      message: the HPA was able to successfully calculate a replica count from cpu
        resource utilization (percentage of request)
      reason: ValidMetricFound
      status: "True"
      type: ScalingActive
    - lastTransitionTime: "2026-06-22T09:52:19Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - resource:
        current:
          averageUtilization: 1
          averageValue: 2m
        name: cpu
      type: Resource
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:09:36Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"process-status-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"process-status-deployment"}}}
    creationTimestamp: "2026-06-22T07:11:57Z"
    name: process-status-hpa
    namespace: backend
    resourceVersion: "123720994"
    uid: c91f4e9c-ea3c-4708-a37a-a14988027101
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: process-status-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:13Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-06-22T07:12:12Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container process-status-container
        of Pod process-status-deployment-f89567657-rhls7'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 0
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"redis-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":3,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"redis-deployment"}}}
    creationTimestamp: "2026-06-22T07:17:56Z"
    name: redis-hpa
    namespace: backend
    resourceVersion: "126291478"
    uid: 59b0c57d-719a-48f8-ac46-72d2506321f1
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 3
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: redis-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:23Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:41Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container redis-container of Pod redis-deployment-79656696b7-kjjkc'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-06-22T07:18:56Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"report-builder-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"report-builder-deployment"}}}
    creationTimestamp: "2026-06-22T07:21:50Z"
    name: report-builder-hpa
    namespace: backend
    resourceVersion: "121666522"
    uid: 603b727e-c6b0-4a9b-87b9-29e1151eb1a0
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: report-builder-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:15Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:49Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container report-builder-container
        of Pod report-builder-deployment-744994cc67-s59g9'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-06-22T07:23:20Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:09:36Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"report-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"report-deployment"}}}
    creationTimestamp: "2026-06-22T07:22:04Z"
    name: report-hpa
    namespace: backend
    resourceVersion: "122026245"
    uid: 7ecbccbd-cbf1-4319-8b82-9435e19c896d
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: report-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:28Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-06-22T07:22:19Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container report-container of Pod
        report-deployment-685559b4db-dpzgr'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 0
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"template-config-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"template-config-deployment"}}}
    creationTimestamp: "2026-06-22T09:30:24Z"
    name: template-config-hpa
    namespace: backend
    resourceVersion: "126291477"
    uid: 320d4eeb-a9cf-4ffc-8faa-284e00c099a2
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: template-config-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:28Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:47Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container template-config-container
        of Pod template-config-deployment-5d99958bfc-fwhqr'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-08-18T04:27:45Z"
      message: the desired replica count is less than the minimum replica count
      reason: TooFewReplicas
      status: "True"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"transactions-hpa","namespace":"backend"},"spec":{"maxReplicas":3,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"transactions-deployment"}}}
    creationTimestamp: "2026-06-22T09:30:34Z"
    name: transactions-hpa
    namespace: backend
    resourceVersion: "126291479"
    uid: c15efe57-4be1-4fe2-ba12-556bb8d7e4d6
  spec:
    maxReplicas: 3
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: transactions-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:23Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:41Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container transactions-container of
        Pod transactions-deployment-696bfbf559-n9f7j'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-08-18T05:34:10Z"
      message: the desired replica count is less than the minimum replica count
      reason: TooFewReplicas
      status: "True"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"user-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"user-deployment"}}}
    creationTimestamp: "2026-06-22T09:27:20Z"
    name: user-hpa
    namespace: backend
    resourceVersion: "123720996"
    uid: f2747893-e230-439e-b732-298cb3366821
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: user-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T11:16:23Z"
      message: the HPA controller was able to get the target's current scale
      reason: SucceededGetScale
      status: "True"
      type: AbleToScale
    - lastTransitionTime: "2026-08-18T06:01:41Z"
      message: 'the HPA was unable to compute the replica count: failed to get cpu
        utilization: missing request for cpu in container user-container of Pod user-deployment-6ff8b8f88f-nmtjh'
      reason: FailedGetResourceMetric
      status: "False"
      type: ScalingActive
    - lastTransitionTime: "2026-06-22T09:28:50Z"
      message: the desired count is within the acceptable range
      reason: DesiredWithinRange
      status: "False"
      type: ScalingLimited
    currentMetrics:
    - type: ""
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:09:51Z"
- apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"autoscaling/v2","kind":"HorizontalPodAutoscaler","metadata":{"annotations":{},"name":"voucher-enquiry-hpa","namespace":"backend"},"spec":{"behavior":{"scaleDown":{"stabilizationWindowSeconds":300},"scaleUp":{"stabilizationWindowSeconds":60}},"maxReplicas":5,"metrics":[{"resource":{"name":"cpu","target":{"averageUtilization":70,"type":"Utilization"}},"type":"Resource"}],"minReplicas":1,"scaleTargetRef":{"apiVersion":"apps/v1","kind":"Deployment","name":"voucher-enquiry-deployment"}}}
    creationTimestamp: "2026-06-23T05:57:18Z"
    name: voucher-enquiry-hpa
    namespace: backend
    resourceVersion: "82184772"
    uid: 6a45c367-dfe2-4289-9ae2-c362f0c83de8
  spec:
    behavior:
      scaleDown:
        policies:
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 300
      scaleUp:
        policies:
        - periodSeconds: 15
          type: Pods
          value: 4
        - periodSeconds: 15
          type: Percent
          value: 100
        selectPolicy: Max
        stabilizationWindowSeconds: 60
    maxReplicas: 5
    metrics:
    - resource:
        name: cpu
        target:
          averageUtilization: 70
          type: Utilization
      type: Resource
    minReplicas: 1
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: voucher-enquiry-deployment
  status:
    conditions:
    - lastTransitionTime: "2026-08-18T05:44:18Z"
      message: 'the HPA controller was unable to get the target''s current scale:
        deployments.apps "voucher-enquiry-deployment" not found'
      reason: FailedGetScale
      status: "False"
      type: AbleToScale
    - lastTransitionTime: "2026-08-05T00:00:05Z"
      message: the HPA was able to successfully calculate a replica count from cpu
        resource utilization (percentage of request)
      reason: ValidMetricFound
      status: "True"
      type: ScalingActive
    - lastTransitionTime: "2026-08-18T05:37:03Z"
      message: the desired replica count is less than the minimum replica count
      reason: TooFewReplicas
      status: "True"
      type: ScalingLimited
    currentMetrics:
    - resource:
        current:
          averageUtilization: 0
          averageValue: 2m
        name: cpu
      type: Resource
    currentReplicas: 1
    desiredReplicas: 1
    lastScaleTime: "2026-08-05T00:08:36Z"
kind: List
metadata:
  resourceVersion: ""
[root@fcppjump ~]# k get configmap -n backend | grep -i redis
config-redis             2      115d
[root@fcppjump ~]#


-----------------------------

application.properties:

spring.application.name=ProcessStatusService
spring.profiles.active=dev
server.port=9006

# --- Kafka Consumer Configuration ---
# We connect to Kafka on the EXTERNAL listener
spring.kafka.consumer.group-id=Airflow_ETL
spring.kafka.consumer.auto-offset-reset=earliest

# --- Debezium JSON Deserialization ---
# This tells Spring Kafka to parse the incoming JSON into our Java objects (DTOs)
#spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
#spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.serializer.JsonDeserializer
#spring.kafka.consumer.properties.spring.json.trusted.packages=*
#spring.kafka.consumer.properties.spring.json.use.type.headers=false
#spring.kafka.consumer.properties.spring.json.value.default.type=com.fincore.process_status_service.dto.AirflowDagEvent
# Airflow API Base URL
#airflow.base-url=http://airflow
# Airflow API Version
airflow.api-version=/api/v2
# HTTP Client Timeouts (in milliseconds)
http.connect-timeout=5000
http.read-timeout=10000
# Logging Levels
logging.level.com.example.process=DEBUG
logging.level.org.springframework.web.reactive.function.client=INFO
# DB Timeouts: Configuration of connection pooling timeouts in application.properties.
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.maximum-pool-size=30
# --- Actuator Base Config ---
# Enable the endpoints, but control exposure in specific profile files
management.endpoints.web.base-path=/actuator
management.endpoint.health.probes.enabled=true
management.endpoints.web.exposure.include=health, info, prometheus
management.endpoint.health.show-details=always
management.metrics.tags.application=${spring.application.name}
management.info.env.enabled=true
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JacksonJsonSerializer
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-serializer=org.springframework.kafka.support.serializer.JacksonJsonSerializer
spring.kafka.consumer.properties.spring.json.trusted.packages=*
spring.kafka.consumer.properties.spring.json.use.type.headers=false
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.listener.ack-mode = manual

# ==============================================================
# JACKSON CONFIGURATION
# ==============================================================
#spring.jackson.date-format=dd/MM/yyyy
spring.jackson.time-zone=Asia/Kolkata
# Ensure dates are Strings (e.g. "2023-10-01 13:30"), not timestamps (169000...)
#spring.jackson.serialization.write-dates-as-timestamps=false
# Ensure these keys are always masked in /actuator/env and /actuator/configprops
management.endpoint.env.keys-to-sanitize=password,secret,key,token,credentials,.*pwd.*,airflow

# Time in milliseconds
#30 Seconds
app.scheduling.fixedRate.in.ms=300000
app.scheduling.initialDelay.in.ms=600000
reconciliation.queued-timeout-minutes=30
#
##new fix to handle large payload in network gzip
#server.compression.enabled=true
#server.compression.mime-types=application/json,text/event-stream
#server.compression.min-response-size=1024

----------------------------
application-preprod.properties


spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.datasource.driver-class-name=${SPRING_DATASOURCE_DRIVER_CLASS_NAME} 
security.internal.kafka-aes-key=${KAFKA_AES_SECRET}
spring.kafka.consumer.bootstrap-servers=${KAFKA_CONSUMER_BOOTSTRAP_SERVERS}
spring.kafka.producer.bootstrap-servers=${KAFKA_PRODUCER_BOOTSTRAP_SERVERS}
jwt.secret=${JWT_SECRET} 
airflow.username=${AIRFLOW_USERNAME}
airflow.pass=${AIRFLOW_PASSWORD}
airflow.base-url=${AIRFLOW_URL}
spring.data.redis.host=${REDIS_HOST}
spring.data.redis.port=${REDIS_PORT}
sftp.hostname=${SFTP_HOSTNAME}
sftp.username=${SFTP_USER}
sftp.password=${SFTP_PASSWORD}
sftp.port=${SFTP_PORT}
