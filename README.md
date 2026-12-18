kubectl exec -it loki-5cd6b94bc8-xp56m -n logging -- \
wget -T 5 -S -O- http://127.0.0.1:3100/ready