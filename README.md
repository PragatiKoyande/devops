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