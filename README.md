
apiVersion: v1
kind: Pod
metadata:
  name: pvc-check
  namespace: backend
spec:
  restartPolicy: Never
  securityContext:
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
  containers:
    - name: check
      image: a2p05vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
      command: ["/bin/sh", "-c", "id; ls -lah /data; sleep 3600"]
      securityContext:
        runAsNonRoot: true
        allowPrivilegeEscalation: false
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: debezium-pvc
