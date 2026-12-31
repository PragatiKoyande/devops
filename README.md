[root@fcuatgateway UAT-Grafana]# k get deployment coredns -n kube-system -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "6"
  creationTimestamp: "2025-12-09T11:25:47Z"
  generation: 6
  labels:
    k8s-app: kube-dns
  name: coredns
  namespace: kube-system
  resourceVersion: "162417476"
  uid: 8138201a-3150-49c0-a38f-91b118ade200
spec:
  progressDeadlineSeconds: 600
  replicas: 2
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      k8s-app: kube-dns
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
    type: RollingUpdate
  template:
    metadata:
      labels:
        k8s-app: kube-dns
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: k8s-app
                  operator: In
                  values:
                  - kube-dns
              topologyKey: kubernetes.io/hostname
            weight: 100
      containers:
      - args:
        - -conf
        - /etc/coredns/Corefile
        image: localhost:5000/vmware.io/coredns:v1.14.7_vmware.13-fips
        imagePullPolicy: IfNotPresent
        livenessProbe:
          failureThreshold: 5
          httpGet:
            path: /health
            port: 8080
            scheme: HTTP
          initialDelaySeconds: 60
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 5
        name: coredns
        ports:
        - containerPort: 53
          name: dns
          protocol: UDP
        - containerPort: 53
          name: dns-tcp
          protocol: TCP
        - containerPort: 9153
          name: metrics
          protocol: TCP
        readinessProbe:
          failureThreshold: 3
          httpGet:
            path: /ready
            port: 8181
            scheme: HTTP
          periodSeconds: 10
          successThreshold: 1
          timeoutSeconds: 1
        resources:
          limits:
            memory: 170Mi
          requests:
            cpu: 100m
            memory: 70Mi
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            add:
            - NET_BIND_SERVICE
            drop:
            - ALL
          readOnlyRootFilesystem: true
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /etc/coredns
          name: config-volume
          readOnly: true
      dnsPolicy: Default
      nodeSelector:
        kubernetes.io/os: linux
        run.tanzu.vmware.com/kubernetesDistributionVersion: v1.36.6---vmware.2-vkr.3
      priorityClassName: system-cluster-critical
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      serviceAccount: coredns
      serviceAccountName: coredns
      terminationGracePeriodSeconds: 30
      tolerations:
      - key: CriticalAddonsOnly
        operator: Exists
      - effect: NoSchedule
        key: node-role.kubernetes.io/control-plane
      volumes:
      - configMap:
          defaultMode: 420
          items:
          - key: Corefile
            path: Corefile
          name: coredns
        name: config-volume
status:
  availableReplicas: 2
  conditions:
  - lastTransitionTime: "2026-12-24T13:23:23Z"
    lastUpdateTime: "2026-12-24T13:23:23Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: "2025-12-09T11:25:47Z"
    lastUpdateTime: "2026-12-24T13:25:52Z"
    message: ReplicaSet "coredns-65c7c5fcb4" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 6
  readyReplicas: 2
  replicas: 2
  terminatingReplicas: 0
  updatedReplicas: 2
[root@fcuatgateway UAT-Grafana]# k get nodes -o wide
NAME                                               STATUS   ROLES           AGE     VERSION            INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                 KERNEL-VERSION          CONTAINER-RUNTIME
h06vksuat1cbopscls-9mgb5-dn6n8                     Ready    control-plane   6d20h   v1.36.6+vmware.2   10.244.7.182   <none>        VMware Photon OS/Linux   6.1.190-3.ph5 (amd64)   containerd://2.3.7+vmware.4-fips
h06vksuat1cbopscls-9mgb5-fckks                     Ready    control-plane   6d20h   v1.36.6+vmware.2   10.244.7.183   <none>        VMware Photon OS/Linux   6.1.190-3.ph5 (amd64)   containerd://2.3.7+vmware.4-fips
h06vksuat1cbopscls-9mgb5-zp95c                     Ready    control-plane   6d20h   v1.36.6+vmware.2   10.244.7.184   <none>        VMware Photon OS/Linux   6.1.190-3.ph5 (amd64)   containerd://2.3.7+vmware.4-fips
h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9   Ready    <none>          6d20h   v1.36.6+vmware.2   10.244.7.185   <none>        VMware Photon OS/Linux   6.1.190-3.ph5 (amd64)   containerd://2.3.7+vmware.4-fips
h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-7qtph   Ready    <none>          6d20h   v1.36.6+vmware.2   10.244.7.186   <none>        VMware Photon OS/Linux   6.1.190-3.ph5 (amd64)   containerd://2.3.7+vmware.4-fips
h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-s9z7m   Ready    <none>          6d20h   v1.36.6+vmware.2   10.244.7.181   <none>        VMware Photon OS/Linux   6.1.190-3.ph5 (amd64)   containerd://2.3.7+vmware.4-fips
