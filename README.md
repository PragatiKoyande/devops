

D:\pragati\HELM_LATEST_26082026>k apply -f loki-pvc.yaml.txt
persistentvolumeclaim/loki-pvc created

D:\pragati\HELM_LATEST_26082026>k get pvc loki-pvc -n logging
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
loki-pvc   Bound    pvc-914104d0-cefc-4614-948b-ac2903798592   100Gi      RWO            h06-vks-sp-6   <unset>                 16s
