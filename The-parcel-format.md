Put most simply, a parcel is a tarball (optionally compressed) that contains some defined metadata in addition to all the files required for the service being deployed in the parcel. If the metadata is ignored, then there is no functional difference between the parcel and an equivalent tarball.

The metadata is what allows management tools, like Cloudera Manager, to manage the parcel.

# What do we mean by "a parcel is a tarball"?

Strictly speaking, a tarball is just a tar archive that contains a bunch of files. There are no rules about the internal organisation of the files or what files are present or absent. A parcel is the same way: if we ignore the requirements around the metadata, there are no other requirements imposed on how you should organise the files in your parcel. If you already build tarballs for your service or application, you can probably turn them into parcels simply by adding the necessary metadata.

# The metadata

* [parcel.json](The parcel.json file)
* [Environment Script](The Parcel Defines Script)
* [alternatives.json](The alternatives.json file)
* [permissions.json](The permissions.json file)

# Compression

The compression formats supported for parcels is dependent on the tool that is managing them. At a minimum, uncompressed and gzip compressed tarballs **MUST** be supported. Additional compression schemes just as bz2 or lzma **MAY** be supported. For maximum compatibility, stick to uncompressed or gzip compressed parcels.

# Cloudera Manager Assumptions

Cloudera Manager makes a set of assumptions about parcels which are not inherent in the format, but have to do with the actual application/service contained within it. If this assumptions cannot be respected, the application/service may not work correctly when deployed by Cloudera Manager.

* The parcel is immutable
 * Configuring a service or running that service from a parcel should **NEVER** modify the contents of the unpacked parcel. As switching to a new parcel version involves switching to a new directory location, any changes made within the old parcel would be lost.
* The service is relocatable
 * Cloudera Manager allows users to choose where, on the filesystem, parcels are deployed for use. If the service requires that it be run from a fixed absolute path, then it may not work at all, or may only work when CM is configured to use an exact location as the parcel deployment directory. As implied by immutability, relocatability cannot be achieved by editing files inside the parcel. The location of the parcel will be provided to the parcel environment script (see format above) so that it can be known at runtime.
* The service should be able to read its configuration from a configurable external location
 * As is generally implied by the previous assumptions, the service configuration must be externally provided. A good example is Hadoop itself, where an environment variable or command line argument is used to specify the location of a directory containing all the config files.