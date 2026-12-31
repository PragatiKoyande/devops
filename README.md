[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- python -c "import socket; print('DNS server:', open('/etc/resolv.conf').read()); print('grafana.com:', socket.getaddrinfo('grafana.com', 443))"
Traceback (most recent call last):
DNS server: search uat-cbops1.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5

  File "<string>", line 1, in <module>
    import socket; print('DNS server:', open('/etc/resolv.conf').read()); print('grafana.com:', socket.getaddrinfo('grafana.com', 443))
                                                                                                ~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^
  File "/usr/python/lib/python3.13/socket.py", line 983, in getaddrinfo
    for res in _socket.getaddrinfo(host, port, family, type, proto, flags):
               ~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
socket.gaierror: [Errno -2] Name or service not known
command terminated with exit code 1
[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- python -c "import socket; print(socket.getaddrinfo('kubernetes.default.svc.cluster.local', 443))"
[(<AddressFamily.AF_INET: 2>, <SocketKind.SOCK_STREAM: 1>, 6, '', ('10.96.0.1', 443)), (<AddressFamily.AF_INET: 2>, <SocketKind.SOCK_DGRAM: 2>, 17, '', ('10.96.0.1', 443)), (<AddressFamily.AF_INET: 2>, <SocketKind.SOCK_RAW: 3>, 0, '', ('10.96.0.1', 443))]
