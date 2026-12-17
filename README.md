OUTPUT fot this::


kubectl exec -it pvc-check -n backend -- ls -lah /data


[root@fcprodkubjump Kafka]# k exec -it pvc-check -n backend -- ls -lah /data
total 36K
drwxrwsr-x 3 root 1000 4.0K Sep 30 07:32 .
drwxr-xr-x 1 root root 4.0K Dec 17 05:46 ..
drwxrws--- 2 root 1000  16K Apr  8  2026 lost+found
-rw-rw-r-- 1 1000 1000  254 Apr 30  2026 offsets.dat
-rw-rw-r-- 1 1000 1000  257 Jul 17 05:29 offsets_fresh.dat
-rw-rw-r-- 1 1000 1000  257 Oct  3 20:04 offsets_fresh1.dat
