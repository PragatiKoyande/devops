[root@fcprodkubjump Kafka]# vim pvc-check.yml
[root@fcprodkubjump Kafka]# kubectl get deployment debezium-server -n backend \
-o jsonpath='{.spec.template.spec.containers[0].securityContext}{"\n"}'
{"runAsGroup":1000,"runAsUser":1000}
[root@fcprodkubjump Kafka]# kubectl get deployment debezium-server -n backend \
-o jsonpath='{.spec.template.spec.securityContext}{"\n"}'
{"fsGroup":1000}
