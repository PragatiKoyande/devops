[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-process-check -c inspector -- /usr/bin/sh -c "grep -E '^(Name|Uid|Gid|Groups):' /proc/7/status"
Name:   grafana
Uid:    472     472     472     472
Gid:    0       0       0       0
Groups: 0
