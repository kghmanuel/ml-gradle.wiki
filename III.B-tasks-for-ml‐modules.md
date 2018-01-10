In general, tasks pre-fixed with 're', e.g. mlRedeploy, mlReloadModules, mlReloadSchemas, would involve running the undeploy tasks of its subfolders (if applicable) followed by the deploy task. 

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