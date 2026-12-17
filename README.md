kubectl run pvc-check -n backend \
  --image=busybox:1.36 \
  --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"check","image":"busybox:1.36","command":["sh","-c","ls -lah /data; sleep 3600"],"volumeMounts":[{"name":"data","mountPath":"/data"}]}],"volumes":[{"name":"data","persistentVolumeClaim":{"claimName":"debezium-pvc"}}]}}'