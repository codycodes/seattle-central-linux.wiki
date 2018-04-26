### Installing Cacti


#### Installation Options

You can install Cacti in one of two ways (note: only the binary package is covered in the guide):

1. By compiling it from source.
  * This is harder and takes more time, but gives you total control over the update process and ensures you're able to get the latest release. The downside is that you need to update Cacti yourself which may result in missed updates which include things security patches and bug fixes.
2. Or by installing it as a binary package.
  * This is easier and takes less time, but takes away the amount of control you'd be able to have with source-compiling and also doesn't ensure that you'll get the latest version of Cacti. You're able to upgrade Cacti easily with less commands using this method, and thus reduce potential discovered security vulnerabilities.

During installation, you may be asked to configure some options which will end with Cacti talking to your MySQL and creating a user and a database in which it'll work. If there's an issue when configuring your Cacti, you can use the command `dpkg-reconfigure cacti` to change your configuration.

#### Installing via binary package

Begin by installing and enabling the `cacti`, `mariadb-server`, `php`, `php-process`, and `php-gd` packages:

> yum -y install cacti  
> yum -y install mariadb-server  
> yum -y install php-process php-gd php  

> systemctl enable mariadb && systemctl start mariadb  
> systemctl enable httpd && systemctl start httpd  
> systemctl enable snmpd && systemctl start snmpd  

The following command allows you to set a password for your mysql backend. Replace `*****` with your chosen password.

`mysqladmin -u root password *****`

This will push the timezones from your linux host into your mysql database.

`mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql`

This file will allow you to authorize your cacti user to your mysql database and configure a timezone option. Take care to also replace this configuration with your password by replacing `*****`:

`echo "create database cacti;
GRANT ALL ON cacti.* TO cacti@localhost IDENTIFIED BY '*****';
FLUSH privileges;

GRANT SELECT ON mysql.time_zone_name TO cacti@localhost;
flush privileges;" > cacti_auth.sql
`
Run this command for the changes to take effect:

`mysql -u root -p < cacti_auth.sql`

This package will list the latest queries at the top and filter them to ensure that `cacti.sql` is listed:

`rpm -ql cacti | grep cacti.sql`

After verifying that `cacti.sql` is listed in the previous command, go ahead and insert that data into your mysql database:

`mysql -u cacti -p cacti < /usr/share/doc/cacti-1.0.4/cacti.sql`

In this configuration we're using a default user of `cactiuser`. We'll update our password and keep the username the same. To do this we'll need to edit the following php file:

`sed -i.bak "s,\$database_password = cactiuser,\$database_password = $cacti_password,g" /etc/cacti/db.php`

In order to access our Cacti web interface, we'll need to change this Apache configuration as follows:

> sed -i 's/Require host localhost/Require all granted/g'  /etc/httpd/conf.d/cacti.conf`

You can now reload `httpd`, which will check for changed files and reinitialize them as necessary:

`systemctl reload httpd`

To bring cacti to life, we'll need to enable a cron job which runs every five minutes by default (essentially this command will remove cron comments):

`sed -i.bak 's/#//g' /etc/cron.d/cacti`

As necessary now, we'll remove SELinux to ensure that cacti runs properly. Input the following commands below:

`sed -i 's,SELINUX=enforcing,SELINUX=disabled,g' /etc/sysconfig/selinux`  
`setenforce 0`


#### Accessing the web interface

You can now complete the configuration process by going to http://localhost/cacti, or http://your.public.ip.here/cacti

After configuration, you can login to your Cacti server by going to http://localhost/cacti/index.php,  or http://your.public.ip.here/cacti/index.php
