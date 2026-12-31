k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-bn9wk:9153/proxy/metrics | grep -E 'coredns_forward|coredns_dns_requests_total'



k get --raw /api/v1/namespaces/kube-system/pods/coredns-65c7c5fcb4-vvbvv:9153/proxy/metrics | grep -E 'coredns_forward|coredns_dns_requests_total'