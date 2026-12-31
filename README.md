[root@fcuatgateway UAT-Grafana]# k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-bn9wk:9153/proxy/metrics | grep -E 'coredns_forward|coredns_dns_requests_total'
# HELP coredns_dns_requests_total Counter of DNS requests made per zone, protocol and family.
# TYPE coredns_dns_requests_total counter
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="A",view="",zone="."} 2.096386e+06
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="AAAA",view="",zone="."} 2.954535e+06
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="PTR",view="",zone="."} 1
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="SRV",view="",zone="."} 456
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="TXT",view="",zone="."} 1472
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="other",view="",zone="."} 6
# HELP coredns_forward_healthcheck_broken_total Counter of the number of complete failures of the healthchecks.
# TYPE coredns_forward_healthcheck_broken_total counter
coredns_forward_healthcheck_broken_total 111493
# HELP coredns_forward_max_concurrent_rejects_total Counter of the number of queries rejected because the concurrent queries were at maximum.
# TYPE coredns_forward_max_concurrent_rejects_total counter
coredns_forward_max_concurrent_rejects_total 0
[root@fcuatgateway UAT-Grafana]# k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-vvbvv:9153/proxy/metrics | grep -E 'coredns_forward|coredns_dns_requests_total'
# HELP coredns_dns_requests_total Counter of DNS requests made per zone, protocol and family.
# TYPE coredns_dns_requests_total counter
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="A",view="",zone="."} 2.095896e+06
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="AAAA",view="",zone="."} 2.952757e+06
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="PTR",view="",zone="."} 1
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="SRV",view="",zone="."} 496
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="TXT",view="",zone="."} 1476
coredns_dns_requests_total{family="1",proto="udp",server="dns://:53",type="other",view="",zone="."} 10
# HELP coredns_forward_healthcheck_broken_total Counter of the number of complete failures of the healthchecks.
# TYPE coredns_forward_healthcheck_broken_total counter
coredns_forward_healthcheck_broken_total 108249
# HELP coredns_forward_max_concurrent_rejects_total Counter of the number of queries rejected because the concurrent queries were at maximum.
# TYPE coredns_forward_max_concurrent_rejects_total counter
coredns_forward_max_concurrent_rejects_total 0
