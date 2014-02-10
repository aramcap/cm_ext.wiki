To make parcels easily accessible to Cloudera Manager, we have a concept of a parcel repository. Like a yum or apt package repository, this is a remote location that CM can connect to do discover and download parcels.

# Structure of a parcel repository

A parcel repository is very simple: It consists of a directory that contains a set of parcel files and a `manifest.json` file that describes them. This simple structure allows a simple http server publishing a filesystem directory to serve as a repository