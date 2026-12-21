[root@fcprodkubjump Microservices]# kubectl get pods -A | grep -Ei 'prometheus|grafana|agent|alloy|telegraf|otel|opentelemetry|vmagent'
backend                        grafana-78644d4775-cgdpg                               1/1     Running     0               2d17h
kube-system                    antrea-agent-2ll8q                                     2/2     Running     0               29d
kube-system                    antrea-agent-4g44l                                     2/2     Running     0               4d13h
kube-system                    antrea-agent-7pvqp                                     2/2     Running     0               4d10h
kube-system                    antrea-agent-7t42j                                     2/2     Running     0               4d13h
kube-system                    antrea-agent-8gpwm                                     2/2     Running     0               10d
kube-system                    antrea-agent-9584z                                     2/2     Running     0               10d
kube-system                    antrea-agent-d6tgn                                     2/2     Running     0               4d10h
kube-system                    antrea-agent-l9gw7                                     2/2     Running     0               10d
kube-system                    antrea-agent-m27fc                                     2/2     Running     0               10d
kube-system                    antrea-agent-m9tsc                                     2/2     Running     0               30d
kube-system                    antrea-agent-mx6dc                                     2/2     Running     0               4d13h
kube-system                    antrea-agent-pk89t                                     2/2     Running     0               30d
kube-system                    antrea-agent-ptwxs                                     2/2     Running     0               4d13h
kube-system                    antrea-agent-pws8w                                     2/2     Running     0               4d10h
kube-system                    antrea-agent-sknbn                                     2/2     Running     0               10d
kube-system                    antrea-agent-t56zb                                     2/2     Running     0               30d
kube-system                    antrea-agent-w59vk                                     2/2     Running     0               18d
kube-system                    antrea-agent-wphss                                     2/2     Running     0               4d9h
kube-system                    antrea-agent-zwjbc                                     2/2     Running     0               10d
pinniped-concierge             pinniped-concierge-kube-cert-agent-586d849bb4-4d225    1/1     Running     0               30d
prod-cbops                     grafana-78644d4775-b7kxx                               1/1     Running     0               2d21h
tanzu-system-monitoring        prometheus-kube-state-metrics-564bcfbbd6-xdqp8         1/1     Running     0               4d13h
tanzu-system-monitoring        prometheus-node-exporter-5ptqx                         1/1     Running     0               4d13h
tanzu-system-monitoring        prometheus-node-exporter-6x2jh                         1/1     Running     0               4d13h
tanzu-system-monitoring        prometheus-node-exporter-842z2                         1/1     Running     0               4d13h
tanzu-system-monitoring        prometheus-node-exporter-csbbv                         1/1     Running     0               30d
tanzu-system-monitoring        prometheus-node-exporter-gl6d6                         1/1     Running     0               4d10h
tanzu-system-monitoring        prometheus-node-exporter-hj9cb                         1/1     Running     0               30d
tanzu-system-monitoring        prometheus-node-exporter-lkrld                         1/1     Running     0               4d9h
tanzu-system-monitoring        prometheus-node-exporter-ls896                         1/1     Running     0               4d10h
tanzu-system-monitoring        prometheus-node-exporter-m5znn                         1/1     Running     0               10d
tanzu-system-monitoring        prometheus-node-exporter-mczb5                         1/1     Running     0               29d
tanzu-system-monitoring        prometheus-node-exporter-nfdnv                         1/1     Running     0               10d
tanzu-system-monitoring        prometheus-node-exporter-q5sls                         1/1     Running     0               18d
tanzu-system-monitoring        prometheus-node-exporter-qgct9                         1/1     Running     0               10d
tanzu-system-monitoring        prometheus-node-exporter-qnr6w                         1/1     Running     0               4d10h
tanzu-system-monitoring        prometheus-node-exporter-rjjtq                         1/1     Running     0               30d
tanzu-system-monitoring        prometheus-node-exporter-t56qz                         1/1     Running     0               10d
tanzu-system-monitoring        prometheus-node-exporter-wl9xx                         1/1     Running     0               10d
tanzu-system-monitoring        prometheus-node-exporter-xtlh8                         1/1     Running     0               10d
tanzu-system-monitoring        prometheus-node-exporter-z8xxv                         1/1     Running     0               4d13h
tanzu-system-monitoring        prometheus-pushgateway-5cdd8cbbff-cgwxx                1/1     Running     0               10d
tanzu-system-monitoring        prometheus-server-55ff794f7-7hbv4                      2/2     Running     1 (17d ago)     29d
[root@fcprodkubjump Microservices]# kubectl get servicemonitor,podmonitor -A
error: the server doesn't have a resource type "servicemonitor"
[root@fcprodkubjump Microservices]# kubectl get cm -A | grep -Ei 'prometheus|grafana|agent|alloy|otel'
kube-system                          antrea-agent-tweaker                                           1      301d
packages                             prometheus.app                                                 1      248d
packages                             prometheus.app-change-dmdvg                                    1      4d13h
packages                             prometheus.app-change-hvhf7                                    1      30d
packages                             prometheus.app-change-kb9bb                                    1      30d
packages                             prometheus.app-change-tjq9v                                    1      4d12h
packages                             prometheus.app-change-vfjpg                                    1      4d12h
tanzu-system-monitoring              prometheus-server                                              6      248d
[root@fcprodkubjump Microservices]# kubectl get svc analytics-service -n backend -o yaml
apiVersion: v1
kind: Service
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"analytics-service","namespace":"backend"},"spec":{"ports":[{"name":"http","port":80,"protocol":"TCP","targetPort":9020}],"selector":{"app":"analytics-backend"},"type":"ClusterIP"}}
    nodeportlocal.antrea.io/enabled: "true"
  creationTimestamp: "2026-10-07T07:27:55Z"
  name: analytics-service
  namespace: backend
  resourceVersion: "177654713"
  uid: 86aa2125-96c2-443e-94b2-5f8f1398134c
spec:
  clusterIP: 10.96.31.88
  clusterIPs:
  - 10.96.31.88
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - name: http
    port: 80
    protocol: TCP
    targetPort: 9020
  selector:
    app: analytics-backend
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
[root@fcprodkubjump Microservices]# kgp
NAME                                               READY   STATUS      RESTARTS        AGE
airflow-api-server-5897787457-d9p2h                1/1     Running     0               10d
airflow-api-server-5897787457-k5z7x                1/1     Running     0               4d12h
airflow-dag-processor-56dbc7db5b-d9gj9             2/2     Running     3 (4d12h ago)   4d13h
airflow-redis-0                                    1/1     Running     0               10d
airflow-scheduler-64658f6648-hswwv                 2/2     Running     7 (4d12h ago)   13d
airflow-statsd-7848885b59-5zn9g                    1/1     Running     0               4d12h
airflow-triggerer-0                                2/2     Running     5 (4d12h ago)   13d
airflow-worker-0                                   2/2     Running     0               4d13h
akhq-85775dbd94-87v2c                              1/1     Running     0               4d13h
analytics-deployment-6f9f689fd8-4nsds              1/1     Running     0               3d19h
analytics-deployment-6f9f689fd8-vcjbw              1/1     Running     0               3d19h
ascii-generation-deployment-5867459d9b-8l9vz       1/1     Running     0               2d18h
ascii-generation-deployment-5867459d9b-w5bgj       1/1     Running     0               2d18h
common-master-deployment-5566cd95c-cfcrp           1/1     Running     0               14d
common-master-deployment-5566cd95c-tbhf4           1/1     Running     0               10d
common-request-deployment-598bfcd749-6dl9h         1/1     Running     0               11d
common-request-deployment-598bfcd749-j58bt         1/1     Running     0               10d
debezium-server-65d5956789-zl8jj                   1/1     Running     0               4d
gl-bal-tkts-driver                                 0/1     Completed   0               2d20h
grafana-78644d4775-cgdpg                           1/1     Running     0               2d17h
kafka-0                                            1/1     Running     0               18d
login-deployment-6d9559576b-7n92k                  1/1     Running     0               10d
login-deployment-6d9559576b-jq9d9                  1/1     Running     0               10d
notification-deployment-9c74c479f-6vl7p            1/1     Running     0               4d13h
notification-deployment-9c74c479f-w72w9            1/1     Running     0               10d
nwsa-variance-deployment-84b996c46b-brdvl          1/1     Running     0               2d18h
process-status-deployment-cd54fb7f-jgdpw           1/1     Running     1 (4d13h ago)   4d13h
redis-deployment-579b7b5d98-d2fbz                  1/1     Running     0               2d20h
report-builder-deployment-d89c9b8cf-mq94p          1/1     Running     0               2d18h
report-deployment-56568fb48d-2rt88                 1/1     Running     0               4d12h
report-deployment-56568fb48d-kxkjp                 1/1     Running     0               10d
spark-operator-controller-768c54db8d-n6v72         1/1     Running     0               4d13h
spark-operator-webhook-6486b48d5c-s9qgr            1/1     Running     0               4d13h
template-config-deployment-79978bcc65-bzsmr        1/1     Running     0               5d
template-config-deployment-79978bcc65-xhxfp        1/1     Running     0               4d13h
transactions-service-deployment-66d4f47b76-9brxk   1/1     Running     0               4d17h
transactions-service-deployment-66d4f47b76-gtwlh   1/1     Running     0               4d12h
user-deployment-6c87c494b-b5vbt                    1/1     Running     0               2d20h
user-deployment-6c87c494b-kgstn                    1/1     Running     0               2d20h
[root@fcprodkubjump Microservices]# k exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/metrics
Connecting to 127.0.0.1:9020 (127.0.0.1:9020)
  HTTP/1.1 500
wget: server returned error: HTTP/1.1 500
command terminated with exit code 1
[root@fcprodkubjump Microservices]# kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/actuator/prometheus
Connecting to 127.0.0.1:9020 (127.0.0.1:9020)
  HTTP/1.1 500
wget: server returned error: HTTP/1.1 500
command terminated with exit code 1



i m not using prometheus in my current configuration i have only 2 namespaces which i have already mentioned my backend services in backend ns and frontend services in prod-cbops ns
