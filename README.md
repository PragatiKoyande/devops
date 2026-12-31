D:\pragati\HELM_LATEST_26082026>k get pvc loki-pvc -n logging -o yaml > loki-pvc-backup.yaml

D:\pragati\HELM_LATEST_26082026>k delete pvc loki-pvc -n logging
persistentvolumeclaim "loki-pvc" deleted

D:\pragati\HELM_LATEST_26082026>k get pvc -n logging
No resources found in logging namespace.

D:\pragati\HELM_LATEST_26082026>k get pv | findstr e9478922

D:\pragati\HELM_LATEST_26082026>
