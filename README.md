
D:\pragati\HELM_LATEST_26082026>k get pods -n backend -o wide
NAME                                          READY   STATUS             RESTARTS          AGE     IP             NODE                                              NOMINATED NODE   READINESS GATES
apache-druid-5f8495d976-4455l                 2/2     Running            0                 2d23h   192.168.9.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
common-master-deployment-5d4f7fb7d6-ztd4c     1/1     Running            0                 3d      192.168.0.17   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
common-request-deployment-68fc5b7657-jdl86    1/1     Running            0                 2d23h   192.168.4.30   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
communication-deployment-5f8f9d777f-prs8z     1/1     Running            0                 2d23h   192.168.8.14   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
dashboard-deployment-856bcb4d6d-rskcv         1/1     Running            0                 2d23h   192.168.4.8    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
debezium-server-d997cb988-52mfs               0/1     CrashLoopBackOff   821 (4m29s ago)   3d      192.168.0.12   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
enquiry-deployment-857d7865cb-g8p42           1/1     Running            0                 3d      192.168.0.14   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
kafka-0                                       1/1     Running            0                 3d      192.168.0.13   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
login-deployment-84c7c944b7-hlc2j             1/1     Running            0                 2d23h   192.168.4.29   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
process-status-deployment-b79d4f8cc-sk62m     1/1     Running            0                 3d      192.168.0.2    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
redis-deployment-5679fdc97d-r2bl7             1/1     Running            0                 2d23h   192.168.8.15   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
report-builder-deployment-7b5d4fd6c-t6584     1/1     Running            0                 2d23h   192.168.8.9    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
report-deployment-748c5d5fc4-zszfw            1/1     Running            1 (3d ago)        3d      192.168.0.3    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
template-config-deployment-7cfd5f6999-dg6wc   1/1     Running            0                 2d23h   192.168.8.11   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
transactions-deployment-648bcff98c-sm9mh      1/1     Running            0                 3d      192.168.0.4    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
user-deployment-5cf9c897b8-nwwr6              1/1     Running            0                 3d      192.168.0.5    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
voucher-deployment-59dd4f496d-f4khz           1/1     Running            0                 3d      192.168.0.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
voucher-enquiry-deployment-7f9c6ff855-jbg4s   1/1     Running            0                 3d      192.168.0.21   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>

D:\pragati\HELM_LATEST_26082026>k get pods -n backend -o jsonpath="{range .items[*]}{.metadata.name}{': '}{range .spec.containers[*]}{.image}{' '}{end}{'\n'}{end}"
apache-druid-5f8495d976-4455l: h06vksharbor.corp.ad.sbi/cbops/druid:v1 h06vksharbor.corp.ad.sbi/cbops/react-service:DEVH-17
common-master-deployment-5d4f7fb7d6-ztd4c: h06vksharbor.corp.ad.sbi/cbops/common-master-service:HDEV-06
common-request-deployment-68fc5b7657-jdl86: h06vksharbor.corp.ad.sbi/cbops/common-request-service:HDEV-03
communication-deployment-5f8f9d777f-prs8z: h06vksharbor.corp.ad.sbi/cbops/communication-service:HDEV-06
dashboard-deployment-856bcb4d6d-rskcv: h06vksharbor.corp.ad.sbi/cbops/dashboard-service:HDEV-08
debezium-server-d997cb988-52mfs: h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
enquiry-deployment-857d7865cb-g8p42: h06vksharbor.corp.ad.sbi/cbops/enquiry-service:HDEV-02
kafka-0: h06vksharbor.corp.ad.sbi/cbops/cp-kafka:v1
login-deployment-84c7c944b7-hlc2j: h06vksharbor.corp.ad.sbi/cbops/login-service:HDEV-09
process-status-deployment-b79d4f8cc-sk62m: h06vksharbor.corp.ad.sbi/cbops/process-status-service:HDEV-03
redis-deployment-5679fdc97d-r2bl7: h06vksharbor.corp.ad.sbi/cbops/redis-server:latest
report-builder-deployment-7b5d4fd6c-t6584: h06vksharbor.corp.ad.sbi/cbops/report-builder-service:HDEV-01
report-deployment-748c5d5fc4-zszfw: h06vksharbor.corp.ad.sbi/cbops/report-service:HDEV-02
template-config-deployment-7cfd5f6999-dg6wc: h06vksharbor.corp.ad.sbi/cbops/template-config-service:HDEV-03
transactions-deployment-648bcff98c-sm9mh: h06vksharbor.corp.ad.sbi/cbops/transactions-service:HDEV-03
user-deployment-5cf9c897b8-nwwr6: h06vksharbor.corp.ad.sbi/cbops/user-service:HDEV-07
voucher-deployment-59dd4f496d-f4khz: h06vksharbor.corp.ad.sbi/cbops/voucher-service:HDEV-04
voucher-enquiry-deployment-7f9c6ff855-jbg4s: h06vksharbor.corp.ad.sbi/cbops/voucher-enquiry-service:UAT06
