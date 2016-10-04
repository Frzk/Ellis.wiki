Ellis configuration resides in a single file. This file is divided in several *sections*. In fact, each section represents the configuration of one Rule.

The file is written using the `ini format`_.


Specifying the configuration file location
==========================================

You can specify the path to Ellis configuration file by calling Ellis with the ``-c`` (or ``--config``) option:

.. code:: sh

    $ ellis --config /path/to/ellis.conf

If you don't specify a path, Ellis will try to read its configuration from the following defaults locations:

* ``/etc/ellis.conf``
* ``/etc/ellis/ellis.conf``
* ``./ellis.conf``

If none of the above exist, Ellis won't be able to start.

If more than one of these **default** locations exist, the configuration is merged, which can lead to one (or more) section(s) being overriden.

The last location (``./ellis.conf``) takes precedence over the second one, which takes precedence over the first one.


Understanding Rules
===================

A Rule is what defines Ellis behavior. Basically, a Rule tells Ellis what to watch, what to do and when to do it.

As such, Rules are the most important part of Ellis. It's very important to understand them, and to have them well-written.

A Rule is made of 5 *things*:

**Name**
    An arbitrary name you can chose to identify the Rule.
    
    For example: ``SSHBan``.

**Filter**
    One (or more) regular expression(s) that will be tested against log entries.
    If you need to provide more than one regex, put each one on its own line.
    
    For example: ``^Invalid user .* from (?P<ip><IP>) port .*$``

**Action**
    A Python function that will be run when the Rule limit is reached.
    
    For example: ``ipset.ban(timeout=600)``

**Systemd-unit**
    The name of the systemd-unit to watch. This allows Ellis to monitor only the needed systemd-units.
    If you don't provide a systemd-unit for all your Rules, Ellis will watch every journald entry, which can lead to poorer performances.
    If the name of the systemd-unit you provide doesn't end with ``.service``, Ellis will try to append it.
    
    For example: ``sshd.service``

**Limit**
    Number of matches that Ellis has to reach to trigger the action.
    
    For example, if you set the limit to ``3``, the action will be triggered only once we get 3 matches.

Rule format
-----------

The format is pretty simple and follows the above definitions:

.. code:: ini

    [<name>]
    systemd-unit = <systemd-unit>
    filter = <filter>
    action = <action>
    limit = <limit>

Following the previously given examples, an example of a valid Rule definition would be:

.. code:: ini

    [SSHBan]
    systemd-unit = sshd.service
    filter = ^Invalid user .* from (?P<ip><IP>) port .*$
    action = ipset.ban(timeout=600)
    limit = 3

To be comprehensive, let's precise that a Rule:

* **MUST** have a ``name``, a ``filter`` and an ``action`` ;
* **SHOULD** have a ``systemd-unit`` (for better performance) ;
* **CAN** have a ``limit`` (defaults to ``1`` if not provided).

This means that this is also a valid Rule definition (not advised though):

.. code:: ini

    [SSHBan]
    filter = ^Invalid user .* from (?P<ip><IP>) port .*$
    action = ipset.ban


Writing Rules
=============

We plan to ship a bunch of pre-made (and well tested) Rules in the near future so users would only have to run the following to get a good starting point.

.. code:: sh

    $ cat rules_repo/SSHBan.rule >> /path/to/ellis.conf
    $ cat rules/repo/SASL.rule >> /path/to/ellis.conf

If you are still interested in writing your own Rules, please follow these 5 steps:

1. Chosing a name for your Rule
-------------------------------

Chosing the good name for your Rule is really up to you. Yet, try to chose something revelant and meaningful. Also be sure not to chose a name already taken by another Rule. Ellis doesn't check that. It will ovewrite the previous Rule (with the same name), which can lead to bad surprises !

2. Identifying the systemd-unit
-------------------------------

The very first thing you will need to do is identifying the systemd-unit you want Ellis to monitor. If you don't really know your system setup, the following command will list all active units, and thus should get you started:

.. code:: sh

    $ systemctl list-units --type=service

It really recommended to specify the systemd-unit parameter for your Rule. If you don't, Ellis will check all journald entries against all filters of all rules, resulting in poor performances.
    
3. Writing Filters
------------------

Writing filters is the most difficult part of configuring Ellis. It requires a good ability to write valid regular expressions.

Here are a few recommendations:

* Make sure the regex starts with ``^`` and ends with ``$`` ;
* Ensure it is as restrictive as possible (for example, don't put ``.*`` where ``\d+`` is sufficient) ;
* Try to keep it as readable as possible ;
* Use *tags* (see below) ;
* Make sure the regex you are writing is not vulnerable to `DoS attacks`_, especially through text injection ;
* You should be able to use any Python regex feature (backreferences, ...) you find useful ;
* If you need to catch a specific portion of the log entry for later use, use *named groups* (see below).

About tags
..........

Tags are small regular expressions made available to ease the creation of filters. For now, Ellis supports two tags:

`\<IP\>`_
    Will match any IPv4 or IPv6 address. The validity of the caught IP address **is not checked**. It's up to the Action to check this validity if needed.

`\<PORT\>`_
    Will match any port number between [1..65534].

For example: ``^Invalid user .* from <IP> port <PORT>.*$``

About named groups
..................

Named groups are a feature of Python regex that allows us to catch a small portion of the given string and reference it with a name.

For example, consider the following filter:

.. code:: ini

    filter = ^Invalid user .* from (?P<ip><IP>) port .*$

We use a named group (``?P<ip>``) with a tag (``<IP>``). This allows us to catch an IP address and store it in a variable called ``ip``. Ellis will also make sure the Action can access this variable by passing it as a named argument.

Note that if your Rule has a Limit bigger than ``1``, you **MUST** have at least one named group in your regex. This named group is then used by Ellis as a reference to count matches.


4. Chosing an Action
--------------------

FIXME

Passing arguments to the Action
...............................

FIXME

5. Setting a Limit
------------------

**This step is optional.**

FIXME



.. _`ini format`: https://en.wikipedia.org/wiki/INI_file
.. _`DoS attacks`: https://en.wikipedia.org/wiki/Denial-of-service_attack
.. _`\<IP\>`: https://github.com/Frzk/Ellis/blob/master/ellis/filter.py#L44
.. _`\<PORT\>`: https://github.com/Frzk/Ellis/blob/master/ellis/filter.py#L46

