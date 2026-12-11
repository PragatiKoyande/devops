[root@fcppjump PRE-PROD-Microservices]# k get sc
NAME                       PROVISIONER              RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
h06-vks-sp-5 (default)     csi.vsphere.vmware.com   Delete          Immediate              true                   365d
h06-vks-sp-5-latebinding   csi.vsphere.vmware.com   Delete          WaitForFirstConsumer   true                   365d
[root@fcppjump PRE-PROD-Microservices]# k get storageclass h06-vks-sp-5 -o yaml
allowVolumeExpansion: true
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
  creationTimestamp: "2025-12-10T14:56:38Z"
  labels:
    isSyncedFromSupervisor: "yes"
  name: h06-vks-sp-5
  resourceVersion: "223"
  uid: efda3b8f-c73c-424f-a8b3-f6046e7707b4
parameters:
  svStorageClass: h06-vks-sp-5
provisioner: csi.vsphere.vmware.com
reclaimPolicy: Delete
volumeBindingMode: Immediate
[root@fcppjump PRE-PROD-Microservices]# k get deploy -n backend -o yaml | grep -n -B 5 -A 8 'REDIS_HOST'
[root@fcppjump PRE-PROD-Microservices]# k get deploy redis-deployment -n backend -o yaml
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
