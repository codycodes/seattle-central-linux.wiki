# Testing Overall configuration

Whenever you are updating or creating a `.cfg` file, ensure that your configuration files work by running the following command:

`/usr/sbin/nagios -v /etc/nagios/nagios.cfg`

An output that passes will look similar to the following:

  Nagios Core 4.3.4
  Copyright (c) 2009-present Nagios Core Development Team and Community Contributors
  Copyright (c) 1999-2009 Ethan Galstad
  Last Modified: 2017-08-24
  License: GPL

  Website: https://www.nagios.org
  Reading configuration data...
     Read main config file okay...
     Read object config files okay...

  Running pre-flight check on configuration data...

  Checking objects...
  	Checked 8 services.
  	Checked 2 hosts.
  	Checked 1 host groups.
  	Checked 0 service groups.
  	Checked 1 contacts.
  	Checked 1 contact groups.
  	Checked 24 commands.
  	Checked 5 time periods.
  	Checked 0 host escalations.
  	Checked 0 service escalations.
  Checking for circular paths...
  	Checked 2 hosts
  	Checked 0 service dependencies
  	Checked 0 host dependencies
  	Checked 5 timeperiods
  Checking global event handlers...
  Checking obsessive compulsive processor commands...
  Checking misc settings...

  Total Warnings: 0
  Total Errors:   0

  Things look okay - No serious problems were detected during the pre-flight check


## Restarting Nagios and NRPE

You can use the command `/etc/init.d/nagios-nrpe-server restart` or `systemctl restart nagios-nrpe-server` to restart your NRPE client.
