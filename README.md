SOURCEPOD='your-original-redis-pod-name'

k get pod "$SOURCEPOD" \
-o 'jsonpath={.status.containerStatuses[?(@.name=="redis")].imageID}{"\n"}'