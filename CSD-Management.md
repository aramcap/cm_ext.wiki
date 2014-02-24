For the first release of the CSD framework, Cloudera Manager does not fully support a dynamic installation of CSDs. Because of this, it is advised that customers go though the full installation instructions to install a CSD. Fully installing a CSD involves the following steps

1. Copy the CSD jar to the local repository location. This location is configurable but the default is: `/opt/cloudera/csd`
1. Restart Cloudera Manager
1. Restart all Management Services

Fully uninstalling a CSD:

1. Make sure all services of the CSD service type are stopped and deleted.
1. Remove the CSD jar from the local repository. 
1. Restart Cloudera Manager
1. Restart all Management Services.

**Note:** This is the only way that Cloudera recommends to our customers install/uninstall a CSD. Documentation can be found [here](http://cloudera.com/content/cloudera-content/cloudera-docs/CM5/latest/Cloudera-Manager-Managing-Clusters/cm5mc_addon_services.html)

## Partial Installation (Development Mode Only)

**WARNING WARNING, DANGER DANGER: These APIs only exist to aid development of CSDs and could disappear with the next release. There is no guarantee that there will be backwards support for them. Use at own risk.** 

During development, it is helpful to have a dynamic way of reinstalling your CSD so that you can see your changes without having to restart Cloudera Manager. In Cloudera Manager 5 there are a few management APIs to help developers while they write their CSD. 

##List 

Reveals the internal state of the CSD repository since the last refresh (or restart).

**Request:**

```
GET /cmf/csd/list
```

**Sample Response:**
```json
{
    "message": "OK",
    "data": {
        "externalRootPath": "/opt/cloudera/csd",
        "internalRootPath": "/usr/share/cmf/csd",
        "availableCsds": [
            {
                "csdName": "SPARK",
                "source": "/usr/share/cmf/csd/SPARK-1.0-20140220.014146-19.jar",
                "isInstalled": true,
                "hasPlaceholder": false
            },
            {
                "csdName": "TESTCSD",
                "source": "/opt/cloudera/csd/TESTCSD-1.0.jar",
                "isInstalled": false,
                "hasPlaceholder": false
            }
        ],
        "shadowedCsds": [],
        "placeholderHandlers": [],
        "invalidCsds": {},
        "repoEnabled": true
    }
}
```

##Refresh

Refreshes the CSD repository and lists all the CSDs found with any validation errors. Refreshing does not install any CSDs.

**Request:**

```
GET /cmf/csd/refresh
```

**Response**

Same as **List**.

##Install

Once the CSD is listed in the repository without any errors, it can be installed. Installing a CSD registers the CSD service type with Cloudera Manager and then is available in the "Add Services" wizard.

**Request:**

```
GET /cmf/csd/install?csdName=<name>
```

**Response:**
```json
{
    "message": "OK",
    "data": null
}
```

##Uninstall

Uninstalling a CSD will remove the service type from the "Add Services" wizard. 

**Request:**
```
GET /cmf/csd/uninstall?csdName=<name>
```

**Response:**
```json
{
    "message": "OK",
    "data": null
}
```

If a service of this service type exists on the cluster, this command will fail with the following error:
```json
{
    "message": "CSD [<name>] cannot be uninstalled since services [<service_name1>,<service_name2>] are still using the CSD",
    "data": null
}
```
To uninstall the CSD, the services will first need to be removed from the cluster. Only then can the CSD be uninstalled.

There is an option to force the uninstallation of the CSD. You can pass `force=true` and the CSD will be uninstalled and a placeholder service type handler will be added for any services of that type that exist on the cluster. This operation is only recommended if the CSD will be added again.

##Reinstall

Reinstalls all the installed CSDs - available CSDs that are not installed won't get touched. 

**Request:**
```
GET /cmf/csd/reinstall
```

**Response:**
```json
{
    "message": "OK",
    "data": null
}
```

During normal development when you make a change to a CSD, you will need to do the following things:

1. Refresh the repo: `GET <hostname:port>/cmf/csd/refresh`
1. Check your CSD doesn't have any validation errors
1. Uninstall your CSD, probably with a force `GET <hostname:port>/cmf/csd/uninstall?csdName=<csd_name>&force=true`
1. Install your CSD `GET <hostname:port>/cmf/csd/install?csdName=<csd_name>`

The reinstall command will do all of these operations on the installed CSDs. If there is a validation error on any of the installed CSDs after refresh, the operation will not proceed. This allows the developer to fix any validation error that surface before proceeding again.

## Limitations

Partial Installation of CSDs is *not* recommended for customers. There may be some unpredictable behavior when partially installing CSDs. Known issues/limitations include:

1. Monitoring does not work on a partially installed CSDs
1. Graphs might show errors because of unknown entity types.

 