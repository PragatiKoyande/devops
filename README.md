[root@fcuatgateway UAT-Grafana]# k get pods -n kube-system -o wide | grep coredns
coredns-65c7c5fcb4-bn9wk                                 1/1     Running   0          6d21h   192.168.5.3    h06vksuat1cbopscls-9mgb5-dn6n8                     <none>           <none>
coredns-65c7c5fcb4-vvbvv                                 1/1     Running   0          6d21h   192.168.5.8    h06vksuat1cbopscls-9mgb5-dn6n8                     <none>           <none>
[root@fcuatgateway UAT-Grafana]# k auth can-i create pods -n uat-cbops1
yes
[root@fcuatgateway UAT-Grafana]#

