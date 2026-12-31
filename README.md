cat > grafana-identity-check.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: grafana-identity-check
  namespace: uat-cbops1
spec:
  restartPolicy: Never
  containers:
    - name: check
      image: h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
      command: ["/usr/bin/id"]
EOF




k apply -f grafana-identity-check.yaml


k get pod grafana-identity-check -n uat-cbops1


k logs grafana-identity-check -n uat-cbops1
