
D:\pragati\HELM_LATEST_26082026>k get pods -n logging -n logging -o wide
NAME                    READY   STATUS    RESTARTS        AGE    IP             NODE                                              NOMINATED NODE   READINESS GATES
fluent-bit-5gbjz        1/1     Running   0               6d7h   192.168.0.15   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>
fluent-bit-92x7b        1/1     Running   0               6d7h   192.168.9.5    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-l8jcq   <none>           <none>
fluent-bit-lf78b        1/1     Running   0               6d7h   192.168.8.4    h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-4t56d   <none>           <none>
fluent-bit-mhwps        1/1     Running   0               6d7h   192.168.4.25   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-fphp2   <none>           <none>
loki-58886b45cd-fhpdj   1/1     Running   24 (110m ago)   6d7h   192.168.0.23   h06vksuatcbopscls-node-pool-1-xg7gx-jkgd8-rvd6b   <none>           <none>

D:\pragati\HELM_LATEST_26082026>k get pv pvc-e9478922-e85a-4419-9291-d367e6a8e505 -o yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  annotations:
    pv.kubernetes.io/provisioned-by: csi.vsphere.vmware.com
    volume.kubernetes.io/provisioner-deletion-secret-name: ""
    volume.kubernetes.io/provisioner-deletion-secret-namespace: ""
  creationTimestamp: "2026-09-25T10:11:10Z"
  finalizers:
  - kubernetes.io/pv-protection
  - external-attacher/csi-vsphere-vmware-com
  - external-provisioner.volume.kubernetes.io/finalizer
  name: pvc-e9478922-e85a-4419-9291-d367e6a8e505
  resourceVersion: "217530293"
  uid: 95c52447-ff9d-46f6-bff0-cbc1f63d575b
spec:
  accessModes:
  - ReadWriteOnce
  capacity:
    storage: 100Gi
  claimRef:
    apiVersion: v1
    kind: PersistentVolumeClaim
    name: loki-pvc
    namespace: logging
    resourceVersion: "174144631"
    uid: e9478922-e85a-4419-9291-d367e6a8e505
  csi:
    driver: csi.vsphere.vmware.com
    fsType: ext4
    volumeAttributes:
      storage.kubernetes.io/csiProvisionerIdentity: 1785882846651-1704-csi.vsphere.vmware.com
      type: vSphere CNS Block Volume
    volumeHandle: 4115ccc9-bcea-4b49-8f61-5e1856a55d49-e9478922-e85a-4419-9291-d367e6a8e505
  persistentVolumeReclaimPolicy: Delete
  storageClassName: h06-vks-sp-6
  volumeMode: Filesystem
status:
  lastPhaseTransitionTime: "2026-09-25T10:11:10Z"
  phase: Bound
