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

The playbook

## Expected behaviour of `cluster_version` and `cluster_upgrade_system_packages`

The JASMIN Cloud Portal can trigger four types of jobs:

  1. 