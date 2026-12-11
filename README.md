helm show chart oci://registry-1.docker.io/bitnamicharts/redis


helm show values oci://registry-1.docker.io/bitnamicharts/redis | grep -n -E '^(architecture:|auth:|master:|replica:|sentinel:|  enabled:|  replicaCount:|  storageClass:|  size:|  resources:)'