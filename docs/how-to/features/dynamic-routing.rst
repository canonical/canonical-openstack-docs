Enable Dynamic Routing
======================

Neutron Dynamic Routing (NDR) advertises tenant subnets and IPv4 floating
IPs to the fabric using BGP.

Configure peering
-----------------

This example uses an IPv4 provider trunk. Allow the VLAN on each node's
trunk. Sunbeam creates the tagged ports on the existing physnet and
assigns the static addresses.

Add the configuration to your deployment manifest. Use the registered
names of nodes with the ``network`` role. See the
:doc:`/reference/dynamic-routing` for other attachment options.

.. code-block:: yaml

   features:
     dynamic-routing:
       config:
         routing-domains:
           red:
             peering:
               provider-trunk:
                 physnet: physnet1
                 vlan: 120
                 nodes:
                   net-01: {address: 192.0.2.3/28}
                   net-02: {address: 192.0.2.4/28}

Apply the manifest
------------------

Apply the manifest to enable the Neutron plugin and start the agents.
Use OpenStack administrator credentials for the target region to find
each agent's UUID by host name, for example
``net-01.red.v4``. Check that the agent is up.

::

   sunbeam enable --manifest deployment.yaml dynamic-routing
   openstack bgp dragent list

Bind a BGP speaker
------------------

Use a separate fabric VRF, external VLAN network, and Neutron router for
each domain. Restrict access to each external network to its intended
projects using Neutron RBAC.

Follow the `Neutron guide to configuring a BGP speaker`_ using the domain's
address family, external network, and fabric peers. IPv4 floating IP
advertisements require centralized OVN floating IPs.

Configure the fabric to accept connections on TCP port 179 from the
agents' peering IPs in the domain's VRF. Filter incoming prefixes and
configure the fabric to export no routes to NDR. For production peers,
use TCP MD5 and supply the key through a secure API client.

Set ``AGENT_ID`` to the UUID of the Sunbeam agent and ``SPEAKER`` to the
Neutron speaker name or UUID. Check that the agent has no speaker before
binding. For redundancy, repeat the binding on another node in the
same domain.

::

   openstack bgp speaker list --agent "$AGENT_ID"
   openstack bgp dragent add speaker "$AGENT_ID" "$SPEAKER"

Verify routing
--------------

On the fabric, check that the session is established and that the VRF has
installed the expected prefixes via the OVN router's external gateway IP.
Probe a workload from that VRF. The workload's security group must allow
the probe.

Change placement
----------------

To move a speaker, add the replacement node to the manifest and run
``sunbeam enable`` again. Bind the replacement agent and verify its advertisements
before unbinding the old agent. Set ``AGENT_ID`` to the old agent's UUID.

::

   openstack bgp dragent remove speaker "$AGENT_ID" "$SPEAKER"

Remove the old placement and reapply the manifest while the old node and
its network-agents unit are available. To change a family, attachment, VLAN,
or address, drain the affected placement before applying the new settings.
Use ``routing-domains: {}`` to drain the last domain.

Disable dynamic routing
-----------------------

Unbind the agents and verify that the fabric has withdrawn or replaced the
routes, then run:

::

   sunbeam disable dynamic-routing

Disabling retains the speaker and peer objects.

.. caution::

   Using ``--force`` to change placement or disable the feature can stop
   bound agents and withdraw routes. Retained bindings can resume
   advertising when the same agent returns.

See :doc:`/how-to/troubleshooting/troubleshoot-dynamic-routing` and
:doc:`/explanation/dynamic-routing`.

.. _Neutron guide to configuring a BGP speaker: https://docs.openstack.org/neutron/2026.1/admin/config-bgp-dynamic-routing.html#create-and-configure-the-bgp-speaker
