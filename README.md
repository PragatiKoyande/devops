cat > grafana-dns-test.yaml <<'EOF'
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