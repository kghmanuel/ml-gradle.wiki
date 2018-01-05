## What you need

1. [Gradle](https://gradle.org/install)
    - consider at least skimming through some of the following Gradle docs to get a little familiar with it:
        - [Gradle overview](https://docs.gradle.org/3.4.1/userguide/overview.html)
        - [Using Gradle from the command line](https://docs.gradle.org/3.4.1/userguide/tutorial_gradle_command_line.html)
        - [Gradle build script basics](https://docs.gradle.org/3.4.1/userguide/tutorial_using_tasks.html)
        - [The Gradle build environment and how properties are used](https://docs.gradle.org/3.4.1/userguide/build_environment.html)
        - [How to write custom Gradle tasks](https://guides.gradle.org/writing-gradle-tasks/)

2. [MarkLogic](https://developer.marklogic.com/products)
    - At least MarkLogic 8.0-4 
    - This tutorial assumes you have installed MarkLogic on localhost.

## Starting a new Gradle project with ml-gradle

1. Create a new folder to contain your project
    - for this tutorial, let's use 'petstore'.
2. Move into the project
3. Initiate the build.gradle file.
    - You can use [gradle init](https://docs.gradle.org/3.4.1/userguide/build_init_plugin.html) and add the lines below accordingly;
    - Or, create the file manually and add the lines below.

**build.gradle**

    plugins { 
      id "com.marklogic.ml-gradle" version "3.3.0"
    }

Above is a Groovy snippet to declare we are using the ml-gradle plugin. ([why Groovy?](https://docs.gradle.org/3.4.1/userguide/overview.html#sec:why_groovy))

4. Creating our initial project configuration file.
    gradle mlNew
    - The wizard will ask you several questions to help stub out a new project, which optionally includes running the "mlScaffold" task to generate some basic resources like a database file and user/role files. 

The below sections for configuring the application and adding resources are still relevant for moving past what the wizard generates for, but with ml-gradle 2.7.0, using the wizard will typically be the best way to start a new project. 

    [ant:input] Application name: [myApp]
    [ant:input] Host to deploy to: [localhost]
    [ant:input] MarkLogic admin username: [admin]
    [ant:input] MarkLogic admin password: [admin]
    [ant:input] REST API port (leave blank for no REST API server):
    [ant:input] Do you want support for multiple environments?  ([y], n)
    [ant:input] Do you want resource files for a content database and set of users/roles created? ([y], n)

    - Selecting 'y' to "multiple environments" will pre-create properties files that could be modified accordingly. Refer to the [plugin documentation](https://github.com/stevesaliman/gradle-properties-plugin) for more info about this plugin.
    - Selecting 'y' to "resource files" will pre-create various resources under the src folder (also created if not available). We'll discuss these generated files more later.

5. Deploy
    gradle mlDeploy

    - You should see some logging like this:

    :mlDeleteModuleTimestampsFile
    :mlPrepareRestApiDependencies
    :mlDeployApp
    :mlPostDeploy UP-TO-DATE
    :mlDeploy
    BUILD SUCCESSFUL
    Total time: 22.518 secs

6. Verify
