[root@fcppjump PRE-PROD-Microservices]# k get deploy -A -o yaml | grep -n -B 5 -A 5 'name: config-redis'
217-            value: preprod
218-          envFrom:
219-          - configMapRef:
220-              name: config-oracle
221-          - configMapRef:
222:              name: config-redis
223-          - configMapRef:
224-              name: config-druid
225-          - secretRef:
226-              name: jwt-secret
227-          - secretRef:
--
304-            value: preprod
305-          envFrom:
306-          - configMapRef:
307-              name: config-oracle
308-          - configMapRef:
309:              name: config-redis
310-          - secretRef:
311-              name: jwt-secret
312-          - secretRef:
313-              name: oracle-secret
314-          image: h06vksharbor.corp.ad.sbi/cbops/common-master-service:preprod-01
--
383-            value: preprod
384-          envFrom:
385-          - configMapRef:
386-              name: config-oracle
387-          - configMapRef:
388:              name: config-redis
389-          - configMapRef:
390-              name: config-kafka
391-          - secretRef:
392-              name: kafka-aes-secret
393-          - secretRef:
--
469-            value: preprod
470-          envFrom:
471-          - configMapRef:
472-              name: config-oracle
473-          - configMapRef:
474:              name: config-redis
475-          - secretRef:
476-              name: jwt-secret
477-          - secretRef:
478-              name: oracle-secret
479-          image: h06vksharbor.corp.ad.sbi/cbops/dashboard-service:preprod-01
--
639-            value: preprod
640-          envFrom:
641-          - configMapRef:
642-              name: config-oracle
643-          - configMapRef:
644:              name: config-redis
645-          - secretRef:
646-              name: jwt-secret
647-          - secretRef:
648-              name: oracle-secret
649-          image: h06vksharbor.corp.ad.sbi/cbops/enquiry-service:preprod-01
--
721-          - configMapRef:
722-              name: config-oracle
723-          - configMapRef:
724-              name: config-ldap
725-          - configMapRef:
726:              name: config-redis
727-          - configMapRef:
728-              name: config-kafka
729-          - secretRef:
730-              name: kafka-aes-secret
731-          - secretRef:
--
832-            value: update
833-          envFrom:
834-          - configMapRef:
835-              name: config-postgres
836-          - configMapRef:
837:              name: config-redis
838-          - configMapRef:
839-              name: config-kafka
840-          - secretRef:
841-              name: kafka-aes-secret
842-          - secretRef:
--
923-          - configMapRef:
924-              name: config-airflow
925-          - configMapRef:
926-              name: config-kafka
927-          - configMapRef:
928:              name: config-redis
929-          - configMapRef:
930-              name: config-sftp
931-          - secretRef:
932-              name: airflow-secret
933-          - secretRef:
--
1082-            value: preprod
1083-          envFrom:
1084-          - configMapRef:
1085-              name: config-oracle
1086-          - configMapRef:
1087:              name: config-redis
1088-          - configMapRef:
1089-              name: config-kafka
1090-          - configMapRef:
1091-              name: config-hdfs
1092-          - secretRef:
--
1176-            value: notifications:progress
1177-          envFrom:
1178-          - configMapRef:
1179-              name: config-oracle
1180-          - configMapRef:
1181:              name: config-redis
1182-          - configMapRef:
1183-              name: config-hdfs
1184-          - configMapRef:
1185-              name: config-kafka
1186-          - secretRef:
--
1263-            value: preprod
1264-          envFrom:
1265-          - configMapRef:
1266-              name: config-oracle
1267-          - configMapRef:
1268:              name: config-redis
1269-          - secretRef:
1270-              name: oracle-secret
1271-          image: h06vksharbor.corp.ad.sbi/cbops/template-config-service:preprod-01
1272-          imagePullPolicy: Always
1273-          name: template-config-container
--
1343-            value: preprod
1344-          envFrom:
1345-          - configMapRef:
1346-              name: config-oracle
1347-          - configMapRef:
1348:              name: config-redis
1349-          - configMapRef:
1350-              name: config-hdfs
1351-          - secretRef:
1352-              name: jwt-secret
1353-          image: h06vksharbor.corp.ad.sbi/cbops/transactions-service:preprod-01
--
1426-            value: -Djava.net.preferIPv4stack=true -Djavax.net.debug=ssl:handshake
1427-          envFrom:
1428-          - configMapRef:
1429-              name: config-oracle
1430-          - configMapRef:
1431:              name: config-redis
1432-          - configMapRef:
1433-              name: config-kafka
1434-          - configMapRef:
1435-              name: config-ldap
1436-          - secretRef:
--
1531-            value: preprod
1532-          envFrom:
1533-          - configMapRef:
1534-              name: config-oracle
1535-          - configMapRef:
1536:              name: config-redis
1537-          - secretRef:
1538-              name: oracle-secret
1539-          - secretRef:
1540-              name: jwt-secret
1541-          image: h06vksharbor.corp.ad.sbi/cbops/voucher-enquiry-service:preprod-01
--
1611-            value: preprod
1612-          envFrom:
1613-          - configMapRef:
1614-              name: config-oracle
1615-          - configMapRef:
1616:              name: config-redis
1617-          - secretRef:
1618-              name: jwt-secret
1619-          - secretRef:
1620-              name: oracle-secret
1621-          image: h06vksharbor.corp.ad.sbi/cbops/voucher-service:preprod-01
[root@fcppjump PRE-PROD-Microservices]# k get sts,ds,cronjob -A
NAMESPACE    NAME                     READY   AGE
avi-system   statefulset.apps/ako     1/1     365d
backend      statefulset.apps/kafka   1/1     177d

NAMESPACE                 NAME                                      DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
kube-system               daemonset.apps/antrea-agent               5         5         5       5            5           kubernetes.io/os=linux   365d
kube-system               daemonset.apps/kube-proxy                 5         5         5       5            5           kubernetes.io/os=linux   365d
logging                   daemonset.apps/fluent-bit                 2         0         0       0            0           <none>                   65d
tanzu-system-ingress      daemonset.apps/envoy                      2         2         2       2            2           <none>                   220d
tanzu-system-logging      daemonset.apps/fluent-bit                 5         5         5       5            5           kubernetes.io/os=linux   302d
tanzu-system-monitoring   daemonset.apps/prometheus-node-exporter   5         5         5       5            5           kubernetes.io/os=linux   220d
vmware-system-auth        daemonset.apps/guest-cluster-auth-svc     3         3         3       3            3           <none>                   365d
vmware-system-csi         daemonset.apps/vsphere-csi-node           5         5         5       5            5           kubernetes.io/os=linux   365d
[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-cli INFO keyspace
# Keyspace
db0:keys=66,expires=0,avg_ttl=0,subexpiry=0
[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-cli DBSIZE
66
