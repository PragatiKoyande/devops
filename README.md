[root@fcprodkubjump Microservices_old]# k get hpa -n backend
NAME                       REFERENCE                                    TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
analytics-hpa              Deployment/analytics-deployment              cpu: 2%/70%    1         5         2          64d
ascii-generation-hpa       Deployment/ascii-generation-deployment       cpu: 0%/70%    2         6         2          162d
common-master-hpa          Deployment/common-master-deployment          cpu: 1%/70%    1         5         1          267d
common-request-hpa         Deployment/common-request-deployment         cpu: 3%/70%    1         3         2          267d
dashboard-hpa              Deployment/dashboard-deployment              cpu: 1%/70%    1         3         1          266d
login-hpa                  Deployment/login-deployment                  cpu: 1%/70%    1         3         1          259d
notification-hpa           Deployment/notification-deployment           cpu: 2%/70%    1         5         1          266d
nwsa-variance-hpa          Deployment/nwsa-variance-deployment          cpu: 1%/70%    1         5         1          257d
process-status-hpa         Deployment/process-status-deployment         cpu: 10%/70%   1         5         1          265d
redis-hpa                  Deployment/redis-deployment                  cpu: 4%/70%    1         3         1          276d
report-builder-hpa         Deployment/report-builder-deployment         cpu: 0%/70%    1         5         1          265d
report-hpa                 Deployment/report-deployment                 cpu: 0%/70%    1         5         1          266d
template-config-hpa        Deployment/template-config-deployment        cpu: 1%/70%    1         5         1          266d
transaction-service-hpa    Deployment/transaction-service-deployment    cpu: 1%/70%    1         5         1          191d
transactions-hpa           Deployment/transactions-deployment           cpu: 1%/70%    1         5         1          266d
transactions-service-hpa   Deployment/transactions-service-deployment   cpu: 1%/70%    1         5         1          191d
user-hpa                   Deployment/user-deployment                   cpu: 2%/70%    1         5         1          266d
[root@fcprodkubjump Microservices_old]# k get deployment -n backend
NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
airflow-api-server                2/2     2            2           251d
airflow-dag-processor             1/1     1            1           251d
airflow-scheduler                 1/1     1            1           251d
airflow-statsd                    1/1     1            1           251d
akhq                              1/1     1            1           266d
analytics-deployment              1/1     1            1           64d
ascii-generation-deployment       2/2     2            2           162d
common-master-deployment          1/1     1            1           3d4h
common-request-deployment         2/2     2            2           7d23h
debezium-server                   0/1     1            0           7d22h
login-deployment                  1/1     1            1           7d20h
notification-deployment           1/1     1            1           231d
nwsa-variance-deployment          1/1     1            1           7d3h
process-status-deployment         1/1     1            1           48d
redis-deployment                  1/1     1            1           266d
report-builder-deployment         1/1     1            1           256d
report-deployment                 1/1     1            1           7d23h
spark-operator-controller         1/1     1            1           254d
spark-operator-webhook            1/1     1            1           254d
template-config-deployment        1/1     1            1           7d23h
transactions-service-deployment   1/1     1            1           191d
user-deployment                   1/1     1            1           7d23h
