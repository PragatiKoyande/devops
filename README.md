[root@fcuatgateway UAT-Grafana]# k logs -n uat-cbops1 deployment/grafana --tail=100
t=2026-12-31T08:48:11.352076229Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.352070492Z msg="App initialized" app=alerting-notifications
t=2026-12-31T08:48:11.352246195Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.352242773Z msg="App initialized" app=advisor
t=2026-12-31T08:48:11.35425705Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.354246277Z msg="App initialized" app=alerting
t=2026-12-31T08:48:11.355564504Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.355549675Z msg="start concurrent job driver" logger=concurrent-job-driver num_drivers=3 job_timeout=20m0s lease_renewal_interval=20s
t=2026-12-31T08:48:11.355632416Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.355624705Z msg="starting job cleanup controller" logger=job-cleanup-controller cleanup_interval=3m0s expiry=1m0s
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.3576146Z level=info msg=starting module=plugins.store
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.368869539Z level=info msg=starting module=plugin.backgroundinstaller
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.368907625Z level=info msg="Plugins installed" plugins=[]
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.368931107Z level=info msg="Installing plugins" plugins="[{ID:grafana-exploretraces-app Version: URL:} {ID:mysql Version: URL:} {ID:grafana-postgresql-datasource Version: URL:} {ID:grafana-pyroscope-app Version: URL:} {ID:mssql Version: URL:} {ID:tempo Version: URL:} {ID:grafana-metricsdrilldown-app Version: URL:} {ID:grafana-advisor-app Version: URL:} {ID:loki Version: URL:} {ID:prometheus Version: URL:} {ID:stackdriver Version: URL:} {ID:jaeger Version: URL:} {ID:grafana-pyroscope-datasource Version: URL:} {ID:influxdb Version: URL:} {ID:zipkin Version: URL:} {ID:grafana-lokiexplore-app Version: URL:} {ID:elasticsearch Version: URL:} {ID:opentsdb Version: URL:}]"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.368982172Z level=info msg="Installing plugin" pluginId=grafana-exploretraces-app version=
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.369682919Z level=info msg=starting module=provisioning
logger=provisioning.alerting t=2026-12-31T08:48:11.382272089Z level=info msg="starting to provision alerting"
logger=provisioning.alerting t=2026-12-31T08:48:11.382314887Z level=info msg="finished to provision alerting"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.421821848Z level=error msg="Failed to install plugin" pluginId=grafana-exploretraces-app version= error="Get \"https://grafana.com/api/plugins/grafana-exploretraces-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.426565136Z level=error msg="Failed to get plugin info" pluginId=mysql error="Get \"https://grafana.com/api/plugins/mysql/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=bleve-backend namespace=default group=dashboard.grafana.app resource=dashboards reason=search t=2026-12-31T08:48:11.429190653Z level=info msg="Building index using memory"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.429966096Z level=error msg="Failed to get plugin info" pluginId=grafana-postgresql-datasource error="Get \"https://grafana.com/api/plugins/grafana-postgresql-datasource/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.430022637Z level=info msg="Installing plugin" pluginId=grafana-pyroscope-app version=
logger=bleve-backend namespace=default group=dashboard.grafana.app resource=dashboards reason=search t=2026-12-31T08:48:11.432018934Z level=info msg="Finished building index" elapsed=2.718753ms listRV=1798706889627993
logger=bleve-backend namespace=default group=dashboard.grafana.app resource=dashboards reason=search t=2026-12-31T08:48:11.432056422Z level=info msg="Storing index in cache" key="{Namespace:default Group:dashboard.grafana.app Resource:dashboards}" expiration=2026-12-31T08:58:11.432055234Z
logger=provisioning.dashboard t=2026-12-31T08:48:11.436001649Z level=info msg="starting to provision dashboards"
logger=provisioning.dashboard t=2026-12-31T08:48:11.436023639Z level=info msg="finished to provision dashboards"
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.43764213Z level=info msg=starting module=*metrics.InternalMetricsService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.437693155Z level=info msg=starting module=*metric.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.437871662Z level=info msg=starting module=*api.HTTPServer
logger=http.server t=2026-12-31T08:48:11.442830753Z level=info msg="HTTP Server Listen" address=[::]:3000 protocol=http subUrl=//grafana socket=
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.442934Z level=info msg=starting module=*statscollector.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.442985029Z level=info msg=starting module=*live.GrafanaLive
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443017728Z level=info msg=starting module=*rendering.RenderingService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443042515Z level=info msg=starting module=*dualwrite.ZanzanaReconciler
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443061015Z level=info msg=starting module=*appregistry.Service
logger=app-registry t=2026-12-31T08:48:11.443086165Z level=info msg="app registry initialized"
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443097845Z level=info msg=starting module=*service.DashboardServiceImpl
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443117879Z level=info msg=starting module=*anonimpl.AnonDeviceService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443132045Z level=info msg=starting module=*dynamic.KeyRetriever
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443461662Z level=info msg=starting module=*notifications.NotificationService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443487038Z level=info msg=starting module=*service.UsageStats
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.443622252Z level=info msg=starting module=*ngalert.AlertNG
logger=ngalert t=2026-12-31T08:48:11.443663268Z level=info msg="Primary node, alert rule evaluation enabled"
logger=ngalert.state.manager t=2026-12-31T08:48:11.443685899Z level=info msg="Warming state cache for startup"
logger=ngalert.state.manager t=2026-12-31T08:48:11.444106266Z level=info msg="State cache has been initialized" rules=0 states=0 duration=419.584µs
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.444145431Z level=info msg=starting module=*cleanup.CleanUpService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.4447343Z level=info msg=starting module=*service.DashboardUpdater
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.44486547Z level=info msg=starting module=*pushhttp.Gateway
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.444884862Z level=info msg=starting module=*authimpl.UserAuthTokenService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.462841528Z level=info msg=starting module=*garbagecollectionworker.Worker
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.462913902Z level=info msg=starting module=*updatemanager.GrafanaService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.463038327Z level=info msg=starting module=*supportbundlesimpl.Service
logger=grafana.update.checker t=2026-12-31T08:48:11.463064921Z level=error msg="Update check failed" error="failed to get stable version from grafana.com: Get \"https://grafana.com/api/grafana/versions/stable\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host" duration=141.756µs
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.463122101Z level=error msg="Failed to install plugin" pluginId=grafana-pyroscope-app version= error="Get \"https://grafana.com/api/plugins/grafana-pyroscope-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
t=2026-12-31T08:48:11.462828943Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.462808435Z msg="Starting ConnectionController" logger=provisioning-connection-controller
t=2026-12-31T08:48:11.463576502Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.463564944Z msg="Starting workers" logger=provisioning-connection-controller count=1
t=2026-12-31T08:48:11.463589044Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.463586066Z msg="Started workers" logger=provisioning-connection-controller
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.463634149Z level=info msg=starting module=*authz.EmbeddedZanzanaService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.463678472Z level=info msg=starting module=*loginattemptimpl.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.463693693Z level=info msg=starting module=*store.standardStorageService
logger=grafanaStorageLogger t=2026-12-31T08:48:11.463701099Z level=info msg="Storage starting"
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.463723457Z level=info msg=starting module=*pluginexternal.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.463742033Z level=info msg=starting module=*migrations.SecretMigrationProviderImpl
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.4641234Z level=info msg=starting module=*remotecache.RemoteCache
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.464163783Z level=info msg=starting module=*manager.ServiceAccountsService
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.464418081Z level=info msg=starting module=*ssosettingsimpl.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.464515461Z level=info msg=starting module=*manager.SecretsService
logger=ngalert.multiorg.alertmanager t=2026-12-31T08:48:11.465152019Z level=info msg="Starting MultiOrg Alertmanager"
logger=ngalert.scheduler t=2026-12-31T08:48:11.465188193Z level=info msg="Starting scheduler" tickInterval=10s maxAttempts=3
logger=ngalert.scheduler t=2026-12-31T08:48:11.465208819Z level=info msg=starting component=ticker first_tick=2026-12-31T08:48:20Z
t=2026-12-31T08:48:11.465417131Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.46536166Z msg="Starting RepositoryController" logger=provisioning-repository-controller
t=2026-12-31T08:48:11.465439746Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.465434671Z msg="Starting workers" logger=provisioning-repository-controller count=1
t=2026-12-31T08:48:11.465450547Z level=info caller=logger.go:214 time=2026-12-31T08:48:11.465448086Z msg="Started workers" logger=provisioning-repository-controller
logger=backgroundsvcs.managerAdapter t=2026-12-31T08:48:11.465498554Z level=info msg="All modules healthy"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.467467662Z level=error msg="Failed to get plugin info" pluginId=mssql error="Get \"https://grafana.com/api/plugins/mssql/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.470200729Z level=error msg="Failed to get plugin info" pluginId=tempo error="Get \"https://grafana.com/api/plugins/tempo/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.470227727Z level=info msg="Installing plugin" pluginId=grafana-metricsdrilldown-app version=
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.472251948Z level=error msg="Failed to install plugin" pluginId=grafana-metricsdrilldown-app version= error="Get \"https://grafana.com/api/plugins/grafana-metricsdrilldown-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.472283949Z level=info msg="Installing plugin" pluginId=grafana-advisor-app version=
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.47436107Z level=error msg="Failed to install plugin" pluginId=grafana-advisor-app version= error="Get \"https://grafana.com/api/plugins/grafana-advisor-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.476496839Z level=error msg="Failed to get plugin info" pluginId=loki error="Get \"https://grafana.com/api/plugins/loki/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.478774379Z level=error msg="Failed to get plugin info" pluginId=prometheus error="Get \"https://grafana.com/api/plugins/prometheus/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.480884413Z level=error msg="Failed to get plugin info" pluginId=stackdriver error="Get \"https://grafana.com/api/plugins/stackdriver/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.483788679Z level=error msg="Failed to get plugin info" pluginId=jaeger error="Get \"https://grafana.com/api/plugins/jaeger/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.498643687Z level=error msg="Failed to get plugin info" pluginId=grafana-pyroscope-datasource error="Get \"https://grafana.com/api/plugins/grafana-pyroscope-datasource/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.5012522Z level=error msg="Failed to get plugin info" pluginId=influxdb error="Get \"https://grafana.com/api/plugins/influxdb/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.503549031Z level=error msg="Failed to get plugin info" pluginId=zipkin error="Get \"https://grafana.com/api/plugins/zipkin/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.503584979Z level=info msg="Installing plugin" pluginId=grafana-lokiexplore-app version=
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.505601407Z level=error msg="Failed to install plugin" pluginId=grafana-lokiexplore-app version= error="Get \"https://grafana.com/api/plugins/grafana-lokiexplore-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.508209392Z level=error msg="Failed to get plugin info" pluginId=elasticsearch error="Get \"https://grafana.com/api/plugins/elasticsearch/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T08:48:11.510406767Z level=error msg="Failed to get plugin info" pluginId=opentsdb error="Get \"https://grafana.com/api/plugins/opentsdb/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=context userId=0 orgId=0 uname= t=2026-12-31T08:48:44.723109312Z level=info msg="Request Completed" method=GET path=/grafana status=302 remote_addr=10.0.19.45 time_ms=0 duration=685.928µs size=60 referer= handler=notfound status_source=server
logger=context userId=0 orgId=0 uname= t=2026-12-31T08:48:52.238000907Z level=info msg="Request Completed" method=GET path=/grafana status=302 remote_addr=10.0.19.45 time_ms=0 duration=652.729µs size=60 referer= handler=notfound status_source=server
logger=context userId=0 orgId=0 uname= t=2026-12-31T08:49:01.499576567Z level=info msg="Request Completed" method=GET path=/grafana status=302 remote_addr=10.0.19.45 time_ms=0 duration=650.275µs size=60 referer= handler=notfound status_source=server
logger=bleve-backend namespace=default group=provisioning.grafana.app resource=repositories reason=getStats t=2026-12-31T08:49:25.445062867Z level=info msg="Building index using memory"
logger=bleve-backend namespace=default group=provisioning.grafana.app resource=repositories reason=getStats t=2026-12-31T08:49:25.445544429Z level=info msg="Finished building index" elapsed=414.027µs listRV=1
logger=bleve-backend namespace=default group=provisioning.grafana.app resource=repositories reason=getStats t=2026-12-31T08:49:25.445568224Z level=info msg="Storing index in cache" key="{Namespace:default Group:provisioning.grafana.app Resource:repositories}" expiration=2026-12-31T08:59:25.445567135Z
logger=bleve-backend namespace=default group=playlist.grafana.app resource=playlists reason=getStats t=2026-12-31T08:49:25.446125395Z level=info msg="Building index using memory"
logger=bleve-backend namespace=default group=playlist.grafana.app resource=playlists reason=getStats t=2026-12-31T08:49:25.446484352Z level=info msg="Finished building index" elapsed=320.498µs listRV=1798706889635999
logger=bleve-backend namespace=default group=playlist.grafana.app resource=playlists reason=getStats t=2026-12-31T08:49:25.446500296Z level=info msg="Storing index in cache" key="{Namespace:default Group:playlist.grafana.app Resource:playlists}" expiration=2026-12-31T08:59:25.446499541Z
logger=bleve-backend namespace=default group=folder.grafana.app resource=folders reason=getStats t=2026-12-31T08:49:25.4470415Z level=info msg="Building index using memory"
logger=bleve-backend namespace=default group=folder.grafana.app resource=folders reason=getStats t=2026-12-31T08:49:25.447430207Z level=info msg="Finished building index" elapsed=331.366µs listRV=1798706889625981
logger=bleve-backend namespace=default group=folder.grafana.app resource=folders reason=getStats t=2026-12-31T08:49:25.447447556Z level=info msg="Storing index in cache" key="{Namespace:default Group:folder.grafana.app Resource:folders}" expiration=2026-12-31T08:59:25.44744659Z
logger=infra.usagestats t=2026-12-31T08:49:25.44843393Z level=info msg="Usage stats are ready to report"
[root@fcuatgateway UAT-Grafana]# k get pods -n uat-cbops1 -l app=grafana -o wide
NAME                      READY   STATUS    RESTARTS   AGE     IP             NODE                                               NOMINATED NODE   READINESS GATES
grafana-664f8d7ff-dlxnh   1/1     Running   0          7m27s   192.168.1.35   h06vksuat1cbopscls-node-pool-1-8qvhf-xttdr-645c9   <none>           <none>
