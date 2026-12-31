[root@fcuatgateway ~]# podman images | grep grafana
[root@fcuatgateway ~]# podman image inspect h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3 --format '{{.Config.User}}'
Error: h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3: image not known
