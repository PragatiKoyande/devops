kubectl logs analytics-deployment-6f9f689fd8-4nsds -n backend --since=30m | \
grep -i -B5 -A15 -E 'prometheus|micrometer|metrics|exception|error'


kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/metrics



kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/actuator/health