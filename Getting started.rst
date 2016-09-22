Requirements
============

Softwares
---------

Required
........

Ellis requires a few things to be able to run:

* `systemd >= 231 <https://www.freedesktop.org/wiki/Software/systemd/>`_
* `Python >= 3.5.2 <https://www.python.org/>`_
* `python-systemd >= 231 <https://github.com/systemd/python-systemd>`_

Optional
........

Depending on your needs and goals (and depending on the Actions you want to trigger), you might need the following:

* If you want to ban IP addresses using the provided *ipset* module:

  + `iptables <https://www.netfilter.org/projects/iptables/index.html>`_
  + `ipset <https://www.netfilter.org/projects/ipset/index.html>`_

* If you want to send e-mails using the provided *mail* module:

  + `smtplibaio >= 1.0.4 <https://github.com/hwmrocker/smtplibaio>`_

Skills
------

Setting up and configuring Ellis is not very complicated but still requires you to be able to:

* understand and edit a configuration file.
* gain sudo/root privileges.
* write a valid regular expressions (only if you want to write your own Rules).

Basic knowledge in either (or both) Python and systemd can definitely help, but is not required.

Setting up
==========

We recommend to install Ellis in its own dedicated environment.

.. code:: sh

    $ mkdir -p /path/to/ellis
    $ cd /path/to/ellis
    $ virtualenv .
    $ . bin/activate
    (ellis) $ pip install ellis

This should be enough to download Ellis from PyPi_ and install it with its dependencies.

You can check that everything went well by running:

.. code:: sh

    (ellis) $ ellis
    There are no valid rules in the config file. Ellis can not run without rules.

If that's not the case, some error message should be able to help you.

Once Ellis is installed, you can go on and configure it.


.. _Pypi: https://pypi.python.org/
