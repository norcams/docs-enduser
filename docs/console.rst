.. |date| date::

.. _Lightweight Linux remote desktop environment: usecase-toturials.html#lightweight-linux-remote-desktop-environment

Instance console
================

Last changed: |date|

.. contents::


Accessing the console
---------------------

You can access a graphical console for your instances from the Console tab
in the Instances panel. For this to be useful, you must configure a user
account and password in the instance, because most images do not have a
password configured by default and instead rely on SSH keys for authentication.

.. image:: images/dash-console.png
   :align: center
   :alt: Dashboard console access


Console limitations
-------------------

The web-based console offered in the dashboard should be used only as a
last resort and is not suitable for production use. Instead, we recommend
using standard remote access protocols appropriate for the operating
system running on your instance.


Examples of remote access protocols
-----------------------------------

.. _ssh: https://en.wikipedia.org/wiki/Secure_Shell
.. _vnc: https://en.wikipedia.org/wiki/Virtual_Network_Computing
.. _x2go: https://en.wikipedia.org/wiki/X2Go
.. _rdp: https://en.wikipedia.org/wiki/Remote_Desktop_Protocol
.. _teamviewer: https://en.wikipedia.org/wiki/TeamViewer

Depending on your use case and the operating systems involved, here are
some suggestions you may consider for accessing your instances:

+---------------------------------+-------------------------------------------------+
| Protocol                        | Description                                     |
+=================================+=================================================+
|Secure shell (ssh_)              |Secure Shell is available by default on          |
|                                 |Linux-based instances. It is command-line based  |
|                                 |and does not provide a graphical console.        |
|                                 |Authentication is key-based.                     |
+---------------------------------+-------------------------------------------------+
|Virtual Network Computer (vnc_)  |VNC is a platform-independent way to access a    |
|                                 |remote machine with a graphical console. Clients |
|                                 |and servers are available for most operating     |
|                                 |systems. This protocol is used by Ubuntu's       |
|                                 |remote desktop function.                         |
+---------------------------------+-------------------------------------------------+
|x2go (x2go_)                     |X2Go provides remote access to the Linux         |
|                                 |graphical user interface. It is easy to          |
|                                 |configure because it runs over SSH. In fact, it  |
|                                 |works out of the box after installation. It is   |
|                                 |session-based, so you can resume your work after |
|                                 |a disconnect. Clients are available for all      |
|                                 |major operating systems.                         |
+---------------------------------+-------------------------------------------------+
|Team Viewer (teamviewer_)        |TeamViewer is a proprietary protocol that        |
|                                 |provides remote control of a machine. Clients    |
|                                 |and servers are available for many operating     |
|                                 |systems.                                         |
+---------------------------------+-------------------------------------------------+
|Remote Desktop Protocol (rdp_)   |RDP is a proprietary protocol from Microsoft.    |
|                                 |However, clients are available for most          |
|                                 |operating systems. On Linux, xrdp is a           |
|                                 |well-known RDP server.                           |
+---------------------------------+-------------------------------------------------+

Please note that all of the protocols listed above require you to create
or modify security groups. In addition, Linux-based cloud images do not
include a graphical console by default. If you want to use a graphical
remote desktop, you need to install the appropriate packages. For a
complete example, see `Lightweight Linux remote desktop environment`_.
