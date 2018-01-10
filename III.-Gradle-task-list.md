In general, tasks pre-fixed with 're', e.g. mlRedeploy, mlReloadModules, mlReloadSchemas, would involve running the undeploy tasks of its subfolders (if applicable) followed by the deploy task. 

# ml-config

All changes to files under configuration can be deployed using a single command: `mlDeploy`. However, some may prefer to only deploy what was changed and avoid having the system / cluster restart unnecessarily. The following table provides a listing of tasks and folders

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

Other tasks that affects ml-config

| Task | Description |
| --- | --- |
| mlPostDeploy | Add dependsOn to this task to add tasks at the end of mlDeploy |
| mlPostUndeploy | Add dependsOn to this task to add tasks at the end of mlUndeploy |
| mlRedeploy | Clears the modules database and then deploys the application |
| mlUndeploy | Undeploys all application resources in the configuration directory and allows for additional steps via mlPostUndeploy.dependsOn; <br><br>requires -Pconfirm=true to be set so this isn't accidentally executed |
