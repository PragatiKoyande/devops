kubectl get pods -A | grep -Ei 'prometheus|grafana|agent|alloy|telegraf|otel|opentelemetry|vmagent'


kubectl get servicemonitor,podmonitor -A



kubectl get cm -A | grep -Ei 'prometheus|grafana|agent|alloy|otel'




kubectl get svc analytics-service -n backend -o yaml



kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/metrics




kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/actuator/prometheus



