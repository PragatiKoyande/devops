kubectl get cm prometheus-server -n tanzu-system-monitoring -o yaml


kubectl logs prometheus-server-55ff794f7-7hbv4 -n tanzu-system-monitoring --all-containers=true --since=2h | grep -i analytics



kubectl exec -it analytics-deployment-6f9f689fd8-4nsds -n backend -- \
wget -S -O- http://127.0.0.1:9020/actuator/health



kubectl logs analytics-deployment-6f9f689fd8-4nsds -n backend --since=30m | grep -B 5 -A 10 '/metrics'