Affinity and anti-affinity with server groups
=============================================

Last changed: 2025-03-14

.. contents::

.. _Upstream Documentation: https://docs.openstack.org/nova/latest/user/server-groups.html

A **server group** is a collection of instances that can be used to
influence how instances are placed on hypervisors relative to one
another. Server groups let you specify whether instances should run on
the same hypervisor (affinity) or on different hypervisors
(anti-affinity). Affinity can reduce network latency, while
anti-affinity can improve fault tolerance and load distribution.

See also:

* `Upstream Documentation`_


Policies and rules
------------------

Server groups can be configured with a policy and, in some cases,
additional rules. There are currently four supported policies:

**affinity** (do not use)
  Places instances in the server group on the same hypervisor.

  .. WARNING:: **NREC does not allow the affinity policy**
    Although OpenStack technically supports the affinity policy, NREC
    does not allow it in practice because it interferes with instance
    migration during hypervisor maintenance. The NREC team will delete
    server groups that use the affinity policy when they are
    encountered.

**anti-affinity**
  Places instances in the server group on separate hypervisors.

**soft-affinity**
  Attempts to place instances in the server group on the same
  hypervisor. If that is not possible, they are placed together on as
  few hypervisors as possible.

**soft-anti-affinity**
  Attempts to place instances in the server group on separate
  hypervisors. If that is not possible, they are spread across as many
  hypervisors as possible.

Only one rule is currently supported:

**max_server_per_host**
  Specifies the maximum number of instances that can be scheduled on a
  single hypervisor when using the anti-affinity policy. This rule is
  not compatible with other policies and can be specified only when
  creating the server group with the OpenStack CLI.


Usage
-----

.. IMPORTANT:: **Server groups and membership are immutable**
  Once a server group has been created, it cannot be modified. Also,
  an instance cannot move between server groups.

To create a server group named ``my-server-group`` with the
``soft-anti-affinity`` policy:

#. Navigate to **Compute** → **Server Groups**, and click on **Create
   Server Group**:

   .. figure:: images/server-groups-01.png
      :align: center
      :alt: Server Groups Tab

#. Name the server group, select the policy, and click **Submit**:
   
   .. figure:: images/server-groups-02.png
      :align: center
      :alt: Configure Server Group

#. The server group is now created:

   .. figure:: images/server-groups-03.png
      :align: center
      :alt: Configure Server Group

#. When launching an instance, you can select the server group:

   .. figure:: images/server-groups-04.png
      :align: center
      :alt: Select Server Group

Using the OpenStack CLI
~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: console

  openstack server group create --policy soft-anti-affinity my-server-group

You can use an existing server group when creating a server. Example:

.. code-block:: console

  openstack server create --hint group=my-server-group ... <NAME>
