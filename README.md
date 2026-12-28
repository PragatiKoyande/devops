D:\pragati\HELM_LATEST_26082026>k exec -n backend debezium-maintenance -- cp -p /debezium/data/offsets.dat /debezium/data/offsets.dat.backup-20261228

D:\pragati\HELM_LATEST_26082026>k exec -n backend debezium-maintenance -- ls -lah /debezium/data
^C
D:\pragati\HELM_LATEST_26082026>k exec -n backend debezium-maintenance -- ls -lah /debezium/data
total 32K
drwxrwsr-x 3 root    appuser 4.0K Dec 28 05:50 .
drwxr-xr-x 3 root    root    4.0K Dec 28 05:47 ..
drwxrws--- 2 root    appuser  16K Sep 17 08:23 lost+found
-rw-rw-r-- 1 appuser appuser  257 Dec 10 16:48 offsets.dat
-rw-rw-r-- 1 appuser appuser  257 Dec 10 16:48 offsets.dat.backup-20261228

D:\pragati\HELM_LATEST_26082026>k cp backend/debezium-maintenance:/debezium/data/offsets.dat.backup-20261228 .\offsets.dat.backup-20261228
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "611181e196434f68eacd66e92d2e47e823bdb3c33d4b972c10673b0235957da2": OCI runtime exec failed: exec failed: unable to start container process: exec: "tar": executable file not found in $PATH

D:\pragati\HELM_LATEST_26082026>k cp backend/debezium-maintenance:/debezium/data/offsets.dat.backup-20261228 .\offsets.dat.backup-20261228
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "09553fa3d9854e6e14daac0e3a73ca8891a15332b3a60859ae0e2a7e3685ff05": OCI runtime exec failed: exec failed: unable to start container process: exec: "tar": executable file not found in $PATH

D:\pragati\HELM_LATEST_26082026>k cp backend/debezium-maintenance:/debezium/data/offsets.dat.backup-20261228 .\offsets.dat.backup-20261228
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "e67143170ca57056db451a53f4342e5a2eb53feac5911dd33de02b721ae62831": OCI runtime exec failed: exec failed: unable to start container process: exec: "tar": executable file not found in $PATH
