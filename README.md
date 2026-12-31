k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "ls -lah /var/lib/grafana/"



k exec -n uat-cbops1 grafana-maintenance -- /usr/bin/sh -c "stat -c '%u:%g %a %n' /var/lib/grafana /var/lib/grafana/grafana.db"