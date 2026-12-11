[root@fcppjump PRE-PROD-Microservices]# k get deploy -n backend | grep -i login
login-deployment                     1/1     1            1           114d
[root@fcppjump PRE-PROD-Microservices]# k get pods -n backend | grep -i login
login-deployment-f7f94f647-6n5br                      1/1     Running   0          18d
[root@fcppjump PRE-PROD-Microservices]# k exec -n backend login-deployment-f7f94f647-6n5br -- printenv SPRING_PROFILES_ACTIVE
preprod
[root@fcppjump PRE-PROD-Microservices]# k exec -n backend login-deployment-f7f94f647-6n5br -- printenv REDIS_HOST
redis-service
[root@fcppjump PRE-PROD-Microservices]# k get pvc
NAME                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
debezium-pvc         Bound    pvc-b97367d4-a913-405d-a8b9-a9ca8cb34a16   5Gi        RWO            h06-vks-sp-5   <unset>                 177d
kafka-data-kafka-0   Bound    pvc-2195f6d4-59f0-4f8d-8a07-9f560116070c   100Gi      RWO            h06-vks-sp-5   <unset>                 177d
