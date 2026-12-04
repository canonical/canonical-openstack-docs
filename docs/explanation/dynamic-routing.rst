Dynamic Routing
===============

Agents and speakers
-------------------

A routing domain in the deployment manifest defines the address family,
peering attachment, and network nodes. Sunbeam runs one agent per domain
on each selected node. Separate IPv4 and IPv6 domains can share a node.

The cloud administrator binds a Neutron BGP speaker to one or more agents
in the domain. Each agent hosts at most one speaker.

Peering and forwarding
----------------------

An agent opens the BGP session from its peering IP. For the routes it
advertises, the next hop is the OVN router's external gateway IP. The fabric
forwards workload traffic to that gateway over the provider network.
The network-agents snap blocks Linux forwarding on the peering interfaces.

The fabric keeps domains separate using VRFs and route policies. Each
domain has its own Neutron external network and router.

Several agents can advertise the same next hop for redundancy. OVN gateway
failover keeps that next hop reachable by moving the gateway to another
eligible chassis.

See the `Neutron BGP documentation`_ for route eligibility and
:doc:`/how-to/features/dynamic-routing` for deployment examples.

.. _Neutron BGP documentation: https://docs.openstack.org/neutron/2026.1/admin/config-bgp-dynamic-routing.html
