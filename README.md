k get deployment grafana -n uat-cbops1 -o yaml | grep -i -A2 -B2 'DATABASE\|SQLITE\|DATA_PATH'



k describe deployment grafana -n uat-cbops1