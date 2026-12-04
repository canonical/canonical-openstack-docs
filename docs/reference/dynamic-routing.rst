Dynamic Routing
===============

Manifest options
----------------

Placement settings are under ``features.dynamic-routing.config``.

.. list-table::
   :header-rows: 1

   * - Field
     - Description
   * - ``routing-domains``
     - Map of domain names to settings. Provide at least one domain on first
       enablement. An empty map drains all domains. Omit the map to reuse
       saved placement.
   * - ``router-id-pool``
     - IPv4 CIDR for router IDs in both address families. Defaults to
       ``198.18.0.0/15``. Omit it to keep the saved pool. Disable dynamic
       routing before changing the pool.

Domain names contain up to 50 lowercase ASCII letters, digits, or single
hyphens between letters or digits. Each domain accepts:

* ``address-families`` takes a list with one value, ``ipv4`` or ``ipv6``.
  The default is ``[ipv4]``.
* ``peering`` takes exactly one of ``provider-trunk`` or ``dedicated-uplink``.
  Both require a non-empty ``nodes`` map keyed by registered Sunbeam
  network node names.

.. list-table::
   :header-rows: 1

   * - Attachment
     - Field
     - Description
   * - ``provider-trunk``
     - ``physnet``
     - Existing MicroOVN physical network on each selected node.
   * - ``provider-trunk``
     - ``vlan``
     - Integer VLAN ID from 1 to 4094.
   * - ``provider-trunk``
     - ``nodes.<node>.address``
     - Static IP with prefix length, unique on the physnet and VLAN.
   * - ``dedicated-uplink``
     - ``nodes.<node>.interface``
     - Required on Manual. On MAAS, the interface must carry the
       ``ndr:<domain>`` tag. An explicit name must match the tagged interface.
   * - ``dedicated-uplink``
     - ``nodes.<node>.address``
     - Existing interface IP without a prefix length. Required when the
       interface has multiple usable addresses in the domain's family.

Manifest examples
-----------------

These domain entries belong under ``features.dynamic-routing.config.routing-domains``.

Dedicated uplink on Manual
~~~~~~~~~~~~~~~~~~~~~~~~~~

The interface and address are configured on the node, outside the OVS
provider bridge. A Linux VLAN uses a separate physical uplink. The
example selects one of the interface's IPv6 addresses.

.. code-block:: yaml

   green:
     address-families: [ipv6]
     peering:
       dedicated-uplink:
         nodes:
           net-01: {interface: enp5s0.122, address: "2001:db8:122::3"}

Dedicated uplink on MAAS
~~~~~~~~~~~~~~~~~~~~~~~~

The ``nodes`` map selects where Sunbeam runs agents. On each listed node,
Sunbeam selects the single MAAS interface tagged ``ndr:blue``. Use ``{}``
when the tagged interface has one usable IPv4 address.

.. code-block:: yaml

   blue:
     peering:
       dedicated-uplink:
         nodes:
           net-01: {}
           net-02: {}

IPv4 and IPv6 on the same node
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``red`` domain in :doc:`/how-to/features/dynamic-routing` and the
``green`` domain above can share ``net-01`` in the same ``routing-domains``
map. Each domain uses a separate speaker.

Agent identity
--------------

The Neutron host is ``<node>.<domain>.v4`` or ``<node>.<domain>.v6``, with
the node name in lowercase. Speaker bindings use the agent UUID.

See the upstream `BGP command reference`_ for speaker and peer options.

.. _BGP command reference: https://docs.openstack.org/python-neutronclient/2026.1/cli/osc/v2/bgp-dynamic-routing.html
