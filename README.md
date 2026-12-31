logger=ngalert.state.manager t=2026-12-31T09:10:16.084129124Z level=info msg="State cache has been initialized" rules=0 states=0 duration=470.14µs
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.084166187Z level=info msg=starting module=*manager.ServiceAccountsService
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.084633593Z level=info msg=starting module=*live.GrafanaLive
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.084678345Z level=info msg=starting module=*store.standardStorageService
logger=grafanaStorageLogger t=2026-12-31T09:10:16.084689647Z level=info msg="Storage starting"
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.084709548Z level=info msg=starting module=*service.DashboardServiceImpl
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.08473709Z level=info msg=starting module=*pushhttp.Gateway
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.084764635Z level=info msg=starting module=*garbagecollectionworker.Worker
logger=ngalert.multiorg.alertmanager t=2026-12-31T09:10:16.085076248Z level=info msg="Starting MultiOrg Alertmanager"
logger=ngalert.scheduler t=2026-12-31T09:10:16.085128028Z level=info msg="Starting scheduler" tickInterval=10s maxAttempts=3
logger=ngalert.scheduler t=2026-12-31T09:10:16.085154558Z level=info msg=starting component=ticker first_tick=2026-12-31T09:10:20Z
logger=grafana.update.checker t=2026-12-31T09:10:16.085274513Z level=error msg="Update check failed" error="failed to get stable version from grafana.com: Get \"https://grafana.com/api/grafana/versions/stable\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host" duration=2.278466ms
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.085418896Z level=error msg="Failed to get plugin info" pluginId=tempo error="Get \"https://grafana.com/api/plugins/tempo/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.085769581Z level=info msg=starting module=*dynamic.KeyRetriever
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086061501Z level=info msg=starting module=*authimpl.UserAuthTokenService
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086211292Z level=info msg=starting module=*manager.SecretsService
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086248576Z level=info msg=starting module=*statscollector.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086267079Z level=info msg=starting module=*loginattemptimpl.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086281387Z level=info msg=starting module=*rendering.RenderingService
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086365065Z level=info msg=starting module=*metric.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.0864904Z level=info msg=starting module=*notifications.NotificationService
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086517403Z level=info msg=starting module=*supportbundlesimpl.Service
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086870193Z level=info msg=starting module=*service.DashboardUpdater
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.086995599Z level=info msg=starting module=*migrations.SecretMigrationProviderImpl
logger=http.server t=2026-12-31T09:10:16.08748436Z level=info msg="HTTP Server Listen" address=[::]:3000 protocol=http subUrl=/grafana socket=
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.08776358Z level=info msg=starting module=*dualwrite.ZanzanaReconciler
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.087794029Z level=info msg=starting module=*authz.EmbeddedZanzanaService
logger=backgroundsvcs.managerAdapter t=2026-12-31T09:10:16.087835627Z level=info msg="All modules healthy"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.088550708Z level=error msg="Failed to get plugin info" pluginId=mssql error="Get \"https://grafana.com/api/plugins/mssql/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.090539966Z level=error msg="Failed to get plugin info" pluginId=influxdb error="Get \"https://grafana.com/api/plugins/influxdb/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.092288486Z level=error msg="Failed to get plugin info" pluginId=zipkin error="Get \"https://grafana.com/api/plugins/zipkin/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.092314706Z level=info msg="Installing plugin" pluginId=grafana-exploretraces-app version=
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.094055235Z level=error msg="Failed to install plugin" pluginId=grafana-exploretraces-app version= error="Get \"https://grafana.com/api/plugins/grafana-exploretraces-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.09715368Z level=error msg="Failed to get plugin info" pluginId=jaeger error="Get \"https://grafana.com/api/plugins/jaeger/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.099149014Z level=error msg="Failed to get plugin info" pluginId=prometheus error="Get \"https://grafana.com/api/plugins/prometheus/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.099182676Z level=info msg="Installing plugin" pluginId=grafana-pyroscope-app version=
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.100727357Z level=error msg="Failed to install plugin" pluginId=grafana-pyroscope-app version= error="Get \"https://grafana.com/api/plugins/grafana-pyroscope-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.102534982Z level=error msg="Failed to get plugin info" pluginId=loki error="Get \"https://grafana.com/api/plugins/loki/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.102561323Z level=info msg="Installing plugin" pluginId=grafana-lokiexplore-app version=
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.123388723Z level=error msg="Failed to install plugin" pluginId=grafana-lokiexplore-app version= error="Get \"https://grafana.com/api/plugins/grafana-lokiexplore-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.126085224Z level=error msg="Failed to get plugin info" pluginId=grafana-pyroscope-datasource error="Get \"https://grafana.com/api/plugins/grafana-pyroscope-datasource/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.128305872Z level=error msg="Failed to get plugin info" pluginId=stackdriver error="Get \"https://grafana.com/api/plugins/stackdriver/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.130636174Z level=error msg="Failed to get plugin info" pluginId=elasticsearch error="Get \"https://grafana.com/api/plugins/elasticsearch/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.132330048Z level=error msg="Failed to get plugin info" pluginId=grafana-postgresql-datasource error="Get \"https://grafana.com/api/plugins/grafana-postgresql-datasource/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
t=2026-12-31T09:10:16.13346777Z level=info caller=logger.go:214 time=2026-12-31T09:10:16.133442358Z msg="Starting RepositoryController" logger=provisioning-repository-controller
t=2026-12-31T09:10:16.133503304Z level=info caller=logger.go:214 time=2026-12-31T09:10:16.133497817Z msg="Starting workers" logger=provisioning-repository-controller count=1
t=2026-12-31T09:10:16.133518363Z level=info caller=logger.go:214 time=2026-12-31T09:10:16.133515676Z msg="Started workers" logger=provisioning-repository-controller
t=2026-12-31T09:10:16.133792207Z level=info caller=logger.go:214 time=2026-12-31T09:10:16.133770679Z msg="Starting ConnectionController" logger=provisioning-connection-controller
t=2026-12-31T09:10:16.133816483Z level=info caller=logger.go:214 time=2026-12-31T09:10:16.133811873Z msg="Starting workers" logger=provisioning-connection-controller count=1
t=2026-12-31T09:10:16.133826894Z level=info caller=logger.go:214 time=2026-12-31T09:10:16.133824756Z msg="Started workers" logger=provisioning-connection-controller
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.13399595Z level=error msg="Failed to get plugin info" pluginId=opentsdb error="Get \"https://grafana.com/api/plugins/opentsdb/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.134017834Z level=info msg="Installing plugin" pluginId=grafana-advisor-app version=
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.136104011Z level=error msg="Failed to install plugin" pluginId=grafana-advisor-app version= error="Get \"https://grafana.com/api/plugins/grafana-advisor-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.136130798Z level=info msg="Installing plugin" pluginId=grafana-metricsdrilldown-app version=
logger=plugin.backgroundinstaller t=2026-12-31T09:10:16.138690603Z level=error msg="Failed to install plugin" pluginId=grafana-metricsdrilldown-app version= error="Get \"https://grafana.com/api/plugins/grafana-metricsdrilldown-app/versions\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=bleve-backend namespace=default group=provisioning.grafana.app resource=repositories reason=getStats t=2026-12-31T09:12:15.088841326Z level=info msg="Building index using memory"
logger=bleve-backend namespace=default group=provisioning.grafana.app resource=repositories reason=getStats t=2026-12-31T09:12:15.089444738Z level=info msg="Finished building index" elapsed=527.12µs listRV=1
logger=bleve-backend namespace=default group=provisioning.grafana.app resource=repositories reason=getStats t=2026-12-31T09:12:15.089471447Z level=info msg="Storing index in cache" key="{Namespace:default Group:provisioning.grafana.app Resource:repositories}" expiration=2026-12-31T09:22:15.089469985Z
logger=bleve-backend namespace=default group=playlist.grafana.app resource=playlists reason=getStats t=2026-12-31T09:12:15.090246216Z level=info msg="Building index using memory"
logger=bleve-backend namespace=default group=playlist.grafana.app resource=playlists reason=getStats t=2026-12-31T09:12:15.090647381Z level=info msg="Finished building index" elapsed=353.128µs listRV=1798706889635999
logger=bleve-backend namespace=default group=playlist.grafana.app resource=playlists reason=getStats t=2026-12-31T09:12:15.090672707Z level=info msg="Storing index in cache" key="{Namespace:default Group:playlist.grafana.app Resource:playlists}" expiration=2026-12-31T09:22:15.090671924Z
logger=bleve-backend namespace=default group=folder.grafana.app resource=folders reason=getStats t=2026-12-31T09:12:15.091286475Z level=info msg="Building index using memory"
logger=bleve-backend namespace=default group=folder.grafana.app resource=folders reason=getStats t=2026-12-31T09:12:15.091689479Z level=info msg="Finished building index" elapsed=363.123µs listRV=1798706889625981
logger=bleve-backend namespace=default group=folder.grafana.app resource=folders reason=getStats t=2026-12-31T09:12:15.091706628Z level=info msg="Storing index in cache" key="{Namespace:default Group:folder.grafana.app Resource:folders}" expiration=2026-12-31T09:22:15.091705555Z
logger=infra.usagestats t=2026-12-31T09:12:15.092696314Z level=info msg="Usage stats are ready to report"
logger=context userId=0 orgId=0 uname= t=2026-12-31T09:16:20.623656203Z level=info msg="Request Completed" method=GET path= status=302 remote_addr=10.0.19.45 time_ms=0 duration=771.672µs size=49 referer= handler=/ status_source=server









logger=context userId=0 orgId=0 uname= t=2026-12-31T09:17:10.89825308Z level=info msg="Request Completed" method=GET path= status=302 remote_addr=10.0.19.45 time_ms=0 duration=296.061µs size=49 referer= handler=/ status_source=server
