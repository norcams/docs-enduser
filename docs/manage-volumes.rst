.. |date| date::

Create and manage volumes
=========================

Last changed: |date|

.. contents::


Volumes are block storage devices that provide persistent storage for
instances. You can attach a volume to a running instance, detach it,
and attach it to another instance. You can also create a snapshot of
or delete a volume.

There are several volume types:

* **mass-storage-default**: Storage backed by spinning hard drives,
  available to all users and the default type. Users have reported
  that it can be too slow for container runtimes (Docker, containerd)
  and PostgreSQL workloads that require consistently low-latency I/O.
  Consider **mass-storage-ssd** or the OS drive for these workloads.
* **rbd**: Legacy storage backed by spinning hard drives.
* **mass-storage-ssd**: Fast storage backed by solid state drives.
  This type is available only after the NREC Team grants access. Some
  projects also have access to more specialized storage.


Create
------

In the dashboard, open the **Volumes** tab and select **Volumes**:

.. image:: images/dashboard-volumes-01.png
   :align: center
   :alt: Dashboard - Volumes -> Volumes

Click ``Create Volume`` to open the following window:

.. image:: images/dashboard-create-volume-01.png
   :align: center
   :alt: Dashboard - Create Volume

Fill in the form:

* **Volume Name**: Enter a recognizable name. (Required)
* **Description**: Optionally enter a description.
* **Volume Source**: Choose whether to create an empty volume or create
  one from an image.
* **Type**: The default type is suitable for most uses. Choose another
  type if you need SSD-backed storage or have other specific
  requirements.
* **Size**: Enter the volume size in GB.
* **Availability Zone**: Choose ``nova``.

Then click ``Create Volume``. The volume will appear as available:

.. image:: images/dashboard-create-volume-02.png
   :align: center
   :alt: Dashboard - Create Volume finished


Snapshot
--------

You can also create a snapshot of a volume. The snapshot will appear
under the **Volumes** tab:

.. image:: images/dashboard-snapshot-01.png
   :align: center
   :alt: Dashboard - Volumes -> Snapshots


Attach
------

After creating a volume, you can attach it to a virtual machine
(instance). A volume is a block storage device that can be attached to
only one instance at a time. In the **Volumes** tab, under
**Volumes**, select *Manage Attachments* from the drop-down menu:

.. image:: images/dashboard-attach-volume-01.png
   :align: center
   :alt: Dashboard - Attach volume

Select the virtual machine (instance) to which you want to attach the
volume. You usually do not need to change the device name. Then click
``Attach Volume``.

.. image:: images/dashboard-attach-volume-02.png
   :align: center
   :alt: Dashboard - Attach volume part 2

The volume is now attached to the virtual machine.

.. image:: images/dashboard-attach-volume-03.png
   :align: center
   :alt: Dashboard - Attach volume finished

Partition, format and mount
---------------------------

After attaching the volume, you can use it as a block device from
within the instance. If this is the first time you are using the
volume, you must partition, format, and mount the corresponding device
before using it. Log in to the instance as root. In the console
examples below, commands are prefixed with ``#``.

Identify the corresponding block device with ``lsblk``:

.. code-block:: console
   
   # lsblk
   NAME   MAJ:MIN RM    SIZE RO TYPE MOUNTPOINT
   vda    253:0    0      1G  0 disk
   `-vda1 253:1    0 1011.9M  0 part /
   vdb    253:16   0     10G  0 disk

The attached volume corresponds to the ``vdb`` block device. Note that
the device name may differ from this example (for instance, it may be
``/dev/sdb`` on Ubuntu or ``/dev/sd2`` on OpenBSD).

.. Important::
   Do not run the next step unless this is the first time you have used
   the volume and it contains no file system. If the volume contains
   any data, skip the ``mkfs`` command; otherwise, you will lose data.


If the block device does not contain a file system, create one. In
this example, we create an EXT4 file system directly on ``vdb`` by
running ``mkfs.ext4 /dev/vdb``. This formats the entire ``vdb`` block
device for use as one partition. Then mount the formatted device on
``/persistent01``:

.. code-block:: console

   # mkfs.ext4 /dev/vdb
   (...output omitted...)

   Create a folder and mount the volume on it:
   # mkdir /persistent01
   # mount /dev/vdb /persistent01

   Check the amount of disk space available on the file system:
   # df -h /persistent01
   Filesystem                Size      Used Available Use% Mounted on
   /dev/vdb                  9.8G    150.5M      9.2G   2% /persistent01

To mount the volume automatically after a reboot, add an entry to
``/etc/fstab``.

First, unmount the volume with ``umount /persistent01`` and verify that
it is unmounted with ``df -h``. If ``umount`` reports that the device
is busy, you can try ``umount -f`` or reboot the instance before
trying again.

It is recommended that you configure ``fstab`` to mount the volume by
UUID. If the device name changes (for example, from ``/dev/vdb`` to
``/dev/vdc``), the mount will still work. You can find the UUID with
``blkid -s UUID``.

The recommended ``fstab`` configuration may vary by Linux distribution
and by the software you use to edit the file. Consult ``man fstab`` for
guidance. In this example, add the following line to ``/etc/fstab`` to
mount the volume automatically after reboots:

.. code-block:: none

   UUID=ca81b002-1037-4698-a0a6-03f6dd4702b0       /persistent01   ext4    defaults        0 2

To apply the mount without rebooting, run ``mount -a`` and verify it
with ``df -h /persistent01``.

Finally, to allow a non-root user to read and write to the volume, use
``sudo`` to change ownership:

``sudo chown -R $USER:$USER /persistent01/``

Detach
------

To detach a volume from an instance, select *Manage Attachments* from
the drop-down menu in the **Volumes** tab.

.. image:: images/dashboard-detach-volume-01.png
   :align: center
   :alt: Dashboard - Detach volume

Select the attachment and click ``Detach Volume``.

.. image:: images/dashboard-detach-volume-02.png
   :align: center
   :alt: Dashboard - Detach volume part 2

Confirm by clicking ``Detach Volume`` in the dialog that appears:

.. image:: images/dashboard-detach-volume-03.png
   :align: center
   :alt: Dashboard - Detach volume confirmation

The volume is now detached.

Re-type
-------

You can change a volume's type, for example, from
**mass-storage-default** to **mass-storage-ssd**. This operation moves
the data from spinning disks to SSDs. It does not work for volumes
that have snapshots. You should not need to detach the volume first,
but some workloads may experience issues during the operation.
Container workloads, such as Docker, may be affected. Ensure that the
project has enough available storage for both types. To change the
volume type, select "Change Volume Type" from the drop-down menu, then
select "On Demand" under "Migration Policy".

Delete
------

To delete volumes, select the check boxes for the volumes you want to
remove in the **Volumes** tab, then click ``Delete Volumes``:

.. image:: images/dashboard-delete-volume-01.png
   :align: center
   :alt: Dashboard - Delete volumes

Confirm your choice by clicking ``Delete Volumes``:

.. image:: images/dashboard-delete-volume-02.png
   :align: center
   :alt: Dashboard - Delete volumes confirmation

The volume is then deleted.


Managing volumes with the CLI
-----------------------------

#. Create a volume:

   .. code-block:: console

     $ openstack volume create --size 10 --description "A test volume" mytestvolume
     +---------------------+--------------------------------------+
     | Field               | Value                                |
     +---------------------+--------------------------------------+
     | attachments         | []                                   |
     | availability_zone   | nova                                 |
     | bootable            | false                                |
     | consistencygroup_id | None                                 |
     | created_at          | 2016-11-11T15:41:00.171512           |
     | description         | A test volume                        |
     | encrypted           | False                                |
     | id                  | a7234dda-a97a-44c3-aa93-9b2952fd2bcf |
     | multiattach         | False                                |
     | name                | mytestvolume                         |
     | properties          |                                      |
     | replication_status  | disabled                             |
     | size                | 10                                   |
     | snapshot_id         | None                                 |
     | source_volid        | None                                 |
     | status              | creating                             |
     | type                | None                                 |
     | updated_at          | None                                 |
     | user_id             | 6bb8dbcdc9b94fff89258094bc56a49f     |
     +---------------------+--------------------------------------+

#. List servers and volumes:

   .. code-block:: console

     $ openstack volume list
     +--------------------------------------+--------------+-----------+------+-------------+
     | ID                                   | Display Name | Status    | Size | Attached to |
     +--------------------------------------+--------------+-----------+------+-------------+
     | a7234dda-a97a-44c3-aa93-9b2952fd2bcf | mytestvolume | available |   10 |             |
     +--------------------------------------+--------------+-----------+------+-------------+

     $ openstack server list
     +--------------------------------------+----------+--------+----------------------+------------+
     | ID                                   | Name     | Status | Networks             | Image Name |
     +--------------------------------------+----------+--------+----------------------+------------+
     | 5a102c14-83fd-4788-939e-bb2e635e49de | myserver | ACTIVE | public=158.39.77.147 | Fedora 24  |
     +--------------------------------------+----------+--------+----------------------+------------+

#. Attach the volume to the server:

   .. code-block:: console

     $ openstack server add volume myserver mytestvolume

   You may also use the IDs of the server and volume instead of the
   names.

#. Confirm the attachment:

   .. code-block:: console

     $ openstack volume list
     +--------------------------------------+--------------+--------+------+-----------------------------------+
     | ID                                   | Display Name | Status | Size | Attached to                       |
     +--------------------------------------+--------------+--------+------+-----------------------------------+
     | a7234dda-a97a-44c3-aa93-9b2952fd2bcf | mytestvolume | in-use |   10 | Attached to myserver on /dev/vdb  |
     +--------------------------------------+--------------+--------+------+-----------------------------------+

#. Partition, format, and mount the volume. See the section above for
   instructions.

#. Detach the volume:

   .. code-block:: console

     $ openstack server remove volume myserver mytestvolume

#. Change the volume type:

   .. code-block:: console

     $ openstack volume set --type mass-storage-ssd --retype-policy on-demand mytestvolume

#. Delete the volume:

   .. code-block:: console

     $ openstack volume delete mytestvolume

#. Confirm deletion:

   .. code-block:: console

     $ openstack volume list

