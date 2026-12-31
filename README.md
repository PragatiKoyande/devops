[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "setpriv --reuid=472 --regid=472 --clear-groups /usr/bin/sh -c 'id; touch /var/lib/grafana/.grafana-test && echo CREATE_OK; rm -f /var/lib/grafana/.grafana-test && echo DELETE_OK'"
uid=472 gid=472 groups=472
CREATE_OK
DELETE_OK
