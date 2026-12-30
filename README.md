for pod in $(k get pods -n backend -l app=login-backend -o name); do
  echo "===== $pod ====="
  k logs -n backend "$pod" --since=1m | tail -20
done