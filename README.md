[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "setpriv --reuid=472 --regid=472 --clear-groups sqlite3 /var/lib/grafana/grafana-write-test.db 'CREATE TABLE test(id INTEGER); INSERT INTO test VALUES(1);'"
[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "rm -f /var/lib/grafana/grafana-write-test.db"
[root@fcuatgateway ~]#
