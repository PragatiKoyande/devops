k exec -n logging loki-58886b45cd-fhpdj -- sh -c "du -h -d 2 /var/loki 2>/dev/null | sort -h"



k exec -n logging loki-58886b45cd-fhpdj -- sh -c "du -h /var/loki 2>/dev/null | sort -h | tail -40"



k get cm loki-config -n logging -o yaml