[root@fcppjump ~]# k get pods -A | grep -Ei 'loki|promtail|alloy'
logging                        loki-84bdf9b7f8-msbw4                                       1/1     Running   0              25d
[root@fcppjump ~]# l ket svc -n logging
bash: l: command not found...
[root@fcppjump ~]# k get svc -n logging
NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
loki   ClusterIP   10.105.69.58   <none>        3100/TCP   151d
[root@fcppjump ~]# k logs -n logging -l app=promtail --tail=100
No resources found in logging namespace.
