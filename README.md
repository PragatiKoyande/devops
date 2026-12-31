[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "ls -lah /var/lib/grafana/grafana.db*"
-rw-r----- 1 472 472 1.2M Nov  3 05:51 /var/lib/grafana/grafana.db
[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "stat -c '%u:%g %a %n' /var/lib/grafana"
0:472 2775 /var/lib/grafana
