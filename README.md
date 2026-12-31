[root@fcuatgateway ~]# k get deployment grafana -n uat-cbops1 -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"grafana","namespace":"uat-cbops1"},"spec":{"replicas":1,"revisionHistoryLimit":10,"selector":{"matchLabels":{"app":"grafana"}},"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0},"type":"RollingUpdate"},"template":{"metadata":{"labels":{"app":"grafana"}},"spec":{"affinity":{"podAntiAffinity":{"preferredDuringSchedulingIgnoredDuringExecution":[{"podAffinityTerm":{"labelSelector":{"matchExpressions":[{"key":"app","operator":"In","values":["grafana"]}]},"topologyKey":"kubernetes.io/hostname"},"weight":100}]}},"containers":[{"env":[{"name":"GF_SECURITY_ADMIN_USER","value":"admin"},{"name":"GF_SECURITY_ADMIN_PASSWORD","value":"admin123"},{"name":"GF_SERVER_DOMAIN","value":"fincore-uat.sbi"},{"name":"GF_SERVER_HTTP_ADDR","value":"0.0.0.0"},{"name":"GF_SERVER_ROOT_URL","value":"https://fincoreuat.sbi//grafana/"},{"name":"GF_SERVER_SERVE_FROM_SUB_PATH","value":"true"},{"name":"GF_SECURITY_CONTENT_SECURITY_POLICY","value":"false"},{"name":"GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES","value":"false"},{"name":"GF_ANALYTICS_REPORTING_ENABLED","value":"false"}],"image":"h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3","livenessProbe":{"failureThreshold":5,"httpGet":{"path":"/grafana/api/health","port":3000},"initialDelaySeconds":20,"periodSeconds":20,"timeoutSeconds":5},"name":"grafana","ports":[{"containerPort":3000}],"readinessProbe":{"failureThreshold":3,"httpGet":{"path":"/grafana/api/health","port":3000},"initialDelaySeconds":10,"periodSeconds":10,"timeoutSeconds":5},"resources":{"limits":{"cpu":"1","memory":"1Gi"},"requests":{"cpu":"200m","memory":"512Mi"}},"volumeMounts":[{"mountPath":"/var/lib/grafana","name":"grafana-storage"}]}],"terminationGracePeriodSeconds":20,"topologySpreadConstraints":[{"labelSelector":{"matchLabels":{"app":"grafana"}},"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"ScheduleAnyway"}],"volumes":[{"name":"grafana-storage","persistentVolumeClaim":{"claimName":"grafana-pvc"}}]}}}}
  creationTimestamp: "2026-12-31T05:39:47Z"
  generation: 2
  name: grafana
  namespace: uat-cbops1
  resourceVersion: "165556495"
  uid: 8d2d366d-f54d-4297-bf75-740a670519d3
spec:
  progressDeadlineSeconds: 600
  replicas: 0
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: grafana
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: grafana
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - grafana
              topologyKey: kubernetes.io/hostname
            weight: 100
      containers:
      - env:
        - name: GF_SECURITY_ADMIN_USER
          value: admin
        - name: GF_SECURITY_ADMIN_PASSWORD
          value: admin123
        - name: GF_SERVER_DOMAIN
          value: fincore-uat.sbi
        - name: GF_SERVER_HTTP_ADDR
          value: 0.0.0.0
        - name: GF_SERVER_ROOT_URL
          value: https://fincoreuat.sbi//grafana/
        - name: GF_SERVER_SERVE_FROM_SUB_PATH
          value: "true"
        - name: GF_SECURITY_CONTENT_SECURITY_POLICY
          value: "false"
        - name: GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES
          value: "false"
        - name: GF_ANALYTICS_REPORTING_ENABLED
          value: "false"
        image: h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 5
          httpGet:
            path: /grafana/api/health
            port: 3000
            scheme: HTTP
          initialDelaySeconds: 20
          periodSeconds: 20
          successThreshold: 1
          timeoutSeconds: 5
        name: grafana
        ports:
        - containerPort: 3000
          protocol: TCP
        readinessProbe:
          failureThreshold: 3
          httpGet:
            path: /grafana/api/health
            port: 3000
            scheme: HTTP
          initialDelaySeconds: 10
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 5
        resources:
          limits:
            cpu: "1"
            memory: 1Gi
          requests:
            cpu: 200m
            memory: 512Mi
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /var/lib/grafana
          name: grafana-storage
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 20
      topologySpreadConstraints:
      - labelSelector:
          matchLabels:
            app: grafana
        maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
      volumes:
      - name: grafana-storage
        persistentVolumeClaim:
          claimName: grafana-pvc
status:
  conditions:
  - lastTransitionTime: "2026-12-31T07:08:35Z"
    lastUpdateTime: "2026-12-31T07:08:35Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: "2026-12-31T07:08:35Z"
    lastUpdateTime: "2026-12-31T07:08:35Z"
    message: ReplicaSet "grafana-59c4cc88df" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 2
  terminatingReplicas: 0
[root@fcuatgateway ~]# k get deployment grafana -n uat-cbops1 -o jsonpath='{.spec.template.spec.securityContext}{"\n"}{range .spec.template.spec.containers[*]}Name: {.name}{"\n"}Image: {.image}{"\n"}SecurityContext: {.securityContext}{"\n"}{end}'
{}
Name: grafana
Image: h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
SecurityContext:
