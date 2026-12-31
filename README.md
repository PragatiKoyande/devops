[root@fcuatgateway ENV-Microservice]# k get deployment grafana -n uat-cbops1 -o jsonpath='{.spec.template.spec.securityContext}{"\n"}{range .spec.template.spec.containers[*]}Container: {.name}{"\n"}SecurityContext: {.securityContext}{"\n"}VolumeMounts: {.volumeMounts}{"\n"}{end}'
{}
Container: grafana
SecurityContext:
VolumeMounts: [{"mountPath":"/var/lib/grafana","name":"grafana-storage"}]
[root@fcuatgateway ENV-Microservice]# k get pod grafana-59c4cc88df-ggkpp -n uat-cbops1 -o jsonpath='{range .spec.containers[*]}Container: {.name}{"\n"}{range .volumeMounts[*]}Mount: {.mountPath} ReadOnly: {.readOnly}{"\n"}{end}{end}'
Container: grafana
Mount: /var/lib/grafana ReadOnly:
Mount: /var/run/secrets/kubernetes.io/serviceaccount ReadOnly: true
