[root@fcprodkubjump ~]# k get svc login-service -n backend -o yaml
apiVersion: v1
kind: Service
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"login-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":8085}],"selector":{"app":"login-backend"},"type":"ClusterIP"}}
    nodeportlocal.antrea.io/enabled: "true"
  creationTimestamp: "2026-12-22T13:19:04Z"
  name: login-service
  namespace: backend
  resourceVersion: "180125745"
  uid: d54119c0-114f-49d9-8802-19694cf9f7a6
spec:
  clusterIP: 10.96.1.227
  clusterIPs:
  - 10.96.1.227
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
[root@fcprodkubjump ~]#
[root@fcprodkubjump ~]# k get pods -n backend --show-labels | grep login
login-deployment-74b7886b45-d4j9c                  1/1     Running   0              41h     app=login-backend,pod-template-hash=74b7886b45
login-deployment-74b7886b45-mzkfz                  1/1     Running   0              41h     app=login-backend,pod-template-hash=74b7886b45
login-deployment-74b7886b45-tnz8j                  1/1     Running   0              41h     app=login-backend,pod-template-hash=74b7886b45
[root@fcprodkubjump ~]# k get endpoints login-service -n backend -o wide
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME            ENDPOINTS                                                  AGE
login-service   192.168.3.126:8085,192.168.35.143:8085,192.168.6.59:8085   7d17h
[root@fcprodkubjump ~]# kubectl get endpointslices -n backend \
-l kubernetes.io/service-name=login-service -o wide
NAME                  ADDRESSTYPE   PORTS   ENDPOINTS                                   AGE
login-service-ktgjp   IPv4          8085    192.168.6.59,192.168.35.143,192.168.3.126   7d17h
