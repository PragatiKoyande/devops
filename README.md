[root@fcuatgateway UAT-Grafana]# k get pod coredns-65c7c5fcb4-bn9wk -n kube-system -o jsonpath='DNS Policy: {.spec.dnsPolicy}{"\n"}Host Network: {.spec.hostNetwork}{"\n"}Node: {.spec.nodeName}{"\n"}'
DNS Policy: Default
Host Network:
Node: h06vksuat1cbopscls-9mgb5-dn6n8
