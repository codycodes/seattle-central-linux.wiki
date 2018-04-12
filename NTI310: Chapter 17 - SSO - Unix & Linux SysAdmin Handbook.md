
1)	*What does LDAP stand for?*

    LDAP stands for Lightweight Directory Access Protocol, but ironically it is anything but lightweight to configure.

2)	*Why is it used in large production environments?*

    LDAP is used in large production environments in part because “Both users and system administrators would like account information to magically propagate to all an environment’s computers so that a user can log in to any system with the same credentials.”

3)	*What does it do?*

    The main functionality of LDAP is to authenticate users. The directory database software can also store additional information to login information: phone numbers, home addresses, and office locations to name a few. In addition, sendmail can be built to use an LDAP database as a way to route incoming emails. LDAP can act as an interface for authentication, which makes it easy for applications to authenticate users via abstraction; it’s well supported in common scripting languages. Since it’s so widely used as a public directory service, an application which requires a public directory service typically supports LDAP.

4)	*What is Kerberos?*

    Kerberos is a tool that serves to authenticate user identities; it’s optional to use with LDAP for the mechanism of authentication, and it was developed at MIT. This software is included as a part of Active Directory and Windows authentication.

5)	*Why is it used in production?*

    We use Kerberos in production for a variety of different reasons. Authentication may be more secure when using Kerberos since the master key is only shared once per day, it can be configured to allow SSO, or Single Sign-On to grant access to domain resources by reusing the per-day ticket and session key while also not needing to store any passwords on the client, and last but not least it’s integrated into Active Directory, so it’s important for authentication in Windows, which means that in most organizations Linux/Unix machines would need to use it as well.
 
6)	*What does it do?*

    The main functionality of Kerberos is to provide Single Sign-On by authenticating user identities and authorizing their access to resources in a domain. This functionality is accomplished via granting tickets on a per-day basis using symmetric-key cryptography. When users authenticate they receive a per-day session key and an encrypted ticket-granting-ticket, using their client’s master key only to receive this data once per day. The client then sends both the session key and the ticket-granting-ticket to authenticate and authorize to other resources as well as to grant access to new tickets.
