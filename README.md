k exec -n uat-cbops1 grafana-dns-test -- python -c "import socket; print('DNS server:', open('/etc/resolv.conf').read()); print('grafana.com:', socket.getaddrinfo('grafana.com', 443))"



k exec -n uat-cbops1 grafana-dns-test -- python -c "import socket; print(socket.getaddrinfo('kubernetes.default.svc.cluster.local', 443))"