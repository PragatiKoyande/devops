D:\pragati\HELM_LATEST_26082026>k apply -f debezium-maintenance.yaml
pod/debezium-maintenance created

D:\pragati\HELM_LATEST_26082026>k get pod debezium-maintenance -n backend
NAME                   READY   STATUS    RESTARTS   AGE
debezium-maintenance   1/1     Running   0          20s
