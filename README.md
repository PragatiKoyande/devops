CFG=/media/DEV-DEPLOYMENT/h06vksuatcbopsc1s-kubeconfig.conf

CTX='h06vksuatcbopsc1s-admin@h06vksuatcbopsc1s'

k() {
  kubectl --kubeconfig "$CFG" \
    --context "$CTX" \
    -n backend "$@"
}



k get pods -o wide | grep -i redis



SOURCEPOD='redis-deployment-5679fdc97d-wnzv8'

k get pod "$SOURCEPOD" \
-o jsonpath='{.spec.containers[*].name}{"\n"}'



k get pod "$SOURCEPOD" \
-o 'jsonpath={.status.containerStatuses[?(@.name=="redis")].imageID}{"\n"}'


