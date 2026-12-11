k exec -n backend redis-deployment-79656696b7-kjjkc -- sh -c 'redis-cli --scan | while IFS= read -r key; do type=$(redis-cli TYPE "$key" | tr -d "\r"); ttl=$(redis-cli TTL "$key"); echo "$type $ttl"; done | awk '\''{t[$1]++; if ($2 == -1) noexp[$1]++; else if ($2 >= 0) exp[$1]++; else missing[$1]++} END {for (x in t) printf "Type=%s Total=%d NoExpiry=%d WithExpiry=%d Missing=%d\n", x,t[x],noexp[x],exp[x],missing[x]; printf "Total keys inspected=%d\n", NR}'\'''



k get deploy -n backend -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'