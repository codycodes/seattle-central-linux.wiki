1) *How did you choose to organize your config files?  How did the Nagios book recommend you organize your config files?  Why is your choice better for your organization?*

  We chose the default configuration for our LDAP files when we setup our nagios-a server in class. We kept the main configuration files: `nagios.cfg`, `cgi.cfg`, and `resource.cfg`. By default, “Those who compile and install Nagios themselves have the advantage that at first they do not even need to adjust nagios.cfg, since all paths are already correctly set.” For those who would like to clean the configuration and organize their `.cfg` file structure, using `cfg_dir` is recommended over `cfg_file`. Using `cfg_dir` allows you to recursively find all `.cfg` files in a directory, including all subdirectories.


2) *Which file(s) control who gets paged or emailed if a service goes down?*

3) *What is the name of the object file that places monitoring on your client machine?*

4) *What is NRPE?  What is it used for?*

5) *What is a dependency?*

6) *Why would you choose to configure a dependency in Nagios?*

7) *Make a quick diagram of dependancies in your network.*
