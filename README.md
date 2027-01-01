kubectl exec -it debezium-server-84d6fd77d7-kqmbb -n backend -- \
sh -c 'env | grep -Ei "offset|snapshot|schema.history|connector"'




kubectl exec -it debezium-server-84d6fd77d7-kqmbb -n backend -- \
sh -c 'find / -name application.properties 2>/dev/null'