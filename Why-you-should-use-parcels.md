As [previously discussed](Parcels: What and Why?), we designed parcels to help address challenges that we, at Cloudera, faced when trying to manage distributing CDH across a cluster and managing upgrades to CDH in a coordinated way. We also needed to account for additional services (such as Impala that wasn't initially part of CDH) and plugins (such as LZO).

These challenges are ones that will equally apply to any other services or plugins that you need to deploy across a cluster that's running CDH and managed by Cloudera Manager, so it's worth considering whether parcels can help you too.

## Distributing a set of bits to many machines is boring but non trivial

Copying bits around is not exciting, but it's very painful if you don't have any tools that automate the process. And there are a lot of tools out there, but that also means that not everyone uses the same ones. You may have some users using Puppet, Chef, Satellite server, or even a terrifying contraption built out of parallel SSH and some shell scripts. Under such circumstances, it's impossible to provide a turn-key way for your bits to get distributed as part of their existing infrastructure. You can provide some documentation on how to integrate with various tools but the only way to provide an end-to-end solution is to write it yourself.

We went through that exercise at Cloudera and Parcels was the result.