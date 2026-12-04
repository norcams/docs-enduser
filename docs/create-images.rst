.. |date| date::

Upload and manage images
========================

Last changed: |date|

.. contents::

Instead of using our GOLD images, you can create an image by uploading
your own cloud image in raw or QCOW2 format. You can then use this
image as the base for your instances.

Upload an image
---------------

#. Log in to the dashboard

#. Select the appropriate project from the drop-down menu at the top left

#. In the Project section, go to Compute -> Images

#. Click Create Image

#. The Create Image dialog box appears

#. Enter the following values:

   +-------------------+----------------------------------------------------------------------+
   | Property          | Description                                                          |
   +===================+======================================================================+
   | Image Name        | Enter a name for the image.                                          |
   +-------------------+----------------------------------------------------------------------+
   | Image Description | Enter a description for the image.                                   |
   +-------------------+----------------------------------------------------------------------+
   | Image Source      | Browse for the image source file.                                    |
   +-------------------+----------------------------------------------------------------------+
   | Format            | Select the image format (for example, QCOW2).                        |
   +-------------------+----------------------------------------------------------------------+
   | Architecture      | Specify the architecture, for example ``i386`` for 32-bit or         |
   |                   | ``x86_64`` for 64-bit images.                                        |
   +-------------------+----------------------------------------------------------------------+
   | Minimum Disk (GB) | Leave this field empty                                               |
   +-------------------+----------------------------------------------------------------------+
   | Minimum RAM (MB)  | Leave this field empty                                               |
   +-------------------+----------------------------------------------------------------------+
   | Protected         | Choose whether only users with the appropriate permissions can        |
   |                   | delete the image.                                                    |
   +-------------------+----------------------------------------------------------------------+


Doing the same with CLI
-----------------------

The simplest way to obtain a virtual machine image that works with
OpenStack is to download one of the official images. We recommend using
images in QCOW2 format.

.. code-block:: console

    $ openstack image create --disk-format qcow2 --public --file ./cirros-x86_64-disk.img DemoImage

.. code-block:: console

    $ openstack image list
    +--------------------------------------+---------------------+-------------+
    | ID                                   | Name                | Status      |
    +--------------------------------------+---------------------+-------------+
    | 6520eb21-09b6-4745-d905-7779ac579af8 | DemoImage           | active      |
    | cbd76177-c79b-490f-9a7f-59f9eed3412e | Debian Jessie 8     | active      |
    | d175564a-156e-41c7-b2a3-fd8b018e9e11 | Outdated (Ubuntu)   | deactivated |
    | 484e5754-f4f7-409c-8ba1-454e422816b4 | Outdated (Ubuntu)   | deactivated |
    | fecf1f4d-e36d-44fe-94de-4eae707b40aa | Outdated (Ubuntu)   | deactivated |
    | 6f24613b-4f98-4caa-9bc6-0294f4c67fac | Outdated (Fedora)   | deactivated |
    | ceb6ff80-24de-460a-9ecc-85f3283aa98e | Outdated (Debian)   | deactivated |
    | d241a2b5-cd1d-4812-8d59-2ccfb1acbf88 | CentOS 7            | active      |
    +--------------------------------------+---------------------+-------------+

Useful image properties
-----------------------

When uploading custom images, you can set a few properties that provide
additional benefits, such as support for more than 28 drives per VM,
different machine topologies, and boot volumes larger than 2 TB. We
recommend setting the following properties:

.. code-block::

    hw_disk_bus: scsi
    hw_scsi_model: virtio-scsi
    hw_qemu_guest_agent: yes

You can set these properties while creating the image by using the
``--property key=value`` parameter, like this:

.. code-block:: console

   $ openstack image create --disk-format qcow2 --file fedora-coreos-34.20210919.3.0-openstack.x86_64.qcow2 \
         --property hw_disk_bus=scsi --property hw_scsi_model=virtio-scsi --property hw_qemu_guest_agent=yes \
         fedora-coreos-34.20210919.3.0-openstack.x86_64

You can also set or change properties on an existing image by using the
same ``--property key=value`` parameter, like this:

.. code-block:: console

   $ openstack image set --property hw_machine_type=q35 --property hw_video_model=virtio cirros-0.5.2-x86_64-disk

Below are some additional properties you can experiment with. Not all
images support all properties. The default values are shown on the
left, and the suggested values on the right. ``hw_machine_type`` can be
finicky on older images. ``hw_firmware_type`` currently works only on
images that support Secure Boot.

.. code-block::

    +--------------------------------------------+
    | Property            | Default  | Suggested |
    +---------------------+----------+-----------+
    | hw_machine_type:    | pc       | q35       |
    | hw_firmware_type:   | bios     | uefi      |
    | hw_video_model:     | cirrus   | virtio    |
    | hw_watchdog_action: | disabled | reset     |
    +--------------------------------------------+

You can read more about image properties here:
https://docs.openstack.org/glance/latest/admin/useful-image-properties.html
