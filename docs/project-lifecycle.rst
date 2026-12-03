.. |date| date::

Project lifecycle
=================

Last changed: 2024-05-22

.. contents::

All NREC projects have a lifespan defined by their creation date and
expiration date, sometimes referred to as the "end date". This
document explains what happens to a project:

* **before** it reaches its expiration date
* **when** it reaches its expiration date
* **after** the expiration date

The figure below shows the lifecycle of a project. The project is
created and enters normal operation. At the end of its lifetime, it
enters quarantine for 90 days and is then deleted.
  
.. figure:: images/project-lifecycle.drawio.png
   :align: center
   :alt: Project Lifecycle

The main reason for enforcing a limited lifespan for projects is to
make sure that projects are deleted when they are no longer being
used. This mitigates security issues that would otherwise arise as the
result of unmaintained instances (servers), and frees resources for
other users.


Policy
------

A new project is created with a maximum expiration period of two years,
except for vGPU projects, which have a maximum duration of six months.
Before a project reaches its expiration date, the project
administrator, and the contact address if one exists, will be notified
by email. When the project reaches its expiration date, it enters
quarantine for 90 days and is then deleted. When a project is deleted,
all of its resources (instances, volumes, snapshots, and so on) and
all data stored in those resources are permanently deleted. There are
no backups.

Detailed description of the policy:

#. **60 days before expiration date**: An email is sent to the project
   administrator (and contact address, if one exists) warning that the
   project will soon enter quarantine

#. **30 days before expiration date**: An email is sent to the project
   administrator (and contact address, if one exists) warning that the
   project will soon enter quarantine

#. **7 days before expiration date**: An email is sent to the project
   administrator (and contact address, if one exists) warning that the
   project will soon enter quarantine

#. **At the expiration date**: The project enters quarantine. The
   following happens to a project that enters quarantine:

   - All instances are shut off
   - The project is disabled. Disabled projects cannot be interacted
      with, and they are not visible in the dashboard
   - The project is tagged as being in quarantine
   
#. **30 days after entering quarantine**: An email is sent to the
   project administrator (and contact address, if one exists)
   warning that the project will soon be deleted

#. **60 days after entering quarantine**: An email is sent to the
   project administrator (and contact address, if one exists)
   warning that the project will soon be deleted

#. **90 days after entering quarantine**: The project is deleted

This process can be interrupted at any time. See `Expiration date
extension`_ below. If a project is re-enabled after quarantine, the
project administrator and members are responsible for restarting any
instances that were shut off when the project entered quarantine.

Mailing lists
-------------

.. _Create a new mailing list in Sympa: https://www.uio.no/english/services/it/email-calendar/mailinglists/help/administrate/new-list.html

If project administration is shared between multiple people, we
recommend creating a mailing list and including it in the "Optional
contact" field when applying for a project. The list will then be used
for automatic emails from support@nrec.no, such as project changes,
maintenance, and security issues.

For UiO users, the instructions for creating a mailing list can be
found here: `Create a new mailing list in Sympa`_. We recommend
choosing the following options when creating a mailing list for use in
the contact field on your UiO NREC project:

* List type: Hotline mailing list

* Audience: Forskningsgrupper

* Purpose: List of employees and external participants, related to
  UiO's purpose, where external can be impersonal addresses. The list
  is owned by one or more employees.
  

Expiration date extension
-------------------------

A project's expiration date can be extended at any time. The maximum
allowed lifetime for a project is two years from the current date.
Extending a project's lifetime is an administrative task and must be
performed by the NREC team. To change the expiration date for a
project, please contact NREC support by sending an email to

* support@nrec.no

Under normal circumstances, extending the expiration date is a
formality and is granted without question. Do not hesitate to ask for
an extension if needed.
