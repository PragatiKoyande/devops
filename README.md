[root@fcuatgateway ~]# k get pod grafana-df57799c7-fp4dc -o jsonpath='{range .spec.containers[*]}Container: {.name}{"\n"}Image: {.image}{"\n"}SecurityContext: {.securityContext}{"\n"}{end}'
Container: grafana
Image: h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
SecurityContext:
[root@fcuatgateway ~]# k get pod grafana-df57799c7-fp4dc -o jsonpath='{range .spec.containers[*]}{.name}{"\n"}{range .volumeMounts[*]}{.name}{"  "}{.mountPath}{"  ReadOnly="}{.readOnly}{"\n"}{end}{end}'
grafana
grafana-storage  /var/lib/grafana  ReadOnly=
kube-api-access-hrsll  /var/run/secrets/kubernetes.io/serviceaccount  ReadOnly=true
[root@fcuatgateway ~]# k describe pvc grafana-pvc
Name:          grafana-pvc
Namespace:     uat-cbops1
StorageClass:  h06-vks-sp-5
Status:        Bound
Volume:        pvc-87294402-befc-4dda-8f2e-ad972bdc14a7
Labels:        <none>
Annotations:   pv.kubernetes.io/bind-completed: yes
               pv.kubernetes.io/bound-by-controller: yes
               volume.beta.kubernetes.io/storage-provisioner: csi.vsphere.vmware.com
               volume.kubernetes.io/storage-provisioner: csi.vsphere.vmware.com
               volumehealth.storage.kubernetes.io/health: accessible
               volumehealth.storage.kubernetes.io/health-timestamp: Wed Jul  8 18:56:55 UTC 2026
Finalizers:    [kubernetes.io/pvc-protection]
Capacity:      5Gi
Access Modes:  RWO
VolumeMode:    Filesystem
Used By:       grafana-df57799c7-fp4dc
Events:        <none>
[root@fcuatgateway ~]# k describe pv pvc-87294402-befc-4dda-8f2e-ad972bdc14a7
Name:            pvc-87294402-befc-4dda-8f2e-ad972bdc14a7
Labels:          <none>
Annotations:     pv.kubernetes.io/provisioned-by: csi.vsphere.vmware.com
                 volume.kubernetes.io/provisioner-deletion-secret-name:
                 volume.kubernetes.io/provisioner-deletion-secret-namespace:
Finalizers:      [kubernetes.io/pv-protection external-attacher/csi-vsphere-vmware-com external-provisioner.volume.kubernetes.io/finalizer]
StorageClass:    h06-vks-sp-5
Status:          Bound
Claim:           uat-cbops1/grafana-pvc
Reclaim Policy:  Delete
Access Modes:    RWO
VolumeMode:      Filesystem
Capacity:        5Gi
Node Affinity:   <none>
Message:
Source:
    Type:              CSI (a Container Storage Interface (CSI) volume source)
    Driver:            csi.vsphere.vmware.com
    FSType:            ext4
    VolumeHandle:      878d6cf5-5d1a-4055-9f9c-5ea43f27824a-87294402-befc-4dda-8f2e-ad972bdc14a7
    ReadOnly:          false
    VolumeAttributes:      storage.kubernetes.io/csiProvisionerIdentity=1765279594871-1414-csi.vsphere.vmware.com
                           type=vSphere CNS Block Volume
Events:                <none>
[root@fcuatgateway ~]# k get deployment grafana -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"grafana","namespace":"uat-cbops1"},"spec":{"replicas":1,"revisionHistoryLimit":10,"selector":{"matchLabels":{"app":"grafana"}},"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0},"type":"RollingUpdate"},"template":{"metadata":{"labels":{"app":"grafana"}},"spec":{"affinity":{"podAntiAffinity":{"preferredDuringSchedulingIgnoredDuringExecution":[{"podAffinityTerm":{"labelSelector":{"matchExpressions":[{"key":"app","operator":"In","values":["grafana"]}]},"topologyKey":"kubernetes.io/hostname"},"weight":100}]}},"containers":[{"env":[{"name":"GF_SECURITY_ADMIN_USER","value":"admin"},{"name":"GF_SECURITY_ADMIN_PASSWORD","value":"admin123"},{"name":"GF_SERVER_DOMAIN","value":"fincore-uat.sbi"},{"name":"GF_SERVER_HTTP_ADDR","value":"0.0.0.0"},{"name":"GF_SERVER_ROOT_URL","value":"https://fincore-uat.sbi/grafana/"},{"name":"GF_SERVER_SERVE_FROM_SUB_PATH","value":"true"},{"name":"GF_SECURITY_CONTENT_SECURITY_POLICY","value":"false"},{"name":"GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES","value":"false"},{"name":"GF_ANALYTICS_REPORTING_ENABLED","value":"false"}],"image":"h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3","livenessProbe":{"failureThreshold":5,"httpGet":{"path":"/grafana/api/health","port":3000},"initialDelaySeconds":20,"periodSeconds":20,"timeoutSeconds":5},"name":"grafana","ports":[{"containerPort":3000}],"readinessProbe":{"failureThreshold":3,"httpGet":{"path":"/grafana/api/health","port":3000},"initialDelaySeconds":10,"periodSeconds":10,"timeoutSeconds":5},"resources":{"limits":{"cpu":"1","memory":"1Gi"},"requests":{"cpu":"200m","memory":"512Mi"}},"volumeMounts":[{"mountPath":"/var/lib/grafana","name":"grafana-storage"}]}],"terminationGracePeriodSeconds":20,"topologySpreadConstraints":[{"labelSelector":{"matchLabels":{"app":"grafana"}},"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"ScheduleAnyway"}],"volumes":[{"name":"grafana-storage","persistentVolumeClaim":{"claimName":"grafana-pvc"}}]}}}}
  creationTimestamp: "2026-12-30T14:01:33Z"
  generation: 1
  name: grafana
  namespace: uat-cbops1
  resourceVersion: "165228937"
  uid: a9a91974-17dc-40ef-b7b8-ba2f64d5f788
spec:
  progressDeadlineSeconds: 600
  replicas: 1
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
          value: https://fincore-uat.sbi/grafana/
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
  - lastTransitionTime: "2026-12-30T14:01:51Z"
    lastUpdateTime: "2026-12-30T14:01:51Z"
    message: Deployment does not have minimum availability.
    reason: MinimumReplicasUnavailable
    status: "False"
    type: Available
  - lastTransitionTime: "2026-12-30T14:11:52Z"
    lastUpdateTime: "2026-12-30T14:11:52Z"
    message: ReplicaSet "grafana-df57799c7" has timed out progressing.
    reason: ProgressDeadlineExceeded
    status: "False"
    type: Progressing
  observedGeneration: 1
  replicas: 1
  terminatingReplicas: 0
  unavailableReplicas: 1
  updatedReplicas: 1
