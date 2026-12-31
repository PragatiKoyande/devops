k scale deployment grafana -n uat-cbops1 --replicas=0



k get pods -n uat-cbops1 | grep grafana


vi grafana-maintenance.yaml


apiVersion: v1
kind: Pod
metadata:
  name: grafana-maintenance
  namespace: uat-cbops1
spec:
  restartPolicy: Never
  containers:
    - name: maintenance
      image: h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
      command:
        - /bin/sh
        - -c
        - sleep 36000
      securityContext:
        runAsUser: 0
      volumeMounts:
        - name: grafana-storage
          mountPath: /var/lib/grafana
  volumes:
    - name: grafana-storage
      persistentVolumeClaim:
        claimName: grafana-pvc




k apply -f grafana-maintenance.yaml






k get pod grafana-maintenance -n uat-cbops1




k exec -it grafana-maintenance -n uat-cbops1 -- /bin/sh





id

ls -ld /var/lib/grafana

ls -lah /var/lib/grafana/

stat /var/lib/grafana/grafana.db

touch /var/lib/grafana/test-write