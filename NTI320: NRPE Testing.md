## NRPE Testing

This wiki page shows you how to test connectivity between a Nagios server and an NRPE client. These instructions are written from the perspective of having a network connection between both server and client. You'll need to update a file to allow the server to run the plugin and get the NRPE version information from the client. To view code which automates this process, please check it out here: [Lab 1 - Configure your first Nagios Server / NRPE Client](https://github.com/codycodes/Linux_at_SCC_NTI/tree/master/NTI320/lab_1)

### NRPE Client

  1. On the NRPE client, create a backup of the `nrpe.cfg`: `cp /etc/nagios/nrpe.cfg /etc/nagios/nrpe.cfg.bak`
  2. Edit the file `/etc/nagios/nrpe.cfg` in your favorite text editor and update the line `allowed_hosts = 127.0.0.1` to `allowed_hosts = 127.0.0.1, <NAGIOS_HOST_IP>`, where the Nagios host ip is configured in the shown placeholder.

### Nagios Host

  1. Use the `whereis nagios` command to discover where Nagios plugins are stored.
  2. `cd /usr/lib64/nagios/plugins` to get easy access to the plugins directory on the client.
  3. `./check_nrpe -H <NRPE_CLIENT_IP>` use the plugin with the host ip address for the NRPE client, which will allow the Nagios server to ping the NRPE client.

If it works, you'll receive output similar to the following: `NRPE v2.15`
