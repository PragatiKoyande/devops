[root@fcuatgateway ~]# k logs grafana-59c4cc88df-ggkpp -n uat-cbops1 --previous
error: error from server (NotFound): pods "grafana-59c4cc88df-ggkpp" not found in namespace "uat-cbops1"
[root@fcuatgateway ~]# k get events -n uat-cbops1 --sort-by='.lastTimestamp' | grep -i grafana
No resources found in uat-cbops1 namespace.
