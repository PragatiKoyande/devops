kubectl get pod analytics-deployment-6f9f689fd8-4nsds -n backend \
-o jsonpath='{.metadata.annotations}{"\n"}'


kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/actuator/prometheus


kubectl get deployment analytics-deployment -n backend \
-o jsonpath='{.spec.template.metadata.annotations}{"\n"}'



