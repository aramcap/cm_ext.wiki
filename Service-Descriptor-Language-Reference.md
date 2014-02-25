The Service Descriptor Language (SDL) is what is used in the `service.sdl` file to describe the CSD service to Cloudera Manager. It is worth first looking at [the CSD tutorial](wiki/A-CSD-Tutorial) to get an idea of how all the CSD components fit together. 

Below is a description of each section of the SDL in more detail. There are some structures that are shared between sections. For example, the parameters under service are the same structure as the parameters under roles. Those structures will be described at the end. 

All keys are required unless specified as optional.

###Service

This is the top level section that describes the service as a whole.

####Example
```json
{
  "name" : "ECHO",
  "label" : "Echo",
  "description" : "The echo service",
  "version" : 1,
  "runAs" : {
    "user" : "echoservice",
    "group" : "echoservice"
   },
  "maxInstances" : 1,
  "icon" : "images/icon.png",
  "compatibility" : {
    "generation" : 2,
    "cdhVersion" : {
      "min" : 4,
      "max" : 5
    }
  },
  "parcel" : {
    "repoUrl" : "http://mywebsite.com",
    "requiredTags" : [ "echo" ],
    "optionalTags" : [ "echo-plugin" ]
  },
  "serviceDependencies" : [
    {"name" : "ZOOKEEPER"}, 
    {"name" : "HDFS", "required" : "true"}
  ],
  "serviceInit" : {
    "preStartSteps" : [
      { 
        "commandName" : "CreateHomeDirCommand"
      }
    ],
    "postStartSteps" : [
      { 
        "commandName" : "CreateParamDirCommand", 
        "failureAllowed" : true
      }
    ]
  },
  "stopRunner" : {
    "relevantRoleTypes" : ["ECHO_WEBSERVER"],
    "runner" : {
      "program" : "scripts/control.sh",
      "args" : ["admin", "stopAll"]
    }, 
    "timeout" : 180000,
    "masterRole" : "ECHO_MASTER"
  }, 
  "inExpressWizard" : true,
  "rolesWithExternalLinks" : ["ECHO_MASTER_SERVER"],
  "hdfsDirs" : [ 
     {   
       "name" : "CreateUserHomeDirCommand",
       "label" : "Create Echo User Home Dir",
       "description" : "Creates the Echo user directory in HDFS",
       "directoryDescription" : "Echo HDFS user directory",
       "path" : "/user/${user}",
       "permissions" : "0750"
     }
  ],
  "commands" : [
    {
      "name" : "service_cmd1",
      "label" : "Service Cmd1 Label",
      "description" : "Service Cmd1 Help",
      "roleName" : "ECHO_WEBSERVER",
      "roleCommand" : "role_cmd1",
      "runMode" : "all"
    }
  ],
  "parameters" : "...."
}
```
#### name
This is the logical name of the service. In CM it is the service type. Cloudera Manager validates that this name is globally unique.

```json
{
  "name" : "ECHO",
}
```
**Note: must be uppercase and only contain letters, numbers and underscores**

#### label
The name that is user facing. Eg. in the "Add Service" wizard. 
```json
{  
  "label" : "Echo"
}
```

#### description
The description of the service - shown in the wizards.
```json
{  
  "description" : "The echo service"
}
```


#### version
The version of the CSD.

```json
{  
  "version" : 1
}
```

#### runAs
The default user and group to run all commands as. If the user/group does not exist, the script will fail to run. The user/group should have been created by Cloudera Manager, the system packages or parcels. The CSD system will not create users and groups. The runAs can be overridden by a CM administrator by going to Service-wide -> Advanced

```json
{  
  "runAs" : {
    "user" : "echoservice",
    "group" : "echoservice"
   }
}
```

#### maxInstances
The number of service instances this service type can have. For example, CM only allows one instance of HDFS to exist per cluster.

**optional**: Defaults to no limit

```json
{
  "maxInstances" : 1
}
```


#### icon
The path and file name to the icon that shows up beside the service.

**optional**: a default service icon exists in Cloudera Manager

```json
{
 "icon" : "images/icon.png"
}
```

#### compatibility
Describes compatibility requirements for this CSD. It is further discussed in detail [here](#compatibility)

**optional**: by default no compatibility checks are enforced.
 
```json
{
  "compatibility" : {
    "generation" : 2,
    "cdhVersion" : {
      "min" : 4,
      "max" : 5
    }
  }
}
```

| Option        | Description     | Required? |
| ------------- |-----------------| ----------|
| generation    | An integer used communicate compatibility between different CSDs of the same name. CSD compatibility is independent of versions by design. | yes |
| cdhVersion      | The range of CDH cluster versions compatible with this CSD   |   no (defaults to all) |


#### parcel 
**optional**
```json
{
 "parcel" : {
    "repoUrl" : "http://mywebsite.com",
    "requiredTags" : [ "echo" ],
    "optionalTags" : [ "echo-plugin" ]
 }
}
```

| Option        | Description     | Required? |
| ------------- |-----------------| ----------|
| repoUrl    | Automatically adds the parcel repository url to the list in Cloudera Manager. This makes deploying the associated parcel easier since the user doesn't have to manually add a parcel url. | no |
| requiredTags      | The tags that must exist in the active parcels on the cluster   |   no  |
| optionalTags      | Any parcel that has this optional tag will get their environment scripts sourced when commands are run.   |   no  |


#### serviceDependencies

**optional**

```json
{
 "serviceDependencies" : [
   {"name" : "ZOOKEEPER"}, 
   {"name" : "HDFS", "required" : "true"}
 ]
}
```
A list of structures containing a service type and if it is required. Validation is performed to make sure these services exist. Declaring a dependency on a service, means that the client configs for all dependencies will also get deployed to the process directory.


#### serviceInit
```json
{
 "serviceInit" : {
   "preStartSteps" : [
     { 
       "commandName" : "CreateHomeDirCommand"
     }
   ],
   "postStartSteps" : [
     { 
       "commandName" : "SomeCommand", 
       "failureAllowed" : true
     }
   ]
 }
}
```
In the wizard, when the service is added, it might be necessary to run some service commands before starting the service and right after starting the service. For example, creating a directory in HDFS.

* preStartSteps (optional, default [])
 * an array of service commands to execute before the service starts
 * failureAllowed (optional, default false) is it okay for the command to fail
* postStartSteps (optional, default [])
 * an array of service commands to execute after the service starts 
 * failureAllowed (optional, default false) is it okay for the command to fail
* optional
  * No commands run before and after the service is started.

#### stopRunner
```json
{
 "stopRunner" : {
  "relevantRoleTypes" : ["ECHO_WEBSERVER"],
  "runner" : {
   "program" : "scripts/control.sh",
   "args" : ["admin", "stopAll"]
  }, 
  "timeout" : 180000,
  "masterRole" : "ECHO_MASTER"
 }
} 
```
Defines a custom runner to gracefully bring down the service. After the runner completes, the remaining standing roles will be abruptly stopped.

* relevantRoleTypes
 * the types of roles to be stopped by the runner
* masterRole (optional) 
 * the role type of the master daemon. If defined, the command will only expect the script to bring down one running master, among possibly multiple masters.
* runner
 * the script to gracefully bring down the processes
 * See [Script Runner](#script-runner)
* timeout
 * the timeout in milliseconds for the runner to complete
* optional
 * When the service is stopped, each role gets a SIGTERM

#### inExpressWizard
```json
{
  "inExpressWizard" : true,
}
```
Set to true if this service should show up in the express wizard. Only services that can be fully configured from the wizard should be added to the express wizard. Otherwise the initial cluster setup will fail. 

* optional
 * defaults to false

#### rolesWithExternalLinks
```json
{
  "rolesWithExternalLinks" : ["ECHO_MASTER_SERVER"],
}
```
Specifies a list of roles that have external links that should be shown on the service main page.

* optional

#### hdfsDirs
```json
{
  "hdfsDirs" : [ 
     {   
       "name" : "CreateUserHomeDirCommand",
       "label" : "Create Echo User Home Dir",
       "description" : "Creates the Echo user directory in HDFS",
       "directoryDescription" : "Echo HDFS user directory",
       "path" : "/user/${user}",
       "permissions" : "0750"
     }
  ] 
}
```
A common requirement of services is that directories exist in HDFS with specific permissions. In order for these directories to exist the user running the command needs to have elevated HDFS privileges. To aid with this, Cloudera Manager can create the needed directories and set the proper permissions. 

* name
 * the name of the command
* label
 * the user facing name in the "Actions" dropdown list
* description
 * help string for the command 
* directoryDescription
 * description for this directory
* path
 * the path in HDFS. 
 * This can have standard [substitutions](#substitutions)
* permissions
 * Permission for the directory
* optional

#### commands
```json
{
 "commands" : [
  {
   "name" : "service_cmd1",
   "label" : "Service Cmd1 Label",
   "description" : "Service Cmd1 Help",
   "roleName" : "ECHO_WEBSERVER",
   "roleCommand" : "role_cmd1",
   "runMode" : "all"
  }
 ]
}
```
A list of service commands. A command needs to execute on a host. Since a service is an abstract entity made up of roles it does not live on a specific host. The way service commands work is they point to a role command on a specific role type.  `runMode` can be used to specify how this command should be run. 
* runMode of "all"
 * The service command will run on all the roles in the service with the required role state. The command will wait until all the roles have completed before completing this command. This is referred to a scatter-gather type of command where you want something to be executed on all the roles.
* runMode of "single" 
 * The service command will pick a single random role to run the role command. The service command will wait until the role has completed the command. This type of command is often needed if the command should only be run once, for example an "Initialization" type of command.
* optional

#### parameters
```json
{
  "parameters" : "...."
}
```
* an array of parameters used to configure the service. See [Parameters](#parameters)
* optional

***

### Roles

A service can have list of role types. These role of a specific role type is associated with a process on a host. 

#### Example
```json
{
 "roles" : [
  {
   "name" : "ECHO_WEBSERVER",
   "label" : "Web Server",
   "pluralLabel" : "Web Servers",
   "startRunner" : {
     "program" : "scripts/control.sh",
     "args" : [ "start" ],
     "environmentVariables" : {
       "WEBSERVER_PORT" : "${port_num}"
      }
    },
    "externalLink" : {
      "name" : "webserver_web_ui",
      "label" : "Web Server Web UI",
      "url" : "http://${host}:${webserver_webui_port}"
    },
    "additionalExternalLinks" : [
      {
        "name" : "webserver_web_ui2",
        "label" : "Web Server WebUI2",
        "url" : "http://${host}:${webserver_webui_port}/ui2"
       }
    ],
    "topology" : {
      "minInstances" : "2",
      "maxInstances" : "10"
    },
    "logging" : {
      "dir" : "/var/log/echo",
      "filename" : "webserver.log",
      "isModifiable" : true,
      "configName" : "log.dir",
      "loggingType" : "log4j"
    },
    "commands" : [
      {
       "name" : "role_cmd1",
       "label" : "Role Cmd1 Label",
       "description" : "Role Cmd1 Help",
       "expectedExitCodes" : [0, 1, 2],
       "requiredRoleState" : "running",
       "commandRunner" : {
         "program" : "scripts/control.sh",
         "args" : ["cmd1"]
       }
      }
     ],
     "configWriter" : {
       "generators" : [
           {
             "filename" : "sample_xml_file.xml",
             "configFormat" : "hadoop_xml",
             "excludedParams" : ["service_var1", "role_var3"]
           }
         ],
         "peerConfigGenerators" : [
           {
             "filename" : "sample_master_peer_file.properties",
             "params" : ["master_server_var1"],
             "roleName" : "ECHO_MASTER_SERVER"
            }
          ]
       },
       "parameters" : "...",
    }
  ]
}
```

***


### <a name="substitutions"/> Substitutions

### <a name="parameters"/> Parameters

### <a name="script-runner"/> Script Runner

### <a name="config-writer"/> Configuration Writers

### <a name="compatibility"/> Compatibility