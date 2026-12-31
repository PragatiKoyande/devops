[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- getent ahostsv4 grafana.com
command terminated with exit code 2
[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- getent ahostsv4 kubernetes.default.svc.cluster.local
10.96.0.1       STREAM kubernetes.default.svc.cluster.local
10.96.0.1       DGRAM
10.96.0.1       RAW
[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- getent ahostsv4 google.com
command terminated with exit code 2
[root@fcuatgateway UAT-Grafana]#

