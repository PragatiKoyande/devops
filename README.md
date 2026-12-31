[root@fcuatgateway ~]# k exec -n uat-cbops1 grafana-process-check -c inspector -- /usr/bin/sh -c 'for p in /proc/[0-9]*; do echo "PID=$p"; cat "$p/status" 2>/dev/null | grep -E "^(Name|Uid|Gid):"; done'
PID=/proc/1
Name:   pause
Uid:    65535   65535   65535   65535
Gid:    65535   65535   65535   65535
PID=/proc/100
Name:   gpx_grafana-lok
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/111
Name:   gpx_grafana-mss
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/125
Name:   gpx_grafana-mys
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/136
Name:   gpx_grafana-ope
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/148
Name:   gpx_grafana-pro
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/158
Name:   gpx_grafana_clo
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/172
Name:   gpx_grafana-tem
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/182
Name:   gpx_grafana-zip
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/198
Name:   sh
Uid:    0       0       0       0
Gid:    0       0       0       0
PID=/proc/29
Name:   sh
Uid:    0       0       0       0
Gid:    0       0       0       0
PID=/proc/35
Name:   sleep
Uid:    0       0       0       0
Gid:    0       0       0       0
PID=/proc/38
Name:   gpx_grafana_ela
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/48
Name:   gpx_grafana_pos
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/60
Name:   gpx_grafana-pyr
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/7
Name:   grafana
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/75
Name:   gpx_grafana_inf
Uid:    472     472     472     472
Gid:    0       0       0       0
PID=/proc/87
Name:   gpx_grafana-jae
Uid:    472     472     472     472
Gid:    0       0       0       0
