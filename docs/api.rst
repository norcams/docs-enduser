OpenStack API and CLI
=====================

Last changed: 2025-04-09

.. contents::

.. _access: https://access.nrec.no

You will receive an API password when you log in for the first time
(see :doc:`login`). Be sure to store it for later use.

If you were an early adopter or have forgotten your password, you can
reset it by clicking **Reset API password** on the `access`_ page.

OpenStack command-line interface (CLI)
--------------------------------------

.. _OpenStackClient: https://docs.openstack.org/python-openstackclient/yoga/

Installing the CLI tools
~~~~~~~~~~~~~~~~~~~~~~~~

.. _DNS service: dns.html

Before using the command-line tools, you need to install them.
Relatively recent versions are available natively on some Linux
distributions. Versions are also available for other operating
systems, such as macOS and Microsoft Windows. See the OpenStack
documentation for more information: `OpenStackClient`_.

**Fedora Linux**
  Installing on Fedora is simple, using the native package manager:

  .. code-block:: console

    # dnf install python3-openstackclient

  In order to use the `DNS service`_ you also need the designate
  client package:

  .. code-block:: console

    # dnf install python3-designateclient


**RHEL at UiO**
  In order to install the CLI tools on RHEL, you need to enable the
  proper repository using **subscription-manager**:

  * For RHEL9:

    .. code-block:: console

      # subscription-manager repos --enable=rhoso-tools-18-for-rhel-9-x86_64-rpms

  * For RHEL8:

    .. code-block:: console

      # subscription-manager repos --enable=openstack-17.1-tools-for-rhel-8-x86_64-rpms

  Then, install the CLI tools using yum:

  * For RHEL8 and RHEL9:

    .. code-block:: console

      # yum install python3-openstackclient

  In order to use the `DNS service`_ you also need the designate
  client package:

  * For RHEL8 and RHEL9:

    .. code-block:: console

      # yum install python3-designateclient


Using the CLI tools
~~~~~~~~~~~~~~~~~~~

.. _first logging in: http://docs.nrec.no/login.html#first-time-login
.. _access.nrec.no: https://access.nrec.no/
.. _Feide identity: https://www.feide.no/

After you receive your API password, you can use the OpenStack
command-line interface (OpenStack CLI) to test access.

Create a :file:`keystone_rc.sh` file:

.. code-block:: bash

  export OS_USERNAME=<feide-id>
  export OS_PROJECT_NAME=<project>
  export OS_PASSWORD=<password>
  export OS_AUTH_URL=https://api.nrec.no:5000/v3
  export OS_IDENTITY_API_VERSION=3
  export OS_USER_DOMAIN_NAME=dataporten
  export OS_PROJECT_DOMAIN_NAME=dataporten
  export OS_REGION_NAME=<region>
  export OS_INTERFACE=public
  export OS_NO_CACHE=1

The above is a template. Replace the following values:

* Replace *<feide-id>* with your `Feide identity`_, for example
  ``username@uio.no``.
* Replace *<project>* with the project name, for example
  ``DEMO-username.uio.no``.
* Replace *<password>* with the API password that you got when `first
  logging in`_, or create a new API password by visiting
  `access.nrec.no`_ and clicking **Reset API password**.
* Replace *<region>* with either ``osl`` or ``bgo``, depending on
  which region you want to use.

This :file:`keystone_rc.sh` file contains your API password and should
be protected. At a minimum, make sure that only you have read and
write access to it:

.. code-block:: console

  $ chmod 0600 keystone_rc.sh

Once this file has been created, you should be able to source it and
run OpenStack commands:

.. code-block:: console

  $ source keystone_rc.sh
  $ openstack server list
  +--------------------------------------+------+--------+----------------------+------------+
  | ID                                   | Name | Status | Networks             | Image Name |
  +--------------------------------------+------+--------+----------------------+------------+
  | 5a102c14-83fd-4788-939e-bb2e635e49de | test | ACTIVE | public=158.39.77.147 | Fedora 24  |
  +--------------------------------------+------+--------+----------------------+------------+

Read more about the OpenStack CLI in the OpenStack CLI reference:
http://docs.openstack.org/cli-reference/

Secure password alternatives
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you do not want to store your password in plain text in a file,
even if it is protected as described above, you can use the operating
system keychain where available. Different operating systems,
distributions, and releases provide a wide variety of keychains and
tools. It is not practical to document the exact steps for all of
them, so the examples below are intended as starting points that you
can adapt to your environment.


macOS
'''''

Run this command:

.. code-block:: console

  $ security add-generic-password -U -a ${USER} -D "environment variable" -s NREC_OPENSTACK_API_KEY -w “secret"

... and then replace the ``OS_PASSWORD`` line in :file:`keystone_rc.sh`
(line 3 in the template above) with:

.. code-block:: bash

  export OS_PASSWORD=$(security find-generic-password -w -a ${USER} -D "environment variable" -s NREC_OPENSTACK_API_KEY)


Linux
'''''

Install ``libsecret`` / ``libsecret-tools``, or whichever package
provides the ``secret-tool`` command.

Run this command:

.. code-block:: console

  $ secret-tool store --label="NREC_OPENSTACK_API_KEY" password NREC_OPENSTACK_API_KEY

... and then replace the ``OS_PASSWORD`` line in :file:`keystone_rc.sh`
(line 3 in the template above) with:

.. code-block:: bash

  export OS_PASSWORD=$(secret-tool lookup password NREC_OPENSTACK_API_KEY)


.. NOTE::
   These are only examples and may not be exactly correct for your
   environment. However, they should be precise enough to help you
   find the right approach for your setup.
