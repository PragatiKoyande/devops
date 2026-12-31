[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "ls -lah /var/lib/grafana/"
total 1.2M
drwxrwsr-x 7 root  472 4.0K Dec 31 05:25 .
drwxr-xr-x 1 root root 4.0K Dec 31 07:12 ..
drwxrwsr-x 3  472  472 4.0K Mar 11  2026 alerting
drwxrws--- 2  472  472 4.0K Mar 11  2026 csv
-rw-r----- 1  472  472 1.2M Nov  3 05:51 grafana.db
drwxrws--- 2 root  472  16K Mar 11  2026 lost+found
drwxrwsr-x 2  472  472 4.0K Mar 11  2026 plugins
drwxrws--- 2  472  472 4.0K Mar 11  2026 png
-rw-r--r-- 1 root  472    0 Dec 31 05:25 test-write
[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "stat -c '%u:%g %a %n' /var/lib/grafana /var/lib/grafana/grafana.db"
0:472 2775 /var/lib/grafana
472:472 640 /var/lib/grafana/grafana.db
[root@fcuatgateway ~]#

