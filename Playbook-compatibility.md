This page describes the requirements that an Ansible playbook must meet to be compatible as a cluster type within the JASMIN Cluster-as-a-Service system.

In order to provide a simple, unified interface for deploying, patching, upgrading and resizing clusters to the user, playbooks must conform to an "interface" for some of the variables they accept and the expected behaviour of the playbook with respect to those variables.

## Expected variables

All playbooks must accept the following variables:

| Name | Description |
| --- | --- |
| `cluster_name` | The name of the cluster. |
| `cluster_state` | Can be one of `present` or `absent`, defaulting to `present` if not given. Determines whether the cluster should be created/updated (`present`) or deleted (`absent`). |
| `cluster_network` | The id or name of the network to which nodes should be attached. |
| `cluster_keypair` | The name of the keypair to inject into nodes. |
| `cluster_version` | The version of the clustering software to install. |
| `cluster_upgrade_system_packages` | Boolean (or any value convertible using the `bool` filter in Ansible) indicating whether system packages should be upgraded (i.e. the equivalent of `yum update -y`). Should default to false (or `no`) if not given. |

With the exception of `cluster_version`, these variables are not directly exposed to the user - instead they are set by the JASMIN Cloud Portal to the correct values.

Any additional variables that the playbook requires can be exposed to the user via metadata (discussed later).

## Expected behaviour

In particular, the JASMIN Cloud Portal has some expectations around the interaction of `cluster_version` and `cluster_upgrade_system_packages`.

The JASMIN Cloud Portal can trigger five types of jobs for a cluster:

  1. **Create**  
Create a new cluster. System packages should be patched.
  1. **Patch**  
Patch system packages, but make no other changes. This is a potentially disruptive operation, but ideally would be performed as a rolling update to minimise downtime.
  1. **Upgrade**  
Upgrade the clustering software. Since this is already a disruptive operation, system packages should also be patched. Ideally would be performed as a rolling update to minimise downtime.
  1. **Configuration change**  
Any other configuration change, e.g. adding a worker node. This should be non-disruptive.
  1. **Delete**  
Delete the cluster.