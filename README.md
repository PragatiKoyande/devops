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
