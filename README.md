[root@fcuatgateway UAT-Grafana]# k get pods -n kube-system -o wide | grep -i coredns
coredns-65c7c5fcb4-bn9wk                                 1/1     Running   0          6d20h   192.168.5.3    h06vksuat1cbopscls-9mgb5-dn6n8                     <none>           <none>
coredns-65c7c5fcb4-vvbvv                                 1/1     Running   0          6d19h   192.168.5.8    h06vksuat1cbopscls-9mgb5-dn6n8                     <none>           <none>
[root@fcuatgateway UAT-Grafana]# k get svc -n kube-system | grep -i dns
kube-dns         ClusterIP   10.96.0.10      <none>        53/UDP,53/TCP,9153/TCP   386d
[root@fcuatgateway UAT-Grafana]# k exec -n uat-cbops1 deployments/grafana -- cat /etc/resolv.conf
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "d214e78d459d72c5589f89ea3f3cc32b9479aab376a60f81c5079c1d52c20a57": OCI runtime exec failed: exec failed: unable to start container process: exec: "cat": executable file not found in $PATH
