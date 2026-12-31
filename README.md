[root@fcuatgateway ~]# k get pods -l app=grafana -o wide
No resources found in uat-cbops1 namespace.
[root@fcuatgateway ~]# k get rs -l app=grafana
NAME                 DESIRED   CURRENT   READY   AGE
grafana-59c4cc88df   0         0         0       101m
