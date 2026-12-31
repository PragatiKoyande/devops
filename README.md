                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age   From               Message
  ----     ------     ----  ----               -------
  Normal   Scheduled  29s   default-scheduler  Successfully assigned uat-cbops1/grafana-identity-check to h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9
  Normal   Pulled     29s   kubelet            spec.containers{check}: Container image "h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3" already present on machine and can be accessed by the pod
  Normal   Created    29s   kubelet            spec.containers{check}: Container created
  Warning  Failed     29s   kubelet            spec.containers{check}: Error: failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "/usr/bin/id": stat /usr/bin/id: no such file or directory
