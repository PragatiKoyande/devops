apiVersion: v1
kind: Pod
metadata:
  name: debezium-maintenance
  namespace: backend
spec:
  restartPolicy: Never
  securityContext:
    fsGroup: 1000
  containers:
    - name: maintenance
      image: h06vksharbor.corp.ad.sbi/cbops/cp-kafka:v1
      command: ["/bin/bash", "-c", "sleep 3600"]
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
      volumeMounts:
        - name: data-volume
          mountPath: /debezium/data
  volumes:
    - name: data-volume
      persistentVolumeClaim:
        claimName: debezium-pvc