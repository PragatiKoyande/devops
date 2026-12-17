apiVersion: v1
kind: Pod
metadata:
  name: pvc-check
  namespace: backend
spec:
  restartPolicy: Never
  containers:
    - name: check
      image: a2p05vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
      command: ["/bin/sh", "-c", "ls -lah /data; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: debezium-pvc