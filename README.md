[root@fcprodkubjump Microservices_old]# kubectl get pod analytics-deployment-6f9f689fd8-4nsds -n backend \
-o jsonpath='{.metadata.annotations}{"\n"}'
{"kubectl.kubernetes.io/restartedAt":"2026-12-17T17:18:20+05:30","nodeportlocal.antrea.io":"[{\"podPort\":9020,\"nodeIP\":\"10.247.0.62\",\"nodePort\":61013,\"protocol\":\"tcp\"}]","prometheus.io/port":"9020","prometheus.io/scrape":"true"}
[root@fcprodkubjump Microservices_old]# kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/actuator/prometheus
Connecting to 127.0.0.1:9020 (127.0.0.1:9020)
  HTTP/1.1 500
wget: server returned error: HTTP/1.1 500
command terminated with exit code 1
[root@fcprodkubjump Microservices_old]# kubectl get deployment analytics-deployment -n backend \
-o jsonpath='{.spec.template.metadata.annotations}{"\n"}'
{"kubectl.kubernetes.io/restartedAt":"2026-12-17T17:18:20+05:30","prometheus.io/port":"9020","prometheus.io/scrape":"true"}
