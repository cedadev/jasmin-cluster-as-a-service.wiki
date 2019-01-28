# JASMIN Cluster-as-a-Service

## Core Assumptions
* All work must assume OpenStack Mitaka release on VMWare-Integrated OpenStack
* All deployments will be based on CentOS base images
* AWX will be used as a single point of management for all operations (and can be used as a repository for platform state for Cluster-as-a-Service platforms).
    * Each cluster type will have an associated job template.
    * All user-customisable values should be made available through the survey of the relevant job template.
    * There will be an inventory per cluster, but the inventory will just contain a `cluster_name` and `cluster_type` (as well as the `openstack` host).
    * The current state of a cluster will be determined by the most recent job for that inventory.
* A single instance of AWX is assumed, and will not be directly connected to tenant networks.  All Ansible-driven interaction will be via bastion/jump hosts with external IPs associated.

## Slurm Platforms
* Slurm deployment will use distribution packages from OpenHPC (which is CentOS based).

## Kubernetes Platforms

## Project Storage Platforms
* Initial and baseline deployments will be served using NFS from a Cinder-backed block device.
* GlusterFS is a consideration for scaled-out deployments (the NERC Data Lab used GlusterFS for backing Kubernetes volumes).