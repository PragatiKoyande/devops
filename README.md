
D:\pragati\HELM_LATEST_26082026>k get pods -A | grep -i loki
'grep' is not recognized as an internal or external command,
operable program or batch file.

D:\pragati\HELM_LATEST_26082026>k get pods -A -o wide
NAMESPACE                      NAME                                                    READY   STATUS                  RESTARTS           AGE    IP             NODE                                              NOMINATED NODE   READINESS GATES
avi-system                     ako-0                                                   2/2     Running                 13 (6d ago)        6d5h   192.168.4.19   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
avi-system                     ako-crd-operator-55579746d4-cvxcx                       1/1     Running                 0                  6d5h   192.168.8.17   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
backend                        apache-druid-5f8495d976-4455l                           2/2     Running                 0                  6d5h   192.168.9.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
backend                        common-master-deployment-5d4f7fb7d6-ztd4c               1/1     Running                 0                  6d5h   192.168.0.17   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
backend                        common-request-deployment-68fc5b7657-jdl86              1/1     Running                 0                  6d5h   192.168.4.30   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
backend                        communication-deployment-5f8f9d777f-prs8z               1/1     Running                 0                  6d5h   192.168.8.14   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
backend                        dashboard-deployment-856bcb4d6d-rskcv                   1/1     Running                 0                  6d5h   192.168.4.8    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
backend                        debezium-server-d997cb988-pr9xc                         1/1     Running                 0                  3d5h   192.168.0.30   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
backend                        enquiry-deployment-98b876554-hlwsl                      1/1     Running                 0                  2d     192.168.8.23   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
backend                        kafka-0                                                 1/1     Running                 0                  6d5h   192.168.0.13   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
backend                        login-deployment-54fd87cfcf-4c2sl                       1/1     Running                 0                  25h    192.168.8.24   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
backend                        process-status-deployment-b79d4f8cc-sk62m               1/1     Running                 0                  6d5h   192.168.0.2    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
backend                        redis-deployment-5679fdc97d-r2bl7                       1/1     Running                 0                  6d5h   192.168.8.15   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
backend                        report-builder-deployment-7b5d4fd6c-t6584               1/1     Running                 0                  6d5h   192.168.8.9    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
backend                        report-deployment-78d988cb87-zrpxp                      1/1     Running                 0                  46h    192.168.9.12   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
backend                        template-config-deployment-7cfd5f6999-dg6wc             1/1     Running                 0                  6d5h   192.168.8.11   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
backend                        transactions-deployment-648bcff98c-sm9mh                1/1     Running                 0                  6d5h   192.168.0.4    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
backend                        user-deployment-5cf9c897b8-nwwr6                        1/1     Running                 0                  6d5h   192.168.0.5    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
backend                        voucher-deployment-59dd4f496d-f4khz                     1/1     Running                 0                  6d5h   192.168.0.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
backend                        voucher-enquiry-deployment-7f9c6ff855-jbg4s             1/1     Running                 0                  6d5h   192.168.0.21   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
cbops                          airflow-api-server-6dff75fcdc-vh7th                     0/1     Init:CrashLoopBackOff   1197 (3m16s ago)   6d5h   192.168.0.7    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
cbops                          airflow-api-server-d47b546d8-stgsd                      0/1     Init:CrashLoopBackOff   1187 (116s ago)    6d5h   192.168.4.4    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          airflow-dag-processor-7bfcc7f597-rz5pp                  0/2     Init:0/1                1188 (5m55s ago)   6d5h   192.168.4.2    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          airflow-dag-processor-dcbc9954-zmx55                    0/2     Init:CrashLoopBackOff   1198 (4m40s ago)   6d5h   192.168.0.8    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
cbops                          airflow-redis-0                                         1/1     Running                 0                  6d5h   192.168.8.20   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
cbops                          airflow-scheduler-66ffcb64bf-jjmx4                      0/2     Init:CrashLoopBackOff   1197 (4m12s ago)   6d5h   192.168.0.22   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
cbops                          airflow-scheduler-cb6f545d4-d62fs                       0/2     Init:CrashLoopBackOff   1187 (3m25s ago)   6d5h   192.168.4.3    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          airflow-statsd-848cff7966-dsztx                         1/1     Running                 0                  6d5h   192.168.4.11   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          airflow-triggerer-0                                     0/2     Pending                 0                  58d    <none>         <none>
 <none>           <none>
cbops                          airflow-worker-0                                        0/2     Pending                 0                  58d    <none>         <none>
 <none>           <none>
cbops                          fn-external-api-569959769d-879tv                        1/1     Running                 1245 (7m8s ago)    6d5h   192.168.4.5    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          grafana-5776c4d7c8-rqzhl                                1/1     Running                 0                  6d5h   192.168.8.19   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
cbops                          kubernetes-dashboard-api-86896f4cd4-c4lx6               1/1     Running                 0                  6d5h   192.168.4.12   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          kubernetes-dashboard-auth-6f6f475657-pzm7m              1/1     Running                 0                  6d5h   192.168.4.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          kubernetes-dashboard-kong-6fdd448cc9-8q45v              1/1     Running                 0                  6d5h   192.168.8.13   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
cbops                          kubernetes-dashboard-metrics-scraper-5ccdc7cf4c-fz9v6   1/1     Running                 0                  6d5h   192.168.4.9    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          kubernetes-dashboard-web-779dff9c96-lrztk               1/1     Running                 0                  6d5h   192.168.4.10   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          react-deployment-7f9d9466cd-5bzh7                       1/1     Running                 0                  2d1h   192.168.9.10   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
cbops                          redis-master-0                                          0/1     ImagePullBackOff        0                  6d5h   192.168.4.31   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cbops                          redis-replicas-0                                        0/1     ImagePullBackOff        0                  6d5h   192.168.8.8    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
cbops                          spark-operator-controller-556bdf4d94-z5bhk              1/1     Running                 0                  6d5h   192.168.8.7    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
cbops                          spark-operator-webhook-788b47b5d6-5299x                 1/1     Running                 0                  6d5h   192.168.8.12   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
cbops                          spark-thrift-5d74b48447-5ft6w                           1/1     Running                 0                  6d5h   192.168.8.16   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
cbops                          utils-deployment-78f569cdc5-z7bvf                       1/1     Running                 0                  6d5h   192.168.4.15   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cert-manager                   cert-manager-775648d5c6-p4vs4                           1/1     Running                 0                  6d5h   192.168.0.9    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
cert-manager                   cert-manager-cainjector-77ddbf95c7-xddbf                1/1     Running                 0                  6d5h   192.168.4.14   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
cert-manager                   cert-manager-webhook-6688b57c9d-h6s9j                   1/1     Running                 0                  6d5h   192.168.0.10   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
kube-system                    antrea-agent-6vtwj                                      2/2     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
kube-system                    antrea-agent-8kckr                                      2/2     Running                 0                  6d5h   10.244.5.107   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
kube-system                    antrea-agent-npbsm                                      2/2     Running                 0                  6d5h   10.244.5.104   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
kube-system                    antrea-agent-pmnwr                                      2/2     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
kube-system                    antrea-agent-pwhcm                                      2/2     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    antrea-agent-w4jk8                                      2/2     Running                 0                  6d5h   10.244.5.106   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
kube-system                    antrea-agent-wcz67                                      2/2     Running                 0                  6d5h   10.244.5.105   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
kube-system                    antrea-controller-77668fd664-jhb2s                      1/1     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    coredns-65c7c5fcb4-4jb7h                                1/1     Running                 0                  6d6h   192.168.6.2    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    coredns-65c7c5fcb4-hnfb6                                1/1     Running                 0                  6d6h   192.168.6.8    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    etcd-h06vksuatcbopscls-2cchf-4wm5w                      1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
kube-system                    etcd-h06vksuatcbopscls-2cchf-75pj2                      1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
kube-system                    etcd-h06vksuatcbopscls-2cchf-9q8pz                      1/1     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    kube-apiserver-h06vksuatcbopscls-2cchf-4wm5w            1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
kube-system                    kube-apiserver-h06vksuatcbopscls-2cchf-75pj2            1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
kube-system                    kube-apiserver-h06vksuatcbopscls-2cchf-9q8pz            1/1     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    kube-controller-manager-h06vksuatcbopscls-2cchf-4wm5w   1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
kube-system                    kube-controller-manager-h06vksuatcbopscls-2cchf-75pj2   1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
kube-system                    kube-controller-manager-h06vksuatcbopscls-2cchf-9q8pz   1/1     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    kube-proxy-9vcxr                                        1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
kube-system                    kube-proxy-fjpfk                                        1/1     Running                 0                  6d5h   10.244.5.106   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
kube-system                    kube-proxy-fw99b                                        1/1     Running                 0                  6d5h   10.244.5.107   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
kube-system                    kube-proxy-lr2cl                                        1/1     Running                 0                  6d5h   10.244.5.104   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
kube-system                    kube-proxy-rwx77                                        1/1     Running                 0                  6d5h   10.244.5.105   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
kube-system                    kube-proxy-sfcmk                                        1/1     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    kube-proxy-tvd2g                                        1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
kube-system                    kube-scheduler-h06vksuatcbopscls-2cchf-4wm5w            1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
kube-system                    kube-scheduler-h06vksuatcbopscls-2cchf-75pj2            1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
kube-system                    kube-scheduler-h06vksuatcbopscls-2cchf-9q8pz            1/1     Running                 1 (6d6h ago)       6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    metrics-server-776cbf9d67-wb87p                         1/1     Running                 0                  6d6h   192.168.6.3    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
kube-system                    snapshot-controller-fd9446d-z9vjx                       1/1     Running                 1 (6d6h ago)       6d6h   192.168.6.4    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
logging                        fluent-bit-5gbjz                                        1/1     Running                 0                  6d5h   192.168.0.15   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
logging                        fluent-bit-92x7b                                        1/1     Running                 0                  6d5h   192.168.9.5    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
logging                        fluent-bit-lf78b                                        1/1     Running                 0                  6d5h   192.168.8.4    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
logging                        fluent-bit-mhwps                                        1/1     Running                 0                  6d5h   192.168.4.25   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
logging                        loki-58886b45cd-fhpdj                                   1/1     Running                 24 (6m9s ago)      6d5h   192.168.0.23   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
monitoring                     alertmanager-mon-kube-prometheus-stack-alertmanager-0   2/2     Running                 0                  6d5h   192.168.0.11   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
monitoring                     mon-grafana-5c7b998cd4-5mts7                            3/3     Running                 0                  6d5h   192.168.8.18   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
monitoring                     mon-kube-prometheus-stack-operator-78ffc979d-zbv74      1/1     Running                 0                  6d5h   192.168.9.7    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
monitoring                     mon-kube-state-metrics-56ddc8d8f6-kqn6p                 1/1     Running                 0                  6d5h   192.168.4.13   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
monitoring                     mon-prometheus-node-exporter-65czn                      1/1     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
monitoring                     mon-prometheus-node-exporter-jdjqq                      1/1     Running                 0                  6d5h   10.244.5.106   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
monitoring                     mon-prometheus-node-exporter-l4d76                      1/1     Running                 0                  6d5h   10.244.5.104   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
monitoring                     mon-prometheus-node-exporter-nqw6w                      1/1     Running                 0                  6d5h   10.244.5.107   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
monitoring                     mon-prometheus-node-exporter-qx7h6                      1/1     Running                 0                  6d5h   10.244.5.105   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
monitoring                     mon-prometheus-node-exporter-r2kvf                      1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
monitoring                     mon-prometheus-node-exporter-rszd4                      1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
monitoring                     prometheus-mon-kube-prometheus-stack-prometheus-0       2/2     Running                 0                  6d5h   192.168.4.27   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
pinniped-concierge             pinniped-concierge-cd6855f-4tkfd                        1/1     Running                 0                  6d6h   192.168.6.10   h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
pinniped-concierge             pinniped-concierge-cd6855f-kcdk9                        1/1     Running                 0                  6d6h   192.168.6.6    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
pinniped-concierge             pinniped-concierge-kube-cert-agent-9cd8fbcf4-kfzq8      1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
secretgen-controller           secretgen-controller-6658fd44f9-zzch7                   1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
tanzu-system-ingress           contour-54684dfffd-9x2qz                                1/1     Running                 0                  6d5h   192.168.9.8    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
tanzu-system-ingress           contour-54684dfffd-tz4t8                                1/1     Running                 1 (6d ago)         6d5h   192.168.4.16   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
tanzu-system-ingress           envoy-kfs8d                                             2/2     Running                 0                  6d5h   192.168.9.9    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
tanzu-system-ingress           envoy-kkq9h                                             2/2     Running                 0                  6d5h   192.168.8.3    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
tanzu-system-ingress           envoy-wdxzm                                             2/2     Running                 0                  6d5h   192.168.4.26   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
tanzu-system-ingress           envoy-zxzft                                             2/2     Running                 0                  6d5h   192.168.0.18   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
tanzu-system-logging           fluent-bit-76gvz                                        1/1     Running                 0                  6d5h   192.168.0.20   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
tanzu-system-logging           fluent-bit-9ck5t                                        1/1     Running                 0                  6d6h   192.168.3.3    h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
tanzu-system-logging           fluent-bit-bmqt6                                        1/1     Running                 0                  6d6h   192.168.6.12   h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
tanzu-system-logging           fluent-bit-dm6s6                                        1/1     Running                 0                  6d5h   192.168.4.32   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
tanzu-system-logging           fluent-bit-nsllr                                        1/1     Running                 0                  6d6h   192.168.7.2    h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
tanzu-system-logging           fluent-bit-ppvt7                                        1/1     Running                 0                  6d5h   192.168.9.3    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
tanzu-system-logging           fluent-bit-sltlf                                        1/1     Running                 0                  6d5h   192.168.8.6    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
tanzu-system-monitoring        alertmanager-65589b5557-sjh89                           0/1     ContainerCreating       0                  6d5h   <none>         h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
tanzu-system-monitoring        prometheus-kube-state-metrics-7767d7fc89-qmrgt          1/1     Running                 0                  6d5h   192.168.4.17   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
tanzu-system-monitoring        prometheus-node-exporter-8f5fm                          1/1     Running                 0                  6d5h   192.168.8.10   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
tanzu-system-monitoring        prometheus-node-exporter-c8zps                          1/1     Running                 0                  6d6h   192.168.7.3    h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
tanzu-system-monitoring        prometheus-node-exporter-nfqm6                          1/1     Running                 0                  6d5h   192.168.4.24   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
tanzu-system-monitoring        prometheus-node-exporter-rzfbb                          1/1     Running                 0                  6d6h   192.168.3.2    h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
tanzu-system-monitoring        prometheus-node-exporter-w6kx8                          1/1     Running                 0                  6d5h   192.168.0.19   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
tanzu-system-monitoring        prometheus-node-exporter-xl5xp                          1/1     Running                 0                  6d5h   192.168.9.2    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
tanzu-system-monitoring        prometheus-node-exporter-zz4jz                          1/1     Running                 0                  6d6h   192.168.6.11   h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
tanzu-system-monitoring        prometheus-pushgateway-58bc6464cb-44sqh                 1/1     Running                 0                  6d5h   192.168.8.2    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
tanzu-system-monitoring        prometheus-server-5f5d9f8956-rrn4c                      0/2     Pending                 0                  39d    <none>         <none>
 <none>           <none>
tkg-system                     kapp-controller-65b45b7599-bfccs                        2/2     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
trendmicro-system              trendmicro-admission-controller-f59958c8b-g9l6w         1/1     Running                 0                  6d5h   192.168.4.18   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
trendmicro-system              trendmicro-api-server-modifier-8xw4z                    1/1     Running                 0                  6d6h   192.168.3.4    h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
trendmicro-system              trendmicro-api-server-modifier-sfkng                    1/1     Running                 0                  6d6h   192.168.7.4    h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
trendmicro-system              trendmicro-api-server-modifier-zrd6g                    1/1     Running                 0                  6d6h   192.168.6.7    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
trendmicro-system              trendmicro-audit-log-collector-7klvf                    2/2     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
trendmicro-system              trendmicro-audit-log-collector-qfhwb                    2/2     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
trendmicro-system              trendmicro-audit-log-collector-tbcd5                    2/2     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
trendmicro-system              trendmicro-malware-scanner-d7bd56cb8-hgbt5              1/1     Running                 0                  6d5h   192.168.4.20   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
trendmicro-system              trendmicro-metacollector-5fd6956bc9-26zgp               1/1     Running                 0                  6d5h   192.168.4.21   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
trendmicro-system              trendmicro-oversight-controller-55f4f7bcb-d6gzf         1/1     Running                 0                  6d5h   192.168.4.22   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
trendmicro-system              trendmicro-policy-operator-58489b65c-2bc2n              1/1     Running                 0                  6d5h   192.168.0.24   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
trendmicro-system              trendmicro-scan-manager-7c4586c874-7cck8                1/1     Running                 0                  6d5h   192.168.4.23   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
trendmicro-system              trendmicro-scout-5bv6m                                  2/2     Running                 0                  6d5h   192.168.9.4    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
trendmicro-system              trendmicro-scout-bzlxn                                  2/2     Running                 0                  6d5h   192.168.4.28   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
trendmicro-system              trendmicro-scout-gwpmr                                  2/2     Running                 0                  6d5h   192.168.8.5    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
trendmicro-system              trendmicro-scout-jwpm5                                  2/2     Running                 0                  6d5h   192.168.0.16   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
trendmicro-system              trendmicro-workload-operator-86c8b9dcd8-g5j7v           1/1     Running                 0                  6d5h   192.168.0.25   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
vmware-system-auth             guest-cluster-auth-svc-24fj6                            1/1     Running                 0                  6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
vmware-system-auth             guest-cluster-auth-svc-4485f                            1/1     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
vmware-system-auth             guest-cluster-auth-svc-hvp9f                            1/1     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
vmware-system-cloud-provider   guest-cluster-cloud-provider-789f9db4cf-v5z7x           1/1     Running                 2 (6d6h ago)       6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
vmware-system-csi              vsphere-csi-controller-6cc96984f5-9vxpk                 7/7     Running                 2 (6d5h ago)       6d6h   192.168.6.9    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
vmware-system-csi              vsphere-csi-node-6zf28                                  3/3     Running                 0                  6d5h   10.244.5.106   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
vmware-system-csi              vsphere-csi-node-n8blx                                  3/3     Running                 0                  6d6h   10.244.5.109   h06vksuatcbopscls-2cchf-4wm5w
 <none>           <none>
vmware-system-csi              vsphere-csi-node-ps5r5                                  3/3     Running                 0                  6d5h   10.244.5.104   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
vmware-system-csi              vsphere-csi-node-r6wsk                                  3/3     Running                 1 (6d6h ago)       6d6h   10.244.5.98    h06vksuatcbopscls-2cchf-9q8pz
 <none>           <none>
vmware-system-csi              vsphere-csi-node-rd5c7                                  3/3     Running                 0                  6d5h   10.244.5.105   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
vmware-system-csi              vsphere-csi-node-sb97q                                  3/3     Running                 0                  6d6h   10.244.5.100   h06vksuatcbopscls-2cchf-75pj2
 <none>           <none>
vmware-system-csi              vsphere-csi-node-znn6j                                  3/3     Running                 0                  6d5h   10.244.5.107   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>

D:\pragati\HELM_LATEST_26082026>k get pvc -A
NAMESPACE                 NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
backend                   debezium-pvc                  Bound    pvc-b6a2575d-a8d7-4f5f-8f93-a294e56117ec   50Gi       RWO            h06-vks-sp-6   <unset>                 105d
backend                   kafka-data-kafka-0            Bound    pvc-34360a99-be86-4953-9d7d-00d5f54947e6   50Gi       RWO            h06-vks-sp-6   <unset>                 105d
cbops                     airflow-dags                  Bound    airflow-new-pv                             5Gi        RWX            h06-vks-sp-6   <unset>                 294d
cbops                     grafana-pvc                   Bound    pvc-5d8c7d99-5eb1-4f4e-a6e3-f427be31eff9   5Gi        RWO            h06-vks-sp-3   <unset>                 78d
cbops                     logs-airflow-triggerer-0      Lost     pvc-34aa3481-3d35-4ca7-8243-5d6edb028deb   0                         h06-vks-sp-3   <unset>                 253d
cbops                     logs-airflow-worker-0         Lost     pvc-a91822ec-97b8-43e5-b61a-ad9a92aa9e9f   0                         h06-vks-sp-3   <unset>                 253d
cbops                     logs-airflow-worker-1         Lost     pvc-8fc62353-980d-433a-901f-0303b72eb857   0                         h06-vks-sp-3   <unset>                 253d
cbops                     logs-airflow-worker-2         Lost     pvc-56358765-3836-47b5-82d6-40aa179e9b55   0                         h06-vks-sp-3   <unset>                 253d
cbops                     redis-airflow-pvc             Bound    redis-airflow-pv                           10Gi       RWX            h06-vks-sp-6   <unset>                 148d
cbops                     redis-data-redis-master-0     Bound    pvc-e2613a78-966b-4f46-8413-af0ca784b2ab   8Gi        RWO            h06-vks-sp-3   <unset>                 20d
cbops                     redis-data-redis-replicas-0   Bound    pvc-4b58dc46-3a3c-489c-8989-b7bd2774afba   8Gi        RWO            h06-vks-sp-3   <unset>                 20d
logging                   loki-pvc                      Bound    pvc-e9478922-e85a-4419-9291-d367e6a8e505   100Gi      RWO            h06-vks-sp-6   <unset>                 97d
tanzu-system-monitoring   alertmanager                  Bound    pvc-72040709-8d9f-4456-8207-16ac6a09245c   2Gi        RWO            h06-vks-sp-3   <unset>                 296d
tanzu-system-monitoring   prometheus-server             Lost     pvc-53ff550d-28bd-4f90-a1b3-eb329f59fab3   0                         h06-vks-sp-3   <unset>                 296d

D:\pragati\HELM_LATEST_26082026>k get nodes
NAME                                              STATUS   ROLES           AGE    VERSION
h06vksuatcbopscls-2cchf-4wm5w                     Ready    control-plane   6d6h   v1.36.6+vmware.2
h06vksuatcbopscls-2cchf-75pj2                     Ready    control-plane   6d6h   v1.36.6+vmware.2
h06vksuatcbopscls-2cchf-9q8pz                     Ready    control-plane   6d6h   v1.36.6+vmware.2
h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   Ready    <none>          6d5h   v1.36.6+vmware.2
h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   Ready    <none>          6d5h   v1.36.6+vmware.2
h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   Ready    <none>          6d5h   v1.36.6+vmware.2
h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   Ready    <none>          6d5h   v1.36.6+vmware.2

D:\pragati\HELM_LATEST_26082026>k get pods -A | findstr /i loki
logging                        loki-58886b45cd-fhpdj                                   1/1     Running                 24 (6m45s ago)     6d5h

D:\pragati\HELM_LATEST_26082026>
