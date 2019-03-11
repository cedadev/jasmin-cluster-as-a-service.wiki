This page describes the (proposed) use of AWX resources for the JASMIN Cluster-as-a-Service system.

## Job execution

There will be a single Project for the `jasmin-appliances` Github repo. There will be a single Job Template for each cluster type referring to this Project. Each Job Template should be capable of creating, patching, upgrading, re-configuring and deleting clusters of that type depending on the variables given to it.

There will be an Inventory per cluster. The Inventory will contain a dummy variable `cluster_type` that is used to infer the cluster type for the Inventory. The Inventory will also contain all the variables needed to define a cluster. The only variable that will be set on a per-Job basis (using extra vars) is `cluster_upgrade_system_packages` (see [Playbook compatibility](../Playbook-compatibility)).

## Authentication and authorisation

All interactions between the JASMIN Cloud Portal and AWX will use a single AWX Organisation and a single service account. Options for individual sign-on were considered, but had limitations:

  * Organisation-per-project is not designed for situations where there are several homogeneous organisations, because job template names must be globally unique.
  * Team-per-project necessitates the use of an admin account anyway, as the Inventory Admin role, required for creating inventories, must be granted on the organisation level.

Authentication to the OpenStack API for Ansible modules is achieved using a custom credential type that stores an OpenStack token. An instance of this credential will be created for each job initiated by the portal using a project-scoped token for the currently logged in user.

Each project for which Cluster-as-a-Service is enabled will have an associated team in the CaaS Organisation. Each team will be granted the Execute role for each job template that they are allowed to use. Although the service account used by the portal can see everything, the portal will use these team permissions to restrict what a user can see.

Inventory names must be unique within an Organisation, so to avoid conflicts between projects they will be prefixed with the name of the project. The portal will add and remove the prefixes as needed so they are not exposed to the user.