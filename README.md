[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "lsattr -d /var/lib/grafana /var/lib/grafana/grafana.db"
--------------e------- /var/lib/grafana
--------------e------- /var/lib/grafana/grafana.db
[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "df -Th /var/lib/grafana"
Filesystem     Type  Size  Used Avail Use% Mounted on
/dev/sde       ext4  4.9G  1.2M  4.6G   1% /var/lib/grafana
