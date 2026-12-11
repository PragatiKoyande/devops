k exec -n backend redis-deployment-79656696b7-kjjkc -- sh -c 'redis-cli --scan | while read key; do count=$(redis-cli SCARD "$key"); echo "$count"; done | sort -n'


k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-cli INFO stats