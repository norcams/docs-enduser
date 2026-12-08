.. |date| date::

Networking considerations
=========================

Last changed: |date|

.. contents::

.. _private network: https://en.wikipedia.org/wiki/Private_network
.. _NAT: https://en.wikipedia.org/wiki/Network_address_translation

IPv6 or dualStack
-----------------

When creating an instance, choose one of two networks:

**IPv6**
  This network provides a public IPv6 address and a private IPv4
  address. The IPv4 address can still be used for communication
  between instances in NREC, but is not accessible from the outside,
  i.e. from the internet. The instance can use its private IPv4
  address to communicate with the outside, via local NAT.

**dualStack**
  This network provides a public IPv6 address and a public IPv4
  address. Both addresses are accessible from the internet.

Both networks provide IPv4 and IPv6 addresses. The difference is the
IPv4 address: on the **IPv6** network, it is an RFC 1918 `private
network`_ address.

Choose only one network; never choose both. Although selecting more
than one is technically possible, it is unnecessary and redundant,
and our images may not work properly with multiple networks.


Which to choose
~~~~~~~~~~~~~~~

.. WARNING::
   **Only one network!**

   The instance will not work correctly if more than one network is
   applied. Only choose one of **IPv6** or **dualStack**.

As explained above, the only difference between the two networks is
the IPv4 address. If you need to reach your instance over IPv4 from
outside NREC, choose **dualStack**. Otherwise, choose **IPv6**.

With the **IPv6** network, the instance can still communicate with the
outside using its private IPv4 address through NAT_. However, NREC's
NAT_ infrastructure is not designed for high volumes of traffic. If
your instance needs to download large amounts of data over IPv4, choose
**dualStack** to get a dedicated IPv4 link. This is not usually an
issue for maintenance tasks such as ``apt`` or ``yum`` operations.

IPv4 address space is much more limited than IPv6 address space, both
globally and within NREC. We therefore encourage users to choose
**IPv6** unless a public IPv4 address is essential.

In summary:

* If your instance needs to be reachable via IPv4 from the internet,
  choose **dualStack**.

* If your instance needs to download large amounts of data via IPv4,
  choose **dualStack**.

* For all other cases, choose **IPv6**.

.. IMPORTANT::
   If you are unsure, choose **IPv6**. IPv4 addresses are limited.
   Login hosts at UiO and UiB support IPv6 and can be used to manage
   your instances over IPv6.


Background
----------

A common networking model in infrastructure clouds virtualizes Layer 2
domains. Tenants or projects receive one or more private networks that
are available only to them. Public IP addresses are connected to virtual
routers and DNATed to target instances. This model gives end users
flexibility to create complex network designs, but it also adds
complexity and overhead.

In this model, all traffic is NATed, and Layer 2 domains span entire
data centers and beyond, adding encapsulation overhead. Linux kernel IP
namespaces isolate tenant networks, and all traffic passes through
dedicated network nodes, adding infrastructure costs. The model is also
highly stateful, so restoring the system to its desired state after a
failure can require significant effort. This complexity also affects
performance.

In NREC, we have chosen a much simpler model based on the Project Calico
OpenStack Neutron core plugin, which provides a pure Layer 3 model for
instance IP traffic. Our hypervisors are connected through a highly
redundant Layer 2 network that uses the Linux teaming driver in an
active/active 802.3ad configuration (LACP), with 10 Gbit interconnects.
Each Linux-based hypervisor runs a BGP router (BIRD); BGP is the protocol
used to route traffic across the internet.

The hypervisors connect to hardware routers in a leaf-spine topology,
with the spines acting as route reflectors for the hypervisor routers.
When an instance starts, a host route to a TAP device on the hypervisor
is created locally (``ip-address/32``) and then reflected to all routers,
including those on other hypervisors. Each instance is isolated in its
own Layer 2 domain. The TAP device appears to the instance as a network
adapter, and its only neighbor is a virtual device that answers ARP
requests using arbitrary MAC addresses. The networking system applies
all security group rules to the TAP device.

Our chosen networking model provides a host of benefits:

.. image:: images/network-model.png
   :align: center
   :alt: NREC Networking Model

Simplicity
~~~~~~~~~~
Layer 2 domains remain small, and each host uses a single IP namespace.
This makes traffic easier to inspect and troubleshooting easier.

Less state
~~~~~~~~~~
Because the cloud network is mostly stateless, both end users and
engineers should be able to recover more easily from failures or
outages.

Performance
~~~~~~~~~~~
Without NAT, DNAT, or dedicated servers forwarding network traffic,
each hypervisor can send and receive traffic at near line rate,
benefiting throughput and latency.

Scalability
~~~~~~~~~~~
BGP routes traffic across the internet and has also proven able to
scale in data centers while keeping failure domains relatively small.

Cost
~~~~
Our routers and switches use Linux for the control plane and run on
commodity hardware, avoiding vendor lock-in and proprietary control
systems. Configuring network equipment in the same way as our servers
reduces management overhead and hardware costs.

Implications
------------
Although this networking model is usually invisible to end users, some
common approaches do not work with it. In particular, systems that
require Layer 2 connectivity between instances will not work with this
model. This most commonly affects container clusters, which can be
challenging to deploy on NREC. Although deployment is possible, failover
mechanisms would require a load balancer outside the IaaS
infrastructure. A single-host deployment should be straightforward.

If you encounter problems related to the networking model, contact the
NREC team. There may be other ways to achieve what you need.

In short, we currently do not offer Load Balancing as a Service or
other networking features that require Layer 2 connectivity between
hosts. Private networking is therefore unavailable. You must secure
your instances with security groups and/or other mechanisms.
