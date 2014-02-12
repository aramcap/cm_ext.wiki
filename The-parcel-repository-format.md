To make parcels easily accessible to Cloudera Manager, we have a concept of a parcel repository. Like a yum or apt package repository, this is a remote location that CM can connect to do discover and download parcels.

# Structure of a parcel repository

A parcel repository is very simple: It consists of a directory that contains a set of parcel files and a `manifest.json` file that describes them. This simple structure allows a repository to be constructed simply by publishing the directory through an http server

## Example repository layout

* manifest.json
* CDH-5.0.0-0.cdh5b2.p0.27-el5.parcel
* CDH-5.0.0-0.cdh5b2.p0.27-el6.parcel
* CDH-5.0.0-0.cdh5b2.p0.27-precise.parcel
* CDH-5.0.0-0.cdh5b2.p0.27-sles11.parcel
* CDH-5.0.0-0.cdh5b2.p0.27-wheezy.parcel

Note that as we have one parcel for each supported distro, there is a separate entry in the manifest for each of them. CM takes care of only showing a single entry in its UI and auto-selecting the right parcel file based on the installed distro on each host in a cluster.

# Building a `manifest.json` file

We recommend that you use the `make_manifest.py` tool, provided in this git repo, to build your `manifest.json` files. This automatically handles generating hashes and copying parcel metadata where appropriate.

## Example

````
$ ./make_manifest.py /var/www/parcel-repo
````