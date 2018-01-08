II.A Project layout

This section will focus on typical project layouts.

# Basic project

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

Other directories and files can exist within the project but the above list are treated in a special way by this gradle plugin.

## databases

This will configure databases to be created. A minimum requirement is to specify the `database-name`. More information about database properties that can be configured is available [in the online documentation](https://docs.marklogic.com/REST/POST/manage/v2/databases). 

Placeholders can be used to take advantage of values configured in gradle.properties. Below is a sample configuration of a database:
```
{
  "database-name": "%%DATABASE%%",
  "schema-database": "%%SCHEMAS_DATABASE%%",
  "triggers-database": "%%TRIGGERS_DATABASE%%",
  "stemmed-searches" : true
}
```

## security - roles

This will configure the different roles that the application is expected to use. More information about database properties that can be configured is available [in the online documentation](https://docs.marklogic.com/REST/POST/manage/v2/roles). 

Placeholders can be used to take advantage of values configured in gradle.properties. Below is a sample configuration of a role:
```
{
  "role-name" : "%%mlAppName%%-role",
  "role" : [ "rest-writer", "rest-reader" ],
  "privilege" : [ {
    "privilege-name" : "any-uri",
    "action" : "http://marklogic.com/xdmp/privileges/any-uri",
    "kind" : "execute"
  }, {
    "privilege-name" : "xdbc:insert-in",
    "action" : "http://marklogic.com/xdmp/privileges/xdbc-insert-in",
    "kind" : "execute"
  }, {
    "privilege-name" : "xdmp:eval-in",
    "action" : "http://marklogic.com/xdmp/privileges/xdmp-eval-in",
    "kind" : "execute"
  } ]
}
```
It is recommended to use placeholders in defining roles to avoid overwrite from other projects.

## security - users

This will configure the different users. More information about database properties that can be configured is available [in the online documentation](https://docs.marklogic.com/REST/POST/manage/v2/users). 

Below is a sample configuration of a role:

```
{
  "role-name" : "%%mlAppName%%-role",
  "role" : [ "rest-writer", "rest-reader" ],
  "privilege" : [ {
    "privilege-name" : "any-uri",
    "action" : "http://marklogic.com/xdmp/privileges/any-uri",
    "kind" : "execute"
  }, {
    "privilege-name" : "xdbc:insert-in",
    "action" : "http://marklogic.com/xdmp/privileges/xdbc-insert-in",
    "kind" : "execute"
  }, {
    "privilege-name" : "xdmp:eval-in",
    "action" : "http://marklogic.com/xdmp/privileges/xdmp-eval-in",
    "kind" : "execute"
  } ]
}
```
Care should be taken when specifying users as these may conflict with pre-existing users.

## ml-modules - ext

This folder would contain your application logic. It is considered good practice to store all application libraries and assets in this directory to avoid any chance of naming collisions with REST API-managed modules.

## ml-modules - options

This folder contains search options that can be used as 'options' parameter to '/v1/search' REST API

//TODO: extensive list of supported folders.
