[root@fcppjump PRE-PROD-Microservices]# k get cm config-redis -n backend -o yaml
apiVersion: v1
data:
  REDIS_HOST: redis-service
  REDIS_PORT: "6379"
kind: ConfigMap
metadata:
  creationTimestamp: "2026-08-18T05:52:19Z"
  name: config-redis
  namespace: backend
  resourceVersion: "82187192"
  uid: 93f8f14e-029b-44ff-bff4-05f77e8c247e
[root@fcppjump PRE-PROD-Microservices]# k get deploy -n backend -o yaml | grep -n -B 8 -A 8 'config-redis'
1-apiVersion: v1
2-items:
3-- apiVersion: apps/v1
4-  kind: Deployment
5-  metadata:
6-    annotations:
7-      deployment.kubernetes.io/revision: "2"
8-      kubectl.kubernetes.io/last-applied-configuration: |
9:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"analytics-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"analytics-backend"}},"template":{"metadata":{"labels":{"app":"analytics-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-druid"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}},{"secretRef":{"name":"secret-druid"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/analytics-service:preprod-01","imagePullPolicy":"Always","name":"analytics-container","ports":[{"containerPort":9020}],"resources":{"limits":{"cpu":"4000m","memory":"10Gi"},"requests":{"cpu":"2000m","memory":"8Gi"}}}]}}}}
10-    creationTimestamp: "2026-08-18T11:16:11Z"
11-    generation: 2
12-    name: analytics-deployment
13-    namespace: backend
14-    resourceVersion: "120245914"
15-    uid: 44495513-40d6-4e76-acbb-53b3e3124e05
16-  spec:
17-    progressDeadlineSeconds: 600
--
36-        containers:
37-        - env:
38-          - name: SPRING_PROFILES_ACTIVE
39-            value: preprod
40-          envFrom:
41-          - configMapRef:
42-              name: config-oracle
43-          - configMapRef:
44:              name: config-redis
45-          - configMapRef:
46-              name: config-druid
47-          - secretRef:
48-              name: jwt-secret
49-          - secretRef:
50-              name: oracle-secret
51-          - secretRef:
52-              name: secret-druid
--
90-    replicas: 1
91-    updatedReplicas: 1
92-- apiVersion: apps/v1
93-  kind: Deployment
94-  metadata:
95-    annotations:
96-      deployment.kubernetes.io/revision: "1"
97-      kubectl.kubernetes.io/last-applied-configuration: |
98:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"common-master-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"common-master-backend"}},"template":{"metadata":{"labels":{"app":"common-master-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/common-master-service:preprod-01","imagePullPolicy":"Always","name":"common-master-container","ports":[{"containerPort":2000}]}]}}}}
99-    creationTimestamp: "2026-08-18T11:16:11Z"
100-    generation: 1
101-    name: common-master-deployment
102-    namespace: backend
103-    resourceVersion: "120245563"
104-    uid: 7de6022f-2e6d-4b18-b176-e492d895db52
105-  spec:
106-    progressDeadlineSeconds: 600
--
123-        containers:
124-        - env:
125-          - name: SPRING_PROFILES_ACTIVE
126-            value: preprod
127-          envFrom:
128-          - configMapRef:
129-              name: config-oracle
130-          - configMapRef:
131:              name: config-redis
132-          - secretRef:
133-              name: jwt-secret
134-          - secretRef:
135-              name: oracle-secret
136-          image: h06vksharbor.corp.ad.sbi/cbops/common-master-service:preprod-01
137-          imagePullPolicy: Always
138-          name: common-master-container
139-          ports:
--
167-    replicas: 1
168-    updatedReplicas: 1
169-- apiVersion: apps/v1
170-  kind: Deployment
171-  metadata:
172-    annotations:
173-      deployment.kubernetes.io/revision: "2"
174-      kubectl.kubernetes.io/last-applied-configuration: |
175:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"common-request-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"common-request-backend"}},"template":{"metadata":{"labels":{"app":"common-request-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-kafka"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/common-request-service:preprod-01","imagePullPolicy":"Always","name":"common-request-container","ports":[{"containerPort":9000}]}]}}}}
176-    creationTimestamp: "2026-08-18T11:16:12Z"
177-    generation: 2
178-    name: common-request-deployment
179-    namespace: backend
180-    resourceVersion: "121717880"
181-    uid: 0bbd0ce0-dec4-4618-b18c-c361ee666406
182-  spec:
183-    progressDeadlineSeconds: 600
--
202-        containers:
203-        - env:
204-          - name: SPRING_PROFILES_ACTIVE
205-            value: preprod
206-          envFrom:
207-          - configMapRef:
208-              name: config-oracle
209-          - configMapRef:
210:              name: config-redis
211-          - configMapRef:
212-              name: config-kafka
213-          - secretRef:
214-              name: kafka-aes-secret
215-          - secretRef:
216-              name: rsa-private-secret
217-          - secretRef:
218-              name: rsa-public-secret
--
255-    replicas: 1
256-    updatedReplicas: 1
257-- apiVersion: apps/v1
258-  kind: Deployment
259-  metadata:
260-    annotations:
261-      deployment.kubernetes.io/revision: "1"
262-      kubectl.kubernetes.io/last-applied-configuration: |
263:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"dashboard-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"dashboard-backend"}},"template":{"metadata":{"labels":{"app":"dashboard-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/dashboard-service:preprod-01","imagePullPolicy":"Always","name":"dashboard-container","ports":[{"containerPort":9015}]}]}}}}
264-    creationTimestamp: "2026-08-18T11:16:12Z"
265-    generation: 1
266-    name: dashboard-deployment
267-    namespace: backend
268-    resourceVersion: "120245878"
269-    uid: d1cd55c8-58d6-402e-b45d-31fc22f42f0e
270-  spec:
271-    progressDeadlineSeconds: 600
--
288-        containers:
289-        - env:
290-          - name: SPRING_PROFILES_ACTIVE
291-            value: preprod
292-          envFrom:
293-          - configMapRef:
294-              name: config-oracle
295-          - configMapRef:
296:              name: config-redis
297-          - secretRef:
298-              name: jwt-secret
299-          - secretRef:
300-              name: oracle-secret
301-          image: h06vksharbor.corp.ad.sbi/cbops/dashboard-service:preprod-01
302-          imagePullPolicy: Always
303-          name: dashboard-container
304-          ports:
--
425-    replicas: 1
426-    updatedReplicas: 1
427-- apiVersion: apps/v1
428-  kind: Deployment
429-  metadata:
430-    annotations:
431-      deployment.kubernetes.io/revision: "1"
432-      kubectl.kubernetes.io/last-applied-configuration: |
433:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"enquiry-service-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"enquiry-service-backend"}},"template":{"metadata":{"labels":{"app":"enquiry-service-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/enquiry-service:preprod-01","imagePullPolicy":"Always","name":"enquiry-service-container","ports":[{"containerPort":4001}]}]}}}}
434-    creationTimestamp: "2026-08-18T11:16:12Z"
435-    generation: 1
436-    name: enquiry-service-deployment
437-    namespace: backend
438-    resourceVersion: "120245821"
439-    uid: bc8d08f5-4703-4c7a-ad67-3ac47b06a435
440-  spec:
441-    progressDeadlineSeconds: 600
--
458-        containers:
459-        - env:
460-          - name: SPRING_PROFILES_ACTIVE
461-            value: preprod
462-          envFrom:
463-          - configMapRef:
464-              name: config-oracle
465-          - configMapRef:
466:              name: config-redis
467-          - secretRef:
468-              name: jwt-secret
469-          - secretRef:
470-              name: oracle-secret
471-          image: h06vksharbor.corp.ad.sbi/cbops/enquiry-service:preprod-01
472-          imagePullPolicy: Always
473-          name: enquiry-service-container
474-          ports:
--
503-    replicas: 1
504-    updatedReplicas: 1
505-- apiVersion: apps/v1
506-  kind: Deployment
507-  metadata:
508-    annotations:
509-      deployment.kubernetes.io/revision: "7"
510-      kubectl.kubernetes.io/last-applied-configuration: |
511:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"login-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"login-backend"}},"template":{"metadata":{"labels":{"app":"login-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-ldap"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-kafka"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"oracle-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"secret-ldap"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/login-service:UAT25","imagePullPolicy":"Always","name":"login-backend-container","ports":[{"containerPort":8085}],"volumeMounts":[{"mountPath":"/etc/fincore/secrets","name":"truststore-volume","readOnly":true}]}],"hostAliases":[{"hostnames":["uatrootdc1.uatad.sbi"],"ip":"10.189.42.83"}],"volumes":[{"name":"truststore-volume","secret":{"items":[{"key":"ad-truststore.jks","path":"ad-truststore.jks"}],"secretName":"ldap-truststore-file"}}]}}}}
512-    creationTimestamp: "2026-08-18T11:16:12Z"
513-    generation: 7
514-    name: login-deployment
515-    namespace: backend
516-    resourceVersion: "120245791"
517-    uid: 3466c4ef-5d94-4e47-a885-129b043e5363
518-  spec:
519-    progressDeadlineSeconds: 600
--
540-          - name: SPRING_PROFILES_ACTIVE
541-            value: preprod
542-          envFrom:
543-          - configMapRef:
544-              name: config-oracle
545-          - configMapRef:
546-              name: config-ldap
547-          - configMapRef:
548:              name: config-redis
549-          - configMapRef:
550-              name: config-kafka
551-          - secretRef:
552-              name: kafka-aes-secret
553-          - secretRef:
554-              name: rsa-private-secret
555-          - secretRef:
556-              name: rsa-public-secret
--
610-    replicas: 1
611-    updatedReplicas: 1
612-- apiVersion: apps/v1
613-  kind: Deployment
614-  metadata:
615-    annotations:
616-      deployment.kubernetes.io/revision: "8"
617-      kubectl.kubernetes.io/last-applied-configuration: |
618:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"notification-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"notification-backend"}},"template":{"metadata":{"labels":{"app":"notification-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"uat"},{"name":"SPRING_KAFKA_CONSUMER_AUTO_OFFSET_RESET","value":"earliest"},{"name":"SPRING_KAFKA_CONSUMER_GROUP_ID","value":"notification-service-group"},{"name":"SPRING_JPA_HIBERNATE_DDL_AUTO","value":"update"}],"envFrom":[{"configMapRef":{"name":"config-postgres"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-kafka"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"secret-postgres"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/notification-service:PRE-PROD-02","imagePullPolicy":"Always","name":"notification-container","ports":[{"containerPort":9010}]}]}}}}
619-    creationTimestamp: "2026-11-26T12:38:35Z"
620-    generation: 8
621-    name: notification-deployment
622-    namespace: backend
623-    resourceVersion: "121729010"
624-    uid: 150ee3d6-c369-4e17-8917-e696462a9ed7
625-  spec:
626-    progressDeadlineSeconds: 600
--
651-          - name: SPRING_KAFKA_CONSUMER_GROUP_ID
652-            value: notification-service-group
653-          - name: SPRING_JPA_HIBERNATE_DDL_AUTO
654-            value: update
655-          envFrom:
656-          - configMapRef:
657-              name: config-postgres
658-          - configMapRef:
659:              name: config-redis
660-          - configMapRef:
661-              name: config-kafka
662-          - secretRef:
663-              name: kafka-aes-secret
664-          - secretRef:
665-              name: rsa-private-secret
666-          - secretRef:
667-              name: rsa-public-secret
--
703-    replicas: 1
704-    updatedReplicas: 1
705-- apiVersion: apps/v1
706-  kind: Deployment
707-  metadata:
708-    annotations:
709-      deployment.kubernetes.io/revision: "5"
710-      kubectl.kubernetes.io/last-applied-configuration: |
711:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"process-status-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"process-status-backend"}},"template":{"metadata":{"labels":{"app":"process-status-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-airflow"}},{"configMapRef":{"name":"config-kafka"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-sftp"}},{"secretRef":{"name":"airflow-secret"}},{"secretRef":{"name":"oracle-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"secret-sftp"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/process-status-service:preprod-01","imagePullPolicy":"Always","name":"process-status-container","ports":[{"containerPort":3000}]}]}}}}
712-    creationTimestamp: "2026-08-18T11:16:13Z"
713-    generation: 5
714-    name: process-status-deployment
715-    namespace: backend
716-    resourceVersion: "121666283"
717-    uid: 34473813-2072-4304-a153-0d0dad75c0b7
718-  spec:
719-    progressDeadlineSeconds: 600
--
742-          envFrom:
743-          - configMapRef:
744-              name: config-oracle
745-          - configMapRef:
746-              name: config-airflow
747-          - configMapRef:
748-              name: config-kafka
749-          - configMapRef:
750:              name: config-redis
751-          - configMapRef:
752-              name: config-sftp
753-          - secretRef:
754-              name: airflow-secret
755-          - secretRef:
756-              name: oracle-secret
757-          - secretRef:
758-              name: jwt-secret
--
866-    replicas: 1
867-    updatedReplicas: 1
868-- apiVersion: apps/v1
869-  kind: Deployment
870-  metadata:
871-    annotations:
872-      deployment.kubernetes.io/revision: "2"
873-      kubectl.kubernetes.io/last-applied-configuration: |
874:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"report-builder-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"report-builder-app"}},"template":{"metadata":{"labels":{"app":"report-builder-app"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-kafka"}},{"configMapRef":{"name":"config-hdfs"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/report-builder-service:preprod-01","imagePullPolicy":"Always","name":"report-builder-container","ports":[{"containerPort":8091}]}]}}}}
875-    creationTimestamp: "2026-08-18T11:16:13Z"
876-    generation: 2
877-    name: report-builder-deployment
878-    namespace: backend
879-    resourceVersion: "121666343"
880-    uid: 764fa3c5-dca5-4711-b03c-18bc99829440
881-  spec:
882-    progressDeadlineSeconds: 600
--
901-        containers:
902-        - env:
903-          - name: SPRING_PROFILES_ACTIVE
904-            value: preprod
905-          envFrom:
906-          - configMapRef:
907-              name: config-oracle
908-          - configMapRef:
909:              name: config-redis
910-          - configMapRef:
911-              name: config-kafka
912-          - configMapRef:
913-              name: config-hdfs
914-          - secretRef:
915-              name: kafka-aes-secret
916-          - secretRef:
917-              name: rsa-private-secret
--
956-    replicas: 1
957-    updatedReplicas: 1
958-- apiVersion: apps/v1
959-  kind: Deployment
960-  metadata:
961-    annotations:
962-      deployment.kubernetes.io/revision: "3"
963-      kubectl.kubernetes.io/last-applied-configuration: |
964:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"report-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"report-backend"}},"template":{"metadata":{"labels":{"app":"report-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"},{"name":"GLIF_REPORTS_BASE_PATH","value":"/reports"},{"name":"NOTIFICATION_PROGRESS_TOPIC","value":"notifications:progress"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-hdfs"}},{"configMapRef":{"name":"config-kafka"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/report-service:preprod-01","imagePullPolicy":"Always","name":"report-container","ports":[{"containerPort":9005}]}]}}}}
965-    creationTimestamp: "2026-08-18T11:16:14Z"
966-    generation: 3
967-    name: report-deployment
968-    namespace: backend
969-    resourceVersion: "122026114"
970-    uid: 3a5f3177-0729-4ee1-a17d-ce49484efa3f
971-  spec:
972-    progressDeadlineSeconds: 600
--
995-          - name: GLIF_REPORTS_BASE_PATH
996-            value: /reports
997-          - name: NOTIFICATION_PROGRESS_TOPIC
998-            value: notifications:progress
999-          envFrom:
1000-          - configMapRef:
1001-              name: config-oracle
1002-          - configMapRef:
1003:              name: config-redis
1004-          - configMapRef:
1005-              name: config-hdfs
1006-          - configMapRef:
1007-              name: config-kafka
1008-          - secretRef:
1009-              name: kafka-aes-secret
1010-          - secretRef:
1011-              name: rsa-private-secret
--
1049-    replicas: 1
1050-    updatedReplicas: 1
1051-- apiVersion: apps/v1
1052-  kind: Deployment
1053-  metadata:
1054-    annotations:
1055-      deployment.kubernetes.io/revision: "1"
1056-      kubectl.kubernetes.io/last-applied-configuration: |
1057:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"template-config-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"template-app"}},"template":{"metadata":{"labels":{"app":"template-app"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/template-config-service:preprod-01","imagePullPolicy":"Always","name":"template-config-container","ports":[{"containerPort":8090}]}]}}}}
1058-    creationTimestamp: "2026-08-18T11:16:14Z"
1059-    generation: 1
1060-    name: template-config-deployment
1061-    namespace: backend
1062-    resourceVersion: "120245804"
1063-    uid: 92542fb2-0601-493c-8bc0-db4e7beb866f
1064-  spec:
1065-    progressDeadlineSeconds: 600
--
1082-        containers:
1083-        - env:
1084-          - name: SPRING_PROFILES_ACTIVE
1085-            value: preprod
1086-          envFrom:
1087-          - configMapRef:
1088-              name: config-oracle
1089-          - configMapRef:
1090:              name: config-redis
1091-          - secretRef:
1092-              name: oracle-secret
1093-          image: h06vksharbor.corp.ad.sbi/cbops/template-config-service:preprod-01
1094-          imagePullPolicy: Always
1095-          name: template-config-container
1096-          ports:
1097-          - containerPort: 8090
1098-            protocol: TCP
--
1125-    replicas: 1
1126-    updatedReplicas: 1
1127-- apiVersion: apps/v1
1128-  kind: Deployment
1129-  metadata:
1130-    annotations:
1131-      deployment.kubernetes.io/revision: "1"
1132-      kubectl.kubernetes.io/last-applied-configuration: |
1133:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"transactions-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"transactions-backend"}},"template":{"metadata":{"labels":{"app":"transactions-backend"}},"spec":{"containers":[{"env":[{"name":"GLIF_REPORTS_BASE_PATH","value":"/reports"},{"name":"NOTIFICATION_PROGRESS_TOPIC","value":"notifications:progress"},{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-hdfs"}},{"secretRef":{"name":"jwt-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/transactions-service:preprod-01","imagePullPolicy":"Always","name":"transactions-container","ports":[{"containerPort":4000}]}]}}}}
1134-    creationTimestamp: "2026-08-18T11:16:14Z"
1135-    generation: 1
1136-    name: transactions-deployment
1137-    namespace: backend
1138-    resourceVersion: "120245757"
1139-    uid: d6842aeb-083a-4c4d-981c-1a2b8ad55833
1140-  spec:
1141-    progressDeadlineSeconds: 600
--
1162-          - name: NOTIFICATION_PROGRESS_TOPIC
1163-            value: notifications:progress
1164-          - name: SPRING_PROFILES_ACTIVE
1165-            value: preprod
1166-          envFrom:
1167-          - configMapRef:
1168-              name: config-oracle
1169-          - configMapRef:
1170:              name: config-redis
1171-          - configMapRef:
1172-              name: config-hdfs
1173-          - secretRef:
1174-              name: jwt-secret
1175-          image: h06vksharbor.corp.ad.sbi/cbops/transactions-service:preprod-01
1176-          imagePullPolicy: Always
1177-          name: transactions-container
1178-          ports:
--
1206-    replicas: 1
1207-    updatedReplicas: 1
1208-- apiVersion: apps/v1
1209-  kind: Deployment
1210-  metadata:
1211-    annotations:
1212-      deployment.kubernetes.io/revision: "4"
1213-      kubectl.kubernetes.io/last-applied-configuration: |
1214:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"user-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"user-backend"}},"template":{"metadata":{"labels":{"app":"user-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_KAFKA_CONSUMER_GROUP_ID","value":"rbac-cache-group"},{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"},{"name":"JAVA_TOOL_OPTIONS","value":"-Djava.net.preferIPv4stack=true -Djavax.net.debug=ssl:handshake"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"configMapRef":{"name":"config-kafka"}},{"configMapRef":{"name":"config-ldap"}},{"secretRef":{"name":"oracle-secret"}},{"secretRef":{"name":"kafka-aes-secret"}},{"secretRef":{"name":"rsa-private-secret"}},{"secretRef":{"name":"rsa-public-secret"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"secret-ldap"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/user-service:preprod-01","imagePullPolicy":"Always","name":"user-container","ports":[{"containerPort":8087}],"volumeMounts":[{"mountPath":"/etc/fincore/secrets","name":"truststore-volume","readOnly":true}]}],"hostAliases":[{"hostnames":["uatrootdc1.uatad.sbi"],"ip":"10.189.42.83"}],"volumes":[{"name":"truststore-volume","secret":{"items":[{"key":"ad-truststore.jks","path":"ad-truststore.jks"}],"secretName":"ldap-truststore-file"}}]}}}}
1215-    creationTimestamp: "2026-08-18T11:16:14Z"
1216-    generation: 4
1217-    name: user-deployment
1218-    namespace: backend
1219-    resourceVersion: "121666286"
1220-    uid: fcf0caab-161a-487d-a68d-4359265e0ae0
1221-  spec:
1222-    progressDeadlineSeconds: 600
--
1245-          - name: SPRING_PROFILES_ACTIVE
1246-            value: preprod
1247-          - name: JAVA_TOOL_OPTIONS
1248-            value: -Djava.net.preferIPv4stack=true -Djavax.net.debug=ssl:handshake
1249-          envFrom:
1250-          - configMapRef:
1251-              name: config-oracle
1252-          - configMapRef:
1253:              name: config-redis
1254-          - configMapRef:
1255-              name: config-kafka
1256-          - configMapRef:
1257-              name: config-ldap
1258-          - secretRef:
1259-              name: oracle-secret
1260-          - secretRef:
1261-              name: kafka-aes-secret
--
1317-    replicas: 1
1318-    updatedReplicas: 1
1319-- apiVersion: apps/v1
1320-  kind: Deployment
1321-  metadata:
1322-    annotations:
1323-      deployment.kubernetes.io/revision: "1"
1324-      kubectl.kubernetes.io/last-applied-configuration: |
1325:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"voucher-enquiry-service-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"voucher-enquiry-service-backend"}},"template":{"metadata":{"labels":{"app":"voucher-enquiry-service-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"secretRef":{"name":"oracle-secret"}},{"secretRef":{"name":"jwt-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/voucher-enquiry-service:preprod-01","imagePullPolicy":"Always","name":"voucher-enquiry-service-container","ports":[{"containerPort":9025}]}]}}}}
1326-    creationTimestamp: "2026-08-18T11:16:14Z"
1327-    generation: 1
1328-    name: voucher-enquiry-service-deployment
1329-    namespace: backend
1330-    resourceVersion: "120245890"
1331-    uid: 0e98688e-bfd5-4d75-aacd-ab1545dca6ff
1332-  spec:
1333-    progressDeadlineSeconds: 600
--
1350-        containers:
1351-        - env:
1352-          - name: SPRING_PROFILES_ACTIVE
1353-            value: preprod
1354-          envFrom:
1355-          - configMapRef:
1356-              name: config-oracle
1357-          - configMapRef:
1358:              name: config-redis
1359-          - secretRef:
1360-              name: oracle-secret
1361-          - secretRef:
1362-              name: jwt-secret
1363-          image: h06vksharbor.corp.ad.sbi/cbops/voucher-enquiry-service:preprod-01
1364-          imagePullPolicy: Always
1365-          name: voucher-enquiry-service-container
1366-          ports:
--
1395-    replicas: 1
1396-    updatedReplicas: 1
1397-- apiVersion: apps/v1
1398-  kind: Deployment
1399-  metadata:
1400-    annotations:
1401-      deployment.kubernetes.io/revision: "3"
1402-      kubectl.kubernetes.io/last-applied-configuration: |
1403:        {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"name":"voucher-service-deployment","namespace":"backend"},"spec":{"replicas":1,"selector":{"matchLabels":{"app":"voucher-service-backend"}},"template":{"metadata":{"labels":{"app":"voucher-service-backend"}},"spec":{"containers":[{"env":[{"name":"SPRING_PROFILES_ACTIVE","value":"preprod"}],"envFrom":[{"configMapRef":{"name":"config-oracle"}},{"configMapRef":{"name":"config-redis"}},{"secretRef":{"name":"jwt-secret"}},{"secretRef":{"name":"oracle-secret"}}],"image":"h06vksharbor.corp.ad.sbi/cbops/voucher-service:preprod-01","imagePullPolicy":"Always","name":"voucher-service-container","ports":[{"containerPort":9999}]}]}}}}
1404-    creationTimestamp: "2026-08-18T11:16:15Z"
1405-    generation: 3
1406-    name: voucher-service-deployment
1407-    namespace: backend
1408-    resourceVersion: "121666342"
1409-    uid: c1a80208-24da-4856-8af9-cbe86442a218
1410-  spec:
1411-    progressDeadlineSeconds: 600
--
1430-        containers:
1431-        - env:
1432-          - name: SPRING_PROFILES_ACTIVE
1433-            value: preprod
1434-          envFrom:
1435-          - configMapRef:
1436-              name: config-oracle
1437-          - configMapRef:
1438:              name: config-redis
1439-          - secretRef:
1440-              name: jwt-secret
1441-          - secretRef:
1442-              name: oracle-secret
1443-          image: h06vksharbor.corp.ad.sbi/cbops/voucher-service:preprod-01
1444-          imagePullPolicy: Always
1445-          name: voucher-service-container
1446-          ports:
[root@fcppjump PRE-PROD-Microservices]# k get svc redis-service -n backend -o yaml
apiVersion: v1
kind: Service
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","kind":"Service","metadata":{"annotations":{},"name":"redis-service","namespace":"backend"},"spec":{"ports":[{"port":6379,"protocol":"TCP","targetPort":6379}],"selector":{"app":"redis-server"},"type":"ClusterIP"}}
  creationTimestamp: "2026-06-22T07:17:56Z"
  name: redis-service
  namespace: backend
  resourceVersion: "60914968"
  uid: 3bd15453-1af8-4df6-8d27-dcf0d1b29be0
spec:
  clusterIP: 10.105.64.13
  clusterIPs:
  - 10.105.64.13
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - port: 6379
    protocol: TCP
    targetPort: 6379
  selector:
    app: redis-server
  sessionAffinity: None
  type: ClusterIP
status:
  loadBalancer: {}
[root@fcppjump PRE-PROD-Microservices]# k get endpoints redis-service -n backend -o yaml
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
apiVersion: v1
kind: Endpoints
metadata:
  annotations:
    endpoints.kubernetes.io/last-change-trigger-time: "2026-11-22T16:30:59Z"
  creationTimestamp: "2026-06-22T07:17:56Z"
  labels:
    endpoints.kubernetes.io/managed-by: endpoint-controller
  name: redis-service
  namespace: backend
  resourceVersion: "120245658"
  uid: d5607766-56da-4671-a8a5-88da4e0ed926
subsets:
- addresses:
  - ip: 192.168.1.12
    nodeName: h06vkspreprodcbopscls-node-pool-1-28vw8-qnbb2-m4vcx
    targetRef:
      kind: Pod
      name: redis-deployment-79656696b7-kjjkc
      namespace: backend
      uid: b699192d-eaff-4da3-b5b1-4690f13c1788
  ports:
  - port: 6379
    protocol: TCP
