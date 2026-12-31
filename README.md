[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "cat /proc/mounts | grep grafana"
/dev/sde /var/lib/grafana ext4 rw,relatime 0 0
