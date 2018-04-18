*1) What does the 'parent' specification allow you to do in the nagios config?*

  In essence, Nagios relies on service checks as a fundamental component of its functionality; without a host to run said service, there is no way for Nagios to work. With this in mind, what Nagios does is attempt to reproduce issues and actually uses a configured methodology to do so. If configured optimally, then Nagios can “...precisely inform the administrator of the failure of an important network component instead of flooding the administrator with irrelevant error messages concerning services that cannot be reached.” Though there are many ways to tell Nagios how to perform its service checks, one of the more straightforward ways is through the `parent` specification. If Nagios attempts and fails to connect to a host, it then looks in that host's configuration (which is stored in Nagios) to find out what its `parent` is. The parent of a host is the single direct neighbor computer which Nagios is to perform a service check on next; in this way, the `parent` gives Nagios a map of the steps it needs to take to diagnose hosts on the network correctly. It is only when hosts are on the same network segment as Nagios server itself where the `parent` specification are omitted. The decision on who the parent is for any given host is completely arbitrary and can be done in multiple ways; for instance, we could decide that the physical path is the way we need to decide which host is a parent of which, or we could decide that the logical path is how parents of hosts will be configured.

*2) What are the four different host states in nagios?*

  0. OK
  1. WARNING
  2. CRITICAL
  3. UNKNOWN

*3) What does `check_by_ssh` do?*

`check_by_ssh` is a plugin for viewing "local" resources on remote hosts via Nagios. In order to use the plugin, you must have the ability to remotely login to the target host using Public Key Authentication (logging in to the host without using a password, but rather a private key file instead.) After logging in, Nagios runs the argument (which is also a plugin) provided with the plugin `check_by_ssh` on the target host. Nagios receives the results of the output of the `check_by_ssh` plugin, which it then processes (“...the reply corresponds to the Nagios standard and contains the status plus a line of comment text for the administrator.”) It is important to note that any plugin to be run from Nagios on on the target host must exist on the target host prior to its invocation via `check_by_ssh` to execute properly.

*4) What does NRPE do?*

NRPE, or the `check_nrpe` plugin, allows Nagios to remotely execute plugins installed on the target host using a TCP port and something called the `inet` daemon. The default port Nagios uses with the `check_nrpe` plugin is TCP 5666; when the target host receives a segment on this port, it looks at the query of said segment to find which plugin it needs to execute. Like `check_by_ssh`, the plugin intended to run on the target host must exist on the target host prior to its invocation.

*5) What does monitoring by snmp do?*

Monitoring by SNMP, or Simple Network Management Protocol, and its variety of plugins available in Nagios allows you to (with an SNMP daemon installed on the target host) “...query local resources such as processes, hard drive, and interface load.” Using the `snmp` plugin is similar to using the `check_nrpe` and `check_by_ssh` plugins, with the main difference being that the `snmp` daemon itself does the heavy-lifting that the plugins passed in to Nagios with the `check_nrpe` and `check_by_ssh` would have done; therefore it is imperative that an snmp daemon such as NET-SNMPD is installed on the target host.

*6) When should you use NRPE?  When should you use Secure Shell?  When should you use Nagios Service Check Acceptor?  When should you use SNMP?*

What I got from this reading is that testing with different service-checking methods primarily depends on your organizations' security requirements, but that there are also .
