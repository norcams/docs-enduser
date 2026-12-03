Shared high-performance computing (sHPC)
========================================

Last changed: 2026-08-28

.. contents::

.. _apply for a project: http://request.nrec.no/
.. _support page: support.html

This document describes the shared high-performance computing (sHPC)
service in NREC.

.. WARNING::
   **Instance disk robustness**

   In the sHPC service, the instance disk (also known as the OS disk) is
   stored on local storage on the hypervisor. This maximises I/O
   performance, but at the cost of robustness: a catastrophic disk
   failure means the instance disk is lost.

   Disk health monitoring mitigates this risk, but it remains higher
   than for central storage, which is more redundant. Keep anything you
   cannot afford to lose on central storage, i.e. in volumes.


How sHPC differs
----------------

The sHPC service in NREC differs slightly from the standard services.
Its purpose is to provide flavors for compute- or memory-hungry
workloads and reduce their impact on workloads in the standard
services.

* sHPC workloads still share resources, as in the standard services,
  but with much lower overcommit ratios. This gives workloads in the
  sHPC service a high level of available resources without requiring
  fully dedicated resources. It also improves overall resource
  utilization in the NREC infrastructure.

* The sHPC service has three flavor sets optimized for compute-
  intensive and memory-intensive workloads. Read more about the
  available flavors below.

* Continuous uptime is not guaranteed in the sHPC service because
  instance disks are stored locally on the hypervisors. Instances will
  be shut down during planned maintenance windows, scheduled for the
  second Tuesday of the month.


These are the key differences in the NREC infrastructure for sHPC
instances compared to normal instances:

+---------------------------------+---------------------------------+
| sHPC                            | Normal                          |
+=================================+=================================+
| AMD EPYC processors, 2nd gen    | Various Intel processor models  |
| or newer.                       | and generations.                |
+---------------------------------+---------------------------------+
| Slight overcommitment of CPU    | Resources such as CPU and memory|
| and memory for better resource  | are overcommitted, as workloads |
| utilization                     | usually don't use more than a   |
|                                 | fraction of the given resources.|
+---------------------------------+---------------------------------+
| Maintenance windows during      | No scheduled downtime for       |
| which instances are shut down   | instances.                      |
| while the NREC team upgrades    |                                 |
| the hypervisors.                |                                 |
+---------------------------------+---------------------------------+


Getting Access
--------------

Use the standard form to `apply for a project`_ and request a shared
project. Then select the "Need access to shared HPC" option to gain
access to the sHPC flavors. If you already have a shared project, use
the normal support channels described on our `support page`_ to
request access.


Flavors
-------

The sHPC flavors are divided into three categories:

+------------+-------------------+---------------------------+
|Flavor Type |Available in Region|Main Purpose               |
+============+===================+===========================+
|``shpc.m1a``|BGO, OSL           |Balanced workloads         |
+------------+-------------------+---------------------------+
|``shpc.c1a``|BGO, OSL           |Compute intensive workloads|
+------------+-------------------+---------------------------+
|``shpc.r1a``|BGO, OSL           |Memory-intensive workloads |
+------------+-------------------+---------------------------+

In addition, we have the following disk-optimized flavor sets. These
use local NVMe or SSD storage on the hypervisor:

+--------------+---------+---------------------------+
|Flavor Type   |Disk Size|Main Purpose               |
+==============+=========+===========================+
|``shpc.m1ad1``|200 GB   |Balanced workloads         |
+--------------+---------+---------------------------+
|``shpc.m1ad2``|500 GB   |Balanced workloads         |
+--------------+---------+---------------------------+
|``shpc.m1ad3``|1000 GB  |Balanced workloads         |
+--------------+---------+---------------------------+
|``shpc.m1ad4``|2000 GB  |Balanced workloads         |
+--------------+---------+---------------------------+
|``shpc.c1ad1``|200 GB   |Compute intensive workloads|
+--------------+---------+---------------------------+
|``shpc.c1ad2``|500 GB   |Compute intensive workloads|
+--------------+---------+---------------------------+
|``shpc.c1ad3``|1000 GB  |Compute intensive workloads|
+--------------+---------+---------------------------+
|``shpc.c1ad4``|2000 GB  |Compute intensive workloads|
+--------------+---------+---------------------------+

The disk-optimized flavors are identical to their ``m1a`` and ``c1a``
counterparts, except for the OS disk size. The disk-optimized flavors
are available only on request.

Detailed information about the sHPC flavors:

+---------------------+------------+-------+---------------+
| Flavor Name         |Virtual CPUs|Memory | Access        |
+=====================+============+=======+===============+
|``shpc.m1a.2xlarge`` | 8          |32 GiB | by default    |
+---------------------+------------+-------+---------------+
|``shpc.m1a.4xlarge`` | 16         |64 GiB | by default    |
+---------------------+------------+-------+---------------+
|``shpc.m1a.8xlarge`` | 32         |128 GiB| by default    |
+---------------------+------------+-------+---------------+
|``shpc.c1a.2xlarge`` | 8          |16 GiB | by default    |
+---------------------+------------+-------+---------------+
|``shpc.c1a.4xlarge`` | 16         |32 GiB | by default    |
+---------------------+------------+-------+---------------+
|``shpc.c1a.8xlarge`` | 32         |64 GiB | by default    |
+---------------------+------------+-------+---------------+
|``shpc.c1a.16xlarge``| 64         |128 GiB| by default    |
+---------------------+------------+-------+---------------+
|``shpc.r1a.xlarge``  | 4          |32 GiB |by request only|
+---------------------+------------+-------+---------------+
|``shpc.r1a.2xlarge`` | 8          |64 GiB |by request only|
+---------------------+------------+-------+---------------+
|``shpc.r1a.4xlarge`` | 16         |128 GiB|by request only|
+---------------------+------------+-------+---------------+
|``shpc.r1a.8xlarge`` | 32         |256 GiB|by request only|
+---------------------+------------+-------+---------------+
|``shpc.r1a.12xlarge``| 48         |384 GiB|by request only|
+---------------------+------------+-------+---------------+
|``shpc.r1a.16xlarge``| 64         |512 GiB|by request only|
+---------------------+------------+-------+---------------+

The term vCPU refers to physical threads, with two threads per
physical CPU core. For example, 64 vCPUs correspond to 32 physical CPU
cores with multithreading enabled.
