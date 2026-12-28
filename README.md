
D:\pragati\HELM_LATEST_26082026>k get deployment debezium-server -n backend -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "3"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"debezium-server","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"debezium-server"}},"template":{"metadata":{"labels":{"app":"debezium-server"}},"spec":{"containers":[{"env":[{"name":"JAVA_OPTS","value":"-Xms512m -Xmx2g"}],"image":"h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1","imagePullPolicy":"IfNotPresent","name":"debezium-server","ports":[{"containerPort":8080}],"resources":{"limits":{"cpu":"2","memory":"3Gi"},"requests":{"cpu":"500m","memory":"1Gi"}},"securityContext":{"runAsGroup":1000,"runAsUser":1000},"volumeMounts":[{"mountPath":"/debezium/conf","name":"config-volume"},{"mountPath":"/debezium/data","name":"data-volume"}]}],"securityContext":{"fsGroup":1000},"volumes":[{"configMap":{"name":"debezium-server-config"},"name":"config-volume"},{"name":"data-volume","persistentVolumeClaim":{"claimName":"debezium-pvc"}}]}}}}
  creationTimestamp: "2026-09-17T08:23:08Z"
  generation: 5
  name: debezium-server
  namespace: backend
  resourceVersion: "219572936"
  uid: f153a8ee-701e-4dda-b278-fd42c5ca6599
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: debezium-server
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      annotations:
        kubectl.kubernetes.io/restartedAt: "2026-11-24T11:56:30+05:30"
      labels:
        app: debezium-server
    spec:
      containers:
      - env:
        - name: JAVA_OPTS
          value: -Xms512m -Xmx2g
        image: h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
        imagePullPolicy: IfNotPresent
        name: debezium-server
        ports:
        - containerPort: 8080
          protocol: TCP
        resources:
          limits:
            cpu: "2"
            memory: 3Gi
          requests:
            cpu: 500m
            memory: 1Gi
        securityContext:
          runAsGroup: 1000
          runAsUser: 1000
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /debezium/conf
          name: config-volume
        - mountPath: /debezium/data
          name: data-volume
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext:
        fsGroup: 1000
      terminationGracePeriodSeconds: 30
      volumes:
      - configMap:
          defaultMode: 420
          name: debezium-server-config
        name: config-volume
      - name: data-volume
        persistentVolumeClaim:
          claimName: debezium-pvc
status:
  conditions:
  - lastTransitionTime: "2026-09-17T08:23:08Z"
    lastUpdateTime: "2026-11-24T06:26:30Z"
    message: ReplicaSet "debezium-server-d997cb988" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  - lastTransitionTime: "2026-12-28T05:38:56Z"
    lastUpdateTime: "2026-12-28T05:38:56Z"
    message: Deployment does not have minimum availability.
    reason: MinimumReplicasUnavailable
    status: "False"
    type: Available
  observedGeneration: 5
  replicas: 1
  terminatingReplicas: 0
  unavailableReplicas: 1
  updatedReplicas: 1

D:\pragati\HELM_LATEST_26082026>kgp
NAME                                          READY   STATUS             RESTARTS          AGE
apache-druid-5f8495d976-4455l                 2/2     Running            0                 2d23h
common-master-deployment-5d4f7fb7d6-ztd4c     1/1     Running            0                 3d
common-request-deployment-68fc5b7657-jdl86    1/1     Running            0                 2d23h
communication-deployment-5f8f9d777f-prs8z     1/1     Running            0                 2d23h
dashboard-deployment-856bcb4d6d-rskcv         1/1     Running            0                 2d23h
debezium-server-d997cb988-52mfs               0/1     CrashLoopBackOff   821 (2m38s ago)   3d
enquiry-deployment-857d7865cb-g8p42           1/1     Running            0                 3d
kafka-0                                       1/1     Running            0                 3d
login-deployment-84c7c944b7-hlc2j             1/1     Running            0                 2d23h
process-status-deployment-b79d4f8cc-sk62m     1/1     Running            0                 3d
redis-deployment-5679fdc97d-r2bl7             1/1     Running            0                 2d23h
report-builder-deployment-7b5d4fd6c-t6584     1/1     Running            0                 2d23h
report-deployment-748c5d5fc4-zszfw            1/1     Running            1 (2d23h ago)     3d
template-config-deployment-7cfd5f6999-dg6wc   1/1     Running            0                 2d23h
transactions-deployment-648bcff98c-sm9mh      1/1     Running            0                 3d
user-deployment-5cf9c897b8-nwwr6              1/1     Running            0                 3d
voucher-deployment-59dd4f496d-f4khz           1/1     Running            0                 3d
voucher-enquiry-deployment-7f9c6ff855-jbg4s   1/1     Running            0                 3d

D:\pragati\HELM_LATEST_26082026>k get pod debezium-server-d997cb988-52mfs -n backend -o yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    kubectl.kubernetes.io/restartedAt: "2026-11-24T11:56:30+05:30"
  creationTimestamp: "2026-12-25T05:40:50Z"
  generateName: debezium-server-d997cb988-
  generation: 1
  labels:
    app: debezium-server
    pod-template-hash: d997cb988
    topology.kubernetes.io/zone: domain-c45777
  name: debezium-server-d997cb988-52mfs
  namespace: backend
  ownerReferences:
  - apiVersion: apps/v1
    blockOwnerDeletion: true
    controller: true
    kind: ReplicaSet
    name: debezium-server-d997cb988
    uid: 0faa96c0-7449-4eea-a531-b2225cb03c12
  resourceVersion: "219573430"
  uid: f796d680-82f2-4817-bd13-db729c66cd74
spec:
  containers:
  - env:
    - name: JAVA_OPTS
      value: -Xms512m -Xmx2g
    image: h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
    imagePullPolicy: IfNotPresent
    name: debezium-server
    ports:
    - containerPort: 8080
      protocol: TCP
    resources:
      limits:
        cpu: "2"
        memory: 3Gi
      requests:
        cpu: 500m
        memory: 1Gi
    securityContext:
      runAsGroup: 1000
      runAsUser: 1000
    terminationMessagePath: /dev/termination-log
    terminationMessagePolicy: File
    volumeMounts:
    - mountPath: /debezium/conf
      name: config-volume
    - mountPath: /debezium/data
      name: data-volume
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: kube-api-access-mv694
      readOnly: true
  dnsPolicy: ClusterFirst
  enableServiceLinks: true
  imagePullSecrets:
  - name: jfrog-secret
  nodeName: h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b
  preemptionPolicy: PreemptLowerPriority
  priority: 0
  restartPolicy: Always
  schedulerName: default-scheduler
  securityContext:
    fsGroup: 1000
  serviceAccount: default
  serviceAccountName: default
  terminationGracePeriodSeconds: 30
  tolerations:
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    operator: Exists
    tolerationSeconds: 300
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    operator: Exists
    tolerationSeconds: 300
  volumes:
  - configMap:
      defaultMode: 420
      name: debezium-server-config
    name: config-volume
  - name: data-volume
    persistentVolumeClaim:
      claimName: debezium-pvc
  - name: kube-api-access-mv694
    projected:
      defaultMode: 420
      sources:
      - serviceAccountToken:
          expirationSeconds: 3607
          path: token
      - configMap:
          items:
          - key: ca.crt
            path: ca.crt
          name: kube-root-ca.crt
      - downwardAPI:
          items:
          - fieldRef:
              apiVersion: v1
              fieldPath: metadata.namespace
            path: namespace
status:
  allocatedResources:
    cpu: 500m
    memory: 1Gi
  conditions:
  - lastProbeTime: null
    lastTransitionTime: "2026-12-25T05:40:54Z"
    observedGeneration: 1
    status: "True"
    type: PodReadyToStartContainers
  - lastProbeTime: null
    lastTransitionTime: "2026-12-25T05:40:51Z"
    observedGeneration: 1
    status: "True"
    type: Initialized
  - lastProbeTime: null
    lastTransitionTime: "2026-12-28T05:38:56Z"
    message: 'containers with unready status: [debezium-server]'
    observedGeneration: 1
    reason: ContainersNotReady
    status: "False"
    type: Ready
  - lastProbeTime: null
    lastTransitionTime: "2026-12-28T05:38:56Z"
    message: 'containers with unready status: [debezium-server]'
    observedGeneration: 1
    reason: ContainersNotReady
    status: "False"
    type: ContainersReady
  - lastProbeTime: null
    lastTransitionTime: "2026-12-25T05:40:50Z"
    observedGeneration: 1
    status: "True"
    type: PodScheduled
  containerStatuses:
  - allocatedResources:
      cpu: 500m
      memory: 1Gi
    containerID: containerd://8ce73c457ad5f97280cb07167631581e041d924be66bcb8b200e14b9e1365a1d
    image: h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
    imageID: h06vksharbor.corp.ad.sbi/cbops/debezium-server@sha256:db96544a508ee71ff174bcf13ce5a02e0b5b57411d8067bafcd916cc0f0025b6
    lastState:
      terminated:
        containerID: containerd://8ce73c457ad5f97280cb07167631581e041d924be66bcb8b200e14b9e1365a1d
        exitCode: 1
        finishedAt: "2026-12-28T05:38:55Z"
        reason: Error
        startedAt: "2026-12-28T05:38:46Z"
    name: debezium-server
    ready: false
    resources:
      limits:
        cpu: "2"
        memory: 3Gi
      requests:
        cpu: 500m
        memory: 1Gi
    restartCount: 821
    started: false
    state:
      waiting:
        message: back-off 5m0s restarting failed container=debezium-server pod=debezium-server-d997cb988-52mfs_backend(f796d680-82f2-4817-bd13-db729c66cd74)
        reason: CrashLoopBackOff
    user:
      linux:
        gid: 1000
        supplementalGroups:
        - 1000
        uid: 1000
    volumeMounts:
    - mountPath: /debezium/conf
      name: config-volume
    - mountPath: /debezium/data
      name: data-volume
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: kube-api-access-mv694
      readOnly: true
      recursiveReadOnly: Disabled
  hostIP: 10.244.5.104
  hostIPs:
  - ip: 10.244.5.104
  observedGeneration: 1
  phase: Running
  podIP: 192.168.0.12
  podIPs:
  - ip: 192.168.0.12
  qosClass: Burstable
  resources:
    limits:
      cpu: "2"
      memory: 3Gi
    requests:
      cpu: 489m
      memory: 1Gi
  startTime: "2026-12-25T05:40:51Z"
