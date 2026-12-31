[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "ls -l /usr/bin/id /bin/id"
-rwxr-xr-x 1 root root 48144 Sep 20  2022 /bin/id
-rwxr-xr-x 1 root root 48144 Sep 20  2022 /usr/bin/id
