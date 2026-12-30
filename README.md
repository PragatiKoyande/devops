[root@fcprodkubjump ~]# for i in {1..100}; do
  kubectl logs -n backend login-deployment-74b7886b45-d4j9c --since=2m | wc -l
  kubectl logs -n backend login-deployment-74b7886b45-mzkfz --since=2m | wc -l
  kubectl logs -n backend login-deployment-74b7886b45-tnz8j --since=2m | wc -l
  sleep 2
done
0
0
3
0
0
3
0
0
3
0
0
3
0
0
3
0
0
3
0
0
8
0
0
8
0
0
8
0
0
8
0
0
8
0
0
8
0
0
8
0
0
8
0
0
8
^C
[root@fcprodkubjump ~]# k get ingress -A
NAMESPACE    NAME          CLASS          HOSTS         ADDRESS          PORTS   AGE
backend      backend-ing   cbops-ingcls   fincore.sbi   10.190.240.129   80      11d
prod-cbops   cbops-ing     cbops-ingcls   fincore.sbi   10.190.240.129   80      11d
[root@fcprodkubjump ~]# k get deployment login-deployment -n backend -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "11"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"login-deployment","namespace":"backend"},"spec":{"replicas":3,"revisionHistoryLimit":5,"selector":{"matchLabels":{"app":"login-backend"}},"strategy":{"rollingUpdate":{"maxSurge":1,"maxUnavailable":0},"type":"RollingUpdate"},"template":{"metadata":{"labels":{"app":"login-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"prod"},{"name":"JAVA_TOOL_OPTIONS","value":"-Djava.net.preferIPv4Stack=true -Dcom.sun.jndi.ldap.connect.pool.protocol=ssl -Dcom.sun.jndi.ldap.connect.pool.timeout=300000"},{"name":"LDAP_LB_ENABLED","value":"true"},{"name":"LDAP_LB_NAMESPACE","value":"fincore-login-prod"},{"name":"LDAP_LB_PORT","value":"636"}],"envFrom":[{"configMapRef":{"name":"redis-config"}},{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-kafka"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"secret-oracle"}},{"configMapRef":{"name":"ldap-config-new"}},{"secretRef":{"name":"ldap-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"login-otp-key"}}],"image":"a2p05vksharbor.corp.ad.sbi/cbops/login-service:PR-11","imagePullPolicy":"Always","lifecycle":{"preStop":{"exec":{"command":["/bin/sh","-c","sleep 10"]}}},"livenessProbe":{"failureThreshold":5,"initialDelaySeconds":90,"periodSeconds":15,"tcpSocket":{"port":8085},"timeoutSeconds":5},"name":"login-backend-container","ports":[{"containerPort":8085}],"readinessProbe":{"failureThreshold":5,"initialDelaySeconds":30,"periodSeconds":10,"tcpSocket":{"port":8085},"timeoutSeconds":5},"resources":{"limits":{"cpu":"2000m","memory":"2Gi"},"requests":{"cpu":"1000m","memory":"1Gi"}},"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":false},"startupProbe":{"failureThreshold":60,"periodSeconds":10,"tcpSocket":{"port":8085}},"volumeMounts":[{"mountPath":"/etc/fincore/secrets","name":"truststore-volume","readOnly":true},{"mountPath":"/logs","name":"logs-volume"}]}],"enableServiceLinks":false,"securityContext":{"fsGroup":10001,"runAsNonRoot":true,"runAsUser":10001},"serviceAccountName":"login-sa","terminationGracePeriodSeconds":30,"volumes":[{"name":"truststore-volume","secret":{"items":[{"key":"ad-truststore.jks","path":"ad-truststore.jks"}],"secretName":"ldap-truststore-file"}},{"emptyDir":{},"name":"logs-volume"}]}}}}
  creationTimestamp: "2026-12-22T13:19:04Z"
  generation: 15
  name: login-deployment
  namespace: backend
  resourceVersion: "183687607"
  uid: cc9060fc-c825-449d-9b72-65a6fd999a9a
spec:
  progressDeadlineSeconds: 600
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app: login-backend
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
    type: RollingUpdate
  template:
    metadata:
      annotations:
        kubectl.kubernetes.io/restartedAt: "2026-12-28T17:41:59+05:30"
      creationTimestamp: null
      labels:
        app: login-backend
    spec:
      containers:
      - env:
        - name: SPRING_PROFILES_ACTIVE
          value: prod
        - name: JAVA_TOOL_OPTIONS
          value: -Djava.net.preferIPv4Stack=true -Dcom.sun.jndi.ldap.connect.pool.protocol=ssl
            -Dcom.sun.jndi.ldap.connect.pool.timeout=300000
        - name: LDAP_LB_ENABLED
          value: "true"
        - name: LDAP_LB_NAMESPACE
          value: fincore-login-prod
        - name: LDAP_LB_PORT
          value: "636"
        envFrom:
        - configMapRef:
            name: redis-config
        - configMapRef:
            name: config-oracle
        - configMapRef:
            name: config-kafka
        - secretRef:
            name: kafka-aes-secret
        - secretRef:
            name: rsa-private-secret
        - secretRef:
            name: rsa-public-secret
        - secretRef:
            name: secret-oracle
        - configMapRef:
            name: ldap-config-new
        - secretRef:
            name: ldap-secret
        - secretRef:
            name: jwt-secret
        - secretRef:
            name: login-otp-key
        image: a2p05vksharbor.corp.ad.sbi/cbops/login-service:PR-11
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
            port: 8085
          timeoutSeconds: 5
        name: login-backend-container
        ports:
        - containerPort: 8085
          protocol: TCP
        readinessProbe:
          failureThreshold: 5
          initialDelaySeconds: 30
          periodSeconds: 10
          successThreshold: 1
          tcpSocket:
            port: 8085
          timeoutSeconds: 5
        resources:
          limits:
            cpu: "2"
            memory: 2Gi
          requests:
            cpu: "1"
            memory: 1Gi
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: false
        startupProbe:
          failureThreshold: 60
          periodSeconds: 10
          successThreshold: 1
          tcpSocket:
            port: 8085
          timeoutSeconds: 1
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /etc/fincore/secrets
          name: truststore-volume
          readOnly: true
        - mountPath: /logs
          name: logs-volume
      dnsPolicy: ClusterFirst
      enableServiceLinks: false
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext:
        fsGroup: 10001
        runAsNonRoot: true
        runAsUser: 10001
      serviceAccount: login-sa
      serviceAccountName: login-sa
      terminationGracePeriodSeconds: 30
      volumes:
      - name: truststore-volume
        secret:
          defaultMode: 420
          items:
          - key: ad-truststore.jks
            path: ad-truststore.jks
          secretName: ldap-truststore-file
      - emptyDir: {}
        name: logs-volume
status:
  availableReplicas: 3
  conditions:
  - lastTransitionTime: "2026-12-28T12:58:24Z"
    lastUpdateTime: "2026-12-28T12:58:24Z"
    message: Deployment has minimum availability.
    reason: MinimumReplicasAvailable
    status: "True"
    type: Available
  - lastTransitionTime: "2026-12-22T14:31:54Z"
    lastUpdateTime: "2026-12-28T13:01:30Z"
    message: ReplicaSet "login-deployment-74b7886b45" has successfully progressed.
    reason: NewReplicaSetAvailable
    status: "True"
    type: Progressing
  observedGeneration: 15
  readyReplicas: 3
  replicas: 3
  updatedReplicas: 3
