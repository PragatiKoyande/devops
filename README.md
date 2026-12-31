[root@fcuatgateway UAT-Grafana]# k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-bn9wk:9153/proxy/metrics | grep -E 'coredns_forward_(requests|responses|healthcheck|healthcheck_failures|healthcheck_broken)'
# HELP coredns_forward_healthcheck_broken_total Counter of the number of complete failures of the healthchecks.
# TYPE coredns_forward_healthcheck_broken_total counter
coredns_forward_healthcheck_broken_total 111511
[root@fcuatgateway UAT-Grafana]# k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-vvbvv:9153/proxy/metrics | grep -E 'coredns_forward_(requests|responses|healthcheck|healthcheck_failures|healthcheck_broken)'
# HELP coredns_forward_healthcheck_broken_total Counter of the number of complete failures of the healthchecks.
# TYPE coredns_forward_healthcheck_broken_total counter
coredns_forward_healthcheck_broken_total 108266
[root@fcuatgateway UAT-Grafana]#
