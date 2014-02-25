The Service Descriptor Language (SDL) is what is used in the `service.sdl` file to describe the CSD service to Cloudera Manager. It is worth first looking at [the CSD tutorial](wiki/A-CSD-Tutorial) to get an idea of how all the CSD components fit together. 

Below is a description of each section of the SDL in more detail. There are some structures that are shared between sections. For example, the parameters under service are the same structure as the parameters under roles. Those structures will be described at the end. 

##Service

This is the top level section that describes the service as a whole.

###Example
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
    {
     "name" : "ZOOKEEPER"
    }, 
    {
      "name" : "HDFS", 
      "required" : "true"
    }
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
  "parameters" : "..."
}
```
### name
This is the logical name of the service. In CM it is the service type. Cloudera Manager validates that this name is globally unique.

**Required?**: Yes

```json
{
  "name" : "ECHO",
}
```
**Note: must be uppercase and only contain letters, numbers and underscores**

### label
The name that is user facing. Eg. in the "Add Service" wizard. 

**Required?**: Yes

```json
{  
  "label" : "Echo"
}
```

### description
The description of the service - shown in the wizards.

**Required?**: Yes

```json
{  
  "description" : "The echo service"
}
```


### version
The version of the CSD.

**Required?**: Yes

```json
{  
  "version" : 1
}
```

### runAs
The default user and group to run all commands as. If the user/group does not exist, the script will fail to run. The user/group should have been created by Cloudera Manager, the system packages or parcels. The CSD system will not create users and groups. The runAs can be overridden by a CM administrator by going to Service-wide -> Advanced

**Required?**: Yes

```json
{  
  "runAs" : {
    "user" : "echoservice",
    "group" : "echoservice"
   }
}
```

### maxInstances
The number of service instances this service type can have. For example, CM only allows one instance of HDFS to exist per cluster.

**Required?**: No, defaults to no limit

```json
{
  "maxInstances" : 1
}
```


### icon
The path and file name to the icon that shows up beside the service.

**Required?**: No, a default service icon exists in Cloudera Manager

```json
{
 "icon" : "images/icon.png"
}
```

### compatibility
Describes compatibility requirements for this CSD. It is further discussed in detail [here](#compatibility)

**Required?**: No, by default no compatibility checks are enforced.
 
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

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| generation    | An integer used communicate compatibility between different CSDs of the same name. CSD compatibility is independent of versions by design. | yes |
| cdhVersion      | The range of CDH cluster versions compatible with this CSD. Defaults to all versions.   |   no |


### parcel 

**Required?**: No

```json
{
 "parcel" : {
    "repoUrl" : "http://mywebsite.com",
    "requiredTags" : [ "echo" ],
    "optionalTags" : [ "echo-plugin" ]
 }
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| repoUrl    | Automatically adds the parcel repository url to the list in Cloudera Manager. This makes deploying the associated parcel easier since the user doesn't have to manually add a parcel url. | no |
| requiredTags      | The tags that must exist in the active parcels on the cluster   |   no  |
| optionalTags      | Any parcel that has this optional tag will get their environment scripts sourced when commands are run.   |   no  |


### serviceDependencies

A list of service types that this CSD depends on. An instance of each of these services needs to exist on
the cluster before a service of this CSD can be added. Declaring a dependency on a service, means that the client configs for all dependencies will also get deployed to the process directory.

**Required?**: No

```json
{
  "serviceDependencies" : [
    {
     "name" : "ZOOKEEPER"
    }, 
    {
      "name" : "HDFS", 
      "required" : "true"
    }
  ]
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| name          | The service type | yes |
| required      | Whether an error should surface if dependency is not met. Defaults to false   |   no  |

### serviceInit

In the wizard, when the service is added, it might be necessary to run some service commands before starting the service and right after starting the service. For example, creating a directory in HDFS.

**Required?**: No, only the start service commands are run.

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

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| preStartSteps    | A list of service commands to execute before the service starts | no |
| postStartSteps   |  A list of service commands to execute after the service starts   |   no  |
| failureAllowed      | For each service command in preStartSteps or postStartSteps, is it acceptable if the commands fail. Defaults to no   |   no  |


### stopRunner

Defines a custom runner to gracefully bring down the service. After the runner completes, the remaining standing roles will be abruptly stopped.

**Required?**: No, when the service is stopped, each role gets a SIGTERM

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

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| relevantRoleTypes    |  The types of roles to be stopped by the runner. Used to know which roles to set as stopped after the command runs. If not specified, all roles are expected to be stopped. | no |
| masterRole   |  The master role name. This is used to determine when the stop command is completed. When the one of the master roles is stopped then the command is considered done. If defined, the command will only expect the script to bring down one running master, among possibly multiple masters.  |  no  |
| runner      | The script to gracefully bring down the roles. See [Script Runner](#script-runner)   |  yes  |
| timeout      | The duration to wait for the shutdown program to complete. If the program does not complete by then, the program will be aborted and the processes will be exited abruptly. Default is no timeout  |   no  |


### inExpressWizard

Set to true if this service should show up in the express wizard. Only services that can be fully configured from the wizard should be added to the express wizard. Otherwise the initial cluster setup will fail. 

**Required?**: No, defaults to false

```json
{
  "inExpressWizard" : true,
}
```

### <a name="rolesWithExternalLinks"/> rolesWithExternalLinks
Specifies a list of roles that have external links that should be shown on the service main page.

**Required?**: No

```json
{
  "rolesWithExternalLinks" : ["ECHO_MASTER_SERVER"],
}
```

### hdfsDirs
A common requirement of services is that directories exist in HDFS with specific permissions. In order for these directories to exist the user running the command needs to have elevated HDFS privileges. To aid with this, Cloudera Manager can create the needed directories and set the proper permissions. 

**Required?**: No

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

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| name    | The name of the command | yes |
| label   |  The user facing name in the "Actions" dropdown list   |   yes  |
| description      | The help string for the command    |   yes  |
| directoryDescription      | The description for this directory    |   yes  |
| path      | The path in HDFS. This can have standard [substitutions](#substitutions)   |   yes  |
| permission  | Permission for the directory  |   yes  |


### <a name="serviceCommands" /> commands
A list of service commands. A command needs to execute on a host. Since a service is an abstract entity made up of roles it does not live on a specific host. The way service commands work is they point to a [role command](#roleCommands) on a specific role type.  `runMode` can be used to specify how this command should be run. 

**Required?**: No

```json
{
 "commands" : [
  {
   "name" : "service_cmd1",
   "label" : "Service Cmd1 Label",
   "description" : "Service Cmd1 Help",
   "roleCommand" : "role_cmd1",
   "roleName" : "ECHO_WEBSERVER",
   "runMode" : "all"
  }
 ]
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| name    | The name of the command | yes |
| label   |  The user facing name in the "Actions" dropdown list   |   yes  |
| description      | The help string for the command    |   yes  |
| roleCommand      | The role command the service command will execute   |   yes  |
| roleName      | The role type the role command lives on.    |   yes  |
| runMode      | Enum of "all" or "single". See [runMode](#commandRunMode)   |   yes  |

#### <a name="commandRunMode" /> runMode

**all**
* The service command will run on all the roles in the service with the required role state. The command will wait until all the roles have completed before completing this command. This is referred to a scatter-gather type of command where you want something to be executed on all the roles.

**single** 

* The service command will pick a single random role to run the role command. The service command will wait until the role has completed the command. This type of command is often needed if the command should only be run once, for example an "Initialization" type of command.


### parameters
A list of parameters used to configure the service. See [Parameters](#parameters)

**Required?**: No

```json
{
  "parameters" : "..."
}
```

***

## Roles

A service can have list of role types. These role of a specific role type is associated with a process on a host. 

### Example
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
     "configWriter" : "...."
     "parameters" : "....",
    }
  ]
}
```

### name
This is the logical name of the role. In CM it is the role type. A current limitation is that the role type needs to be globally unique. Because of this it is suggested that the service type be prepended to the role type to make it scoped to this service. 

**Required?**: Yes

```json
{
  "name" : "ECHO_WEBSERVER",
}
```
**Note: must be uppercase and only contain letters, numbers and underscores**

### label
The name that is user facing. Eg. in the "Add Service" wizard. 

**Required?**: Yes

```json
{  
  "label" : "Web Server"
}
```

### pluralLabel
The plural name that is user facing. Shows up in the home screen. 

**Required?**: Yes

```json
{  
  "pluralLabel" : "Web Servers"
}
```

### <a name="roleStartRunner" /> startRunner
The script to run to start this role.

**Required?**: Yes

```json
{
 "startRunner" : {
   "program" : "scripts/control.sh",
   "args" : [ "start" ],
   "environmentVariables" : {
     "WEBSERVER_PORT" : "${port_num}"
   }
 }
}
```
The `startRunner` structure is of type [Script Runner](#script-runner) 

### <a name="externalLink" />externalLink

Specifies an external link that shows up in the status page of the role. This is often a Web UI for the role. If this role is present in the service [rolesWithExternalLinks](#rolesWithExternalLinks), it would be this external link that is used in the service status page.

**Required?**: No

```json
{
  "externalLink" : {
    "name" : "webserver_web_ui",
    "label" : "Web Server Web UI",
    "url" : "http://${host}:${webserver_webui_port}"
  }
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| name    | The internal identifier for the link | yes |
| label   |  The user facing name. Show up on the Status Page  |   yes  |
| url     | The url to the status page.  This can have standard [substitutions](#substitutions)   | yes  |

### additionalExternalLinks

Specifies additional external links. These links will show up alongside the [externalLink](#externalLink) on the role process page. These links will not show up in the main status page of the role. Ideally, a [externalLink](#externalLink) should first be specified before specifying additional links.

**Required?**: No

```json
{
  "additionalExternalLinks" : [
      {
        "name" : "webserver_web_ui2",
        "label" : "Web Server WebUI2",
        "url" : "http://${host}:${webserver_webui_port}/ui2"
       }
    ]
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| name    | The internal identifier for the link | yes |
| label   |  The user facing name.  |   yes  |
| url     | The url to the status page.  This can have standard [substitutions](#substitutions)   | yes | 

### topology

Provides restrictions on the number of instance of this role type should exist on the cluster. For example, a singleton type role like a master can have `minInstaces = 1` and `maxInstances = 1`. 

**Required?**: No

```json
{
  "topology" : {
    "minInstances" : "2",
    "maxInstances" : "10"
  }
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| minInstances   | The minimum number of instances. Defaults to 1. | no |
| maxInstances   | The maximum number of instances. Default is no limit  |   no  |

### logging

Instructs Cloudera Manager where the logging location of the role log file is. By specifying this structure, the CSD can also participate in log collection when a support bundle is requested. In addition, if the loggingType of `log4j` is set, then a log4j.properties file is generated from user provided configuration and sent to the agent's process directory. The start script can then place the log4j.properties file in the appropriate location where the role process can read it.

**Required?**: No

```json
{
  "logging" : {
    "dir" : "/var/log/echo",
    "filename" : "webserver.log",
    "isModifiable" : true,
    "configName" : "log.dir",
    "loggingType" : "log4j"
  }
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| dir   | The location on disk where the logs are written. This directory gets created automatically by the CM agent. | yes |
| filename   | The log file name.  |  yes  |
| isModifiable   | Whether the directory should be exposed in CM UI for modification. Default is false.   |  no  |
| configName   | The name of the configuration key to output when being written to a config file. Default is "log_dir"  |  no  |
| loggingType   | Enum of "log4j" or "other". Defaults to "other". See [loggingType](#loggingType) |  no  |

#### <a name="loggingType" /> loggingType

**log4j**

* Cloudera Manager auto-generates the following parameters for the role:
 * Log Threshold
 * Max file size
 * Max backup index size
 * Log4j safety valve
* A log4j.properties file is generated and deployed to the process directory. 

**other** 
* Cloudera Manager doesn't do anything special for this logging type.

### <a name="roleCommands" /> commands

A list of commands that can be run on the role. A command as a few pieces of metadata but essentially it is a script that gets executed on the host of the role. The command script should return one of a predefined list of exit codes to be considered successful. This is the building block for a [service commands](#serviceCommands)

**Required?**: No

```json
{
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
 ]
}
```

| Key           | Description     | Required? |
| ------------- |-----------------| ----------|
| name   | The internal name of the role command. | yes |
| label   | The user facing name in the "Actions" dropdown list  |  yes  |
| description   | The help text for the command.  |  yes  |
| expectedExitCodes   | The exit codes from the command that are expected. If an exit code doesn't is found that is not in this list, the command will be flagged as failed.  |  yes  |
| requiredRoleState   | The state the role needs to be in for the command to be available. Enum of "stopped" and "started". |  yes  |
| commandRunner | The script to execute for this command. The structure is of type [Script Runner](#script-runner) | yes |


### configWriter

Specifies what configuration files should be written out to the process directory when commands get run for this role. This includes the [start command](#roleStartRunner) and additional [role commands](#roleCommands). 

**Required?**: No

```json
{
  "configWriter" : "..."
}
```
The `configWriter` structure is of type [Configuration Writer](#config-writer) 

### parameters
A list of parameters used to configure the role. See [Parameters](#parameters). Roles inherit all the
parameters that are specified in the service.

**Required?**: No

```json
{
  "parameters" : "..."
}
```

***

## Gateway

The gateway structure is used to describe the client configuration of the service. 

```json
"gateway" : {
  "alternatives" : {
    "name" : "echo-conf",
    "priority" : 50,
    "linkRoot" : "/etc/echo"
  },
  "scriptRunner" : {
    "program" : "scripts/cc.sh",
     "args" : ["deploy"]
    },
    "parameters" : "....",
    "configWriter" : "...."
  }
```



### configWriter

Specifies what configuration files should be written out to the process directory when the deploy client configuration command is run.

**Required?**: No

```json
{
  "configWriter" : "..."
}
```
The `configWriter` structure is of type [Configuration Writer](#config-writer) 

### parameters
A list of parameters used to configure the client configuration. See [Parameters](#parameters). 

**Required?**: No

```json
{
  "parameters" : "..."
}
```

***


### <a name="substitutions"/> Substitutions

### <a name="parameters"/> Parameters

### <a name="script-runner"/> Script Runner

### <a name="config-writer"/> Configuration Writers

### <a name="compatibility"/> Compatibility