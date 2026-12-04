.. |Y| unicode:: U+2714
.. |N| unicode:: U+2716
.. |W| unicode:: U+26A0

Known Issues
============

.. contents::

Debian 12 instance loses network connectivity
---------------------------------------------

We have seen issues with GOLD Debian 12 images created before January
2025, where the instance loses network connectivity. If this applies
to you, here is how to fix it.

Root Cause
~~~~~~~~~~

At some point in the lifetime of Debian 12, the network device name
in the upstream cloud images changed from ``enp1s0`` to
``enp3s0``. The network configuration in the NREC GOLD image was still
using the previous name.

This has been permanently fixed in the GOLD images by switching to
cloud-init networking version 2, which allows wildcards in the device
name.

Verification
~~~~~~~~~~~~

First make sure that loss of network connectivity is not caused by
missing or incorrect security group rules. You can then verify that
this bug applies to your instance by running:

.. code-block:: text

   openstack console log show <server>

Alternatively, you can access the console log from the dashboard.

If the console log contains the text below, your instance is affected
by this bug:

.. code-block:: text

   ci-info: +++++++++++++++++++++++++++Net device info++++++++++++++++++++++++++++
   ci-info: +--------+-------+-----------+-----------+-------+-------------------+
   ci-info: | Device |   Up  |  Address  |    Mask   | Scope |     Hw-Address    |
   ci-info: +--------+-------+-----------+-----------+-------+-------------------+
   ci-info: | enp3s0 | False |     .     |     .     |   .   | fa:16:3e:9a:4e:de |
   ci-info: |   lo   |  True | 127.0.0.1 | 255.0.0.0 |  host |         .         |
   ci-info: |   lo   |  True |  ::1/128  |     .     |  host |         .         |
   ci-info: +--------+-------+-----------+-----------+-------+-------------------+
   ci-info: +++++++++++++++++++Route IPv6 info+++++++++++++++++++
   ci-info: +-------+-------------+---------+-----------+-------+
   ci-info: | Route | Destination | Gateway | Interface | Flags |
   ci-info: +-------+-------------+---------+-----------+-------+
   ci-info: +-------+-------------+---------+-----------+-------+

In the output above, you can see that the network device ``enp3s0`` is
down and the routing table is empty.

How to fix
~~~~~~~~~~

Follow these steps to fix the issue:

#. We have a Debian 12 instance with no network connectivity:

   .. figure:: images/debian12-failed-image-01.png
      :align: center
      :alt: Failed Debian 12 instance

#. Select **Rescue Instance** in the drop-down menu:

   .. figure:: images/debian12-failed-image-02.png
      :align: center
      :alt: Rescue Instance
   
#. Select **GOLD Debian 12** as the rescue image and click **Confirm**:

   .. figure:: images/debian12-failed-image-03.png
      :align: center
      :alt: Rescue Image

#. The instance will now boot into rescue mode, using the image you
   selected as the base. Log in to the instance via SSH:

   .. code-block:: console

      $ ssh -l debian 2001:700:2:8301::129d
      ...
      debian@deb12-fail:~$ 

#. Become root:

   .. code-block:: console

      debian@deb12-fail:~$ sudo -i
      root@deb12-fail:~# 

#. Create a mount point for the original image:

   .. code-block:: console

      root@deb12-fail:~# mkdir /rescue

#. Mount the original image:

   .. code-block:: console

      root@deb12-fail:~# mount /dev/sdb1 /rescue

#. Replace the file ``custom-networking.cfg`` with the one from the
   rescue image:

   .. code-block:: console

      root@deb12-fail:~# cp /etc/cloud/cloud.cfg.d/custom-networking.cfg /rescue/etc/cloud/cloud.cfg.d/

#. Remove the contents of ``/rescue/var/lib/cloud`` so that cloud-init
   runs again at the next boot:

   .. code-block:: console

      root@deb12-fail:~# rm -rf /rescue/var/lib/cloud/*
      
#. Unmount the original image:

   .. code-block:: console

      root@deb12-fail:~# umount /rescue

#. Log out from the rescue instance, go back to the dashboard and
   select **Unrescue Instance**:

   .. figure:: images/debian12-failed-image-04.png
      :align: center
      :alt: Unrescue Instance

That is all. The Debian 12 instance will now boot with the changes we
made, and networking should work.

Note that because we re-ran cloud-init, items such as SSH host keys
will have changed.


SSH keys with Windows instances
-------------------------------

There are certain limitations when using various types of SSH
keys with Windows instances. While all normal SSH keys work for
simply connecting to an instance, there are limitations to consider if
you want to use an SSH key to retrieve the Admin password.

+-----------------------------+------------+--------------------------+--------------------------+-------------------------------------+
| Key                         | Connecting | Retrieve password in CLI | Retrieve password in GUI | How to create key                   |
+=============================+============+==========================+==========================+=====================================+
| ed25519                     | |Y|        | |N|                      | |N|                      | ``ssh-keygen -t ed25519``           |
+-----------------------------+------------+--------------------------+--------------------------+-------------------------------------+
| ecdsa                       | |Y|        | |N|                      | |N|                      | ``ssh-keygen -t ecdsa``             |
+-----------------------------+------------+--------------------------+--------------------------+-------------------------------------+
| rsa (regular)               | |Y|        | |N|                      | |N|                      | ``ssh-keygen -t rsa -b 4096``       |
+-----------------------------+------------+--------------------------+--------------------------+-------------------------------------+
| rsa (PEM with passphrase)   | |Y|        | |Y|                      | |N|                      | ``ssh-keygen -t rsa -b 4096 -m PEM``|
+-----------------------------+------------+--------------------------+--------------------------+-------------------------------------+
| rsa (PEM without passphrase)| |Y|        | |Y|                      | |Y|                      | ``ssh-keygen -t rsa -b 4096 -m PEM``|
+-----------------------------+------------+--------------------------+--------------------------+-------------------------------------+

Our recommendations for SSH keys are:

* Whenever possible, protect your SSH key with a strong passphrase.

* **ed25519** is the strongest type overall. Use this if you do not
  have a specific reason to use something else (for example,
  retrieving the Admin password on Windows).

* **ecdsa** is acceptable, but there is no reason to prefer it over
  ed25519.

* **RSA** is acceptable but is becoming old. It is probably only a
  matter of time before RSA is considered obsolete and insecure.


(Jan 2023) New vGPU licenses in OSL
-----------------------------------

New NVIDIA Compute licenses have been issued in the OSL region. We are
transitioning to a new licensing setup as the previous scheme will
reach end of life in July 2023. The old licenses have expired. The new
licensing implies new license servers with slightly different
configuration, and the configuration resides in the instances. In
order to use the new licenses in OSL, issue the following command from
the instance::

  sudo curl https://download.iaas.uio.no/nrec/nrec-resources/files/nvidia-vgpu/jan-2023-osl-fix.sh | bash

Note that this URL is only accessible from NREC IP ranges. You should
always be wary of piping commands from URLs directly into ``bash`` as
root. To see what would be done when running the command above, run it
without piping to ``bash``, i.e.::

  curl https://download.iaas.uio.no/nrec/nrec-resources/files/nvidia-vgpu/jan-2023-osl-fix.sh

After running the command, you should see that the vGPU is licensed::

  $ nvidia-smi -q | grep -A2 'vGPU Software Licensed Product'
      vGPU Software Licensed Product
          Product Name                      : NVIDIA Virtual Compute Server
          License Status                    : Licensed (Expiry: 2023-1-31 11:32:22 GMT)

Note that this is needed only for existing instances. New GOLD images
issued on February 1, 2023 come preconfigured with the new licenses.


CentOS 8 downstream end-of-life December 31, 2021
-------------------------------------------------

A policy change from the CentOS team changed the end-of-life date from
2029 to the end of 2021, shifting focus to the CentOS Stream
distribution. The difference is that Stream is an upstream release for
Red Hat Enterprise Linux (RHEL), as opposed to a downstream
distribution as it has been. The Stream distribution releases packages
one minor version ahead of Red Hat Enterprise Linux, and for some
users this represents a stability concern. This has prompted a
community response in the form of two new downstream RHEL
distributions: Alma Linux and Rocky Linux.

The NREC Team now provides GOLD images for Alma Linux, Rocky Linux, and CentOS Stream 8.
Existing CentOS 8 instances can easily be converted to one of these
distributions, or you can create new instances. The NREC team will
provide more information on how to proceed when CentOS 8 reaches end
of life.

Please refer to :doc:`gold-image` for more information on available GOLD images.

API access
----------

All new users receive a passphrase to use against the API when they
provision a personal project (see :doc:`login`). There is currently no
way to retrieve this passphrase if it is lost. Please contact us if
you lose it.


Console considerations
----------------------

The instance web console is configured for an English (EN) keyboard
layout. This may be an issue for users with other locales, such as
Norwegian (NO). If you experience problems with key mapping (for
example, special characters mapping to unexpected keys or not working
at all), change the keyboard layout on your local system to EN. How to
do this depends on your operating system; please refer to its
documentation.

Console doesn't appear
----------------------
.. _here: http://docs.nrec.no/powercycle.html

We have recently made some changes to the console that require you to
reboot your instance. Note that you must perform a power cycle from
within OpenStack; a soft reboot does not help. We have made a short
guide on how to do that here_

SSH keys different in API and dashboard
---------------------------------------

For now, when uploading SSH keys through the dashboard, those keys are
not accessible from the API (and vice versa). Work around this issue
by uploading the SSH keys both via the dashboard and via the API.

Booting instance from a volume
------------------------------

Booting instances from volumes is an experimental feature. Several
features do not work when the instance is booted from a volume. If you
create a snapshot of the instance, the snapshot will not be
bootable. You can, however, turn off the instance and create a volume
snapshot of the boot disk. It is also not possible to attach another
volume to the instance. These constraints should be fixed in future
upgrades.

Maximum number of volume attachments to an instance
---------------------------------------------------

Currently, a bug in the upstream software stack used in our service
prevents attaching more than six volumes to a single instance. When a
user tries to attach more than six volumes, the attempt will silently
fail.

Network availability
--------------------

To use the access web page, you must use a computer at your educational
institution. Currently, this usually implies the wired network only at
the universities and colleges that are authorized for access.


No access after changed email address
-------------------------------------

Sometimes a user's primary email address changes. This is an issue
because Feide uses this email address as the user ID, and thus the
user ID and demo/personal projects in NREC are tied to this
address. The issue may arise, for example, when users change status
from student to employee or vice versa. If this situation applies to
you, please send an email to support@nrec.no including your current
and previous primary email addresses. You will then receive further
instructions on how to proceed.


Outdated size
-------------
.. _flavors: http://docs.nrec.no/changelog.html#id1

As we have updated flavors_, users who previously had access to the
larger machines may now see the size status "Outdated" on the Horizon
dashboard. These flavors are no longer available for new instances,
but this does not affect any running instances.


Missing network when provisioning from snapshot
-----------------------------------------------

Debian 9, 10
''''''''''''

IPv6 is broken in an instance started from a snapshot, and this can
also affect the original instance. If the resolver addresses are
configured using their IPv6 addresses, even IPv4 is affected. This
issue appears regardless of which network is selected for the
instance. Here is a workaround:

1. Log in to the instance as the **debian** user

#. Remove the IPv6 dhclient leases file::

     rm /var/lib/dhcp/dhclient6.eth0.leases

#. Log out and shut down the system

#. Create a snapshot

#. The original instance might be restarted at this point

You should now be able to create new machines based on this snapshot
and get fully functional networking.


CentOS 7
''''''''

.. NOTE::
   This issue only affects CentOS 7 instances provisioned from our
   GOLD image before 2019-01-01. As of January 1, 2019 the GOLD image
   for CentOS 7 is upgraded to CentOS 7.6, and the networking setup
   has been fixed.

There is an issue with CentOS and provisioning instances from a
snapshot. This is due to a local workaround we have added to mitigate
a bug in the CentOS cloud-init package. This bug is fixed in CentOS
7.6 onwards. However, for instances originally provisioned with CentOS
7.5 or older this is a problem. Here is how to fix it:

#. Log in to your instance as the **centos** user

#. Make sure that the instance is fully updated::

     sudo yum upgrade -y

#. Make sure that the instance is running at least CentOS 7.6
   (example)::

     [centos@centos ~]$ cat /etc/centos-release
     CentOS Linux release 7.6.1810 (Core)

#. Install the **NetworkManager** package::

     sudo yum -y install NetworkManager

#. Enable the **NetworkManager** service::

     sudo systemctl enable NetworkManager

#. Remove the file
   ``/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg``::

     sudo rm /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

#. Create a file ``/etc/cloud/cloud.cfg.d/custom-networking.cfg``
   with the following contents::

     network:
       version: 2
       ethernets:
         eth0:
           dhcp4: true
           dhcp6: true

After this change, you should be able to take a snapshot from the
instance, and use that snapshot to provision other
instances. Networking should just work. Note that we have introduced a
significant change to the original instance. This instance should be
rebooted after the changes, if possible.


Cannot delete DNS zones or records in dashboard
-----------------------------------------------

.. _Deleting records in CLI: dns.html#id7
.. _Deleting a zone in CLI: dns.html#id8

Currently, the GUI module for the DNS service has a JavaScript bug
that prevents deletion of zones and records from the GUI. Preliminary
testing suggests that this bug is fixed in the next release of
OpenStack (the "Rocky" release). An upgrade to the "Rocky" release is
planned later this year. For now, zones and records can be deleted
using the API, for example via the command line (CLI):

* `Deleting records in CLI`_
* `Deleting a zone in CLI`_


Web GUI does not list all records or zones if more than 20 are defined
---------------------------------------------------------------------
There is a bug in our version of OpenStack Horizon (the web GUI) where
it does not list more than 20 records or zones, and there is no
indication of this limitation. Workaround: use the CLI.


Instance name
-------------
We recommend that you name your instances using only ``[a-zA-Z0-9]``
characters to avoid maintenance issues.


Security Groups caution
-----------------------
When creating security groups via the API (for example, with
Terraform), be as explicit as possible when setting parameters. In one
case we discovered that opening a port range for all IPs without
explicitly setting ``0.0.0.0/0`` for the ``remote-ip`` parameter
(which is the default) opened all ports for all IPs. We routinely
report bugs to OpenStack developers; however, this is the workaround
for now.

Security group rules created in the dashboard are not affected by this
bug. However, make sure your CIDR notation is correct and makes sense
to avoid OpenStack "correcting" it by guessing your intentions. Use a
CIDR calculator if you are unsure.

Users are always advised to ensure that their security group rules work
as intended with respect to both IP and port filtering.

Security Groups rule description
--------------------------------

It is not possible to add a description to a security group rule due
to a bug. This will hopefully be fixed in future upgrades.

Can choose both IPv6 and dualStack
----------------------------------

.. _IPv6 or dualStack: networking.html#ipv6-or-dualstack

It is possible, when creating an instance, to select more than one
network on a single host. As described in `IPv6 or dualStack`_ you
should only select one network.

If an instance has more than one network enabled, it will most likely
not work correctly. In order to fix this issue, do the following:

#. Shut down the instance

#. In the GUI, select **Detach Interface** and select the network you
   wish to remove

#. Start the instance

It may take a few minutes for the instance to become available with
the fixed networking setup.


GOLD image may vary between regions
-----------------------------------

As our GOLD images are built separately for each region, and not necessarily on
the same day, the base upstream image may be altered between the builds. Thus
there may be some differencies between instances started at the same time in our
two regions, even though they may seem to be started from the same GOLD image.


Large files (>2 GB) fail via dashboard
--------------------------------------

Uploading files larger than approximately 2 GB to an object storage
container via the OpenStack dashboard (Horizon) fails. This is a known
limitation of the dashboard upload mechanism.

Workaround: Use an S3-compatible CLI tool such as `AWS CLI`_ for
uploading large files.

.. _AWS CLI: https://docs.nrec.no/object.html#amazon-s3-tools-s3cmd-s3
