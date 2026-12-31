[root@fcuatgateway ~]# k logs grafana-df57799c7-fp4dc -f
logger=settings t=2026-12-31T05:00:48.881094037Z level=info msg="Starting Grafana" version=13.2.3 commit=90ffed056f0884267356c12a0eeb72a022af53f1 branch=release-13.2.3#patched compiled=2026-09-28T20:55:24Z
logger=settings t=2026-12-31T05:00:48.881696146Z level=info msg="Unified migration configs enforced" storage_type=unified target=[all]
logger=settings t=2026-12-31T05:00:48.881714776Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=playlists.playlist.grafana.app
logger=settings t=2026-12-31T05:00:48.881725255Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=folders.folder.grafana.app
logger=settings t=2026-12-31T05:00:48.881727742Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=shorturls.shorturl.grafana.app
logger=settings t=2026-12-31T05:00:48.881729924Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=dashboards.dashboard.grafana.app
logger=settings t=2026-12-31T05:00:48.881872479Z level=info msg="Config loaded from" file=/usr/share/grafana/conf/defaults.ini
logger=settings t=2026-12-31T05:00:48.881880589Z level=info msg="Config loaded from" file=/etc/grafana/grafana.ini
logger=settings t=2026-12-31T05:00:48.881883277Z level=info msg="Config overridden from command line" arg="default.log.mode=console"
logger=settings t=2026-12-31T05:00:48.881885387Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_DATA=/var/lib/grafana"
logger=settings t=2026-12-31T05:00:48.881887404Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_LOGS=/var/log/grafana"
logger=settings t=2026-12-31T05:00:48.881889313Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PLUGINS=/var/lib/grafana/plugins"
logger=settings t=2026-12-31T05:00:48.881891233Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PROVISIONING=/etc/grafana/provisioning"
logger=settings t=2026-12-31T05:00:48.881893039Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_HTTP_ADDR=0.0.0.0"
logger=settings t=2026-12-31T05:00:48.881894836Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_DOMAIN=fincore-uat.sbi"
logger=settings t=2026-12-31T05:00:48.881899581Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_ROOT_URL=https://fincore-uat.sbi/grafana/"
logger=settings t=2026-12-31T05:00:48.881905235Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_SERVE_FROM_SUB_PATH=true"
logger=settings t=2026-12-31T05:00:48.881907349Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_REPORTING_ENABLED=false"
logger=settings t=2026-12-31T05:00:48.881909198Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false"
logger=settings t=2026-12-31T05:00:48.881917422Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_USER=admin"
logger=settings t=2026-12-31T05:00:48.881919596Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_PASSWORD=*********"
logger=settings t=2026-12-31T05:00:48.881921558Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_CONTENT_SECURITY_POLICY=false"
logger=settings t=2026-12-31T05:00:48.881923945Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_CONFIG=/etc/grafana/grafana.ini"
logger=settings t=2026-12-31T05:00:48.881925895Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_HOME=/usr/share/grafana"
logger=settings t=2026-12-31T05:00:48.881927981Z level=info msg=Target target=[all]
logger=settings t=2026-12-31T05:00:48.881933292Z level=info msg="Path Home" path=/usr/share/grafana
logger=settings t=2026-12-31T05:00:48.881935363Z level=info msg="Path Data" path=/var/lib/grafana
logger=settings t=2026-12-31T05:00:48.88193719Z level=info msg="Path Logs" path=/var/log/grafana
logger=settings t=2026-12-31T05:00:48.881938982Z level=info msg="Path Plugins" path="[/var/lib/grafana/plugins /usr/share/grafana/data/plugins-bundled]"
logger=settings t=2026-12-31T05:00:48.881941898Z level=info msg="Path Provisioning" path=/etc/grafana/provisioning
logger=settings t=2026-12-31T05:00:48.881944026Z level=info msg="App mode production"
logger=featuremgmt t=2026-12-31T05:00:48.882675258Z level=info msg=FeatureToggles alertRuleRestore=true alertingBulkActionsInUI=true alertingImportYAMLUI=true alertingListViewV2=true alertingMigrationUI=true alertingNavigationV2=true alertingNotificationsStepMode=true alertingQueryAndExpressionsStepMode=true alertingRulePermanentlyDelete=true alertingRuleRecoverDeleted=true alertingRuleVersionHistoryRestore=true alertingUIOptimizeReducer=true alertingUIUseBackendFilters=true alertingUIUseFullyCompatBackendFilters=true alertingUseNewSimplifiedRoutingHashAlgorithm=true annotationPermissionUpdate=true auditLoggingAppPlatform=true awsAsyncQueryCaching=true awsDatasourcesTempCredentials=true azureMonitorEnableUserAuth=true azureMonitorPrometheusExemplars=true azureResourcePickerUpdates=true cloudWatchCrossAccountQuerying=true cloudWatchNewLabelParsing=true cloudWatchRoundUpEndTime=true dashboardNewLayouts=true dashboardUnifiedDrilldownControls=true disableScriptedDashboards=true enableSCIM=true feedbackButton=true grafana.dashboardSettingsRedesign=true grafana.newPreferencesPage=true grafana.queryVarEditorRedesign=true grafana.scenesFlickeringFix=true grafana.unifiedDataSourcePicker=true grafana.viewPanelPane=true grafanaAssistantInProfilesDrilldown=true improvedExternalSessionHandling=true improvedExternalSessionHandlingSAML=true lokiLabelNamesQueryApi=true lokiQuerySplitting=true newClickhouseConfigPageDesign=true newSavedQueriesExperience=true onlyStoreActionSets=true preferences.rerouteLegacyAPIs=true profilesExemplars=true prometheusAzureOverrideAudience=true prometheusTypeMigration=true provisioning.gitConventions=true provisioning.readmes=true provisioning.userAttribution=true provisioningFolderMetadata=true pyroscopeUTF8LabelNames=true queryLibrary=true react19=true rememberUserOrgForSso=true renderAuthJWT=true restrictedPluginApis=true savedQueriesRBAC=true sqlExpressions=true useKubernetesShortURLsAPI=true useSessionStorageForRedirection=true
logger=sqlstore t=2026-12-31T05:00:48.88272893Z level=info msg="Connecting to DB" dbtype=sqlite3
logger=sqlstore t=2026-12-31T05:00:48.882732152Z level=info msg="Using SQLite driver" driver=modernc.org/sqlite
logger=sqlstore t=2026-12-31T05:00:48.88273936Z level=warn msg="SQLite database file has broader permissions than it should" path=/var/lib/grafana/grafana.db mode=-rw-rw---- expected=-rw-r-----
logger=migrator t=2026-12-31T05:00:48.88332654Z level=info msg="Starting DB migrations"
logger=migrator t=2026-12-31T05:00:48.888418254Z level=info msg="Executing migration" id="Add uid column to user"
logger=migrator t=2026-12-31T05:00:48.888724467Z level=error msg="Executing migration failed" id="Add uid column to user" error="attempt to write a readonly database (1544)" duration=305.839µs
logger=migrator t=2026-12-31T05:00:48.888740819Z level=error msg="Exec failed" error="attempt to write a readonly database (1544)" sql="alter table `user` ADD COLUMN `uid` TEXT NULL "
Error: ✗ migration failed (id = Add uid column to user): attempt to write a readonly database (1544)
