Security group sanity check
===========================

.. _CIDR: https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing
.. _CIDR (Wikipedia): https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing
.. _CIDR Calculator IPv6: https://www.vultr.com/resources/subnet-calculator-ipv6/
.. _CIDR Calculator IPv4: https://www.vultr.com/resources/subnet-calculator/

.. contents::

Security groups are firewalls in OpenStack. They consist of one or
more firewall rules, called **security group rules**. A security group
rule is typically used to open one or more ports to one or more IP
addresses, giving access to services on the instances to which the
security group is applied.

Creating security group rules can be easy or difficult, depending on
your understanding of networking and firewalls. Regardless, it is easy
to make mistakes and open more access than intended. For this reason,
security group rules are checked automatically every day for simple
mistakes, such as:

* Wrong IP address and subnet mask combination
* The rule opens too many ports to too many IP addresses

If the check finds a potential issue, an email is sent to the project
administrator to make them aware of it. No further action is taken. If
the issue persists, another email is sent after 30 days, and then
every 30 days until the issue is resolved.


General Considerations
----------------------

The following general considerations govern the check:

* Only individual rules are checked. We do not consider complete
  security groups, or the combination of security groups that together
  form the firewall for an instance

* Only rules that are members of a security group that is applied to
  actual instances are checked. Unused security group rules are
  ignored

* The IP address ranges of UiO and UiB are whitelisted. As long as the
  IP address and subnet mask describes a subset of these ranges, the
  rule is ignored

* Ports 22 (ssh), 80 (http) and 443 (https) are whitelisted. Any rule
  that opens one of these three ports is ignored

* The ICMP protocol is whitelisted. Rules that open for ICMP are
  ignored

* Only ingress rules (incoming traffic) are checked. Egress rules
  (outgoing traffic) are ignored

* Only rules that use a CIDR_ address as the target are checked. Rules
  that use a security group as the target are ignored


Wrong Subnet Mask
-----------------

The system accepts combinations of subnet masks and IP addresses that
we would consider incorrect. For example, the system accepts
``129.240.114.36/0`` as a valid CIDR_ address. However, this is
identical to ``0.0.0.0/0``, because a subnet mask of ``0`` masks out
the entire IP address. This is an extreme example in which the user
probably intended to allow access to a single host, but instead
allowed access from the entire internet. In this case, the correct
CIDR_ address for a single host would be ``129.240.114.36/32``.

A less extreme example would be ``129.240.114.0/16``. A subnet mask of
``16`` is too small, and this CIDR_ address is
effectively the same as ``129.240.0.0/16``. Here the user probably meant
``129.240.114.0/24`` or similar.

These are IPv4 examples. The same applies to IPv6. For example, the
CIDR_ address ``2001:700:100:8070::36/0`` is valid, but the subnet mask
``0`` negates the entire IP address and this CIDR_ block is
effectively the same as ``::/0``, the entire internet.

If you get an alert about wrong subnet mask, the email will also
contain the smallest subnet mask that makes sense. Note that this is
the **minimum** subnet mask. It should be this number or higher.


Port Limits
-----------

The NREC team has created a set of port limits that describe the
maximum number of ports that should be opened for a specific subnet
mask. These limits are different for IPv4 and IPv6:

**IPv4**
  * For subnet masks ``0`` through ``16``, only a single port is
    considered safe

  * For subnet mask ``32`` you may open all 65535 ports

  * For subnet masks between ``16`` and ``32``, the number of ports
    considered safe for a given subnet mask :math:`m` is calculated by
    the formula:

    :math:`2^{m - 16}`

**IPv6**
  * For subnet masks ``0`` through ``32``, only a single port is
    considered safe

  * For subnet masks ``64`` through ``128`` you may open all 65535
    ports

  * For subnet masks between ``32`` and ``64``, the number of ports
    considered safe for a given subnet mask :math:`m` is calculated by
    the formula:

    :math:`2^{\frac{m - 32}{2}}`

We recommend that you stay within these limits to ensure that your
instances are safe. Always try to open only what you need, and no
more.

If necessary, we can whitelist security group rules that exceed these
limits. If you believe that is justified in your case, contact us at
support@nrec.no.


How to fix it
-------------

.. _Deleting Rules: security-groups.html#deleting-rules
.. _Adding Rules: security-groups.html#adding-rules
.. _Understanding CIDR Notations: security-groups.html#understanding-cidr-notations

Chances are that you are visiting this documentation page because you
have received an email from us. The first thing to know is that
security group rules are immutable and cannot be edited. Your only
option is to delete the problematic rule and create a new rule, or
several new rules, to replace it.

1. Follow the guide on how to delete a security group rule: `Deleting
   Rules`_. Make a note of the details of the rule before deleting it,
   in case you want to replace it. The email also includes these
   details.

2. Follow the guide on how to create security group rules: `Adding
   Rules`_. Make sure to use a CIDR_ with a correct subnet mask
   (see `Understanding CIDR Notations`_), and be as conservative as
   possible when opening ports to CIDR_ addresses. See the `Port
   Limits`_ section above for details.

When the problematic rule has been deleted you will no longer receive
alerts about that rule. You may receive alerts about the new rules
that replace it if they are also considered problematic.
