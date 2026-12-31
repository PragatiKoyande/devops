k logs grafana-59c4cc88df-ggkpp -n uat-cbops1 --previous



k get events -n uat-cbops1 --sort-by='.lastTimestamp' | grep -i grafana