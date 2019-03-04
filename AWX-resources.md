This page describes the (proposed) use of AWX resources for the JASMIN Cluster-as-a-Service system.

## Job execution

There will be a single Project for the `jasmin-appliances` Github repo. There will be a single Job Template for each cluster type referring to this Project. Each Job Template should be capable of creating, patching, upgrading, re-configuring and deleting clusters of that type depending on the variables given to it.

There will be an Inventory per cluster. The Inventory will contain a dummy variable `cluster_type` that is used to infer the cluster type for the Inventory. The Inventory will also contain all the variables needed to define a cluster. The only variable that will be set on a per-Job basis (using extra vars) is `cluster_upgrade_system_packages` (see [Playbook compatibility](../Playbook-compatibility)).

## Authentication and authorisation

In production, AWX will authenticate users using JASMIN's LDAP directory. Membership of any organisations/teams corresponding to OpenStack projects will be controlled by LDAP groups.

In development, users can be manually created with the same username and password as OpenStack for testing. Similarly, membership of any organisations/teams can be done manually.

The JASMIN Cloud Portal will create an AWX session using the user's username and password when they sign in.

Authentication to the OpenStack API for Ansible modules will be achieved by creating/updating a *user-scoped* OpenStack credential for each OpenStack project that the user belongs to at sign-in time. These credentials will contain the username and (encrypted) password of the user, which is known in plain-text at sign-in. The appropriate credential will be used when a job is triggered to create, update or delete a cluster.

For separation of projects, there are two possible levels of separation in AWX - Organisations and Teams. Both are capable of providing per-project isolation - even if a user logged directly into AWX they could only see the resources that belong to their tenancy.

## Option 1 - Organisation per project

Pros:

  * All operations can be performed by the authenticated user.
    * Users can be granted the Inventory Admin role without exposing the inventories of other projects.
    * Removes the need for the JASMIN Cloud Portal to have a special service account.

Cons:

  * Projects and Job Templates cannot be shared between Organisations, so a copy of the relevant resources must be maintained for each Organisation.
    * Counter: Updates to Organisations, Projects and Job Templates should be scripted using Ansible anyway.

## Option 2 - Single CaaS Organisation, Team per project

Pros:

  * Can maintain a single set of Projects and Templates for all Teams. Execute access can be granted on a per-Team basis.
  * Could use the same AWX instance for other things if desired (probably not desirable anyway...).

Cons:

  * Inventory names must be unique within an Organisation, so to avoid conflicts we must prefix Inventory names with the project name.
    * Counter: Users do not get direct access to AWX - the JASMIN Cloud Portal can deal with adding/removing prefixes.
  * Inventories can only be added by users with the "Inventory Admin" role, which is an Organisation-level thing.
    * Inventory admins can see and modify **all the Inventories in the Organisation**.
    * Counter: Users do not get direct access to AWX - the JASMIN Cloud Portal could have an Inventory Admin account that it uses for creating inventories.
