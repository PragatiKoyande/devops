[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- sh -c 'redis-cli --scan | while read key; do type=$(redis-cli TYPE "$key" | tr -d "\r"); ttl=$(redis-cli TTL "$key"); if [ "$ttl" -eq -1 ]; then category=no-expiry; elif [ "$ttl" -ge 0 ]; then category=with-expiry; else category=missing; fi; echo "$type $category"; done | sort | uniq -c'
     66 set no-expiry
[root@fcppjump PRE-PROD-Microservices]# k get deploy login-deployment -n backend -o jsonpath='{.spec.template.spec.containers[0].env}'
[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}][root@fcppjump PRE-PROD-Microservices]#
