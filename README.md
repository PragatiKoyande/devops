[root@fcuatgateway ENV-Microservice]# k logs grafana-59c4cc88df-ggkpp -f
logger=settings t=2026-12-31T06:47:22.878647699Z level=info msg="Starting Grafana" version=13.2.3 commit=90ffed056f0884267356c12a0eeb72a022af53f1 branch=release-13.2.3#patched compiled=2026-09-28T20:55:24Z
logger=settings t=2026-12-31T06:47:22.879246101Z level=info msg="Unified migration configs enforced" storage_type=unified target=[all]
logger=settings t=2026-12-31T06:47:22.879265087Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=dashboards.dashboard.grafana.app
logger=settings t=2026-12-31T06:47:22.879270401Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=shorturls.shorturl.grafana.app
logger=settings t=2026-12-31T06:47:22.879277627Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=playlists.playlist.grafana.app
logger=settings t=2026-12-31T06:47:22.87928051Z level=info msg="Enforcing mode 5 for resource in unified storage" resource=folders.folder.grafana.app
logger=settings t=2026-12-31T06:47:22.879393567Z level=info msg="Config loaded from" file=/usr/share/grafana/conf/defaults.ini
logger=settings t=2026-12-31T06:47:22.879401243Z level=info msg="Config loaded from" file=/etc/grafana/grafana.ini
logger=settings t=2026-12-31T06:47:22.879404232Z level=info msg="Config overridden from command line" arg="default.log.mode=console"
logger=settings t=2026-12-31T06:47:22.879406249Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_DATA=/var/lib/grafana"
logger=settings t=2026-12-31T06:47:22.879411485Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_LOGS=/var/log/grafana"
logger=settings t=2026-12-31T06:47:22.879413468Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PLUGINS=/var/lib/grafana/plugins"
logger=settings t=2026-12-31T06:47:22.879415411Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_PROVISIONING=/etc/grafana/provisioning"
logger=settings t=2026-12-31T06:47:22.879417298Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_HTTP_ADDR=0.0.0.0"
logger=settings t=2026-12-31T06:47:22.879419127Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_DOMAIN=fincore-uat.sbi"
logger=settings t=2026-12-31T06:47:22.879421534Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_ROOT_URL=https://fincoreuat.sbi//grafana/"
logger=settings t=2026-12-31T06:47:22.879424484Z level=info msg="Config overridden from Environment variable" var="GF_SERVER_SERVE_FROM_SUB_PATH=true"
logger=settings t=2026-12-31T06:47:22.879427603Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_REPORTING_ENABLED=false"
logger=settings t=2026-12-31T06:47:22.87943081Z level=info msg="Config overridden from Environment variable" var="GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES=false"
logger=settings t=2026-12-31T06:47:22.879433722Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_USER=admin"
logger=settings t=2026-12-31T06:47:22.879436354Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_ADMIN_PASSWORD=*********"
logger=settings t=2026-12-31T06:47:22.879443212Z level=info msg="Config overridden from Environment variable" var="GF_SECURITY_CONTENT_SECURITY_POLICY=false"
logger=settings t=2026-12-31T06:47:22.87944547Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_CONFIG=/etc/grafana/grafana.ini"
logger=settings t=2026-12-31T06:47:22.879447342Z level=info msg="Config overridden from Environment variable" var="GF_PATHS_HOME=/usr/share/grafana"
logger=settings t=2026-12-31T06:47:22.879449297Z level=info msg=Target target=[all]
logger=settings t=2026-12-31T06:47:22.879452088Z level=info msg="Path Home" path=/usr/share/grafana
logger=settings t=2026-12-31T06:47:22.879454319Z level=info msg="Path Data" path=/var/lib/grafana
logger=settings t=2026-12-31T06:47:22.879456288Z level=info msg="Path Logs" path=/var/log/grafana
logger=settings t=2026-12-31T06:47:22.8794583Z level=info msg="Path Plugins" path="[/var/lib/grafana/plugins /usr/share/grafana/data/plugins-bundled]"
logger=settings t=2026-12-31T06:47:22.879463706Z level=info msg="Path Provisioning" path=/etc/grafana/provisioning
logger=settings t=2026-12-31T06:47:22.879465766Z level=info msg="App mode production"
logger=featuremgmt t=2026-12-31T06:47:22.880341699Z level=info msg=FeatureToggles alertRuleRestore=true alertingBulkActionsInUI=true alertingImportYAMLUI=true alertingListViewV2=true alertingMigrationUI=true alertingNavigationV2=true alertingNotificationsStepMode=true alertingQueryAndExpressionsStepMode=true alertingRulePermanentlyDelete=true alertingRuleRecoverDeleted=true alertingRuleVersionHistoryRestore=true alertingUIOptimizeReducer=true alertingUIUseBackendFilters=true alertingUIUseFullyCompatBackendFilters=true alertingUseNewSimplifiedRoutingHashAlgorithm=true annotationPermissionUpdate=true auditLoggingAppPlatform=true awsAsyncQueryCaching=true awsDatasourcesTempCredentials=true azureMonitorEnableUserAuth=true azureMonitorPrometheusExemplars=true azureResourcePickerUpdates=true cloudWatchCrossAccountQuerying=true cloudWatchNewLabelParsing=true cloudWatchRoundUpEndTime=true dashboardNewLayouts=true dashboardUnifiedDrilldownControls=true disableScriptedDashboards=true enableSCIM=true feedbackButton=true grafana.dashboardSettingsRedesign=true grafana.newPreferencesPage=true grafana.queryVarEditorRedesign=true grafana.scenesFlickeringFix=true grafana.unifiedDataSourcePicker=true grafana.viewPanelPane=true grafanaAssistantInProfilesDrilldown=true improvedExternalSessionHandling=true improvedExternalSessionHandlingSAML=true lokiLabelNamesQueryApi=true lokiQuerySplitting=true newClickhouseConfigPageDesign=true newSavedQueriesExperience=true onlyStoreActionSets=true preferences.rerouteLegacyAPIs=true profilesExemplars=true prometheusAzureOverrideAudience=true prometheusTypeMigration=true provisioning.gitConventions=true provisioning.readmes=true provisioning.userAttribution=true provisioningFolderMetadata=true pyroscopeUTF8LabelNames=true queryLibrary=true react19=true rememberUserOrgForSso=true renderAuthJWT=true restrictedPluginApis=true savedQueriesRBAC=true sqlExpressions=true useKubernetesShortURLsAPI=true useSessionStorageForRedirection=true
logger=sqlstore t=2026-12-31T06:47:22.880417264Z level=info msg="Connecting to DB" dbtype=sqlite3
logger=sqlstore t=2026-12-31T06:47:22.880424824Z level=info msg="Using SQLite driver" driver=modernc.org/sqlite
logger=migrator t=2026-12-31T06:47:22.881078834Z level=info msg="Starting DB migrations"
logger=migrator t=2026-12-31T06:47:22.886136335Z level=info msg="Executing migration" id="Add uid column to user"
logger=migrator t=2026-12-31T06:47:22.886467159Z level=error msg="Executing migration failed" id="Add uid column to user" error="attempt to write a readonly database (1544)" duration=329.958µs
logger=migrator t=2026-12-31T06:47:22.886484652Z level=error msg="Exec failed" error="attempt to write a readonly database (1544)" sql="alter table `user` ADD COLUMN `uid` TEXT NULL "
Error: ✗ migration failed (id = Add uid column to user): attempt to write a readonly database (1544)
