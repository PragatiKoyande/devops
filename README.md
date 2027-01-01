[root@fcsitgateway ENV-Microservice]# kubectl get pod airflow-api-server-7c664f7745-74fdl \
-n backend \
-o jsonpath='{.status.initContainerStatuses}'
[{"image":"h06vksharbor.corp.ad.sbi/cbops/airflow-latest:v2","imageID":"","lastState":{},"name":"wait-for-airflow-migrations","ready":false,"restartCount":0,"started":false,"state":{"waiting":{"reason":"PodInitializing"}},"volumeMounts":[{"mountPath":"/opt/airflow/airflow.cfg","name":"config","readOnly":true,"recursiveReadOnly":"Disabled"},{"mountPath":"/opt/airflow/config/airflow_local_settings.py","name":"config","readOnly":true,"recursiveReadOnly":"Disabled"},{"mountPath":"/etc/ssl/airflow","name":"s3-ca-volume","readOnly":true,"recursiveReadOnly":"Disabled"},{"mountPath":"/var/run/secrets/kubernetes.io/serviceaccount","name":"kube-api-access-xlpbx","readOnly":true,"recursiveReadOnly":"Disabled"}]}][root@fcsitgateway ENV-Microservice]# kubectl get pod airflow-api-server-7c664f7745-74fdl \
-n backend \
-o jsonpath='{.spec.initContainers[*].name}'
wait-for-airflow-migrations[root@fcsitkubectl logs airflow-api-server-7c664f7745-74fdl \i-server-7c664f7745-74fdl \
-n backend \
-c wait-for-airflow-migrations
Error from server (BadRequest): container "wait-for-airflow-migrations" in pod "airflow-api-server-7c664f7745-74fdl" is waiting to start: PodInitializing
[root@fcsitgateway ENV-Microservice]#




