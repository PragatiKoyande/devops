docker image inspect h06vksharbor.corp.ad.sbi/cbops/grafana/grafana:13.2.3 --format '{{.Config.User}}'



crictl images | grep grafana