(airflow)setpriv --reuid=472 --regid=472 --clear-groups /usr/bin/sh -c 'id; test -r /var/lib/grafana/grafana.db && echo "DB readable"; test -w /var/lib/grafana/grafana.db && echo "DB writable"; test -w /var/lib/grafana && echo "Directory writable"'
uid=472 gid=472 groups=472
DB readable
DB writable
Directory writable
