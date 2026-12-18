kubectl get pods -A | grep -Ei 'ingress|nginx|traefik|haproxy'
kubectl get svc -A | grep -Ei 'ingress|nginx|traefik|haproxy'