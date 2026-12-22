SOURCEPOD='your-original-redis-pod-name'

kubectl --kubeconfig "$CFG" --context "$CTX" \
-n backend get pod "$SOURCEPOD" \
-o 'jsonpath={.status.containerStatuses[?(@.name=="redis")].imageID}{"\n"}'