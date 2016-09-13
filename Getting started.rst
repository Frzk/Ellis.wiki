Requirements
============

Softwares
---------

Required
........

Rìg requires a few things to be able to run:

* `systemd >= 231 <https://www.freedesktop.org/wiki/Software/systemd/>`_
* `Python >= 3.5.2 <https://www.python.org/>`_
* `python-systemd >= 231 <https://github.com/systemd/python-systemd>`_

Optional
........

Depending on your needs and goals (and depending on the Actions you want to trigger), you might need the following:

* If you want to ban IP addresses using the provided functions in `rig_actions/ipset.py`:

    + `iptables <https://www.netfilter.org/projects/iptables/index.html>`_
    + `ipset <https://www.netfilter.org/projects/ipset/index.html>`_

* If you want to send e-mails using the provided functions in `rig_actions/mail.py`:

    + `smtplibaio >= 1.0.4 <https://github.com/hwmrocker/smtplibaio>`_

Skills
------

Setting up and configuring Rìg is not very complicated but still requires you to be able to:

- understand and edit a configuration file.
- gain sudo/root privileges.
- write a valid regular expressions (only if you want to write your own Rules).

Basic knowledge in either (or both) Python and systemd can definitely help, but is not required.

Setting up
==========
