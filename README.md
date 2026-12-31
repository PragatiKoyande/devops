cat > grafana-process-check.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: grafana-process-check
  namespace: uat-cbops1
spec:
  shareProcessNamespace: true
  restartPolicy: Never
  containers:
    - name: grafana
      image: h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3

    - name: inspector
      image: h06vksharbor.corp.ad.sbi/cbops/airflow/airflow-latest:v3
      command: ["/usr/bin/sh", "-c", "sleep 36000"]
      securityContext:
        runAsUser: 0
EOF