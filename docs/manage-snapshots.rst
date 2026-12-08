.. |date| date::

.. _Create a Linux virtual machine: create-virtual-machine.html
.. _Upload and manage images: create-images.html
.. _troubleshooting: troubleshoot.html
.. _Frequently Asked Questions (FAQ): faq.html
.. _Downloading a snapshot: manage-snapshots.html#download

Create and manage snapshots
===========================

.. contents::

You can create a snapshot of an instance as a backup or as the source
image for new instances. Before creating one, consider the following:

* Does the instance have attached volumes? If so, you may need to
  comment out the corresponding mount entries in **/etc/fstab** so
  that instances launched from the snapshot can boot successfully.

* For a consistent snapshot to use as a source image, it is best to
  shut down the instance before taking the snapshot.


Create
------

Follow these steps to create a snapshot of an instance.

Dashboard
~~~~~~~~~

#. In the dashboard, select **Instances** in the **Compute** tab:

   .. image:: images/snapshot-01.png
      :align: center
      :alt: Dashboard - Compute -> Instances

#. Use the drop-down menu and select ``Shut off instance``:

   .. image:: images/snapshot-02.png
      :align: center
      :alt: Dashboard - Compute -> Instances -> shutoff

#. When the instance is shut off, use the drop-down menu and select
   ``Create Snapshot``:

   .. image:: images/snapshot-03.png
      :align: center
      :alt: Dashboard - Compute -> Instances -> create snapshot
   
#. Fill in the **Snapshot Name** and click on ``Create Snapshot`` in
   the window that appears:

   .. image:: images/snapshot-04.png
      :align: center
      :alt: Dashboard - Snapshot Name

The snapshot will appear under **Images** in the **Compute** tab. If
the list is long, search for part of the snapshot's name.

.. image:: images/snapshot-05.png
   :align: center
   :alt: Dashboard - Snapshot Created

.. NOTE::
   Image creation may take a long time. You may need to reload the
   browser page.

CLI
~~~

#. First list your instances (servers):

   .. code-block:: console

     $ openstack server list
     +--------------------------------------+--------+--------+----------------------------------------+---------------+----------+
     | ID                                   | Name   | Status | Networks                               | Image         | Flavor   |
     +--------------------------------------+--------+--------+----------------------------------------+---------------+----------+
     | fd35e22f-6519-46d5-95c1-01e80b02ca17 | test01 | ACTIVE | IPv6=2001:700:2:8201::1246, 10.2.2.105 | GOLD CentOS 8 | m1.small |
     +--------------------------------------+--------+--------+----------------------------------------+---------------+----------+

#. Shut down the server you want to snapshot. This step is optional,
   but skipping it may compromise the integrity of the operating
   system in the snapshot:

   .. code-block:: console

     $ openstack server stop fd35e22f-6519-46d5-95c1-01e80b02ca17

#. Take a snapshot:

   .. code-block:: console

     $ openstack server image create --name test01-snapshot fd35e22f-6519-46d5-95c1-01e80b02ca17
     (output omitted...)

#. Turn on the server (optional):

   .. code-block:: console

     $ openstack server start fd35e22f-6519-46d5-95c1-01e80b02ca17

#. List images to verify that your snapshot has been created
   (optional):
   
   .. code-block:: console

     $ openstack image list --private
     +--------------------------------------+-----------------+--------+
     | ID                                   | Name            | Status |
     +--------------------------------------+-----------------+--------+
     | 6edb8ab8-df9b-4339-b5d0-9e33d9d36e5d | my-test-image   | active |
     | 8fae2165-ef86-4e36-91a5-5caad9698aab | test01-snapshot | active |
     +--------------------------------------+-----------------+--------+


Download
--------

You may want to download a snapshot to your local computer to keep an
off-site backup or upload it to another project for use as a source
image for new instances.

You cannot download a snapshot through the dashboard; use the CLI or
API instead. The CLI steps are below.

CLI
~~~

#. List images using the option ``--private``, thus excluding official
   NREC images:

   .. code-block:: console

     $ openstack image list --private
     +--------------------------------------+-----------------+--------+
     | ID                                   | Name            | Status |
     +--------------------------------------+-----------------+--------+
     | ada4524b-72f5-4b41-b28e-1ac57c6634a0 | test01-snapshot | active |
     +--------------------------------------+-----------------+--------+

#. Download the image using the image ID. Select a name of the file
   (here: ``test01-snapshot.img``) for the ``--file`` option:

   .. code-block:: console

      $ openstack image save --file test01-snapshot.img ada4524b-72f5-4b41-b28e-1ac57c6634a0
      $ ls -lh test01-snapshot.img 
      -rw-r--r--. 1 user group 10G Feb 11 14:18 test01-snapshot.img


Upload
------

If you have previously downloaded a snapshot as described in
`Downloading a snapshot`_, you can upload it to a different project or
region. A snapshot is uploaded as an image.

.. NOTE::
   The uploaded image may not retain all the properties of the original
   image. This can cause problems, such as a change to the network
   interface name on a Debian instance. To resolve this, manually set
   the original properties on the uploaded snapshot, as described in
   `troubleshooting`_. See `Upload and manage images`_ for useful image
   properties, and `Frequently Asked Questions (FAQ)`_ for more
   information.

Dashboard
~~~~~~~~~

To upload a snapshot, navigate to **Images** and click ``Create Image``:

.. image:: images/snapshot-10.png
   :align: center
   :alt: Dashboard - Compute -> Images -> create image

In the window that appears, enter an image name (here,
"my-test-image"), select the file on your computer (here,
"test01-snapshot.img"), and choose the image format. For this example
and for previously downloaded snapshots, choose "Raw":

.. image:: images/snapshot-11.png
   :align: center
   :alt: Dashboard - Compute -> Images -> image details

You can also add a description and metadata, such as disk and memory
requirements. Click "Create Image" to continue. Images and snapshots
can be large, so uploading may take a long time.

After the image has been uploaded, it will appear in the **Images**
tab:

.. image:: images/snapshot-12.png
   :align: center
   :alt: Dashboard - Compute -> Images

CLI
~~~

.. NOTE::
   If the purpose of uploading the snapshot is to move a workload or
   instance between projects, make sure that your shell environment
   variables are set correctly:

   .. code-block:: console

      $ env | egrep '(OS_REGION_NAME|OS_PROJECT_NAME)'
      OS_REGION_NAME=osl
      OS_PROJECT_NAME=DEMO-xxxxxxxx.uio.no

   Set these variables for the project and region where you want to
   upload the snapshot. For example:

   .. code-block:: console

      $ export OS_PROJECT_NAME=PRIVATE-xxxxxxxx.uio.no

Upload the image with:

.. code-block:: console

  $ openstack image create --file test01-snapshot.img --disk-format raw my-test-image
  (output omitted)

Specify the file, disk format, and image name. You can set additional
image metadata with other options; see the output of
``openstack image create --help`` for details.


Launch
------

Dashboard: Directly from snapshot image
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Select *Images* in the *Compute* tab:

.. image:: images/create-snapshot-05.png
   :align: center
   :alt: Dashboard - Launch Snapshot

Choose the snapshot and click ``Launch``. For the remaining steps, see
`Create a Linux virtual machine`_.

The new instance will include the customizations from the original
instance.

Dashboard: By creating instance
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Follow the steps outlined in `Create a Linux virtual machine`_. The
only difference is when choosing the image from which to launch the
new instance. Choose ``Instance Snapshot`` as the boot source and your
snapshots should appear. Then choose the preferred snapshot and
proceed as normal:

.. image:: images/snapshot-06.png
   :align: center
   :alt: Dashboard - Compute -> Instances -> launch instance

You can also launch an instance from the **Images** tab. Choose the
snapshot and click ``Launch``. For the remaining steps, see `Create a
Linux virtual machine`_.

The new instance will include the customizations from the original
instance.

CLI
~~~

This will be exactly as described in `Create a Linux virtual
machine`_. Use your snapshot as the source for the instance:

.. code-block:: console

  $ openstack server create --image "test01-snapshot" --flavor m1.small \
        --security-group SSH_and_ICMP --security-group default \
        --key-name mykey --nic net-id=IPv6 myserver

Delete
------

.. NOTE::
   You cannot delete a snapshot while it is being used as the source
   image for an instance. If you try, you will see an error:

   .. image:: images/snapshot-07.png
      :align: center
      :alt: Dashboard - Delete Snapshot ERROR

To delete a snapshot that you no longer need, follow these steps:

Dashboard
~~~~~~~~~

#. Navigate to the **Images** tab under **Compute**. If the list is
   long, search for part of the image name.

   .. image:: images/snapshot-05.png
      :align: center
      :alt: Dashboard - Compute -> Images

#. Select ``Delete Image`` to delete the snapshot:

   .. image:: images/snapshot-08.png
      :align: center
      :alt: Dashboard - Compute -> Images -> delete image

You should now get a confirmation that the snapshot is deleted:

.. image:: images/snapshot-09.png
   :align: center
   :alt: Dashboard - Delete Snapshot CONFIRMATION

CLI
~~~

#. List your private images:

   .. code-block:: console

     $ openstack image list --private
     +--------------------------------------+-----------------+--------+
     | ID                                   | Name            | Status |
     +--------------------------------------+-----------------+--------+
     | 6edb8ab8-df9b-4339-b5d0-9e33d9d36e5d | my-test-image   | active |
     | 8fae2165-ef86-4e36-91a5-5caad9698aab | test01-snapshot | active |
     +--------------------------------------+-----------------+--------+

#. Delete the snapshot using the ID or name:

   .. code-block:: console

     $ openstack image delete 8fae2165-ef86-4e36-91a5-5caad9698aab

