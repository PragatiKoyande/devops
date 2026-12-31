k exec -n uat-cbops1 airflow-api-server-6d4795479d-5k8rp -- /bin/sh -c 'id; command -v sh; command -v ls; command -v stat; command -v chown'



k exec -n uat-cbops1 airflow-api-server-6d4795479d-5k8rp -- /bin/bash -c 'id; command -v ls; command -v stat'



k get deployment grafana -n uat-cbops1


h06vksharbor.corp.ad.sbi/cbops/airflow/airflow-latest:v3