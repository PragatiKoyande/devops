k patch deployment grafana -n uat-cbops1 --type='merge' -p '{"spec":{"template":{"spec":{"securityContext":{"supplementalGroups":[472]}}}}}'



k get deployment grafana -n uat-cbops1 -o yaml



