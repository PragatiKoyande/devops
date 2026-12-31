[root@fcuatgateway ~]# cat grafana-maintenance.yaml
apiVersion: v1
kind: Pod
metadata:
  name: grafana-maintenance
  namespace: uat-cbops1
spec:
  restartPolicy: Never
  containers:
    - name: maintenance
      image: h06vksharbor.corp.ad.sbi/cbops/airflow/airflow-latest:v3
      command:
        - /usr/bin/sh
        - -c
        - sleep 36000
      securityContext:
        runAsUser: 0
        runAsGroup: 0
      volumeMounts:
        - name: grafana-storage
          mountPath: /var/lib/grafana
  volumes:
    - name: grafana-storage
      persistentVolumeClaim:
        claimName: grafana-pvc
[root@fcuatgateway ~]# k apply -f grafana-maintenance.yaml
pod/grafana-maintenance created
[root@fcuatgateway ~]# k get pod grafana-maintenance
NAME                  READY   STATUS    RESTARTS   AGE
grafana-maintenance   1/1     Running   0          9s
[root@fcuatgateway ~]# k exec -it grafana-maintenance -n uat-cbops1 -- /usr/bin/sh
(airflow)id
uid=0(root) gid=0(root) groups=0(root)
(airflow)ls -ld /var/lib/grafana
drwxrwsr-x 7 root 472 4096 Nov  3 05:51 /var/lib/grafana
(airflow)ls -lah /var/lib/grafana/
total 1.2M
drwxrwsr-x 7 root  472 4.0K Nov  3 05:51 .
drwxr-xr-x 1 root root 4.0K Dec 31 05:24 ..
drwxrwsr-x 3  472  472 4.0K Mar 11  2026 alerting
drwxrws--- 2  472  472 4.0K Mar 11  2026 csv
-rw-rw---- 1  472  472 1.2M Nov  3 05:51 grafana.db
drwxrws--- 2 root  472  16K Mar 11  2026 lost+found
drwxrwsr-x 2  472  472 4.0K Mar 11  2026 plugins
drwxrws--- 2  472  472 4.0K Mar 11  2026 png
(airflow)stat /var/lib/grafana/grafana.db
  File: /var/lib/grafana/grafana.db
  Size: 1167360         Blocks: 2288       IO Block: 4096   regular file
Device: 8,64    Inode: 12          Links: 1
Access: (0660/-rw-rw----)  Uid: (  472/ UNKNOWN)   Gid: (  472/ UNKNOWN)
Access: 2026-12-30 14:02:10.887979686 +0000
Modify: 2026-11-03 05:51:02.568855220 +0000
Change: 2026-11-03 05:51:02.568855220 +0000
 Birth: 2026-03-11 13:30:01.360310375 +0000
(airflow)touch /var/lib/grafana/test-write
(airflow)ls -lah /var/lib/grafana/grafana.db*
-rw-rw---- 1 472 472 1.2M Nov  3 05:51 /var/lib/grafana/grafana.db
