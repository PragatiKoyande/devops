k get pod grafana-df57799c7-fp4dc -o yaml | grep -A10 -E 'securityContext:'


k describe pod grafana-df57799c7-fp4dc | grep -A20 "Mounts:"


k exec -it grafana-df57799c7-fp4dc -- sh


id

ls -ld /var/lib/grafana

ls -l /var/lib/grafana/grafana.db

touch /var/lib/grafana/test-write



k get pod grafana-df57799c7-fp4dc \
-o jsonpath='{range .spec.containers[*].volumeMounts[*]}{.name}{" "}{.mountPath}{" readOnly="}{.readOnly}{"\n"}{end}'






k get pvc



k describe pvc <grafana-pvc-name>





