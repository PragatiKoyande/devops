k patch deployment loki -n logging --type=merge -p "{\"spec\":{\"strategy\":{\"type\":\"Recreate\"}}}"




k patch deployment loki -n logging --type=strategic -p "{\"spec\":{\"template\":{\"spec\":{\"containers\":[{\"name\":\"loki\",\"volumeMounts\":[{\"name\":\"tmp-storage\",\"mountPath\":\"/tmp\"}]}],\"volumes\":[{\"name\":\"tmp-storage\",\"emptyDir\":{\"sizeLimit\":\"1Gi\"}}]}}}}"