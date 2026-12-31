  kube-api-access-dvcxl:
    Type:                     Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:   3607
    ConfigMapName:            kube-root-ca.crt
    Optional:                 false
    DownwardAPI:              true
QoS Class:                    Burstable
Node-Selectors:               <none>
Tolerations:                  node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                              node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Topology Spread Constraints:  kubernetes.io/hostname:ScheduleAnyway when max skew 1 is exceeded for selector app=grafana
Events:
  Type     Reason              Age   From                     Message
  ----     ------              ----  ----                     -------
  Normal   Scheduled           37s   default-scheduler        Successfully assigned uat-cbops1/grafana-556c764b8b-g5mp9 to h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-7qtph
  Warning  FailedAttachVolume  37s   attachdetach-controller  Waiting for detach for volume "pvc-87294402-befc-4dda-8f2e-ad972bdc14a7" Volume is already used by pod(s) grafana-664f8d7ff-dlxnh



if i restart the pod and edit the deployment it always goes in this state
