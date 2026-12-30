kubectl get endpointslices -n backend \
-l kubernetes.io/service-name=login-service -o wide