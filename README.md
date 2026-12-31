k exec -n uat-cbops1 grafana-dns-test -- getent ahostsv4 grafana.com



k exec -n uat-cbops1 grafana-dns-test -- getent ahostsv4 google.com




k exec -n uat-cbops1 grafana-dns-test -- getent ahostsv4 kubernetes.default.svc.cluster.local