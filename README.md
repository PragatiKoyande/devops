# 1. Check Helm availability and existing repositories
helm version
helm repo list

# 2. Check existing Helm releases
helm list -A

# 3. Confirm the existing Redis image version and binaries
k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-server --version
k exec -n backend redis-deployment-79656696b7-kjjkc -- redis-cli INFO server

# 4. Check cluster scheduling capacity
k get nodes -o wide
k describe nodes | grep -E 'Name:|Allocatable:|cpu:|memory:'

# 5. Check storage class
k get sc h06-vks-sp-5-latebinding -o yaml