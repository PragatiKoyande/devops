kubectl get deployment debezium-server -n backend \
-o jsonpath='{.spec.template.spec.containers[0].securityContext}{"\n"}'





kubectl get deployment debezium-server -n backend \
-o jsonpath='{.spec.template.spec.securityContext}{"\n"}'