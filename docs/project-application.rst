Project application
===================

Demo projects
-------------

When you first log in to `access.nrec.no`_ with your Feide
credentials, you are automatically assigned a **demo project**. You do
not need to apply for this project; it is created automatically. Demo
projects have a fixed default quota that cannot be changed, and their
instances have a maximum lifetime of 90 days.

.. _access.nrec.no: https://access.nrec.no/

Applying for additional projects
--------------------------------

If you need additional resources or want to collaborate with other
users, you can apply for different types of projects at
`request.nrec.no`_.

.. _request.nrec.no: https://request.nrec.no

* **Personal projects**: Single-user projects. Personal projects are
  usually provided a ``small`` quota, unless a valid justification is
  provided.

* **Shared projects**: Multi-user projects. Users can be added or
  removed at any time. Quotas are assigned per project and can be
  adjusted by contacting support.

* **vGPU projects**: GPU-accelerated compute for accelerated desktops,
  AI/ML workloads, and other GPU-accelerated tasks. Quotas are per
  vGPU instance and multiplied by the number of requested instances.
  See
  `Virtual GPU Accelerated instance (vGPU) <vgpu.html>`_ for
  details.


Quotas
------

Quotas are set per project type. The **default** quota is applied to
demo projects and cannot be altered.

The default quota is:

=================== ===========
 Quota               Default
=================== ===========
 Instances           2
 vCPU                2
 Memory              2048 MB
 Number of volumes   1
 Volume size         20 GB
 Volume snapshots    3
=================== ===========

The **small** tier provides:

=================== ===========
 Quota               Small
=================== ===========
 Instances           5
 vCPU                10
 Memory              16 GB
 Number of volumes   5
 Volume size         100 GB
 Volume snapshots    10
=================== ===========

The **medium** tier provides:

=================== ===========
 Quota               Medium
=================== ===========
 Instances           20
 vCPU                40
 Memory              64 GB
 Number of volumes   20
 Volume size         200 GB
 Volume snapshots    40
=================== ===========

The **large** tier provides:

=================== ===========
 Quota               Large
=================== ===========
 Instances           50
 vCPU                100
 Memory              96 GB
 Number of volumes   20
 Volume size         500 GB
 Volume snapshots    40
=================== ===========

Quota definitions
~~~~~~~~~~~~~~~~~

**Instances**
  The total number of instances that can be created in a project.

**vCPU**
  The total number of virtual CPUs available within a project.

**Memory**
  The total amount of memory available within a project.

**Number of volumes**
  In NREC, block storage is provided as volumes. The number indicates
  how many volumes are available in a project.

**Volume size**
  The total size of all volumes in a project.

**Volume snapshots**
  The total number of volume snapshots allowed in a project.
