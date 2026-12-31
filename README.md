k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "lsattr -d /var/lib/grafana /var/lib/grafana/grafana.db"




k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "df -Th /var/lib/grafana"