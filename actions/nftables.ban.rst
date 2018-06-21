Overview
=========

The ``nftables.ban`` Action allows you to add IP addresses in an nftables named set.
Combined with the appropriate nftables rules, this allow you to block some hosts, based on their IP addresses.

For further help, you can read our `dedicated guide`_.

Arguments
=========

+-------------+-------------------------------------------------------------------------+----------------------+
| Name        | Description                                                             | Default value        |
+=============+=========================================================================+======================+
| **Automatically passed**                                                                                     |
+-------------+-------------------------------------------------------------------------+----------------------+
| ``ip``      | IP address we want to ban.                                              |                      |
+-------------+-------------------------------------------------------------------------+----------------------+
| **Optional**                                                                                                 |
+-------------+-------------------------------------------------------------------------+----------------------+
| ``family``  | Family of the table containing the sets.                                | ``ip``               |
+-------------+-------------------------------------------------------------------------+----------------------+
| ``table``   | Name of the table containing the sets.                                  | ``"filter"``         |
+-------------+-------------------------------------------------------------------------+----------------------+
| ``timeout`` | Time **in seconds** after which the IP address is removed from the set. | set default timeout. |
+-------------+-------------------------------------------------------------------------+----------------------+

Notes:

- Arguments listed in the *Automatically passed* section are directly gathered from the log entry, thanks to the `Filter named group(s)`_. They are automatically passed to the Action, so you don't need to set them.
- ``family`` depends on your configuration and can be one of the following: ``ip`` (default), ``ip6``, ``inet``, ``arp``, ``bridge``, or ``netdev``.

Example
=======

Let's say:

- You want to ban IP addresses of hosts that try to break in through SSH,
- And so, that fail to identify 3 times,
- You want them banned for 24 hours,
- And your firewall is configured in a table called *firewall* of family *inet*.

You could add a Rule like this one to your Ellis configuration file:

.. code:: ini
    
    [SSHBan]
    systemd-unit = sshd.service
    filter = ^Invalid user .* from (?P<ip><IP>) port .*$
    action = nftables.ban(family='inet', table='firewall', timeout=86400)
    limit = 3



.. _`dedicated guide`: https://github.com/Frzk/Ellis/wiki/Using-nftables
.. _`Filter named group(s)`: https://github.com/Frzk/Ellis/wiki/Configuring-Ellis#about-named-groups
