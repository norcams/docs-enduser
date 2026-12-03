.. |date| date::

ACL for incoming traffic
========================

Last changed: |date|

.. contents::

A firewall blocks incoming traffic to NREC instances and
infrastructure. This helps protect our users and the services they run
on NREC.

Some ports are completely blocked, meaning that traffic to those ports
is not allowed from any source. For other ports, traffic is allowed
only from IP addresses belonging to Norwegian universities and
colleges, and blocked from everywhere else.


Completely Blocked Ports
------------------------

The following ports are completely blocked:

+--------+--------+------------+--------------------------------------------+
|Port    |Protocol|Service     |Comment                                     |
+========+========+============+============================================+
|``23``  |All     |telnet      |Telnet is an unencrypted remote login       |
|        |        |            |service and should never be used. Use an    |
|        |        |            |encrypted service such as SSH instead       |
+--------+--------+------------+--------------------------------------------+
|``111`` |All     |portmapper  |The portmapper protocol is mostly used for  |
|        |        |            |NFS versions 2 and 3. It is vulnerable to   |
|        |        |            |DDoS attacks and should not be exposed to   |
|        |        |            |the internet.                               |
+--------+--------+------------+--------------------------------------------+
|``139`` |All     |netbios-ssn |This port is used for SMB/CIFS              |
|        |        |            |services. Exposing SMB from NREC to the     |
|        |        |            |outside creates significant security risks. |
|        |        |            |                                            |
+--------+--------+------------+--------------------------------------------+
|``445`` |All     |microsoft-ds|This port is used for SMB/CIFS              |
|        |        |            |services. Exposing SMB from NREC to the     |
|        |        |            |outside creates significant security risks. |
|        |        |            |                                            |
+--------+--------+------------+--------------------------------------------+
|``2049``|All     |nfs         |Exposing NFS from NREC to the outside       |
|        |        |            |creates significant security risks.         |
|        |        |            |                                            |
|        |        |            |                                            |
+--------+--------+------------+--------------------------------------------+


Allowed only from Norwegian Universities and Colleges
-----------------------------------------------------

The following ports are blocked except for traffic originating from
Norwegian universities and colleges.

.. # +---------+--------+--------------+--------------------------------------------+
.. # |``123``  |All     |Network Time  |There are very few reasons why one would    |
.. # |         |        |Protocol (NTP)|want to run NTP servers in NREC. An         |
.. # |         |        |              |incorrectly configured NTP service could    |
.. # |         |        |              |disrupt other services running on NREC      |


+---------+--------+--------------+--------------------------------------------+
|Port     |Protocol|Service       |Comment                                     |
+=========+========+==============+============================================+
|``25``   |All     |SMTP          |Port used by mail servers. If not managed   |
|         |        |              |carefully, mail servers are easily          |
|         |        |              |exploited.                                  |
|         |        |              |                                            |
+---------+--------+--------------+--------------------------------------------+
|``53``   |All     |Domain Name   |There are very few reasons to run DNS       |
|         |        |Service (DNS) |servers in NREC. An incorrectly configured  |
|         |        |              |DNS service could disrupt other services in |
|         |        |              |NREC.                                       |
+---------+--------+--------------+--------------------------------------------+
|``1186`` |All     |MySQL         |Database ports should never be exposed to   |
|         |        |Cluster       |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
|``1433`` |All     |Microsoft     |Database ports should never be exposed to   |
|         |        |SQL Server    |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
|``1434`` |All     |Microsoft     |Database ports should never be exposed to   |
|         |        |SQL Monitor   |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
|``3128`` |All     |Squid Web     |An exposed Squid service poses a security   |
|         |        |Proxy         |risk and should not exist in NREC.          |
+---------+--------+--------------+--------------------------------------------+
|``3306`` |All     |MySQL         |Database ports should never be exposed to   |
|         |        |              |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
|``3389`` |All     |RDP           |This port is used for graphical login       |
|         |        |              |access to Windows servers. It can be easily |
|         |        |              |exploited if the server is not kept         |
|         |        |              |aggressively patched.                       |
+---------+--------+--------------+--------------------------------------------+
|``5432`` |All     |PostgreSQL    |Database ports should never be exposed to   |
|         |        |              |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
|``5900`` |All     |VNC           |This port is used for VNC, which is easy to |
|         |        |              |misconfigure and should not be exposed to   |
|         |        |              |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
|``6379`` |TCP     |Redis noSQL   |Database ports should never be exposed to   |
|         |        |database      |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
|``8080`` |All     |"Configuration|This port is used by various web services   |
|         |        |Port"         |(for example, Tomcat) for configuration and |
|         |        |              |administrative access. It should not be     |
|         |        |              |open to the whole internet.                 |
+---------+--------+--------------+--------------------------------------------+
|``8443`` |All     |"Configuration|This port is used by various web services   |
|         |        |Port"         |for configuration and administrative        |
|         |        |              |access. It should not be open to the whole  |
|         |        |              |internet.                                   |
|         |        |              |                                            |
+---------+--------+--------------+--------------------------------------------+
|``9200`` |TCP     |Elasticsearch |The default port used by Elasticsearch for  |
|         |        |              |client requests.                            |
|         |        |              |                                            |
|         |        |              |                                            |
+---------+--------+--------------+--------------------------------------------+
|``27017``|TCP     |MongoDB noSQL |Database ports should never be exposed to   |
|         |        |database      |the internet.                               |
+---------+--------+--------------+--------------------------------------------+
