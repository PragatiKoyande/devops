[root@fcuatgateway ~]# k get pod grafana-df57799c7-fp4dc  -o yaml | grep -A15 -E 'securityContext|vloumeMounts'
  securityContext: {}
  serviceAccount: default
  serviceAccountName: default
  terminationGracePeriodSeconds: 20
  tolerations:
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    operator: Exists
    tolerationSeconds: 300
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    operator: Exists
    tolerationSeconds: 300
  topologySpreadConstraints:
  - labelSelector:
      matchLabels:
[root@fcuatgateway ~]# k get pod grafana-df57799c7-fp4dc -o jsonpath='{range .spec.volumes[*]}{.name}{"  "}{.persistentVolumeClaim.claimName}{"\n"}{end}'
grafana-storage  grafana-pvc
kube-api-access-hrsll
[root@fcuatgateway ~]# k get pvc
NAME                       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS               VOLUMEATTRIBUTESCLASS   AGE
airflow-uat-dags           Bound    airflow-uat-pv                             10Gi       RWX            h06-vks-sp-6               <unset>                 7d21h
airflow-uat-logs-pvc       Bound    airflow-uat-logs-pv                        10Gi       RWX            h06-vks-sp-3               <unset>                 7d21h
data-fc-ha-0               Bound    pvc-b7cf4df4-0cbb-4577-99f9-78ff70b9eaed   5Gi        RWO            h06-vks-sp-5               <unset>                 45h
data-fc-ha-1               Bound    pvc-fecb30ef-732b-4348-bf71-a4b2f7ae9085   5Gi        RWO            h06-vks-sp-5               <unset>                 45h
data-fc-ha-2               Bound    pvc-717712dc-56a1-4e35-9a1b-866706d14269   5Gi        RWO            h06-vks-sp-5               <unset>                 45h
debezium-pvc               Bound    pvc-b2b16a05-a190-4a60-a922-15221fb3a4dd   5Gi        RWO            h06-vks-sp-5               <unset>                 82d
grafana-pvc                Bound    pvc-87294402-befc-4dda-8f2e-ad972bdc14a7   5Gi        RWO            h06-vks-sp-5               <unset>                 294d
kafka-data-kafka-0         Bound    pvc-27f0d756-ffe2-44fd-a2c9-9b004b8630b4   5Gi        RWO            h06-vks-sp-5-latebinding   <unset>                 361d
logs-airflow-triggerer-0   Bound    pvc-20c6cb3e-a749-4bf8-b04d-956f94536c4d   100Gi      RWO            h06-vks-sp-5               <unset>                 247d
logs-airflow-worker-0      Bound    pvc-9723a2c6-95ab-4cc3-bc0f-f74bc9213233   100Gi      RWO            h06-vks-sp-5               <unset>                 247d
logs-airflow-worker-1      Bound    pvc-3190dc5f-d616-448c-8bbc-f184d4b2a9fc   100Gi      RWO            h06-vks-sp-5               <unset>                 247d
logs-airflow-worker-2      Bound    pvc-b42a8ea5-6b67-4fae-9a31-407edd0e43d9   100Gi      RWO            h06-vks-sp-5               <unset>                 247d
postgres-data              Bound    pvc-f15bbf79-8582-4d17-bbd9-ec88113eb987   20Gi       RWO            h06-vks-sp-5-latebinding   <unset>                 361d
redis-airflow-uat-pvc      Bound    redis-airflow-uat-pv                       10Gi       RWX            h06-vks-sp-6               <unset>                 58d
redis-vector-pvc           Bound    pvc-baafef22-0d74-4386-85dc-65739ffe2cbb   10Gi       RWO            h06-vks-sp-5               <unset>                 219d



i cannot do sh inside pod as it is in crashloopback error
