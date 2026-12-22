k config view --minify \
-o 'jsonpath={.clusters[0].cluster.server}{"\n"}'



k get namespace backend \
-o 'jsonpath={.metadata.uid}{"\n"}'