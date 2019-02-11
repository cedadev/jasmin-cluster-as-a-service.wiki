# JASMIN Cluster-as-a-Service

## High-level architecture

<img align="right" height="500" src="https://user-images.githubusercontent.com/13452123/51839334-ddd1d800-2300-11e9-94cd-5c2123024bbd.png" />

The JASMIN Cloud Portal API provides a simplified interface to the underlying OpenStack cloud that takes advantage of the assumptions we make about how a project is set up. Similarly, it will provide a "clusters" interface that can be consumed by downstream tools.

Rather than driving Ansible directly from the Cloud Portal API, AWX (or Ansible Tower) is used as a job manager. This has several advantages:

  * Provides an admin interface onto all deployed clusters.
  * Saves having to reimplement "job manager functionality" e.g. job queues, long-running process management, scheduled jobs.

## Core Assumptions
* All work must assume OpenStack Mitaka release on VMWare-Integrated OpenStack
* All deployments will be based on CentOS base images
* AWX will be used as a single point of management for all operations (and can be used as a repository for platform state for Cluster-as-a-Service platforms).
    * Each cluster type will have an associated job template.
    * All user-customisable values should be made available through the survey of the relevant job template.
    * There will be an inventory per cluster, but the inventory will just contain a `cluster_name` and `cluster_type` (as well as the `openstack` host).
    * The current state of a cluster will be determined by the most recent job for that inventory.
* A single instance of AWX is assumed, and will not be directly connected to tenant networks.  All Ansible-driven interaction will be via bastion/jump hosts with external IPs associated.
* Multi-homed networking is not required for VMs.
* Non-default security groups are not required for VMs.
* A configuration in which some nodes have floating IPs associated and others do not is required.  Flexible control is required for the allocation of floating IPs to specific groups of nodes.

## Slurm Platforms
* Slurm deployment will use distribution packages from OpenHPC (which is CentOS based).

## Kubernetes Platforms

## Project Storage Platforms
* Initial and baseline deployments will be served using NFS from a Cinder-backed block device.
* GlusterFS is a consideration for scaled-out deployments (the NERC Data Lab used GlusterFS for backing Kubernetes volumes).

## Example sequence diagram

This sequence diagram shows a cluster creation:

<p align="center"><img height="600" src="https://user-images.githubusercontent.com/13452123/51839564-76685800-2301-11e9-886a-001a2b8ad61d.png" /></p>

## Module Documentation
* [README for the JASMIN Cluster-Infra Heat module](https://github.com/cedadev/jasmin-cluster-infra-ansible/blob/master/README.md)
* [[Guide to the JASMIN-Appliances playbooks|JasminAppliances]]