Ellis comes with `a module that allows you to ban IP addresses`_, thanks to the **ipset.ban** action.

This module uses a tool called ipset_ to achieve this goal. ``ipset`` doesn't ban IP addresses itself. It allows you to create *sets* of IP addresses. Combined with a firewall able to read *ipsets*, we have a powerful way of banning multiple IP addresses without adding one rule per banned IP address.

This documentation focuses on ``iptables`` but you might be able to use the tool of your choice as long as it's able to read ipsets.


Setting up ipset
================

Ellis uses two ipsets to ban IP addresses. One for IPv4 addresses and one for IPv6 addresses. These two sets are configured with a default *timeout*. When an IP address is added to the set, the timeout starts to decrease. When it reaches zero, the IP address is automatically removed from the set.

Please note that you **have to** respect the names of the ipsets.

To setup the two needed ipsets, run the following as root:

.. code:: sh

    ipset create ellis_blacklist4 family inet4 hash:ip timeout 86400 counters
    ipset create ellis_blacklist6 family inet6 hash:ip timeout 86400 counters

Check that everything is allright:

.. code:: sh

    ipset list

You should see the two sets (empty for now).

It is highly recommended to save this ipset configuration so you don't have to create them after every reboot:

.. code:: sh

    # Path to the ipset configuration file may change depending on your Linux distro.
    ipset save > /etc/ipset.conf

It is also highly recommended to start ipset automatically:

.. code:: sh

    systemctl enable --now ipset

That's it ! You're good to go !


Setting up your firewall
========================

Disclaimer
----------

**WARNING**: make sure you know what you do !

Building a complete ruleset for your firewall is out of the scope of this documentation. We consider that you have an existing, working ruleset and that you know what you do.

iptables
--------

Update the *INPUT* chain with the following rule:

.. code:: sh

    iptables -I INPUT -m set --match-set ellis_blacklist4 src -m comment --comment "Ellis blacklist" -j DROP

This asks iptables to drop all traffic coming from an IP address stored in the *ellis_blacklist4* ipset.

The same logic applies for IPv6:

.. code:: sh

    ip6tables -I INPUT -m set --match-set ellis_blacklist6 src -m comment --comment "Ellis blacklist" -j DROP

Once you are satisfied with your ruleset, it is recommended to save it ! As root:

.. code:: sh

    # Path to your iptables rules may change depending on your Linux distro.
    iptables-save > /etc/iptables/iptables.v4
    ip6tables-save > /etc/iptables/iptables.v6

And finally restart iptables:

.. code:: sh

    systemctl restart iptables
    systemctl restart ip6tables



.. _`a module that allows you to ban IP addresses`: https://github.com/Frzk/Ellis/blob/master/ellis_actions/ipset.py
.. _ipset: http://ipset.netfilter.org/
