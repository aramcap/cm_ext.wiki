Cloudera Manager provides several different means of managing a cluster's resources. These methods are described in more detail in the [[resource management documentation|http://cloudera.com/content/cloudera-content/cloudera-docs/CM5/latest/Cloudera-Manager-Managing-Clusters/cm5mc_managing_resources.html]].

CSDs can participate in static service pools. The rest of this page describes how to add support for static service pools to a CSD.

## Control groups

The foundation of static service pools is based on Linux control groups (cgroups). Cgroups make it easy to partition a system's resources amongst different processes, ensuring that each receives a certain guaranteed proportion. The CM static service pool configuration page exposes all of this information in one central place. Moreover, the page exposes a wizard that will automatically configure cgroups cluster-wide based on per-service resource percentages provided by the user. More details can be found [[here|http://cloudera.com/content/cloudera-content/cloudera-docs/CM5/latest/Cloudera-Manager-Managing-Clusters/cm5mc_cgroups.html]]. 

To participate in the wizard, at least one role in a CSD must define a cgroup descriptor. A sample descriptor is shown below:

```json
{
  "cgroup" : {
    "cpu" : {
      "autoConfigured" : true
    },
    "memory" : {
      "autoConfigured" : true,
      "autoConfiguredMin" : 1073741824
    },
    "blkio" : {
      "autoConfigured" : true
    }
  }
}
```

Within the cgroup descriptor, each subdescriptor describes a different cgroup subsystem. If `autoConfigured` is true, the wizard will automatically configure that cgroup's resource control based on the resource percentage corresponding to this role's service. Here are the supported resource controls:

1. cpu: `cpu.shares`
1. memory: `memory.limit_in_bytes`
1. blkio: `blkio.weight`

Additionally, the memory cgroup subsystem exposes `autoConfiguredMin` which, if set, specifies the absolute minimum memory value that the wizard may use for this role.

## Cooperative memory limits

Cgroup-based memory limiting can apply to any process whatsoever, but it has a major disadvantage: when the limit is reached, the Linux kernel reclaims memory by swapping or killing the process. In lieu of cgroup memory limits, a process can implement its own memory policing system, the details of which are particular to the process in question. For example, the JVM forces users to specify a maximum heap size. Provided it doesn't use JNI or direct memory allocation, the maximum heap size serves as a proxy for a true process memory limit. In this section, we will refer to such parameters as "cooperative" memory limits.