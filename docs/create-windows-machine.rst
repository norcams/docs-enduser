.. |date| date::

Create a Windows virtual machine
================================

Last changed: |date|

.. _IPv6 or dualStack: networking.html#ipv6-or-dualstack

.. contents::

.. # .. IMPORTANT::
.. #    Because of Windows' rather steep resource demands, a demo
.. #    project will have insufficient disk quota to launch windows
.. #    instances. In other words, you will need another project with
.. #    higher quotas in order to run Windows. Ask for access to the "win" flavor.
.. # 
.. # .. TIP::
.. #    An SSH server is automatically configured
.. #    and started in your Windows Instance. It takes some time from the instance
.. #    appears configured until it is actually finished. Be patient if you want
.. #    to start an SSH session to your Windows instance.
.. # 
.. # .. NOTE::
.. #    When launching Windows instances in the BGO region, these will automatically
.. #    be activated. However, for licensing reasons, this will not as yet happen
.. #    in the OSL region, and the Windows instances there will run unactivated.
.. # 
.. # .. WARNING::
.. #    If you want to create a snapshot of a windows instance as a base for new
.. #    instances, you must run sysprep.exe in order for any instances launched from
.. #    the snapshot to work.

Caveats and Limitations
-----------------------

.. _Virtual Desktop Infrastructure (VDI) at UiO: https://www.uio.no/english/services/it/computer/vdi/

As a platform, NREC does not offer Windows-specific services like
those available in large commercial clouds such as Microsoft Azure and
Amazon AWS. There are therefore a few additional things to consider
when running Windows in NREC compared with, for example, Linux,
mostly because Windows requires a graphical console and is a
commercial product that must be licensed to remain secure over time.

The following caveats and limitations should be kept in mind when
considering Windows in NREC:

* NREC does not generally license its hypervisors for running
  Windows. Microsoft provides updates for unlicensed Windows hosts only
  for a limited period. If your Windows instance is expected to run
  longer than that, you will need to provide your own license in order
  to continue receiving updates.

  An exception applies to UiB users, who may get access to the
  **win** flavor. Instances using this flavor run on licensed
  hypervisors in the BGO region.

* NREC offers basic VNC for remote console access. This is a simple
  service and does not provide advanced remote display features. You
  should therefore set up remote access via RDP, which is superior to
  the NREC console. For even more advanced remote display features
  such as GPU acceleration, consider `Virtual Desktop Infrastructure
  (VDI) at UiO`_.

* Because of Windows' rather steep resource demands, a demo project
  will have insufficient disk quota to launch Windows instances. You
  will need another project with higher quotas in order to run
  Windows. Ask for access to the **d1** or **win** flavors.

* An SSH server is automatically configured and started in your Windows
  instance. However, it may take some time before it is fully ready,
  even after the instance appears to be configured. Be patient if you
  want to start an SSH session to your Windows instance.

* If you want to create a snapshot of a Windows instance as a base for
  new instances, you must run ``sysprep.exe`` with specific parameters
  in order for any instances launched from the snapshot to work correctly.
  The procedure with the necessary parameters is described on this page.

* The NREC platform supports only Windows Server Standard Edition. If
  you need other variants, such as Core Edition, please let us know.
  For supported Windows versions, see :doc:`nrec-gold-images`.

.. # 
.. # Supported Windows versions
.. # --------------------------
.. # 
.. # The NREC platform supports Windows Server Standard Edition only. If you
.. # need other variants like the Core Edition, please let us know.


Setting up a key pair
---------------------

For Windows instances, SSH keys can be used either to retrieve a
randomly generated password or to open an SSH session to the instance.
In either case, you will need an SSH key pair for your Windows
instance. Refer to :doc:`create-virtual-machine` for more information
about creating an SSH key pair.


Create a virtual machine
------------------------

Once you have an SSH key pair, you can proceed with creating a
virtual machine (instance). In the **Project** tab,
select **Instances**:

.. image:: images/dashboard-create-instance-01.png
   :align: center
   :alt: Dashboard - Instances

Click "Launch Instance". The following window will appear:

.. image:: images/dashboard-create-windows-01.png
   :align: center
   :alt: Dashboard - Launch instance

In this window, enter the following values:

* **Instance Name**: Choose a name for your new virtual machine.
* **Availability Zone**: Select ``bgo-default-1`` or ``osl-default-1``,
  depending on the region.
* **Instance Count**: Specify how many virtual machines to create,
  usually just one.

When you are finished with this tab, select the next one, **Source**:

.. image:: images/dashboard-create-windows-02.png
   :align: center
   :alt: Dashboard - Launch instance - Source

**Select Boot Source** should be left at "Image", which is the
default. In this case, the virtual machine will boot from a standard
cloud image. When selecting this option, you can choose from a list of
images. In our example, we have selected "GOLD Windows Server 2022 Standard".

When you are finished with this tab, select the next one, **Flavor**:

.. image:: images/dashboard-create-windows-03.png
   :align: center
   :alt: Dashboard - Launch instance - Flavor

This is where you select the flavor for the virtual machine, i.e. a
pre-defined set of compute resources. In our example, we have selected
the ``win.medium`` flavor, which is enough to run our Windows
instance. By default, you do not have access to this flavor. Request
it in your project application, or submit a support case.

When you are finished with this tab, select the next one, **Networks**:

.. image:: images/dashboard-create-windows-04.png
   :align: center
   :alt: Dashboard - Launch instance - Networks

In NREC, there are two networks to choose from: "dualStack" and
"IPv6". Both networks provide a public IPv6 address, so the difference
lies in IPv4 connectivity.

* **IPv6** provides a private IPv4 address (RFC 1918), which gives the
  instance outbound IPv4 connectivity through NAT.

* **dualStack** provides both a public IPv4 address and a public IPv6
  address.

For more information, see `IPv6 or dualStack`_.

.. NOTE::
   **Only one network!**

   The instance will not work correctly if more than one network is
   applied. Only choose one of **IPv6** or **dualStack**.

   If unsure, choose **IPv6**. Our IPv4 address space is very
   limited. Login hosts at UiO and UiB have IPv6 configured, and can
   be used to manage your instances via IPv6.

When you are finished with this tab, you can optionally add security
groups. In our example, we skip this step and create the security
group later.

Select the **Key Pair** tab:

.. image:: images/dashboard-create-windows-05.png
   :align: center
   :alt: Dashboard - Launch instance - Key Pair

Here, choose the SSH key pair you want to assign to this virtual
machine for password retrieval and SSH login. In this example, we have
created a new SSH key pair and downloaded the ``.pem`` file to our
local computer as ``windowskey.pem``.

Optionally, you can specify a one-shot configuration to be executed
when the instance starts for the first time. In this example, we want
to run a simple PowerShell script.

.. image:: images/dashboard-create-windows-05-conf.png
   :align: center
   :alt: Dashboard - Launch instance - Customization script

When you are satisfied, click "Launch Instance" to create your virtual
machine.


Allowing RDP access
-------------------

.. _Working with Security Groups: security-groups.html

.. TIP::
   An SSH server is automatically configured and started in your
   Windows instance. You will need to create a security group that
   opens port 22 in order to access it. Unlike on Linux instances, the
   username is ``Admin``. When you SSH into your Windows instance, you
   will start in a CMD shell. If you want PowerShell instead, simply
   type ``powershell``.

While we wait for the virtual machine to be created and configured, we
can create a security group for Remote Desktop Protocol (RDP) access:

Select **Security Groups** under the **Network** tab and click
**Create Security Group**:

.. image:: images/dashboard-create-windows-06.png
   :align: center
   :alt: Dashboard - Network - Security Groups

Enter a name and optionally a description, then click **Create
Security Group**. Click **Manage Rules** for your newly created
security group, and then click **Add Rule**:

.. image:: images/dashboard-create-windows-07.png
   :align: center
   :alt: Dashboard - Add Security Group Rule

``RDP`` is predefined in the system, so select it from the menu. In
this example, we limit access to an IPv4 CIDR range corresponding to
the University of Bergen campus network. Click **Add**. For more
information on this important topic, refer to `Working with Security
Groups`_.

.. IMPORTANT::
   Unlike Linux instances, Windows instances have both an internal
   Windows Firewall and external security groups. By default, the
   internal Windows Firewall has the ports for SSH open, but you still
   have to create the appropriate security groups and associate them
   with the instance in order to use the services.

.. WARNING::
   Because of recent security concerns about RDP, we have had to limit
   the internal Windows Firewall to allow connections only from the
   campus networks of the Universities of Bergen and Oslo, for both
   IPv4 and IPv6. If you are not on one of these campus networks, you
   will need to use a VPN service. Specifically, we have modified the
   rules "Remote Desktop - User Mode (TCP-In)" and "Remote Desktop -
   User Mode (UDP-In)".

If the instance is ready, we can now assign our new rule to the virtual machine.
Click your instance in the **Instances** tab, then select **Edit
Security Groups**:

.. image:: images/dashboard-create-windows-08.png
   :align: center
   :alt: Dashboard - Edit Security Groups

Click the plus sign for the new rule so that it moves to the right-hand
box, **Instance Security Groups**, and then click **Save**:

.. image:: images/dashboard-create-windows-09.png
   :align: center
   :alt: Dashboard - Edit Instance Security Groups

Optionally, you can also add a rule for ICMP access so that you can
ping the instance. This is described in the previous chapter, "Create
a Linux virtual machine".


Retrieve Admin password
-----------------------

.. TIP:: See below for how to set the Admin password instead of
   retrieving it.

The local "Administrator" account is disabled by the system a short
while after your instance is spawned. "Admin" is the only account
available for logon.

We are now almost ready to log on to the new Windows virtual machine,
but first we must retrieve the password. Select "Retrieve Password"
from the drop-down menu:

.. image:: images/dashboard-create-windows-10.png
   :align: center
   :alt: Dashboard - Access and Security - Retrieve Password

.. IMPORTANT::
   It takes some time before the password retrieval feature becomes
   available on a newly launched instance, so please be patient. Until
   the system is ready, the Retrieve Instance Password dialog will say
   "Instance Password is not set or is not yet available".

When the system is ready to decrypt the password, you will be asked for
your private key. In this example, we click "Choose File" and select
the ``.pem`` file we downloaded when creating the key pair:

.. image:: images/dashboard-create-windows-11.png
   :align: center
   :alt: Dashboard - Access and Security - Retrieve Instance Password

When you click "Decrypt Password", the password will be shown in the
"Password" field.

.. TIP::
   You can also retrieve the password from the command line by using
   the ``nova`` client. The ``openstack`` client does not currently
   implement this feature. Both the ``openstack`` and ``nova`` clients
   can be installed with ``pip`` in a Python virtual environment. The
   packages are called ``python-openstackclient`` and
   ``python-novaclient``. Because both clients rely on the UNIX-style
   OpenRC format for environment variables, they are usually easiest to
   use on Windows from within WSL. Every instance has both a name and
   an ID:

   .. code-block:: console

     $ openstack server list 
     +--------------------------------------+------------------+--------+----------------------+-----------------------------------+
     | ID                                   | Name             | Status | Networks             | Image Name                        |
     +--------------------------------------+------------------+--------+----------------------+-----------------------------------+
     | e88b1380-65a5-4975-9338-7213d8df47f2 | windows-instance | ACTIVE | public=158.37.63.197 | GOLD Windows Server 2022 Standard |
     +--------------------------------------+------------------+--------+----------------------+-----------------------------------+
   
   You can then use either the name or the ID to retrieve the password:

   .. code-block:: console

     $ nova get-password e88b1380-65a5-4975-9338-7213d8df47f2 /home/user/windowskey.pem
     ceq26oGb2xw8RQR3Gcdn

   If your private key is password-protected, you will be prompted for
   the password. If the system is not yet ready to provide the
   instance password, you may receive no output. Wait a while and try
   again.

.. IMPORTANT::
   If you have a password-protected private key, you **must** use the
   ``nova`` command-line client, as this feature is unavailable in the
   dashboard.

Set Admin Password
------------------

It is not necessary to retrieve the password as described above. If
you prefer, you can instead set the password for the ``Admin`` account
via SSH, provided you created a security group that allows SSH access.
To set the password via SSH, use the following command:

.. code-block:: console

   $ ssh -l Admin -i <ssh-key> <ip-address> net user Admin <password>

In the command above, replace:

* ``<ssh-key>`` is the private key used when creating the Windows
  instance, for example ``windowskey.pem``
* ``<ip-address>`` is the IPv6 or IPv4 address of the instance
* ``<password>`` is the new password

In the example below, we use **pwmake** to generate a password, and
proceed to set the new password for the Admin account:

.. code-block:: console

   $ pwmake 96
   iDyS+UqePIwoqOhariK0m

   $ ssh -l Admin -i ~/.ssh/windowskey.pem 2001:700:2:8201::2a3c net user Admin 'iDyS+UqePIwoqOhariK0m'
   The command completed successfully.


Launch Remote Desktop
---------------------

Once you have retrieved the password, you are ready to log on. For
example, from a Linux client:

.. code-block:: console

  $ xfreerdp /cert:ignore /w:1280 /h:1024 /kbd:Norwegian /u:Admin /p:ceq26oGb2xw8RQR3Gcdn /v:158.37.63.197

This creates a session with a fixed size (the ``/w:`` and ``/h:``
options), a Norwegian keyboard layout, and the user ``Admin``, which
is created automatically on the virtual machine. From a Windows
machine, you can launch "Remote Desktop Connection":

.. image:: images/dashboard-create-windows-12.png
   :align: center
   :alt: Remote Desktop Connection

Congratulations! You now have a virtual machine running Windows. You can now proceed to
create and mount volumes and install software:

.. image:: images/dashboard-create-windows-13.png
   :align: center
   :alt: Windows desktop


Creating a snapshot image
-------------------------

Creating a Windows snapshot to use as a base image for new instances
requires a few additional steps:

* Before running ``sysprep.exe``, you **must** have restarted the instance
  at least once after the initial login with the Admin user.

* ``sysprep.exe`` requires elevated privileges. To get an elevated
  shell, start ``powershell.exe`` with the "Run as Administrator"
  option. The procedure will **not** work without elevated privileges.

* To work around an IPv6 bug and rearm Cloudbase-Init so that it
  initializes on the next boot, run ``sysprep.exe`` as follows in the
  elevated PowerShell session:

  .. code-block:: pwsh-session

    PS C:\Users\Admin> $unattendedXmlPath = "c:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\Unattend.xml" ; ipconfig /release6 ; c:\windows\system32\sysprep\Sysprep /generalize /oobe /shutdown /unattend:"$unattendedXmlPath"

If you connected to your Windows instance over IPv6, your connection
will now be interrupted. Sysprep should still complete successfully,
and after a while the Windows instance will shut down. You can then
proceed to create the snapshot.
