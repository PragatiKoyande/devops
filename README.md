[root@fcuatgateway ~]# k get deployment grafana -n uat-cbops1 -o yaml | grep -i -A2 -B2 'DATABASE\|SQLITE\|DATA_PATH'
[root@fcuatgateway ~]# k describe deployment grafana -n uat-cbops1
Name:                   grafana
Namespace:              uat-cbops1
CreationTimestamp:      Thu, 31 Dec 2026 11:09:47 +0530
Labels:                 <none>
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=grafana
Replicas:               0 desired | 0 updated | 0 total | 0 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  0 max unavailable, 1 max surge
Pod Template:
  Labels:  app=grafana
  Containers:
   grafana:
    Image:      h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
    Port:       3000/TCP
    Host Port:  0/TCP
    Limits:
      cpu:     1
      memory:  1Gi
    Requests:
      cpu:      200m
      memory:   512Mi
    Liveness:   http-get http://:3000/grafana/api/health delay=20s timeout=5s period=20s #success=1 #failure=5
    Readiness:  http-get http://:3000/grafana/api/health delay=10s timeout=5s period=10s #success=1 #failure=3
    Environment:
      GF_SECURITY_ADMIN_USER:                 admin
      GF_SECURITY_ADMIN_PASSWORD:             admin123
      GF_SERVER_DOMAIN:                       fincore-uat.sbi
      GF_SERVER_HTTP_ADDR:                    0.0.0.0
      GF_SERVER_ROOT_URL:                     https://fincoreuat.sbi//grafana/
      GF_SERVER_SERVE_FROM_SUB_PATH:          true
      GF_SECURITY_CONTENT_SECURITY_POLICY:    false
      GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES:  false
      GF_ANALYTICS_REPORTING_ENABLED:         false
    Mounts:
      /var/lib/grafana from grafana-storage (rw)
  Volumes:
   grafana-storage:
    Type:                       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:                  grafana-pvc
    ReadOnly:                   false
  Topology Spread Constraints:  kubernetes.io/hostname:ScheduleAnyway when max skew 1 is exceeded for selector app=grafana
  Node-Selectors:               <none>
  Tolerations:                  <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  <none>
NewReplicaSet:   grafana-59c4cc88df (0/0 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  22m   deployment-controller  Scaled down replica set grafana-59c4cc88df from 1 to 0
