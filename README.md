[root@fcuatgateway UAT-Grafana]# cat > grafana-dns-test.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: grafana-dns-test
  namespace: uat-cbops1
spec:
  restartPolicy: Never
  containers:
    - name: dns-test
      image: h06vksharbor.corp.ad.sbi/cbops/airflow/airflow-latest:v3
      command: ["/usr/bin/sh", "-c", "sleep 3600"]
EOF
[root@fcuatgateway UAT-Grafana]# k apply -f grafana-dns-test.yaml
pod/grafana-dns-test created
[root@fcuatgateway UAT-Grafana]# k get pod grafana-dns-test
NAME               READY   STATUS    RESTARTS   AGE
grafana-dns-test   1/1     Running   0          14s
[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- nslookup grafana.com
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "e7e701d6ce0a3726ecc1c07125dec12632280f87cf85a32fae0d21724b32b810": OCI runtime exec failed: exec failed: unable to start container process: exec: "nslookup": executable file not found in $PATH
[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 grafana-dns-test -- nslookup kuberenetes.default.svc.cluster.local
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "22f0cc26c8eba58fab55d1409036d2e9d33b4274130a5805e9b172984242854c": OCI runtime exec failed: exec failed: unable to start container process: exec: "nslookup": executable file not found in $PATH
[root@fcuatgateway UAT-Grafana]#

