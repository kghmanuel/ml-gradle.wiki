A typical project will have at least the following resources:
```
project_root
│       build.gradle
│       gradle.properties
│       gradle-local.properties
└───src
    └───main
        ├───ml-config
        │   ├───databases
        │   │       content-database.json
        │   │
        │   └───security
        │       ├───roles
        │       │       my-app-role.json
        │       │
        │       └───users
        │               my-app-user.json
        │    
        └───ml-modules
            ├───ext
            │       my-custom-code.xqy
            │
            └───options
                    my-rest-api-search-options.xml
```

Other directories and files can exist within the project but the following list are treated in a special way by this gradle plugin. 

# ml-config

This folder would contain various MarkLogic configuration details. These would control how resources like databases, roles, servers, etc. behave. Changes to any of the files under this folder would require the execution of the following command:

```
gradle mlDeploy
```

Smaller commands can be used to deploy specific sub-folders of this main folder. More info is available in the [Task Reference](TODO: task page to be built) page

## alert
```
alert
└───configs
    │   another-alert-config.xml
    │   sample-alert-config.xml
    │
    ├───sample-alert-config-actions
    │       log-alert.xml
    │
    └───sample-alert-config-rules
            sample-rule.xml
```
This folder is used to configure [alerting applications in MarkLogic.](https://docs.marklogic.com/guide/search-dev/alerts). A working example is available in the [examples](https://github.com/marklogic-community/ml-gradle/tree/master/examples/alert-project) of this project.

Some naming conventions are expected. An alert's rules need to be added inside a folder of the same name with suffix of "-rules" while an alert's actions can be declared inside a folder of the same name with suffix of "-actions" as shown above.

## cpf
```
cpf
├───cpf-configs
│       sample-cpf-config.json
│
├───domains
│       sample-domain.json
│
└───pipelines
        sample-pipeline.json
        status-change-handling.xml
```
More information about CPF is available in the [MarkLogic docs](https://docs.marklogic.com/guide/cpf/overview). A working example is available in the [examples](https://github.com/marklogic-community/ml-gradle/tree/master/examples/cpf-project) of this project.

Although there are no file naming rules affecting the upload, it is recommended to maintain the same prefix for related configurations.

### cpf-configs
See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/databases/[id-or-name]/cpf-configs) for what a 
CPF configuration JSON/XML file can contain.

### domains
See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/databases/[id-or-name]/domains) for what a 
CPF domain JSON/XML file can contain.

### pipelines
See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/databases/[id-or-name]/pipelines) for what a 
CPF pipeline JSON/XML file can contain.

Note that as of MarkLogic 8.0-3, the pipeline schema does not allow for a condition element to have a nested options
element. This will be fixed in 8.0-4. In the meantime, the best way to work around this is to create your own 
condition module that does not require an options element - in effect, move the logic expressed by the options element
into a custom condition. 

Additionally, files that does not end with '.json' and '.xml' are ignored.

## databases

This will configure databases to be created. A minimum requirement is to specify the `database-name`. More information about database properties that can be configured is available [in the online documentation](https://docs.marklogic.com/REST/POST/manage/v2/databases). 


## flexrep
```
flexrep
└───configs
    │   flexrep-example-domain.xml
    └───flexrep-example-domain-targets
            target-1.xml
```
### configs

Will contain a number of flexrep configurations. Each `domain-name` within each xml configuration should have a folder counterpart that contains a suffix "-targets". That folder will contain the configuration of the target host.

It's recommended that each xml configuration's name would match the `domain-name` contained within.

## forests
```
│   content-forest.json
│
└───custom-forest-example-content
        custom-forests.json
        single-custom-forest.json
```
Unless completely necessary, we recommend creating forests using the property approach, i.e. to make use of [gradle.properties](https://github.com/kghmanuel/ml-gradle/wiki/II.B-gradle.properties-reference#database-and-forest-properties). If high level of control over forest creation is needed, the following section will help.

See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/forests) for what a forest JSON/XML file can
contain.

Defining a content-forest.json file is optional - without it, ml-gradle will still create "plain vanilla" forests
for the main content database and the optional test content database. The DeployContentDatabasesCommand is configured 
to look for content-forest.json by default, and if it exists, that command will use that file for creating content
forests.

There currently isn't a command that will just iterate over every forest file in the forests directory and process it.
Instead, similar to databases, you would write a new command that reads a specific file in the forests directory.

If you do make such a command, consider extending DeployForestsCommand, which supports the tokens %%FOREST_NAME%%, 
%%FOREST_HOST%%, and %%FOREST_DATABASE%%.

Starting in version 2.3.0 of ml-gradle, both mlDeploy and mlDeployCustomForests will process
each directory under ./ml-config/forests. Each directory is assumed to be a database name, and thus the forest files
within each directory are created for the database with the same name as the directory.

Currently, only JSON files in the directories are supported. A JSON file may contain a single JSON object,
defining a single forest, or it can contain an array of many JSON objects, each defining a single forest. This
is a little different from how ml-gradle normally works, where the contents of a file match exactly what
the Management REST API expects. But in this scenario, where it's common to have many forests that are all
very similar in their configuration, it seemed worth supporting an array of objects to avoid creating a lot
of different files. 

Also, note that the custom forests all use "localhost". It's more common, in a large cluster, to specify
the exact host so you have precise control over where each forest is created.

## groups

Group configurations are used to control cache sizes of hosts that belong to a particular group. Please refer to [knowledge base](https://help.marklogic.com/Knowledgebase/Article/View/420/18/group-level-cache-settings-based-on-ram) for recommended values relative to available memory.

See [the MarkLogic docs](https://docs.marklogic.com/REST/POST/manage/v2/groups) for what a forest JSON/XML file can
contain.

## mimetypes

## security
```
├───amps
│       amp-1.json
│
├───certificate-templates
│       template-1.xml
│
├───external-security
│       external-security-1.xml.old
│
├───privileges
│       my-privilege.json
│
├───protected-collections
│       my-collection.json
│
├───roles
│       my-app-role.json
│
└───users
        my-user.json
```
### amps

Amps are used to elevate execution privileges for a particular function. See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/amps) for what an amp JSON/XML file can contain.

### certificate-templates

See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/certificate-templates) for what a certificate 
template JSON/XML file can contain.

### privileges

See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/privileges) for what a privilege JSON/XML file can contain.

### protected-collections

See [the MarkLogic docs](http://docs.marklogic.com/REST/POST/manage/v2/protected-collections) for what a protected 
collection JSON/XML file can contain.

### roles
This will configure the different roles that the application is expected to use. More information about database properties that can be configured is available [in the online documentation](https://docs.marklogic.com/REST/POST/manage/v2/roles). 

It is recommended to use placeholders in defining roles to avoid overwrite from other projects.

### users

This will configure the different users. More information about database properties that can be configured is available [in the online documentation](https://docs.marklogic.com/REST/POST/manage/v2/users). 

Care should be taken when specifying usernames as these may conflict with pre-existing users.

# ml-modules

This folder will contain application code ranging from library modules, REST API extensions, document transforms, etc. To allow the plugin to properly identify how each code is to be handled, certain naming conventions are used. Changes and additions to these files can be deployed using the following gradle task:

```
gradle mlLoadModules
```

Smaller commands can be used to deploy specific sub-folders of this main folder. More info is available in the [Task Reference](TODO: task page to be built) page

## ext

This folder would contain your application logic. It is considered good practice to store all application libraries and assets in this directory to avoid any chance of naming collisions with REST API-managed modules. Content under this folder will retain the "/ext" prefix for all files. In the example above, `my-custom-code.xqy` will get uploaded as `/ext/my-custom-code.xqy` 

## options

This folder contains search options that can be used as 'options' parameter to '/v1/search' REST API. In the example above, `my-rest-api-search-options.xqy` can be used as `/v1/search?options=my-rest-api-search-options`.

More information about search options is available [here](https://docs.marklogic.com/guide/search-dev/appendixa)

## services

This folder will contain REST API extensions and can be accessed using `/v1/ext/file-name`. More information about REST API extensions is available [here](https://docs.marklogic.com/guide/rest-dev/extensions)

## transforms

This folder will contain document transforms. These are used in conjunction with the REST API. More information about content transforms are available [here](https://docs.marklogic.com/guide/rest-dev/transforms).

## namespaces 

This folder will contain namespace declarations. More information about content transforms are available [here](https://docs.marklogic.com/guide/admin/namespaces).

## "unrecognized" directories

Prior to ml-gradle 3.0.0, the URI of each such document would include the name of the unrecognized directory, i.e.:
```
ml-modules
├───my-module
│       my-file.xqy
│
└───my-web
        my-page.html
```
will get loaded as `/my-module/my-file.xqy` and `/my-web/my-page.html` respectively.

But with version 3.0.0 and greater, the URI does not have the unrecognized directory name which will result in the files getting uploaded as `/my-file.xqy` and `/my-page.html`, respectively.

It is recommended to use "ext" and "root" for your application code.

# ml-schemas

//TODO: add info here regarding TDE and other schema related stuff.