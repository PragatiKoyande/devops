[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- sh -c 'redis-cli --scan | while IFS= read -r key; do type=$(redis-cli TYPE "$key" | tr -d "\r"); ttl=$(redis-cli TTL "$key"); echo "$type $ttl"; done | awk '\''{t[$1]++; if ($2 == -1) noexp[$1]++; else if ($2 >= 0) exp[$1]++; else missing[$1]++} END {for (x in t) printf "Type=%s Total=%d NoExpiry=%d WithExpiry=%d Missing=%d\n", x,t[x],noexp[x],exp[x],missing[x]; printf "Total keys inspected=%d\n", NR}'\'''
awk: line 1: syntax error at or near [
awk: line 1: syntax error at or near [
command terminated with exit code 2
[root@fcppjump PRE-PROD-Microservices]# k exec -n backend redis-deployment-79656696b7-kjjkc -- sh -c 'redis-cli --scan | while IFS= read -r key; do type=$(redis-cli TYPE "$key" | tr -d "\r"); ttl=$(redis-cli TTL "$key"); echo "$type $ttl"; done | awk '\''{t[$1]++; if ($2 == -1) noexp[$1]++; else if ($2 >= 0) exp[$1]++; else missing[$1]++} END {for (x in t) printf "Type=%s Total=%d NoExpiry=%d WithExpiry=%d Missing=%d\n", x,t[x],noexp[x],exp[x],missing[x]; printf "Total keys inspected=%d\n", NR}'\'''
awk: line 1: syntax error at or near [
awk: line 1: syntax error at or near [
command terminated with exit code 2
[root@fcppjump PRE-PROD-Microservices]# k get deploy -n backend -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
NAME                                 IMAGE
analytics-deployment                 h06vksharbor.corp.ad.sbi/cbops/analytics-service:preprod-01
common-master-deployment             h06vksharbor.corp.ad.sbi/cbops/common-master-service:preprod-01
common-request-deployment            h06vksharbor.corp.ad.sbi/cbops/common-request-service:preprod-01
dashboard-deployment                 h06vksharbor.corp.ad.sbi/cbops/dashboard-service:preprod-01
debezium-server                      h06vksharbor.corp.ad.sbi/cbops/debezium-server:oracle-v1
enquiry-service-deployment           h06vksharbor.corp.ad.sbi/cbops/enquiry-service:preprod-01
login-deployment                     h06vksharbor.corp.ad.sbi/cbops/login-service:UAT25
notification-deployment              h06vksharbor.corp.ad.sbi/cbops/notification-service:PRE-PROD-02
process-status-deployment            h06vksharbor.corp.ad.sbi/cbops/process-status-service:preprod-01
redis-deployment                     h06vksharbor.corp.ad.sbi/cbops/redis-server:latest
report-builder-deployment            h06vksharbor.corp.ad.sbi/cbops/report-builder-service:preprod-01
report-deployment                    h06vksharbor.corp.ad.sbi/cbops/report-service:preprod-01
template-config-deployment           h06vksharbor.corp.ad.sbi/cbops/template-config-service:preprod-01
transactions-deployment              h06vksharbor.corp.ad.sbi/cbops/transactions-service:preprod-01
user-deployment                      h06vksharbor.corp.ad.sbi/cbops/user-service:preprod-01
voucher-enquiry-service-deployment   h06vksharbor.corp.ad.sbi/cbops/voucher-enquiry-service:preprod-01
voucher-service-deployment           h06vksharbor.corp.ad.sbi/cbops/voucher-service:preprod-01
