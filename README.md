for i in {1..100}; do
  kubectl logs -n backend login-deployment-74b7886b45-d4j9c --since=2m | wc -l
  kubectl logs -n backend login-deployment-74b7886b45-mzkfz --since=2m | wc -l
  kubectl logs -n backend login-deployment-74b7886b45-tnz8j --since=2m | wc -l
  sleep 2
done