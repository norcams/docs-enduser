Rebuilding a server
===================

Last changed: 2026-06-03

.. contents::

Rebuilding a server means re-creating a virtual machine instance based
on its existing properties. In the current version of OpenStack in
NREC, rebuild operations must be performed with the OpenStack CLI. The
following use cases have been tested and verified in NREC. Note that
you may need to set a minimum compute API version for the rebuild to
succeed:

- Rebuild an instance from an image. The image can be a snapshot or
  server backup of the instance, or a completely different server
  image. This can be used to restore an instance. If the instance is
  stopped, omit ``--wait``, as the command may otherwise hang
  indefinitely::

     openstack --os-compute-api-version 2.79 server rebuild --image $backup_reupload --wait [server name or uuid]

- Rebuild an instance with user data. In the following example, user
  data is used to set the root password on an instance that supports
  cloud-init::

     openstack --os-compute-api-version 2.57 server rebuild [server name or uuid] --wait --user-data <(cat <<EOF
     #cloud-config
     chpasswd:
       list: |
         root:myrootpassword
       expire: False
     EOF
     )

- Rebuild an instance with a new public SSH key. The new public key
  should be added to ``~/.ssh/authorized_keys`` in the rebuilt
  instance. Note that this may not remove previously configured keys,
  including keys that were added manually to the
  ``authorized_keys`` file::

     openstack --os-compute-api-version 2.54 server rebuild --key-name [name of keypair in OpenStack] --wait [server name or uuid]
