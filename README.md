[root@fcuatgateway UAT-Grafana]# k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-bn9wk:9153/proxy/metrics | grep '^coredns_forward'
coredns_forward_healthcheck_broken_total 111570
coredns_forward_max_concurrent_rejects_total 0
[root@fcuatgateway UAT-Grafana]# k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-vvbvv:9153/proxy/metrics | grep '^coredns_forward'
coredns_forward_healthcheck_broken_total 108328
coredns_forward_max_concurrent_rejects_total 0
[root@fcuatgateway UAT-Grafana]#
