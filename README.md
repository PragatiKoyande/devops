k exec -n uat-cbops1 fc-ha-0 -c redis -- \
sh -c 'redis-cli -a "$PASS" INFO replication | grep -E "^(role|connected_slaves|master_host|master_link_status):"'



k exec -n uat-cbops1 fc-ha-1 -c redis -- \
sh -c 'redis-cli -a "$PASS" INFO replication | grep -E "^(role|connected_slaves|master_host|master_link_status):"'



k exec -n uat-cbops1 fc-ha-2 -c redis -- \
sh -c 'redis-cli -a "$PASS" INFO replication | grep -E "^(role|connected_slaves|master_host|master_link_status):"'