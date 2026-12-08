==============
Object Storage
==============

.. IMPORTANT::
   Object storage is available only as a **PILOT SERVICE**. Do not use
   it to store important data. The service is available in the BGO and
   OSL regions.

.. WARNING::
   Because of physical limitations of the backing hardware, the service
   is not suited to very high-volume use. If you need to store a very
   large number of objects, process a high volume of transactions, or
   use a large amount of storage, contact the NREC team via Slack or
   email at support@nrec.no.

.. contents::

.. _Amazon S3 Tools: https://s3tools.org/usage
.. _AWS CLI: https://docs.aws.amazon.com/cli/
.. _OpenStack Swift: https://docs.openstack.org/swift/latest/
.. _Amazon S3: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
.. _EPEL: https://docs.fedoraproject.org/en-US/epel/

Access
======

To request access to the object storage pilot service, email
support@nrec.no with the name of the project that needs access.

Usage
=====

Our object storage supports two APIs:

* `OpenStack Swift`_
* `Amazon S3`_

The following are the endpoint URLs for the BGO and OSL regions,
respectively:

.. code-block:: none

  https://object.api.bgo.nrec.no
  https://object.api.osl.nrec.no

Dashboard (Swift)
-----------------

This simple web interface lets you create containers (buckets) and
upload and download files.


OpenStack CLI (Swift)
---------------------

Install the Python ``swiftclient`` package for OpenStack. You can then
create containers (buckets) and upload and download files.

* For Fedora and RHEL, Alma Linux, Rocky Linux and CentOS Stream 8.x and later:

  .. code-block:: console

    # yum install python3-swiftclient


Amazon S3 Tools: s3cmd (S3)
---------------------------

.. WARNING::
  Ensure that the OpenStack RC file includes
  ``export OS_INTERFACE=public``.

To use the S3 API, first create EC2 credentials. With OpenStack CLI
version 3.8 or later, run:

.. code-block:: none

  openstack ec2 credentials create
  openstack ec2 credentials list
  openstack ec2 credentials show <id>

Install s3cmd:

* For Fedora and RHEL, Alma Linux, Rocky Linux and CentOS Stream 8.x
  and later with EPEL_ enabled:

  .. code-block:: console

    # yum install s3cmd

Then create a configuration file at :file:`~/.s3cfg`.

.. code-block:: ini

  [default]
  access_key = <access_key>
  host_base = object.api.bgo.nrec.no
  host_bucket = object.api.bgo.nrec.no
  secret_key = <secret_key>

See `Amazon S3 Tools`_ for more information.

AWS CLI (S3)
------------

You can install `AWS CLI`_ on Fedora and RHEL, Alma Linux, Rocky Linux,
and CentOS Stream 8.x or later with EPEL_ enabled:

.. code-block:: console

  # yum install awscli

Create EC2 credentials as described in the ``s3cmd`` section. You can
configure the `AWS CLI`_ in several ways; one simple method is to set
environment variables:

.. code-block:: bash

  export AWS_ACCESS_KEY_ID=<access_key>
  export AWS_SECRET_ACCESS_KEY=<secret_key>
  export AWS_ENDPOINT_URL=https://object.api.<region>.nrec.no
  export AWS_DEFAULT_REGION=None

See `AWS CLI`_ for more information.

.. NOTE::
  ``AWS_ENDPOINT_URL`` was introduced in AWS CLI 2.13 (2023) and may
  not be available in the AWS CLI package provided by your operating
  system. Alternatively, pass the endpoint as a parameter:

.. code-block:: none

  aws --endpoint-url $AWS_ENDPOINT_URL command...

Public Access (S3)
==================

To access a public object, first set its public ACL. Its URL has this
format:

.. code-block:: none

  <endpoint>/<project_id>:<bucket>/<path-to-object>

Example:

.. code-block:: console

  https://object.api.bgo.nrec.no/<project-id>:<bucket>/<object>

Object Locking (S3)
===================

S3 Object Lock lets you use retention periods, legal holds, and bucket
configuration to implement Write Once, Read Many (WORM) functionality.
This example uses the `AWS CLI`_ to create a bucket and configure
object locking for new objects.

.. IMPORTANT::
   For Object Lock to work correctly in **GOVERNANCE** or **COMPLIANCE**
   mode, you must identify an object by its version, not its name. Record
   the version when the object is uploaded so that you can retrieve it
   later.

First, create a bucket and enable object locking for the new bucket.

.. code-block:: console

  $ aws s3api create-bucket --bucket myimportantbackup --object-lock-enabled-for-bucket

Set a retention period for the bucket. In this example, we set a
30-day retention period, which will apply by default to new objects
uploaded to the bucket.

.. code-block:: console

  $ aws s3api put-object-lock-configuration --bucket myimportantbackup \
  --object-lock-configuration '{ "ObjectLockEnabled": "Enabled", \
  "Rule": { "DefaultRetention": { "Mode": "GOVERNANCE", "Days": 30 }}}'

.. NOTE::
  You can choose either **GOVERNANCE** or **COMPLIANCE** for
  ``RETENTION_MODE``. Each mode provides a different level of
  protection for object versions protected by Object Lock.

  In **GOVERNANCE** mode, users cannot overwrite or delete a protected
  object version or change its lock settings unless they have special
  permissions.

  In **COMPLIANCE** mode, no user can overwrite or delete a protected
  object version. Its ``RETENTION_MODE`` cannot be changed, and its
  retention period cannot be shortened. This mode ensures that the
  version remains protected for the duration of its retention period.

Upload an object to the bucket with a specific retention period:

.. code-block:: console

  $ aws s3api put-object --bucket myimportantbackup --object-lock-mode GOVERNANCE \
  --object-lock-retain-until-date "2023-12-30" --key governance-upload --body /tmp/testfile1

  {
      "ETag": "\"224585ee94754d3d9095726275da863b\"",
      "VersionId": "BT5ILU5W8KCqi5BXHOptVDFb.JyHXFc"
  }

Now upload another object using the same key:

.. code-block:: console

  $ aws s3api put-object --bucket myimportantbackup --object-lock-mode GOVERNANCE \
  --object-lock-retain-until-date "2023-12-30" --key governance-upload --body /tmp/testfile2

  {
      "ETag": "\"404290d1d1cad1390cd77a0a56c960ec\"",
      "VersionId": "ynk5tyro6BufAQaKfPA0yg3vY6lKAh6"
  }

List the object versions in the bucket:

.. code-block:: console

  $ aws s3api list-object-versions --bucket myimportantbackup

  {
    "Versions": [
      {
          "ETag": "\"404290d1d1cad1390cd77a0a56c960ec\"",
          "Size": 126720,
          "StorageClass": "STANDARD",
          "Key": "governance-upload",
          "VersionId": "ynk5tyro6BufAQaKfPA0yg3vY6lKAh6",
          "IsLatest": true,
          "LastModified": "2023-12-07T14:05:42.423000+00:00",
          "Owner": {
              "DisplayName": "some-nrec-project",
              "ID": "a4549966f6e94851bb991c34aff828f0$a4549966f6e94851bb991c34aff828f0"
          }
      },
      {
          "ETag": "\"224585ee94754d3d9095726275da863b\"",
          "Size": 459164,
          "StorageClass": "STANDARD",
          "Key": "governance-upload",
          "VersionId": "BT5ILU5W8KCqi5BXHOptVDFb.JyHXFc",
          "IsLatest": false,
          "LastModified": "2023-12-07T13:57:10.669000+00:00",
          "Owner": {
              "DisplayName": "some-nrec-project",
              "ID": "a4549966f6e94851bb991c34aff828f0$a4549966f6e94851bb991c34aff828f0"
          }
      }
    ],
    "RequestCharged": null
  }

List the latest objects in the bucket:

.. code-block:: console

  $  aws s3api list-objects --bucket myimportantbackup
  {
      "Contents": [
          {
              "Key": "governance-upload",
              "LastModified": "2023-12-07T13:59:58.806000+00:00",
              "ETag": "\"404290d1d1cad1390cd77a0a56c960ec\"",
              "Size": 126720,
              "StorageClass": "STANDARD",
              "Owner": {
                  "DisplayName": "some-nrec-project",
                  "ID": "a4549966f6e94851bb991c34aff828f0$a4549966f6e94851bb991c34aff828f0"
              }
          }
      ],
      "RequestCharged": null
  }
