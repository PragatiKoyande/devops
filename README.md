k get deployment grafana -n uat-cbops1 -o yaml



k get deployment grafana -n uat-cbops1 -o jsonpath='{.spec.template.spec.securityContext}{"\n"}{range .spec.template.spec.containers[*]}Name: {.name}{"\n"}Image: {.image}{"\n"}SecurityContext: {.securityContext}{"\n"}{end}'