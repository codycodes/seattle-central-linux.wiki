## Cacti Cheat Sheet

### Getting started with Cacti:

#### Required dependencies:

* Web server such as `Apache`
* &gt;= `PHP 4.3.6`
* &gt;= `MySQL4.1.x`
  * `php5-mysql`
* `NET-SNMP`
  * `php5-snmp`
* &gt;= `RRDTool1.0.49`

You can verify your web server install by going to http://localhost from any web browser on your server, or by going to http://your.public.ip.here and seeing if a page loads or not.

You can test that PHP is installed an working by creating the file `/var/www/info.php`, in which you'll input this code:

>`<?php`  
>`phpinfo();`  
>`?>`  

You can verify the PHP output by going to the following link: http://localhost/info.php or http://your.public.ip.here/info.php. Ensure that the `MySQL` module and `SNMP` modules are showing as loaded on the `info.php` page; if not, issue the `systemctl reload httpd` command and check again.


## Installing SNMP

It is best to use either `SNMP 2c` or `SNMP 3`, and avoid using the first version. As stated in Cacti 0.8 - Network Monitoring, “The Cacti Group recommends version 2c for ease of use and general support.”

To install Net-SNMP, use the `apt-get install snmp php5-snmp`or equivalent command for your Linux distribution. Restart your web server after using the appropriate command (e.g. `systemctl reload httpd`)

### Execution types of SNMP

**External SNMP**|**Internal SNMP**|**Spine SNMP**
:-----:|:-----:|:-----:
Call Net-SNMP via its binaries|Call Net-SNMP via PHP or ucd-snmp during compile-time (SNMPv1 only)|Link and call Net-SNMP/usd-snmp via its API

#### Installing Cacti:

You can install Cacti in one of two ways:
1. By compiling it from source.
  * This is harder and takes more time, but gives you total control over the update process and ensures you're able to get the latest release. The downside is that you need to update Cacti yourself which may result in missed updates which include things security patches and bug fixes.
2. Or by installing it as a binary package.
  * This is easier and takes less time, but takes away the amount of control you'd be able to have with source-compiling and also doesn't ensure that you'll get the latest version of Cacti. You're able to upgrade Cacti easily with less commands using this method, and thus reduce potential discovered security vulnerabilities.

During installation, if you use the <>, you'll be asked to configure some options which will end with Cacti talking to your MySQL and creating a user and a database in which it'll work. If there's an issue when configuring your Cacti, you can use the command `dpkg-reconfigure cacti` to change your configuration. You can now complete the configuration process by going to http://localhost/cacti, or http://your.public.ip.here/cacti and configuring the correct paths for Cacti's required dependencies.

After configuration, you can login to your Cacti server by going to http://localhost/cacti/index.php,  or http://your.public.ip.here/cacti/index.php; the default username and password fields are both `admin`.


#### Patching:

“Patches are the fixes for an existing installation of Cacti. You should always keep a eye on http://cacti.net/download_patches.php, so that you are not missing any patches.”

To install these patches, use the command `patch -p1 -N < your_patch_name_here.patch`

## Creating devices:

_Cacti can create graphs for any SNMP-enabled, network-attached devices._

### Basic options when creating a Cacti device

**Description**|**Hostname**|**Host Template**|**Notes**|**Disable Host**
:-----:|:-----:|:-----:|:-----:|:-----:
Shown in the first column of the device view panel|FQDN or IP address of host|Responsible for the types of data collected|Anything specific to the host|A checkbox which allows you to disable checking for the host

### Creating your first generic SNMP-enabled device

1. Click `Devices` under `Management`.
2. Click `Add` in the top right corner to add new devices.
3. You're required to add the names for `Description` and `Hostname`, but no other fields.
4. The `Generic SNMP-enabled host` template can be selected; any device-specific templates can be configured later as necessary. It's important to note that any graphs and queries can be added later to your newly created device.

### Example options

The below options were configured for a localhost running Linux (excerpt from Cacti 0.8 - Network Monitoring)

> Description: CactiBox  
> Hostname: 192.168.59.128  
> Host Template: Local Linux Machine  
> Downed Device Detection: Ping and SNMP  
> Ping Method: UDP Ping  
> Ping Port: 23  
> Ping Timeout Value: 400  
> Ping Retry Count: 1  
> SNMP Version: Version 2  
> SNMP Community: Public  
> SNMP Port: 161  
> SNMP Timeout: 500  
> Maximum OID's Per Get Request: 10 (this performance function does not work if you don't use the spine poller).  

### Troubleshooting

After creating your device, if you see an SNMP error, you can run this command to diagnose:

`snmpwalk -v 2c -c public <your.ip.address.here> sysUpTimeInstance`

If SNMP is installed and correctly configured on your client, you'll receive information which describes your client machine on your Cacti server.

## Adding graphs

In order to create a graph, you'll need to have selected a template when creating your host in the previous, section ([Creating Devices](#creating-devices))

You're able to create graphs in two ways:
1. From the Console select `New Graphs` (which is under `Create`).
2. If you're in the editing mode of the device, click `Create Graph for this Host`.

Now you'll see _Graph Templates_ and/or _Data Query_ sections, which you can use to add data to your graph. After checking the options, click the `Create` button. On the next form you'll be able can choose visual features of the graph as well as other options, depending on what you chose for the previous sections.

### Organizing graphs

* Graphs are created in a hierarchical tree structure.
* Each graph tree contains zero or more branches containing hosts or individual graphs.
* Allows for graphs to be sorted in different ways based on sorting methodology.


To create graph trees, click `Graph Trees` (under management). Now click `add` to create a new graph tree. The following sorting methods are available to choose from when creating a graph tree:

**Manual**|**Alphabetic**|**Numeric**|**Natural**
:-----:|:-----:|:-----:|:-----:
Ability to re-order and graph/device in the tree|Alphabetically ordered|Numerically ordered|Alphanumerically ordered
