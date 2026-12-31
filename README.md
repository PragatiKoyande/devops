[root@fcuatgateway ~]# k describe pod grafana-maintenance
Name:             grafana-maintenance
Namespace:        uat-cbops1
Priority:         0
Service Account:  default
Node:             h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9/10.244.7.185
Start Time:       Thu, 31 Dec 2026 10:47:38 +0530
Labels:           topology.kubernetes.io/zone=domain-c45777
Annotations:      <none>
Status:           Failed
IP:               192.168.1.29
IPs:
  IP:  192.168.1.29
Containers:
  maintenance:
    Container ID:  containerd://ea85f1f6ce008fe6c99d0e16f864a5fae75fe4edaeeaeba402b3acf3a3cd1bfb
    Image:         h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3
    Image ID:      h06vksharbor.corp.ad.sbi/cbops/grafana/grafana@sha256:8c7801a8ed84616d266ce871f3728c2e1054c284ec2eae766e42310361895fd4
    Port:          <none>
    Host Port:     <none>
    Command:
      sh
      -c
      sleep 36000
    State:          Terminated
      Reason:       StartError
      Message:      failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "sh": executable file not found in $PATH
      Exit Code:    128
      Started:      Thu, 01 Jan 1970 05:30:00 +0530
      Finished:     Thu, 31 Dec 2026 10:47:46 +0530
    Ready:          False
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/lib/grafana from grafana-storage (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-krt84 (ro)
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
  kube-api-access-krt84:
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
  Normal   Scheduled               19s   default-scheduler        Successfully assigned uat-cbops1/grafana-maintenance to h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9
  Normal   SuccessfulAttachVolume  17s   attachdetach-controller  AttachVolume.Attach succeeded for volume "pvc-87294402-befc-4dda-8f2e-ad972bdc14a7"
  Normal   Pulled                  11s   kubelet                  spec.containers{maintenance}: Container image "h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3" already present on machine and can be accessed by the pod
  Normal   Created                 11s   kubelet                  spec.containers{maintenance}: Container created
  Warning  Failed                  11s   kubelet                  spec.containers{maintenance}: Error: failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "sh": executable file not found in $PATH
