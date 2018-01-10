In general, tasks pre-fixed with 're', e.g. mlRedeploy, mlReloadModules, mlReloadSchemas, would involve running the undeploy tasks of its subfolders (if applicable) followed by the deploy task. 

# ml-config

All changes to files under configuration can be deployed using a single command: `mlDeploy`. However, some may prefer to only deploy what was changed and avoid having the system / cluster restart unnecessarily. 

The following tables provides a listing of tasks and folders

| Sub-folder | Deploy Task | Undeploy Task |
| --- | --- | --- |
| alert | mlDeployAlerting | mlDeleteAllAlertConfigs |
| cpf | mlDeployCpf <br> mlRedeployCpf <br> mlLoadDefaultPipelines ||
| databases | mlDeployDatabases ||
| flexrep | mlDeployFlexrep <br> mlDeployFlexrepAtPath | mlDeleteAllFlexrepConfigs |
| forests | mlDeployCustomForests <br> mlDeployForestReplicas |
| groups | mlDeployGroups | |
| mimetypes | mlDeployMimetypes |
| security | mlDeploySecurity | mlUndeploySecurity |
| servers | mlDeployServers | mlUndeployOtherServers |
| tasks | mlDeployTasks | mlUndeployTasks <br> mlDeleteAllTasks |
| temporal | mlDeployTemporal | |
| triggers | mlDeployTriggers | |
| view-schemas | mlDeployViewSchemas | |

Security sub folder is a bit more detailed and would require a separate list as shown below

| Sub-folder | Deploy Task | Undeploy Task |
| --- | --- | --- |
| amps | mlDeployAmps | mlUndeployAmps | 
| certificate-templates | mlDeployCertificateTemplates | mlUndeployCertificateTemplates | 
| external-security | mlDeployExternalSecurity | mlUndeployExternalSecurity | 
| privileges | mlDeployPrivileges | mlUndeployPrivileges | 
| protected-collections | mlDeployProtectedCollections | mlUndeployProtectedCollections | 
| roles | mlDeployRoles | mlUndeployRoles | 
| users | mlDeployUsers | mlUndeployUsers | 

## Other tasks that affects ml-config

### Deployment
| Task | Description |
| --- | --- |
| mlPostDeploy | Add dependsOn to this task to add tasks at the end of mlDeploy |
| mlPostUndeploy | Add dependsOn to this task to add tasks at the end of mlUndeploy |
| mlRedeploy | Clears the modules database and then deploys the application |
| mlUndeploy | Undeploys all application resources in the configuration directory and allows for additional steps via mlPostUndeploy.dependsOn; <br><br>requires -Pconfirm=true to be set so this isn't accidentally executed |

### Database tasks

| Task | Description |
| --- | --- |
| mlClearContentDatabase | Deletes all documents in the content database; requires -Pconfirm=true to be set so this isn't accidentally executed
| mlClearDatabase | Deletes all documents in a database specified by -Pdatabase=(name); requires -Pconfirm=true to be set so this isn't accidentally executed
| mlClearModulesDatabase | Deletes potentially all of the documents in the modules database; has a property for excluding documents from deletion
| mlClearSchemasDatabase | Deletes all documents in the schemas database
| mlClearTriggersDatabase | Deletes all documents in the triggers database
| mlMergeContentDatabase | Merge the database named by mlAppConfig.contentDatabaseName
| mlMergeDatabase | Merge the database named by the project property dbName; e.g. gradle mlMergeDatabase -PdbName=my-database
| mlReindexContentDatabase | Reindex the database named by mlAppConfig.contentDatabaseName
| mlReindexDatabase | Reindex the database named by the project property dbName; e.g. gradle mlReindexDatabase -PdbName=my-database
| mlSetContentUpdatesAllowed | Sets updated-allowed on each primary forest for the content database; must set the mode via e.g. -Pmode=flash-backup

### Flexible Replication tasks

| Task | Description |
| --- | --- |
| mlDisableAllFlexrepTargets | Disable every target on every flexrep config
| mlEnableAllFlexrepTargets | Enable every target on every flexrep config

### Group tasks

| Task | Description |
| --- | --- |
| mlSetTraceEvents | Set trace events via a comma-delimited string - e.g. -Pevents=event1,event2

### Task tasks

| Task | Description |
| --- | --- |
| mlDisableAllTasks | Disable each scheduled task in the group identified by the mlGroupName property, which defaults to 'Default'
| mlEnableAllTasks | Enable each scheduled task in the group identified by the mlGroupName property, which defaults to 'Default'
| mlWaitForTaskServer | Wait for the task server to not have any requests in progress

# ml-modules

Application code under ml-modules can be loaded simply by issuing 'mlLoadModules'. This task makes use of the REST API to push resources into MarkLogic. The /v1/ext endpoint in the ML Client REST API only allows for loading one module at a time, and thus loading hundreds of modules or more can take minutes. This isn't too painful for initializing an empty modules database, but it's unacceptable during a code-test cycle. 

To address this, ml-gradle keeps track of when it last loaded each module. This is done via a properties file in the "build" directory of the project (so that the properties file is not in version control). The path of the file is build/ml-last-installed-timestamp.properties. When ml-gradle tries to load a module, it first checks to see if the module's last-modified timestamp is greater than what is recorded in the properties file. If so, the module is loaded, and the properties file is updated. 

## Loading modules with static checking

As of version 2.5.0, you can load modules - via any task, such as mlLoadModules, and (most typically) mlWatch - with static checking of asset modules enabled. The REST API will automatically statically check a REST API service, transform, or options file, but it won't do so for asset modules - i.e. those loaded via /v1/ext and stored under /ext. 

To enable this, just include the following command line property flag:
```
gradle mlWatch -PmlStaticCheckAssets=true
```
Then, when mlWatch tries to load an asset module that has a compilation error in it, the error (with line number) will be written both to stdout where mlWatch is running and to the MarkLogic ErrorLog.txt file (it's currently logged via xdmp:log; please file an issue if you'd prefer that xdmp:trace be used). This helps you know immediately when you have an issue, as opposed to finding out later when e.g. manually testing or running an automated test. 

**A note about library modules**

This feature will attempt to static check both main and library modules. For library modules, it does some hacky parsing of the module contents to determine its namespace so that it can use `xdmp:invoke` on a script that imports the module. It assumes your library modules have at least this on one line (you can use either single or double quotes around the namespace):

```
module namespace someprefix = "any:namespace";
```

As long as that's the case, the feature should be able to extract the module's namespace and include it in an XQuery script that is then invoked via `xdmp:invoke`. If you run into problems with this, please file an issue and include your module's namespace declaration.

Also, this doesn't work for server-side JavaScript modules yet, only XQuery. If you'd like SJS support, please file an issue for that too.

| Task | Description |
| --- | --- |
| mlClearModulesDatabase | Deletes potentially all of the documents in the modules database; has a property for excluding documents from deletion |
| mlDeleteModuleTimestampsFile | Delete the properties file in the build directory that keeps track of when each module was last loaded |
| mlExportModules | Export modules matching a URI pattern of ** (can be overridden via -PuriPattern) from the database defined by mlModulesDatabaseName (can be overridden via -PdatabaseName) to the last path defined by mlModulePaths (can be overridden via -PexportPath). For each module that cannot be exported, an error will be logged; an error will be thrown instead by setting -PlogErrors to false. |
| mlLoadModules | Loads modules from directories defined by mlAppConfig or via a property on this task |
| mlReloadModules | Reloads modules by first clearing the modules database and then loading modules |
| mlWatch | Run a loop that checks for new/modified modules every second and loads any that it finds. To ignore files that are already dirty and only process new changes, include -PignoreDirty=true . |

# ml-schemas

| Task | Description |
| --- | --- |
| mlClearSchemasDatabase | Deletes all documents in the schemas database |
| mlLoadSchemas | Loads special-purpose data into the schemas database (XSD schemas, Inference rules, and [MarkLogic 9] Extraction Templates) |
| mlReloadSchemas | Clears schemas database then loads special-purpose data into the schemas database (XSD schemas, Inference rules, and [MarkLogic 9] Extraction Templates) |

# Other available tasks

## Admin tasks

These tasks are meant for wiring fresh installations of MarkLogic.

| Task | Description |
| --- | --- |
| mlInit | Perform a one-time initialization of a MarkLogic server; uses the properties 'mlLicenseKey' and 'mlLicensee'
| mlInstallAdmin | Perform a one-time installation of an admin user; uses the properties 'mlAdminUsername'/'mlUsername' and 'mlAdminPassword'/'mlPassword'

## Cluster tasks

| Task | Description |
| --- | --- |
| mlAddHost | Add host to the cluster; must define 'host', 'hostGroup' (optional), and 'hostZone' (optional) properties
| mlDisableSslFips | Disable SSL FIPS across the cluster
| mlEnableSslFips | Enable SSL FIPS across the cluster
| mlModifyCluster | Modify the properties of the local cluster based on the ml-config/clusters/local-cluster.json file
| mlRemoveHost | Remove a host from the cluster; must define 'host' property
| mlRestartCluster | Restart the local cluster

## Data Movement tasks

These tasks makes use of [DMSDK](https://developer.marklogic.com/learn/data-movement-sdk).

| Task | Description |
| --- | --- |
| mlAddCollections | Add collections to documents. Run with -PjobProperties (no value needed) for more information.
| mlAddPermissions | Add permissions to documents. Run with -PjobProperties (no value needed) for more information.
| mlDeleteCollections | Delete collections. Run with -PjobProperties (no value needed) for more information.
| mlExportBatchesToDirectory | Export batches of documents to files in a directory. Run with -PjobProperties (no value needed) for more information.
| mlExportBatchesToZips | Export batches of documents to zips in a directory. Run with -PjobProperties (no value needed) for more information.
| mlExportToFile | Export documents to a single file. Run with -PjobProperties (no value needed) for more information.
| mlExportToZip | Export documents to a single zip. Run with -PjobProperties (no value needed) for more information.
| mlRemoveCollections | Remove collections from documents. Run with -PjobProperties (no value needed) for more information.
| mlRemovePermissions | Remove permissions from documents. Run with -PjobProperties (no value needed) for more information.
| mlSetCollections | Set collections on documents. Run with -PjobProperties (no value needed) for more information.
| mlSetPermissions | Set permissions on documents. Run with -PjobProperties (no value needed) for more information.

## Development tasks

These tasks are meant for stubbing out resources. mlNew[Project] is what we used in [Quick Start](https://github.com/kghmanuel/ml-gradle/wiki/I.-Quick-Start)

| Task | Description |
| --- | --- |
| mlCreateResource | Create a new resource extension in the modules services directory; use -PresourceName and -PresourceType to set the resource name and type (either xqy or sjs)
| mlCreateTransform | Create a new transform in the modules transforms directory; use -PtransformName and -PtransformType to set the transform name and type (xqy, xsl, or sjs)
| mlExportResources | Export resources based on a properties file specified via -PpropertiesFile, -Pprefix, or -Pregex; use -PincludeTypes to select resource types to export via a comma-delimited string; use -PexportPath to specify where to export resources to
| mlNewProject | Run a wizard for creating a new project, which includes running mlScaffold
| mlPrepareRestApiDependencies | Downloads (if necessary) and unzips in the build directory all mlRestApi dependencies
| mlPrintTokens | Print the customTokens map on the mlAppConfig object (typically for debugging purposes)
| mlScaffold | Generate project scaffold for a new project

## Entity Services tasks

| Task | Description |
| --- | --- |
| mlGenerateModelArtifacts | Generate model artifacts for the Entity Services models in the default directory of ./data/entity-services

## qconsole tasks
| Task | Description |
| --- | --- |
| mlExportWorkspaces | Export workspaces from qconsole
| mlImportWorkspaces | Import workspaces into qconsole

## Roxy tasks
These tasks are specially made to assist in migrating users from [ml-roxy](https://github.com/marklogic-community/roxy) to ml-gradle. A more in-depth discussion about this transition is available at [TODO: to be made]

| Task | Description |
| --- | --- |
| mlRoxyMigrateBuildSteps | Migrate build steps from deploy/app_specific.rb into custom Gradle tasks. Use -ProxyProjectPath to define the location of your Roxy project, and -PappSpecificPath to define a path other than deploy/app_specific.rb
| mlRoxyMigrateFiles | Migrate Roxy source files into this Gradle project. Use -ProxyProjectPath to define the location of your Roxy project.
| mlRoxyMigrateProject | Run all tasks for migrating a Roxy project into this Gradle project. Use -ProxyProjectPath to define the location of your Roxy project.
| mlRoxyMigrateProperties | Migrate Roxy properties into the gradle.properties file in this project. Use -ProxyProjectPath to define the location of your Roxy project.

## Shell tasks

| Task | Description |
| --- | --- |
| mlShell | Run groovysh with MarkLogic-specific support built in
