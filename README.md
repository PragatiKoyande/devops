QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason   Age   From     Message
  ----     ------   ----  ----     -------
  Normal   Pulling  20s   kubelet  spec.containers{inspector}: Pulling image "h06vksharbor.corp.ad.sbi/cbops/airflow/airflow-latest:v3"
  Warning  Evicted  9s    kubelet  The node was low on resource: ephemeral-storage. Threshold quantity: 1606508977, available: 1127080Ki.
