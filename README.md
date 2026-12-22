CFG=/media/DEV-DEPLOYMENT/h06vksuatcbopsc1s-kubeconfig.conf

CTX='h06vksuatcbopsc1s-admin@h06vksuatcbopsc1s'

k() {
  kubectl --kubeconfig "$CFG" \
    --context "$CTX" \
    -n backend "$@"
}