[root@fcprodkubjump ~]# for pod in $(k get pods -n backend -l app=login-backend -o name); do
  echo "===== $pod ====="
  k logs -n backend "$pod" --since=1m | tail -20
done
===== pod/login-deployment-74b7886b45-d4j9c =====
===== pod/login-deployment-74b7886b45-mzkfz =====
===== pod/login-deployment-74b7886b45-tnz8j =====
