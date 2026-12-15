[root@fcsitgateway ~]# k get svc redis-service -n backend -o wide
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE    SELECTOR
redis-service   ClusterIP   10.101.80.22   <none>        6379/TCP   123d   app=redis-server
[root@fcsitgateway ~]# k get endpoints redis-service -n backend -o wide
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME            ENDPOINTS           AGE
redis-service   192.168.2.24:6379   123d
[root@fcsitgateway ~]# k get pods -n backend -o wide | grep -i redis
airflow-redis-0                                       0/1     Pending    0          112d    <none>         <none>                                            <none>           <none>
redis-deployment-79656696b7-rtbmd                     1/1     Running    0          22d     192.168.2.24   h06vkssitcbopscls-node-pool-1-2nb6d-qhtlx-shm8l   <none>           <none>
[root@fcsitgateway ~]# k exec -it voucher-enquiry-service-deployment-597b6cd94b-n5fhh -n backend -- sh
/ # nc -vz redis-service 6379
redis-service (10.101.80.22:6379) open
/ # ^C

/ # exit
command terminated with exit code 130
[root@fcsitgateway ~]# k exec -it voucher-enquiry-service-deployment-597b6cd94b-n5fhh -n backend -- printenv | grep -i SPRING
SPRING_DATASOURCE_DRIVER_CLASS_NAME=oracle.jdbc.OracleDriver
SPRING_DATASOURCE_URL=jdbc:oracle:thin:@10.177.179.46:1523/fincorepdb1
SPRING_DATASOURCE_USERNAME=fincore
SPRING_JPA_PROPERTIES_HIBERNATE_DIALECT=org.hibernate.dialect.OracleDialect
SPRING_PROFILES_ACTIVE=st
SPRING_DATASOURCE_PASSWORD=Password#1234
