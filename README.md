cat > coredns-node-dns-check.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: coredns-node-dns-check
  namespace: uat-cbops1
spec:
  nodeName: h06vksuat1cbopscls-9mgb5-dn6n8
  hostNetwork: true
  dnsPolicy: Default
  restartPolicy: Never
  containers:
    - name: inspector
      image: h06vksharbor.corp.ad.sbi/cbops/airflow/airflow-latest:v3
      command:
        - /usr/bin/sh
        - -c
        - sleep 3600
EOF


k apply -f coredns-node-dns-check.yaml



k get pod coredns-node-dns-check -n uat-cbops1 -o wide




k exec -n uat-cbops1 coredns-node-dns-check -- cat /etc/resolv.conf