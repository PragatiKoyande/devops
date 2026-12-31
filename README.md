
D:\pragati\HELM_LATEST_26082026>k patch deployment loki -n logging --type=strategic -p "{\"spec\":{\"template\":{\"spec\":{\"containers\":[{\"name\":\"loki\",\"volumeMounts\":[{\"name\":\"tmp-storage\",\"mountPath\":\"/tmp\"}]}],\"volumes\":[{\"name\":\"tmp-storage\",\"emptyDir\":{\"sizeLimit\":\"1Gi\"}}]}}}}"
deployment.apps/loki patched

D:\pragati\HELM_LATEST_26082026>k get deployment loki -n logging -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"loki","namespace":"logging"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"loki"}},"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0},"type":"RollingUpdate"},"template":{"metadata":{"labels":{"app":"loki"}},"spec":{"containers":[{"args":["-config.file=/etc/loki/loki.yaml"],"image":"h06vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4","lifecycle":{"preStop":{"exec":{"command":["/bin/sh","-c","sleep 20"]}}},"livenessProbe":{"failureThreshold":5,"httpGet":{"path":"/ready","port":3100},"initialDelaySeconds":30,"periodSeconds":20},"name":"loki","ports":[{"containerPort":3100}],"readinessProbe":{"failureThreshold":5,"httpGet":{"path":"/ready","port":3100},"initialDelaySeconds":10,"periodSeconds":10},"resources":{"limits":{"cpu":"1","memory":"1Gi"},"requests":{"cpu":"250m","memory":"512Mi"}},"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true},"startupProbe":{"failureThreshold":30,"httpGet":{"path":"/ready","port":3100},"periodSeconds":10},"volumeMounts":[{"mountPath":"/etc/loki","name":"config","readOnly":true},{"mountPath":"/var/loki","name":"storage"}]}],"securityContext":{"fsGroup":10001},"serviceAccountName":"loki-sa","terminationGracePeriodSeconds":60,"topologySpreadConstraints":[{"labelSelector":{"matchLabels":{"app":"loki"}},"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"ScheduleAnyway"}],"volumes":[{"configMap":{"name":"loki-config"},"name":"config"},{"name":"storage","persistentVolumeClaim":{"claimName":"loki-pvc"}}]}}}}
  creationTimestamp: "2026-09-25T10:11:09Z"
  generation: 4
  name: loki
  namespace: logging
  resourceVersion: "221286099"
  uid: c4a08cd8-8b13-4f31-a11a-a6a7b1519204
spec:
  progressDeadlineSeconds: 600
  replicas: 0
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: loki
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: loki
    spec:
      containers:
      - args:
        - -config.file=/etc/loki/loki.yaml
        image: h06vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4
        imagePullPolicy: IfNotPresent
        lifecycle:
          preStop:
            exec:
              command:
              - /bin/sh
              - -c
              - sleep 20
        livenessProbe:
          failureThreshold: 5
          httpGet:
            path: /ready
            port: 3100
            scheme: HTTP
          initialDelaySeconds: 30
          periodSeconds: 20
          successThreshold: 1
          timeoutSeconds: 1
        name: loki
        ports:
        - containerPort: 3100
          protocol: TCP
        readinessProbe:
          failureThreshold: 5
          httpGet:
            path: /ready
            port: 3100
            scheme: HTTP
          initialDelaySeconds: 10
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        resources:
          limits:
            cpu: "1"
            memory: 1Gi
          requests:
            cpu: 250m
            memory: 512Mi
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true
        startupProbe:
          failureThreshold: 30
          httpGet:
            path: /ready
            port: 3100
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /tmp
          name: tmp-storage
        - mountPath: /etc/loki
          name: config
          readOnly: true
        - mountPath: /var/loki
          name: storage
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext:
        fsGroup: 10001
      serviceAccount: loki-sa
      serviceAccountName: loki-sa
      terminationGracePeriodSeconds: 60
      topologySpreadConstraints:
      - labelSelector:
          matchLabels:
            app: loki
        maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
      volumes:
      - emptyDir:
          sizeLimit: 1Gi
        name: tmp-storage
      - configMap:
          defaultMode: 420
          name: loki-config
        name: config
      - name: storage
        persistentVolumeClaim:
          claimName: loki-pvc
status:
  conditions:
  - lastTransitionTime: "2026-09-25T10:11:09Z"
    lastUpdateTime: "2026-09-25T10:12:00Z"
    message: ReplicaSet "loki-58886b45cd" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  - lastTransitionTime: "2026-12-31T11:29:28Z"
    lastUpdateTime: "2026-12-31T11:29:28Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  observedGeneration: 3
  terminatingReplicas: 0
