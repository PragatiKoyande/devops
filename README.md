k get pod grafana-59c4cc88df-ggkpp -n uat-cbops1 -o jsonpath='{.status.containerStatuses[0].imageID}{"\n"}'


