kubectl get pod airflow-api-server-7c664f7745-74fdl \
-n <airflow-namespace> \
-o jsonpath='{.status.initContainerStatuses}'



kubectl get pod airflow-api-server-7c664f7745-74fdl \
-n <airflow-namespace> \
-o jsonpath='{.spec.initContainers[*].name}'



kubectl logs airflow-api-server-7c664f7745-74fdl \
-n <airflow-namespace> \
-c <init-container-name>



kubectl logs airflow-api-server-7c664f7745-74fdl \
-n <airflow-namespace> \
-c <container-name>



kubectl logs airflow-api-server-7c664f7745-74fdl \
-n <airflow-namespace> \
-c <container-name> --previous
