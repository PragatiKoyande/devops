D:\pragati\HELM_LATEST_26082026>k get pods -n logging -l app=loki
No resources found in logging namespace.

D:\pragati\HELM_LATEST_26082026>k get pvc loki-pvc -n logging
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
loki-pvc   Bound    pvc-e9478922-e85a-4419-9291-d367e6a8e505   100Gi      RWO            h06-vks-sp-6   <unset>                 97d
