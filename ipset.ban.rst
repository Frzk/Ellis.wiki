Overview
========

The ``ipset.ban`` Action allows you to add IP addresses in an ipset.
Combined with a firewall that has the ability to read ipsets and the
appropriate rules, this allow you to block some hosts, based on their IP
addresses.

For further help, you can read our `dedicated guide`_.

Arguments
=========

+-------------+-----------------------------------------------------------------------+------------------------+
| Name        | Description                                                           | Default value          |
+=============+=======================================================================+========================+
| **Automatically passed**                                                                                     |
+-------------+-----------------------------------------------------------------------+------------------------+
| ``ip``      | IP address we want to ban.                                            |                        |
+-------------+-----------------------------------------------------------------------+------------------------+
| **Optional**                                                                                                 |
+-------------+-----------------------------------------------------------------------+------------------------+
| ``timeout`` | Time in seconds after which the IP address is removed from the ipset. | ipset default timeout. |
+-------------+-----------------------------------------------------------------------+------------------------+

Notes:

- Arguments listed in the *Automatically passed* section are directly gathered
  from the log entry, thanks to the `Filter named group(s)`_. They are
  automatically passed to the Action, so you don't need to set them.

Example
=======

Let's say:

- You want to ban IP addresses of hosts that try to break in through SSH,
- And so, that fail to identify 3 times,
- You want them banned for 24 hours.

.. code:: ini
    
    [SSHBan]
    systemd-unit = sshd.service
    filter = ^Invalid user .* from (?P<ip><IP>) port .*$
    action = ipset.ban(timeout=86400)
    limit = 3



.. _`dedicated guide`: https://github.com/Frzk/Ellis/wiki/Using-ipset
.. _`Filter named group(s)`: https://github.com/Frzk/Ellis/wiki/Configuring-Ellis#about-named-groups
