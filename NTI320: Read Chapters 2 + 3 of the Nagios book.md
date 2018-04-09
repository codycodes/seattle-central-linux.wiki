1) *How did you choose to organize your config files?  How did the Nagios book recommend you organize your config files?  Why is your choice better for your organization?*

  We chose the default configuration for our LDAP files when we setup our nagios-a server in class. We kept the main configuration files: `nagios.cfg`, `cgi.cfg`, and `resource.cfg`. By default, “Those who compile and install Nagios themselves have the advantage that at first they do not even need to adjust nagios.cfg, since all paths are already correctly set.” For those who would like to consolidate the amount of `.cfg` files in `nagios.cfg` you're able to use `cfg_dir`instead of `cfg_file`. Using `cfg_dir` allows you to recursively find all `.cfg` files in a directory, including all subdirectories. If we were a larger organization, it might be beneficial to use the `cfg_dir` command and divide object definitions into individual files (e.g. Linux, Windows, and Router files each get their own directory). If there are multiple locations, then it might be better to split up host and service objects based on location (e.g. commands, contacts, templates, and timeperiods, which are folders which contain files for objects of the same name).

  We chose to keep our choice for our organization based on our requirements as well as our characteristics. For our installation, we are using a single location. In our class, we can be considered as a small "organization" in that we have relatively little amount of computers to manage. Since we are naive to learning Nagios, using the default configuration will probably be best.


2) *Which file(s) control who gets paged or emailed if a service goes down?*

3) *What is the name of the object file that places monitoring on your client machine?*

4) *What is NRPE?  What is it used for?*

5) *What is a dependency?*

6) *Why would you choose to configure a dependency in Nagios?*

7) *Make a quick diagram of dependancies in your network.*
