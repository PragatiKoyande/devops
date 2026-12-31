[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "setpriv --reuid=472 --regid=472 --clear-groups sqlite3 /var/lib/grafana/grafana.db 'BEGIN IMMEDIATE; ROLLBACK;'"
[root@fcuatgateway ~]#



