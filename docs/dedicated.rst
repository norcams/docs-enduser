.. |date| date::

Dedicated instances
===================

Last changed: 2026-08-17

.. contents::

.. _Shared HPC: shpc.html

.. NOTE::
   The Dedicated Instances service is only available in the OSL region.

This document describes the **Dedicated Instances** service in NREC.
It differs from the general compute service in one key way:

* The resources assigned to an instance are dedicated, meaning they are
  not shared or overcommitted. This applies to CPU and RAM resources,
  which are usually shared among instances. In the Dedicated Instances
  service, physical CPU cores and memory are assigned exclusively to
  each instance.

Note that network resources, including disk I/O, are still shared
among instances on the same hypervisor.

Because these resources are dedicated, live migration between
hypervisors is difficult or impossible. As a result, downtime on a
hypervisor, including scheduled maintenance, also affects the instances
running on that hypervisor.


When to use Dedicated Instances
-------------------------------

There are two use cases where the Dedicated Instances service is
particularly useful:

**Critical Instances:**
  Instances that are business-critical for a limited period, such as
  instances running exam software. The dedicated resources guarantee
  that no other instances on the hypervisor can affect performance by causing
  resource starvation.

**High performance requirements:**
  Workloads such as high-performance computing (HPC), complex database
  engines that require predictable throughput, or instances that use
  100% CPU and/or memory for extended periods. Such instances may not
  fit in a shared environment such as `Shared HPC`_.

There may be other use cases as well.


Getting Access
--------------

To request access to this service, contact support@nrec.no.


Flavors
-------

The following flavors are currently available for dedicated instances:

+--------------------------+--------------+---------+
| Flavor name              | Virtual CPUs | Memory  |
+==========================+==============+=========+
|``dedicated.m1a.2xlarge`` | 8            | 30 GiB  |
+--------------------------+--------------+---------+
|``dedicated.m1a.4xlarge`` | 16           | 60 GiB  |
+--------------------------+--------------+---------+
|``dedicated.m1a.8xlarge`` | 32           | 120 GiB |
+--------------------------+--------------+---------+
|``dedicated.m1a.16xlarge``| 64           | 240 GiB |
+--------------------------+--------------+---------+
