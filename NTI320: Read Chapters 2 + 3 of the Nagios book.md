 1) *How did you choose to organize your config files?  How did the Nagios book recommend you organize your config files?  Why is your choice better for your organization?*

    We chose the default configuration for our LDAP files when we setup our nagios-a server in class. We kept the main configuration files: `nagios.cfg`, `cgi.cfg`, and `resource.cfg`. By default, “Those who compile and install Nagios themselves have the advantage that at first they do not even need to adjust nagios.cfg, since all paths are already correctly set.” For those who would like to consolidate the amount of `.cfg` files in `nagios.cfg` you're able to use `cfg_dir`instead of `cfg_file`. Using `cfg_dir` allows you to recursively find all `.cfg` files in a directory, including all subdirectories. If we were a larger organization, it might be beneficial to use the `cfg_dir` command and divide object definitions into individual files (e.g. Linux, Windows, and Router files each get their own directory). If there are multiple locations, then it might be better to split up host and service objects based on location (e.g. commands, contacts, templates, and timeperiods, which are folders which contain files for objects of the same name).

    We chose to keep our choice for our organization based on our requirements as well as our characteristics. For our installation, we are using a single location. In our class, we can be considered as a small "organization" in that we have relatively little amount of computers to manage. Since we are naive to learning Nagios, using the default configuration will probably be best.


2) *Which file(s) control who gets paged or emailed if a service goes down?*

    The `contact_group` file defines who gets paged or emailed when a service goes down. This information is included in the host definition, and can also be defined in a service definition; in Nagios 3.0 if the `contact_group` isn't present in the service definition, Nagios will proceed to lookup this information in the host definition. It is essentially the “...interface between the notification system and the individual contacts.” In fact, Nagios only uses `contact_group` and not `contact` to determine who gets contacted when a service goes down.

3) *What is the name of the object file that places monitoring on your client machine?*

    The name of the object file that places monitoring on your client's machine is the `host` file. It contains many required fields which make it a highly configurable file.

4) *What is NRPE?  What is it used for?*

    NRPE, or Nagios Remote Plugin Executor is a Nagios agent which is responsible for being able to execute scripts which are hosted on remote systems. It allows you to monitor remote machine metrics such as memory usage, disk usage, current users, CPU load, and more. Essentially you can monitor any private resource you'd be able to monitor locally on Linux/Unix machine. NRPE gives Nagios the ability to remotely monitor resources which appear as "local" on remote machines. It is because these resources are not typically exposed externally that NRPE is required to be installed on clients as an agent on remote machines. You can also configure NRPE to monitor "public" resources indirectly via a remote host which has NRPE installed. An example is being able to gain information about a web server which your host with NRPE can access, but Nagios monitoring server cannot.

5) *What is a dependency?*

  A dependency is when you have a server/service that needs another server/service to function. An example of this is Django, which requires Postgres on the backend to function. Without Postgres, Django simply will not work.

6) *Why would you choose to configure a dependency in Nagios?*

  In Nagios it's a good idea to configure a dependency when you have a server/service that needs another server/service to function. Since Nagios is essentially monitoring software, many servers/services depend on Nagios to enable their functionality. For instance, if you would like to execute Nagios plugins on a remote machine, you can use NRPE to do so; but if you don't have Nagios installed on your server and acting as a location for the client NRPE server to interface with, then NRPE will not function correctly; this is because NRPE is a Nagios dependency. In Nagios you'll use the `nagios.cfg` file to configure your dependencies.

7) *Make a quick diagram of dependencies in your network.*

  Here's a diagram of dependencies in my network, which is currently a simple server/client configuration in which my Nagios server is monitoring an NRPE client:

  <p align="center">
  <img src="https://github.com/codycodes/Linux_at_SCC_NTI/blob/master/resources/nti320_nagios_2_3_diagram.png" alt="Nagios dependencies" />
  </p>
