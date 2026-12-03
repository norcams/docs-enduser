.. |date| date::

NREC flavors
============

.. contents::

.. _shared High-Performance Computing (sHPC): shpc.html
.. _Virtual GPU Accelerated instance (vGPU): vgpu.html
.. _support: support.html

The NREC team provides a range of flavors based on use case and
pricing. Flavor availability generally depends on the project type.
The naming scheme broadly follows this pattern:

- ``m``: General-purpose
- ``c``: CPU-intensive
- ``d``: Disk-intensive
- ``r``: RAM-intensive
- ``win``: Windows, disk-intensive

You can see which flavors are available in your project in the
Dashboard when creating an instance: **Instances** → **Launch
Instance** → **Flavor**. You can also list them with the CLI, for
example sorted by RAM:

.. code-block:: console
   openstack flavor list --all --sort-column RAM

Personal
--------

+---------------------+------------+-------+-----------+---------------+
| Flavor Name         |Virtual CPUs|RAM    |Root disk  |Access         |
+=====================+============+=======+===========+===============+
|``m1.tiny``          |1           |512 MiB|2 GiB      |by default     |
+---------------------+------------+-------+-----------+---------------+
|``m1.small``         |1           |2 GiB  |10 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``m1.medium``        |1           |4 GiB  |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``m1.large``         |2           |8 GiB  |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``m1.xlarge``        |4           |16 GiB |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``m2.2xlarge``       |8           |32 GiB |20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``m2.4xlarge``       |16          |64 GiB |20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``m2.8xlarge``       |32          |128 GiB|20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``c1.medium``        |1           |2 GiB  |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``c1.large``         |2           |4 GiB  |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``c1.xlarge``        |4           |8 GiB  |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``c1.2xlarge``       |8           |16 GiB |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``c1.4xlarge``       |16          |32 GiB |20 GiB     |by default     |
+---------------------+------------+-------+-----------+---------------+
|``c1.8xlarge``       |32          |64 GiB |20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``d1.small``         |1           |4 GiB  |40 GiB     |OSL only, win  |
+---------------------+------------+-------+-----------+---------------+
|``d1.medium``        |1           |4 GiB  |40 GiB     |OSL only, win  |
+---------------------+------------+-------+-----------+---------------+
|``d1.large``         |2           |8 GiB  |60 GiB     |OSL only, win  |
+---------------------+------------+-------+-----------+---------------+
|``d1.xlarge``        |4           |16 GiB |80 GiB     |OSL only, win  |
+---------------------+------------+-------+-----------+---------------+
|``d1.2xlarge``       |8           |32 GiB |80 GiB     |OSL only, win  |
+---------------------+------------+-------+-----------+---------------+
|``d1.4xlarge``       |16          |64 GiB |80 GiB     |OSL only, win  |
+---------------------+------------+-------+-----------+---------------+
|``r1.medium``        |1           |8 GiB  |20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``r1.large``         |2           |16 GiB |20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``r1.xlarge``        |4           |32 GiB |20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``r1.2xlarge``       |8           |64 GiB |20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``r1.4xlarge``       |16          |128 GiB|20 GiB     |DEPRECATED     |
+---------------------+------------+-------+-----------+---------------+
|``win.small``        |1           |2 GiB  |40 GiB     |BGO only by req|
+---------------------+------------+-------+-----------+---------------+
|``win.medium``       |1           |4 GiB  |40 GiB     |BGO only by req|
+---------------------+------------+-------+-----------+---------------+
|``win.large``        |2           |8 GiB  |60 GiB     |BGO only by req|
+---------------------+------------+-------+-----------+---------------+
|``win.xlarge``       |4           |16 GiB |80 GiB     |BGO only by req|
+---------------------+------------+-------+-----------+---------------+
|``win.2xlarge``      |8           |32 GiB |80 GiB     |BGO only by req|
+---------------------+------------+-------+-----------+---------------+
|``win.4xlarge``      |16          |64 GiB |80 GiB     |BGO only by req|
+---------------------+------------+-------+-----------+---------------+

Shared
------

See the `shared High-Performance Computing (sHPC)`_ documentation.

Virtual GPU
-----------

See the `Virtual GPU Accelerated instance (vGPU)`_ documentation.

Custom
------

We also maintain custom flavors and hardware for special needs. Please
contact us via `support`_ for questions or requests.
