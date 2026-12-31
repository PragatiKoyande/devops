k get pod grafana-df57799c7-fp4dc -o jsonpath='{range .spec.containers[*]}Container: {.name}{"\n"}Image: {.image}{"\n"}SecurityContext: {.securityContext}{"\n"}{end}'



k get pod grafana-df57799c7-fp4dc -o jsonpath='{range .spec.containers[*]}{.name}{"\n"}{range .volumeMounts[*]}{.name}{"  "}{.mountPath}{"  ReadOnly="}{.readOnly}{"\n"}{end}{end}'




k describe pvc grafana-pvc



k describe pv pvc-87294402-befc-4dda-8f2e-ad972bdc14a7



k get deployment grafana -o yaml
