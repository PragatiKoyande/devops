helm show chart oci://registry-1.docker.io/bitnamicharts/redis





k get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints'





helm show values oci://registry-1.docker.io/bitnamicharts/redis | grep -n -E '^(architecture:|auth:|master:|replica:|sentinel:|  enabled:|  replicaCount:|  storageClass:|  size:|  resources:)'