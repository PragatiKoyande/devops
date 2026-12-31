apiVersion: v1
kind: Pod
metadata:
  name: grafana-maintenance
  namespace: uat-cbops1
spec:
  restartPolicy: Never
  containers:
  - name: maintenance
    image: busybox:1.36
    command: ["sh", "-c", "sleep 36000"]
    securityContext:
      runAsUser: 0
    volumeMounts:
    - name: grafana-storage
      mountPath: /var/lib/grafana
  volumes:
  - name: grafana-storage
    persistentVolumeClaim:
      claimName: grafana-pvc