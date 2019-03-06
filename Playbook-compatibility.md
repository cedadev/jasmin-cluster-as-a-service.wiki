This page describes the requirements that an Ansible playbook must meet to be compatible as a cluster type within the JASMIN Cluster-as-a-Service system.

In order to provide a simple, unified interface for deploying, patching, upgrading and configuring clusters to the user, playbooks must conform to an "interface" for some of the variables they accept and the expected behaviour of the playbook with respect to those variables.

## Base image for cluster nodes

In order to be sure that a cluster can scale up and down without unexpectedly rebuilding all the nodes, it is important that the base image for the cluster is fixed for the lifetime of the cluster. It is anticipated that the `jasmin-cluster-infra` role will support this automatically by creating a snapshot at cluster creation that can be used for future cluster nodes.

## Gateway hosts

Because nodes are being deployed on a private tenant network but configured from outside the tenancy, there must be some kind of gateway host through which communication can pass.

Unless completely necessary, clusters should not permanently consume an external IP (these are a scarce resource in JASMIN). For example, a SLURM cluster does not need a permanent external IP but it makes very little sense to have a Pangeo cluster without an external IP.

For clusters that have a permanent external IP, that host should be used as the gateway host. Information about the IP to use should be collected from the user (see metadata).

For clusters that do **not** have a permanent external IP, an ephemeral gateway host should be deployed, used for configuration and then destroyed. This will require that an external IP is available (or a new one can be allocated) when the deployment begins, but will be released when the deployment is complete. Ideally, an Ansible module would be developed to do this IP detection, but for the time being the variables `cluster_gw_fip_id` and `cluster_gw_fip_ip` will be used.

## Expected variables

All playbooks must accept the following variables:

| Name | Description |
| --- | --- |
| `cluster_name` | The name of the cluster. |
| `cluster_state` | Can be one of `present` or `absent`, defaulting to `present` if not given. Determines whether the cluster should be created/updated (`present`) or deleted (`absent`). |
| `cluster_network` | The id or name of the network to which nodes should be attached. |
| `cluster_keypair` | The name of the keypair to inject into nodes. |

These variables are not directly exposed to the user - instead they are set by the JASMIN Cloud Portal to the correct values. Any playbook that creates its infrastructure using the `jasmin-cluster-infra` role will automatically support these variables.

There are also two variables that determine when software should be updated:

| Name | Description |
| --- | --- |
| `cluster_upgrade_system_packages` | **Required**<br><br>Boolean (or any value convertible using the `bool` filter in Ansible) indicating whether system packages should be upgraded (i.e. the equivalent of `yum update -y`). Should default to `false` if not given. |
| `cluster_version` | **Optional**<br><br>The version of the clustering software to install. This could be a single specific version or, if the versioning is well-behaved, a defined range. For example, if the software follows SemVer, this could be a minor version (see later for examples).<br><br>This variable is intended to be used for playbooks where upgrading the version of the clustering software may result in significant changes, e.g. to the provided APIs (as is the case with Kubernetes).<br><br>If not supported or required for the cluster type, the clustering software should be upgraded when `cluster_upgrade_system_packages=true`. |

The playbook may also accept any number of additional variables. In particular, the flavor and number of nodes for each type of node in the cluster fall into this category. Values for these variables can be collected from the user (see metadata).

## Expected behaviour

The JASMIN Cloud Portal will trigger the playbook in one of five ways:

### Create
  
If no cluster with name `cluster_name` exists when the playbook is run, create the cluster with the given `cluster_version`. Behave as if `cluster_upgrade_system_packages=true`, i.e. all nodes should have the latest patches to system packages applied.

### Upgrade

If the given `cluster_version` does *not* match the installed version, upgrade the clustering software to the given version.

For example, if the clustering software follows SemVer, `cluster_version=1.13` and `1.12.2` is currently installed, then the software should be upgraded to the latest `1.13.X` version.

Since this is already a disruptive operation, system packages should also be patched (i.e. `cluster_upgrade_system_packages=true` is implied).

Ideally would be performed as a rolling update to minimise downtime.

### Patch

If the given `cluster_version` matches the currently installed version but `cluster_upgrade_system_packages=true`, upgrade system packages.

Where applicable, the clustering software should be upgraded to the latest version that still matches the given `cluster_version`. For example, if the clustering software follows SemVer, `cluster_version=1.12` is given, the installed version is `1.12.1` and `1.12.2` is available, a "patch" operation should upgrade to `1.12.2`.

This is a potentially disruptive operation, but ideally would be performed as a rolling update to minimise downtime.

### Configuration change (including number of nodes)

If the given `cluster_version` matches the installed version and `cluster_upgrade_system_packages=false`, don't upgrade any software packages.

This type of job is meant for applying changes to the additional cluster-type-specific variables that are presented to the user, for example the number of nodes in the cluster.

If adding a new node, use the same software version that is on the other nodes. For example, if `cluster_version=1.12` and the master/head node has version `1.12.1` installed, the new node should have `1.12.1` even if `1.12.2` is available. New nodes should have the latest system packages applied, as if `cluster_upgrade_system_packages=true`. This may result in some drift in package versions from the other nodes, but this should be corrected by the next patch operation.

This operation should be as non-disruptive as possible.

### Delete

If `cluster_state=absent`, delete the cluster.

## Worked Example - Kubernetes

This is a good example of how a project respecting SemVer will interact with the variables described above.

### Create

Suppose a cluster is created with the following variables:

```yaml
# Required variables
cluster_name: kubernetes-test
cluster_state: present
cluster_network: <netname>   # Immutable, omitted from now on
cluster_keypair: <keyname>   # Immutable, omitted from now on
cluster_version: "1.12"

# Cluster-specific configuration
cluster_master_flavor: j3.medium   # Immutable, omitted from now on
cluster_worker_flavor: j3.medium   # Immutable, omitted from now on
cluster_num_workers: 3
```

Then this cluster would be created with the latest 1.12.x version of Kubernetes (even if 1.13.x was available). System packages should be patched to the latest version.

### Upgrade

A subsequent upgrade job would then run the playbook with the following variables (the immutable variables from above would be present but unchanged):

```yaml
# Required variables
cluster_name: kubernetes-test
cluster_state: present
cluster_version: "1.13"

# Cluster-specific configuration
cluster_num_workers: 3
```

I.e. everything is the same except `cluster_version`. This would upgrade Kubernetes to the latest 1.13.x release, and also patch system packages.

### Patch

A subsequent patch job would run the playbook with these variables (the immutable variables from above would be present but unchanged):

```yaml
# Required variables
cluster_name: kubernetes-test
cluster_state: present
cluster_version: "1.13"
cluster_upgrade_system_packages: true

# Cluster-specific configuration
cluster_num_workers: 3
```

I.e. everything is the same except that `cluster_upgrade_system_packages: true` is given.

This should upgrade system packages, but would also upgrade to the latest 1.13.x release (but no further, even if 1.14.x is available).

### Update configuration

A subsequent configuration job might use the following variables (the immutable variables from above would be present but unchanged):

```yaml
# Required variables
cluster_name: kubernetes-test
cluster_state: present
cluster_version: "1.13"

# Cluster-specific configuration
cluster_num_workers: 10
```

In particular, `cluster_version` will stay the same and `cluster_upgrade_system_packages` is not given so should default to `false`.

In this case, the Kubernetes version should not be updated, e.g. if it is 1.13.1, it should not be upgraded to 1.13.2 even if it is available. The new nodes should have system packages upgraded, but the installed Kubernetes version should also be 1.13.1.

### Delete

To delete the cluster, `cluster_state: absent` is given (the immutable variables from above would be present but unchanged):

```yaml
# Required variables
cluster_name: kubernetes-test
cluster_state: absent
cluster_version: "1.13"

# Cluster-specific configuration
cluster_num_workers: 10
```

## Playbook implementation

In reality, the playbook implementation for this is not that complicated.

Basically, the decision on whether or not to upgrade system packages and cluster software should follow this flow chart:

![](https://user-images.githubusercontent.com/13452123/53740835-01061f00-3e8d-11e9-9b3c-b9e42588009e.png)

Apart from that, the playbook should just make the current state of the cluster match the given variables, just like an Ansible playbook would normally do. The 5 different "modes" are just portal conventions for what variables the user is allowed to modify.

## Metadata

Coming soon...