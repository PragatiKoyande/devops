[root@fcuatgateway ~]# k exec -n uat-cbops1 airflow-api-server-6d4795479d-5k8rp -- /bin/sh -c 'id; command -v sh; command -v ls; command -v stat; command -v chown'
Defaulted container "api-server" out of: api-server, wait-for-airflow-migrations (init)
uid=50000(airflow) gid=0(root) groups=0(root)
/usr/bin/sh
/usr/bin/ls
/usr/bin/stat
/usr/bin/chown
[root@fcuatgateway ~]# k exec -n uat-cbops1 airflow-api-server-6d4795479d-5k8rp -- /bin/bash -c 'id; command -v ls; command -v stat
> ^C
[root@fcuatgateway ~]# k get deployment grafana -n uat-cbops1
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
grafana   0/0     0            0           15h
