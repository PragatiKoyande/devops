[root@fcuatgateway UAT-Grafana]# k get endpoints kube-dns -n kube-system -o wide
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME       ENDPOINTS                                                      AGE
kube-dns   192.168.5.3:9153,192.168.5.8:9153,192.168.5.3:53 + 3 more...   386d
[root@fcuatgateway UAT-Grafana]# k get endpointslice -n kube-system -l kubernetes.io/service-name=kube-dns -o wide
NAME             ADDRESSTYPE   PORTS        ENDPOINTS                 AGE
kube-dns-6t9js   IPv4          53,53,9153   192.168.5.3,192.168.5.8   386d
