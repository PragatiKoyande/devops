loki-5cd6b94bc8-xp56m   1/1     Running   0          87s
[root@fcprodkubjump PROD-Granafa]# k describe pod loki-5cd6b94bc8-xp56m -n logging
Name:             loki-5cd6b94bc8-xp56m
Namespace:        logging
Priority:         0
Service Account:  loki-sa
Node:             a2p05vkscbopscls-node-pool-0-48lq6-98525-hmscw/10.247.0.60
Start Time:       Fri, 18 Dec 2026 14:26:38 +0530
Labels:           app=loki
                  pod-template-hash=5cd6b94bc8
Annotations:      <none>
Status:           Running
IP:               192.168.32.21
IPs:
  IP:           192.168.32.21
Controlled By:  ReplicaSet/loki-5cd6b94bc8
Containers:
  loki:
    Container ID:  containerd://ef94677f744b78304401a7b2e797301511c1573601c894f9d52271df65ebd8e1
    Image:         a2p05vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4
    Image ID:      a2p05vksharbor.corp.ad.sbi/cbops/grafana/loki@sha256:4a825ed37cf574f9cfeda62bd50c00fa1020b0aca8202aaa42cd0c0e5bfe0f63
    Port:          3100/TCP
    Host Port:     0/TCP
    Args:
      -config.file=/etc/loki/loki.yaml
    State:          Running
      Started:      Fri, 18 Dec 2026 14:26:44 +0530
    Ready:          True
    Restart Count:  0
    Limits:
      cpu:     16
      memory:  6Gi
    Requests:
      cpu:        10
      memory:     3Gi
    Liveness:     http-get http://:3100/ready delay=180s timeout=1s period=20s #success=1 #failure=5
    Readiness:    http-get http://:3100/ready delay=60s timeout=1s period=10s #success=1 #failure=2
    Startup:      http-get http://:3100/ready delay=0s timeout=2s period=10s #success=1 #failure=120
    Environment:  <none>
    Mounts:
      /etc/loki from config (ro)
      /tmp from tmp (rw)
      /var/loki from storage (rw)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
  config:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      loki-config
    Optional:  false
  storage:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  loki-pvc
    ReadOnly:   false
  tmp:
    Type:                     EmptyDir (a temporary directory that shares a pod's lifetime)
    Medium:
    SizeLimit:                <unset>
QoS Class:                    Burstable
Node-Selectors:               <none>
Tolerations:                  node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                              node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Topology Spread Constraints:  kubernetes.io/hostname:ScheduleAnyway when max skew 1 is exceeded for selector app=loki
Events:
  Type     Reason                  Age                From                     Message
  ----     ------                  ----               ----                     -------
  Normal   Scheduled               92s                default-scheduler        Successfully assigned logging/loki-5cd6b94bc8-xp56m to a2p05vkscbopscls-node-pool-0-48lq6-98525-hmscw
  Normal   SuccessfulAttachVolume  91s                attachdetach-controller  AttachVolume.Attach succeeded for volume "pvc-c2d52118-63d1-4e3f-b48d-6562c51b7629"
  Normal   Pulling                 88s                kubelet                  spec.containers{loki}: Pulling image "a2p05vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4"
  Normal   Pulled                  87s                kubelet                  spec.containers{loki}: Successfully pulled image "a2p05vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4" in 915ms (915ms including waiting). Image size: 24585849 bytes.
  Normal   Created                 87s                kubelet                  spec.containers{loki}: Created container: loki
  Normal   Started                 87s                kubelet                  spec.containers{loki}: Started container loki
  Warning  Unhealthy               68s (x2 over 78s)  kubelet                  spec.containers{loki}: Startup probe failed: HTTP probe failed with statuscode: 503


--------------------------
above is the logs in which probe are failing 

and below is my manifest please guide me through the probe setup and send me file back

# ================================
# Persistent Volume Claim
# ================================
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: loki-pvc
  namespace: logging
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: a2p05-vksapp-sp09
  resources:
    requests:
      storage: 250Gi
---
# ================================
# Service Account
# ================================
apiVersion: v1
kind: ServiceAccount
metadata:
  name: loki-sa
  namespace: logging
automountServiceAccountToken: false
---
# ================================
# Deployment
# ================================
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loki
  namespace: logging
spec:
  replicas: 1

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1

  selector:
    matchLabels:
      app: loki

  template:
    metadata:
      labels:
        app: loki

    spec:
      serviceAccountName: loki-sa
      terminationGracePeriodSeconds: 60

      securityContext:
        fsGroup: 10001

      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: loki

      containers:
        - name: loki
          image: a2p05vksharbor.corp.ad.sbi/cbops/grafana/loki:2.9.4
          args:
            - -config.file=/etc/loki/loki.yaml

          ports:
            - containerPort: 3100

          resources:
            requests:
              cpu: "10000m"
              memory: "3Gi"
            limits:
              cpu: "16000m"
              memory: "6Gi"

          readinessProbe:
            httpGet:
              path: /ready
              port: 3100
            initialDelaySeconds: 60
            periodSeconds: 10
            failureThreshold: 2

          livenessProbe:
            httpGet:
              path: /ready
              port: 3100
            initialDelaySeconds: 180
            periodSeconds: 20
            failureThreshold: 5

          startupProbe:
            httpGet:
              path: /ready
              port: 3100
            failureThreshold: 120
            periodSeconds: 10
            timeoutSeconds: 2

          lifecycle:
            preStop:
              exec:
                command: [ "/bin/sh","-c","sleep 20" ]

          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL

          volumeMounts:
            - name: config
              mountPath: /etc/loki
              readOnly: true
            - name: storage
              mountPath: /var/loki
            - name: tmp
              mountPath: /tmp

      volumes:
        - name: config
          configMap:
            name: loki-config
        - name: storage
          persistentVolumeClaim:
            claimName: loki-pvc
        - name: tmp
          emptyDir: { }
---
# ================================
# Service
# ================================
apiVersion: v1
kind: Service
metadata:
  name: loki
  namespace: logging
spec:
  type: ClusterIP
  selector:
    app: loki
  ports:
    - port: 3100
      targetPort: 3100
      protocol: TCP


