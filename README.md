D:\pragati\HELM_LATEST_26082026>k get pvc loki-pvc -n logging -o wide
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE   VOLUMEMODE
loki-pvc   Bound    pvc-e9478922-e85a-4419-9291-d367e6a8e505   100Gi      RWO            h06-vks-sp-6   <unset>                 97d   Filesystem

D:\pragati\HELM_LATEST_26082026>k describe pvc loki-pvc -n logging
Name:          loki-pvc
Namespace:     logging
StorageClass:  h06-vks-sp-6
Status:        Bound
Volume:        pvc-e9478922-e85a-4419-9291-d367e6a8e505
Labels:        <none>
Annotations:   pv.kubernetes.io/bind-completed: yes
               pv.kubernetes.io/bound-by-controller: yes
               volume.beta.kubernetes.io/storage-provisioner: csi.vsphere.vmware.com
               volume.kubernetes.io/storage-provisioner: csi.vsphere.vmware.com
               volumehealth.storage.kubernetes.io/health: accessible
               volumehealth.storage.kubernetes.io/health-timestamp: Fri Sep 25 10:13:02 UTC 2026
Finalizers:    [kubernetes.io/pvc-protection]
Capacity:      100Gi
Access Modes:  RWO
VolumeMode:    Filesystem
Used By:       loki-58886b45cd-fhpdj
Events:        <none>
