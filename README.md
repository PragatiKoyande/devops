k get deployment grafana -n uat-cbops1 -o jsonpath='{.spec.template.spec.securityContext}{"\n"}{range .spec.template.spec.containers[*]}Container: {.name}{"\n"}SecurityContext: {.securityContext}{"\n"}VolumeMounts: {.volumeMounts}{"\n"}{end}'




k get pod grafana-59c4cc88df-ggkpp -n uat-cbops1 -o jsonpath='{range .spec.containers[*]}Container: {.name}{"\n"}{range .volumeMounts[*]}Mount: {.mountPath} ReadOnly: {.readOnly}{"\n"}{end}{end}'