[root@fcprodkubjump PROD-Granafa]# k get ingress -A -o wide
NAMESPACE    NAME          CLASS          HOSTS         ADDRESS          PORTS   AGE
backend      backend-ing   cbops-ingcls   fincore.sbi   10.190.240.129   80      267d
prod-cbops   cbops-ing     cbops-ingcls   fincore.sbi   10.190.240.129   80      298d
[root@fcprodkubjump PROD-Granafa]# k get ingressclass
NAME           CONTROLLER              PARAMETERS                                 AGE
avi-lb         ako.vmware.com/avi-lb   <none>                                     298d
cbops-ingcls   ako.vmware.com/avi-lb   AviInfraSetting.ako.vmware.com/cbops-avi   298d
[root@fcprodkubjump PROD-Granafa]# k get svc -n prod-cbops
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
grafana         ClusterIP   10.96.14.149   <none>        3000/TCP   15d
login-service   ClusterIP   10.96.12.97    <none>        80/TCP     269d
react-service   ClusterIP   10.96.29.167   <none>        80/TCP     282d
user-service    ClusterIP   10.96.23.187   <none>        80/TCP     267d
[root@fcprodkubjump PROD-Granafa]# k get endpoints -n prod-cbops
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME            ENDPOINTS                           AGE
grafana         192.168.28.48:3000                  15d
login-service   <none>                              269d
react-service   192.168.13.101:80,192.168.3.63:80   282d
user-service    <none>                              267d
[root@fcprodkubjump PROD-Granafa]# k get pods -n prod-cbops -o wide
NAME                                   READY   STATUS    RESTARTS   AGE     IP               NODE                                             NOMINATED NODE   READINESS GATES
grafana-78644d4775-b7kxx               1/1     Running   0          83m     192.168.28.48    a2p05vkscbopscls-node-pool-0-48lq6-98525-rfs7l   <none>           <none>
react-app-deployment-ff9c97f75-bscf9   1/1     Running   0          7d20h   192.168.3.63     a2p05vkscbopscls-node-pool-0-48lq6-98525-ktcb6   <none>           <none>
react-app-deployment-ff9c97f75-d8d6n   1/1     Running   0          41h     192.168.13.101   a2p05vkscbopscls-node-pool-0-48lq6-98525-kf8p6   <none>           <none>
[root@fcprodkubjump PROD-Granafa]# k logs grafana-78644d4775-b7kxx -n prod-cbops  --tail=200
logger=settings t=2026-12-18T09:20:04.343955737Z level=info msg="Starting Grafana" version=10.2.3 commit=1e84fede543acc892d2a2515187e545eb047f237 branch=HEAD compiled=2023-12-18T15:46:07Z
logger=settings t=2026-12-18T09:20:04.344182507Z level=info msg="Config loaded from" file=/usr/share/grafana/conf/defaults.ini
logger=settings t=2026-12-18T09:20:04.344195216Z level=info msg="Config loaded from" file=/etc/grafana/grafana.ini
logger=settings t=2026-12-18T09:20:04.344199523Z level=info msg="Config overridden from command line" arg="default.paths.data=/var/lib/grafana"
logger=settings t=2026-12-18T09:20:04.344203478Z level=info msg="Config overridden from command line" arg="default.paths.logs=/var/log/grafana"
logger=settings t=2026-12-18T09:20:04.344207424Z level=info msg="Config overridden from command line" arg="default.paths.plugins=/var/lib/grafana/plugins"
logger=settings t=2026-12-18T09:20:04.34421114Z level=info msg="Config overridden from command line" arg="default.paths.provisioning=/etc/grafana/provisioning"
logger=settings t=2026-12-18T09:20:04.344214926Z level=info msg="Config overridden from command line" arg="default.log.mode=console"
logger=settings t=2026-12-18T09:20:04.344218731Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_DATA=/var/lib/grafana"
logger=settings t=2026-12-18T09:20:04.344223038Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_LOGS=/var/log/grafana"
logger=settings t=2026-12-18T09:20:04.344226793Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PLUGINS=/var/lib/grafana/plugins"
logger=settings t=2026-12-18T09:20:04.3442309Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PROVISIONING=/etc/grafana/provisioning"
logger=settings t=2026-12-18T09:20:04.344236999Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_HTTP_ADDR=0.0.0.0"
logger=settings t=2026-12-18T09:20:04.344240724Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_DOMAIN=fincore.sbi"
logger=settings t=2026-12-18T09:20:04.3442445Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_ROOT_URL=https://fincore.sbi/grafana/"
logger=settings t=2026-12-18T09:20:04.344248045Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_SERVE_FROM_SUB_PATH=true"
logger=settings t=2026-12-18T09:20:04.344251531Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_REPORTING_ENABLED=false"
logger=settings t=2026-12-18T09:20:04.344258882Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false"
logger=settings t=2026-12-18T09:20:04.344262607Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_USER=admin"
logger=settings t=2026-12-18T09:20:04.344266072Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_PASSWORD=*********"
logger=settings t=2026-12-18T09:20:04.344269778Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_CONTENT_SECURITY_POLICY=false"
logger=settings t=2026-12-18T09:20:04.344273564Z level=info msg=Target target=[all]
logger=settings t=2026-12-18T09:20:04.344279813Z level=info msg="Path Home" path=/usr/share/grafana
logger=settings t=2026-12-18T09:20:04.344283489Z level=info msg="Path Data" path=/var/lib/grafana
logger=settings t=2026-12-18T09:20:04.344287024Z level=info msg="Path Logs" path=/var/log/grafana
logger=settings t=2026-12-18T09:20:04.344290429Z level=info msg="Path Plugins" path=/var/lib/grafana/plugins
logger=settings t=2026-12-18T09:20:04.344294285Z level=info msg="Path Provisioning" path=/etc/grafana/provisioning
logger=settings t=2026-12-18T09:20:04.34429805Z level=info msg="App mode production"
logger=sqlstore t=2026-12-18T09:20:04.344616158Z level=info msg="Connecting to DB" dbtype=sqlite3
logger=sqlstore t=2026-12-18T09:20:04.34463782Z level=warn msg="SQLite database file has broader permissions than it should" path=/var/lib/grafana/grafana.db mode=-rw-rw---- expected=-rw-r-----
logger=migrator t=2026-12-18T09:20:04.345227645Z level=info msg="Starting DB migrations"
logger=migrator t=2026-12-18T09:20:04.367934484Z level=info msg="migrations completed" performed=0 skipped=523 duration=455.343µs
logger=secrets t=2026-12-18T09:20:04.368623868Z level=info msg="Envelope encryption state" enabled=true currentprovider=secretKey.v1
logger=plugin.store t=2026-12-18T09:20:04.381571955Z level=info msg="Loading plugins..."
logger=local.finder t=2026-12-18T09:20:04.444217437Z level=warn msg="Skipping finding plugins as directory does not exist" path=/usr/share/grafana/plugins-bundled
logger=plugin.store t=2026-12-18T09:20:04.444293752Z level=info msg="Plugins loaded" count=55 duration=62.722257ms
logger=query_data t=2026-12-18T09:20:04.446781645Z level=info msg="Query Service initialization"
logger=live.push_http t=2026-12-18T09:20:04.449213083Z level=info msg="Live Push Gateway initialization"
logger=ngalert.migration t=2026-12-18T09:20:04.45333063Z level=info msg=Starting
logger=ngalert.migration CurrentType=UnifiedAlerting DesiredType=UnifiedAlerting CleanOnDowngrade=false CleanOnUpgrade=false t=2026-12-18T09:20:04.454392183Z level=info msg="Migration already complete"
logger=infra.usagestats.collector t=2026-12-18T09:20:04.465139979Z level=info msg="registering usage stat providers" usageStatsProvidersLen=2
logger=provisioning.alerting t=2026-12-18T09:20:04.465355252Z level=info msg="starting to provision alerting"
logger=provisioning.alerting t=2026-12-18T09:20:04.465370495Z level=info msg="finished to provision alerting"
logger=grafanaStorageLogger t=2026-12-18T09:20:04.465553489Z level=info msg="Storage starting"
logger=ngalert.state.manager t=2026-12-18T09:20:04.465605688Z level=info msg="Warming state cache for startup"
logger=ngalert.multiorg.alertmanager t=2026-12-18T09:20:04.465797215Z level=info msg="Starting MultiOrg Alertmanager"
logger=http.server t=2026-12-18T09:20:04.46740026Z level=info msg="HTTP Server Listen" address=[::]:3000 protocol=http subUrl=/grafana socket=
logger=grafana.update.checker t=2026-12-18T09:20:04.491958206Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=26.309905ms
logger=ngalert.state.manager t=2026-12-18T09:20:04.529406012Z level=info msg="State cache has been initialized" states=0 duration=63.79721ms
logger=ngalert.scheduler t=2026-12-18T09:20:04.529476077Z level=info msg="Starting scheduler" tickInterval=10s
logger=ticker t=2026-12-18T09:20:04.529551921Z level=info msg=starting first_tick=2026-12-18T09:20:10Z
logger=plugin.signature.key_retriever t=2026-12-18T09:20:04.540496723Z level=error msg="Error downloading plugin manifest keys" error="Get \"https://grafana.com/api/plugins/ci/keys\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=plugin.signature.key_retriever t=2026-12-18T09:21:04.561262864Z level=error msg="Error downloading plugin manifest keys" error="Get \"https://grafana.com/api/plugins/ci/keys\": dial tcp: lookup grafana.com on 10.96.0.10:53: no such host"
logger=infra.usagestats t=2026-12-18T09:21:58.471654992Z level=info msg="Usage stats are ready to report"
logger=cleanup t=2026-12-18T09:30:04.476721582Z level=info msg="Completed cleanup jobs" duration=10.479643ms
logger=grafana.update.checker t=2026-12-18T09:30:04.534732119Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=42.355439ms
logger=cleanup t=2026-12-18T09:40:04.467403797Z level=info msg="Completed cleanup jobs" duration=1.543526ms
logger=grafana.update.checker t=2026-12-18T09:40:04.521917468Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=29.777717ms
logger=cleanup t=2026-12-18T09:50:04.477118719Z level=info msg="Completed cleanup jobs" duration=11.210119ms
logger=grafana.update.checker t=2026-12-18T09:50:04.533112331Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=40.651753ms
logger=infra.usagestats t=2026-12-18T09:51:58.476312737Z level=info msg="Usage stats are ready to report"
logger=cleanup t=2026-12-18T10:00:04.479993859Z level=info msg="Completed cleanup jobs" duration=13.728347ms
logger=grafana.update.checker t=2026-12-18T10:00:08.501085779Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: server misbehaving" duration=4.008508219s
logger=cleanup t=2026-12-18T10:10:04.471405769Z level=info msg="Completed cleanup jobs" duration=5.390508ms
logger=grafana.update.checker t=2026-12-18T10:10:04.540025905Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=47.158085ms
logger=cleanup t=2026-12-18T10:20:04.475403192Z level=info msg="Completed cleanup jobs" duration=8.700044ms
logger=grafana.update.checker t=2026-12-18T10:20:04.522500276Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=29.515244ms
logger=infra.usagestats t=2026-12-18T10:21:58.475715068Z level=info msg="Usage stats are ready to report"
logger=cleanup t=2026-12-18T10:30:04.481869981Z level=info msg="Completed cleanup jobs" duration=15.251684ms
logger=grafana.update.checker t=2026-12-18T10:30:04.544196995Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=51.382753ms
logger=cleanup t=2026-12-18T10:40:04.476509083Z level=info msg="Completed cleanup jobs" duration=9.950629ms
logger=grafana.update.checker t=2026-12-18T10:40:04.523882361Z level=error msg="Update check failed" error="failed to get latest.json repo from github.com: Get \"https://raw.githubusercontent.com/grafana/grafana/main/latest.json\": dial tcp: lookup raw.githubusercontent.com on 10.96.0.10:53: no such host" duration=31.598109ms
[root@fcprodkubjump PROD-Granafa]# kubectl get pods -A | grep -Ei 'ingress|nginx|traefik|haproxy'
tanzu-system-ingress           contour-5dfd75cd5f-f6bnx                               1/1     Running   0             7d17h
tanzu-system-ingress           contour-5dfd75cd5f-kv2sw                               1/1     Running   0             7d18h
tanzu-system-ingress           envoy-2llht                                            2/2     Running   0             26d
tanzu-system-ingress           envoy-4rzcp                                            2/2     Running   0             7d18h
tanzu-system-ingress           envoy-799q2                                            2/2     Running   0             7d17h
tanzu-system-ingress           envoy-92676                                            2/2     Running   0             7d18h
tanzu-system-ingress           envoy-97gvv                                            2/2     Running   0             41h
tanzu-system-ingress           envoy-fvfb4                                            2/2     Running   0             38h
tanzu-system-ingress           envoy-fvl2w                                            2/2     Running   0             41h
tanzu-system-ingress           envoy-fzzzq                                            2/2     Running   0             15d
tanzu-system-ingress           envoy-g7tr7                                            2/2     Running   0             7d17h
tanzu-system-ingress           envoy-gmg5b                                            2/2     Running   0             7d17h
tanzu-system-ingress           envoy-k95cp                                            2/2     Running   0             38h
tanzu-system-ingress           envoy-mzh2d                                            2/2     Running   0             41h
tanzu-system-ingress           envoy-q7jrj                                            2/2     Running   0             38h
tanzu-system-ingress           envoy-sg4t4                                            2/2     Running   0             37h
tanzu-system-ingress           envoy-w28dc                                            2/2     Running   0             41h
tanzu-system-ingress           envoy-wqkc4                                            2/2     Running   0             7d18h
[root@fcprodkubjump PROD-Granafa]# kubectl get svc -A | grep -Ei 'ingress|nginx|traefik|haproxy'
tanzu-system-ingress      contour                                          ClusterIP      10.96.10.208   <none>          8001/TCP                     245d
tanzu-system-ingress      envoy                                            LoadBalancer   10.96.16.195   10.190.240.28   80:30215/TCP,443:30264/TCP   245d
