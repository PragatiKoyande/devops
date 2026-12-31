[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- python -c "import shutil; print({x:shutil.which(x) for x in ['getent','dig','nslookup','ping','curl']})"
{'getent': '/usr/bin/getent', 'dig': None, 'nslookup': None, 'ping': '/usr/bin/ping', 'curl': '/usr/bin/curl'}
[root@fcuatgateway UAT-Grafana]#
