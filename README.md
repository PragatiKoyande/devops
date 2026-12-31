k exec -n logging loki-58886b45cd-fhpdj -- df -h /var/loki




k exec -n logging loki-58886b45cd-fhpdj -- df -i /var/loki



k exec -n logging loki-58886b45cd-fhpdj -- sh -c "cat /proc/mounts"




k describe pod -n logging loki-58886b45cd-fhpdj


k logs -n logging loki-58886b45cd-fhpdj --previous --tail=100