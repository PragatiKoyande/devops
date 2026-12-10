NAME                       MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
analytics-pdb              2               N/A               0                     64d
ascii-generation-pdb       1               N/A               1                     132d
common-master-pdb          1               N/A               0                     132d
common-request-pdb         1               N/A               0                     132d
login-pdb                  1               N/A               0                     132d
notification-pdb           1               N/A               0                     132d
nwsa-variance-pdb          1               N/A               0                     132d
process-status-pdb         1               N/A               0                     132d
redis-pdb                  1               N/A               0                     132d
report-builder-pdb         1               N/A               0                     132d
report-pdb                 1               N/A               0                     132d
template-config-pdb        1               N/A               0                     132d
transactions-service-pdb   1               N/A               0                     132d
user-pdb                   1               N/A               0                     132d
[root@fcprodkubjump Microservices_old]#


this is my pdb and i want to make ALLOWED DISRUPTIONS count 1 as it is present for one other pdb below is my pdb file i m direct editing it but after saving its not getting refelected

-------------------

apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"policy/v1","kind":"PodDisruptionBudget","metadata":{"annotations":{},"name":"analytics-pdb","namespace":"backend"},"spec":{"minAvailable":1,"selector":{"matchLabels":{"app":"analytics-backend"}}}}
  creationTimestamp: "2026-10-07T07:27:55Z"
  generation: 4
  name: analytics-pdb
  namespace: backend
  resourceVersion: "172622959"
  uid: 5afb2dd0-eec4-46dd-b62b-10651a8973c8
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: analytics-backend
status:
  conditions:
  - lastTransitionTime: "2026-12-02T12:02:07Z"
    message: ""
    observedGeneration: 4
    reason: InsufficientPods
    status: "False"
    type: DisruptionAllowed
  currentHealthy: 1
  desiredHealthy: 2
  disruptionsAllowed: 0
  expectedPods: 1
  observedGeneration: 4


