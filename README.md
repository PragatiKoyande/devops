[root@fcuatgateway UAT-Grafana]# k logs grafana-df57799c7-fp4dc -f
logger=settings t=2026-12-30T14:02:44.871149674Z level=info msg="Starting Grafana" version=13.2.3 commit=90ffed056f0884267356c12a0eeb72a022af53f1 branch=release-13.2.3#patched compiled=2026-09-28T20:55:24Z
logger=settings t=2026-12-30T14:02:44.871886023Z level=info msg="Unified migration configs enforced" storage_type=unified target=[all]
logger=settings t=2026-12-30T14:02:44.871904467Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=playlists.playlist.grafana.app
logger=settings t=2026-12-30T14:02:44.871908401Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=folders.folder.grafana.app
logger=settings t=2026-12-30T14:02:44.87191055Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=dashboards.dashboard.grafana.app
logger=settings t=2026-12-30T14:02:44.871912582Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=shorturls.shorturl.grafana.app
logger=settings t=2026-12-30T14:02:44.872072462Z level=info msg="Config loaded from" file=/usr/share/grafana/conf/defaults.ini
logger=settings t=2026-12-30T14:02:44.872079824Z level=info msg="Config loaded from" file=/etc/grafana/grafana.ini
logger=settings t=2026-12-30T14:02:44.872082335Z level=info msg="Config overridden from command line" arg="default.log.mode=console"
logger=settings t=2026-12-30T14:02:44.872084534Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_DATA=/var/lib/grafana"
logger=settings t=2026-12-30T14:02:44.872086683Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_LOGS=/var/log/grafana"
logger=settings t=2026-12-30T14:02:44.872096393Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PLUGINS=/var/lib/grafana/plugins"
logger=settings t=2026-12-30T14:02:44.872102692Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PROVISIONING=/etc/grafana/provisioning"
logger=settings t=2026-12-30T14:02:44.872104963Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_HTTP_ADDR=0.0.0.0"
logger=settings t=2026-12-30T14:02:44.872107146Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_DOMAIN=fincore-uat.sbi"
logger=settings t=2026-12-30T14:02:44.87210909Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_ROOT_URL=https://fincore-uat.sbi/grafana/"
logger=settings t=2026-12-30T14:02:44.872111245Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_SERVE_FROM_SUB_PATH=true"
logger=settings t=2026-12-30T14:02:44.872113215Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_REPORTING_ENABLED=false"
logger=settings t=2026-12-30T14:02:44.872139954Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false"
logger=settings t=2026-12-30T14:02:44.872143288Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_USER=admin"
logger=settings t=2026-12-30T14:02:44.872145934Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_PASSWORD=*********"
logger=settings t=2026-12-30T14:02:44.872148457Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_CONTENT_SECURITY_POLICY=false"
logger=settings t=2026-12-30T14:02:44.872150863Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_CONFIG=/etc/grafana/grafana.ini"
logger=settings t=2026-12-30T14:02:44.872153895Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_HOME=/usr/share/grafana"
logger=settings t=2026-12-30T14:02:44.872156512Z level=info msg=Target target=[all]
logger=settings t=2026-12-30T14:02:44.872160462Z level=info msg="Path Home" path=/usr/share/grafana
logger=settings t=2026-12-30T14:02:44.872173757Z level=info msg="Path Data" path=/var/lib/grafana
logger=settings t=2026-12-30T14:02:44.872176559Z level=info msg="Path Logs" path=/var/log/grafana
logger=settings t=2026-12-30T14:02:44.872179148Z level=info msg="Path Plugins" path="[/var/lib/grafana/plugins /usr/share/grafana/data/plugins-bundled]"
logger=settings t=2026-12-30T14:02:44.872183883Z level=info msg="Path Provisioning" path=/etc/grafana/provisioning
logger=settings t=2026-12-30T14:02:44.872186451Z level=info msg="App mode production"
logger=featuremgmt t=2026-12-30T14:02:44.873297559Z level=info msg=FeatureToggles alertRuleRestore=true alertingBulkActionsInUI=true alertingImportYAMLUI=true alertingListViewV2=true alertingMigrationUI=true alertingNavigationV2=true alertingNotificationsStepMode=true alertingQueryAndExpressionsStepMode=true alertingRulePermanentlyDelete=true alertingRuleRecoverDeleted=true alertingRuleVersionHistoryRestore=true alertingUIOptimizeReducer=true alertingUIUseBackendFilters=true alertingUIUseFullyCompatBackendFilters=true alertingUseNewSimplifiedRoutingHashAlgorithm=true annotationPermissionUpdate=true auditLoggingAppPlatform=true awsAsyncQueryCaching=true awsDatasourcesTempCredentials=true azureMonitorEnableUserAuth=true azureMonitorPrometheusExemplars=true azureResourcePickerUpdates=true cloudWatchCrossAccountQuerying=true cloudWatchNewLabelParsing=true cloudWatchRoundUpEndTime=true dashboardNewLayouts=true dashboardUnifiedDrilldownControls=true disableScriptedDashboards=true enableSCIM=true feedbackButton=true grafana.dashboardSettingsRedesign=true grafana.newPreferencesPage=true grafana.queryVarEditorRedesign=true grafana.scenesFlickeringFix=true grafana.unifiedDataSourcePicker=true grafana.viewPanelPane=true grafanaAssistantInProfilesDrilldown=true improvedExternalSessionHandling=true improvedExternalSessionHandlingSAML=true lokiLabelNamesQueryApi=true lokiQuerySplitting=true newClickhouseConfigPageDesign=true newSavedQueriesExperience=true onlyStoreActionSets=true preferences.rerouteLegacyAPIs=true profilesExemplars=true prometheusAzureOverrideAudience=true prometheusTypeMigration=true provisioning.gitConventions=true provisioning.readmes=true provisioning.userAttribution=true provisioningFolderMetadata=true pyroscopeUTF8LabelNames=true queryLibrary=true react19=true rememberUserOrgForSso=true renderAuthJWT=true restrictedPluginApis=true savedQueriesRBAC=true sqlExpressions=true useKubernetesShortURLsAPI=true useSessionStorageForRedirection=true
logger=sqlstore t=2026-12-30T14:02:44.873369905Z level=info msg="Connecting to DB" dbtype=sqlite3
logger=sqlstore t=2026-12-30T14:02:44.873377507Z level=info msg="Using SQLite driver" driver=modernc.org/sqlite
logger=sqlstore t=2026-12-30T14:02:44.873385067Z level=warn msg="SQLite database file has broader permissions than it should" path=/var/lib/grafana/grafana.db mode=-rw-rw---- expected=-rw-r-----
logger=migrator t=2026-12-30T14:02:44.874182191Z level=info msg="Starting DB migrations"
logger=migrator t=2026-12-30T14:02:44.885599491Z level=info msg="Executing migration" id="Add uid column to user"
logger=migrator t=2026-12-30T14:02:44.886034657Z level=error msg="Executing migration failed" id="Add uid column to user" error="attempt to write a readonly database (1544)" duration=434.694µs
logger=migrator t=2026-12-30T14:02:44.886054317Z level=error msg="Exec failed" error="attempt to write a readonly database (1544)" sql="alter table `user` ADD COLUMN `uid` TEXT NULL "
Error: ✗ migration failed (id = Add uid column to user): attempt to write a readonly database (1544)
