Troubleshoot Neutron dynamic routing
====================================

Agent missing or down
---------------------

Check Neutron's ``ovsdb-cms`` relation to ``sunbeam-ovn-proxy`` and the
AMQP relation on the network-agents subordinate.

::

   juju status -m openstack --relations
   juju status -m openstack-machines --relations
   openstack bgp dragent list

On the affected network node, check the host service and agent log.
Replace ``agent-red-v4`` with your agent's service name.

::

   sudo snap logs openstack-network-agents.ndr-host
   sudo tail /var/snap/openstack-network-agents/common/ndr-logs/agent-red-v4.log

Check the physnet mapping and VLAN for a provider trunk. For a dedicated
uplink, check the interface and its address. On MAAS, check that exactly
one interface on the node has the ``ndr:<domain>`` tag. After correcting
the problem, retry failed enablement with the same full manifest.

BGP session down
----------------

Check that the speaker is bound to an agent in the intended Sunbeam domain.

::

   openstack bgp dragent list --bgp-speaker speaker-red

On the network node, use ``ip route get 192.0.2.1`` or
``ip -6 route get 2001:db8:122::1``, substituting your peer address.
Check that the route uses the peering interface and source IP from
the domain's placement.

Routes missing or traffic fails
--------------------------------

Compare ``openstack bgp speaker list advertised routes speaker-red`` with
the routes installed on the fabric. If Neutron omits a route, check
upstream `prefix advertisement requirements`_. If the fabric holds stale
routes, check the agent log for AMQP or route synchronization errors.
The BGP session can stay established during RPC loss.

For an installed route, check that the fabric resolves the OVN router's
external gateway IP over the provider network in the intended VRF.
Use the :doc:`network debugging reference </reference/network-debugging>`
to trace traffic through OVN.

.. _prefix advertisement requirements: https://docs.openstack.org/neutron/2026.1/admin/config-bgp-dynamic-routing.html#prefix-advertisement
