[root@fcuatgateway ~]# k logs grafana-maintenance -f
[root@fcuatgateway ~]# k describe pod grafana-maintenance
Name:             grafana-maintenance
Namespace:        uat-cbops1
Priority:         0
Service Account:  default
Node:             h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9/10.244.7.185
Start Time:       Thu, 31 Dec 2026 10:44:11 +0530
Labels:           topology.kubernetes.io/zone=domain-c45777
Annotations:      <none>
Status:           Failed
IP:               192.168.1.28
IPs:
  IP:  192.168.1.28
Containers:
  maintenance:
    Container ID:  containerd://de9464abf21321ffefedc44784b5270720f020c9d756c7fdd76c57f59bbcd539
    Image:         h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/grafana/grafana@sha256:8c7801a8ed84616d266ce871f3728c2e1054c284ec2eae766e42310361895fd4
    Port:          <none>
    Host Port:     <none>
    Command:
      /bin/sh
      -c
      sleep 36000
    State:          Terminated
      Reason:       StartError
      Message:      failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "/bin/sh": stat /bin/sh: no such file or directory
      Exit Code:    128
      Started:      Thu, 01 Jan 1970 05:30:00 +0530
      Finished:     Thu, 31 Dec 2026 10:44:13 +0530
    Ready:          False
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/lib/grafana from grafana-storage (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-p4g8x (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   False
  Initialized                 True
  Ready                       False
  ContainersReady             False
  PodScheduled                True
Volumes:
  grafana-storage:
    Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
    ClaimName:  grafana-pvc
    ReadOnly:   false
  kube-api-access-p4g8x:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason                  Age   From                     Message
  ----     ------                  ----  ----                     -------
  Normal   Scheduled               23s   default-scheduler        Successfully assigned uat-cbops1/grafana-maintenance to h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9
  Normal   SuccessfulAttachVolume  23s   attachdetach-controller  AttachVolume.Attach succeeded for volume "pvc-87294402-befc-4dda-8f2e-ad972bdc14a7"
  Normal   Pulled                  22s   kubelet                  spec.containers{maintenance}: Container image "h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3" already present on machine and can be accessed by the pod
  Normal   Created                 22s   kubelet                  spec.containers{maintenance}: Container created
  Warning  Failed                  22s   kubelet                  spec.containers{maintenance}: Error: failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "/bin/sh": stat /bin/sh: no such file or directory
