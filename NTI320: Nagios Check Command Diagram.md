### Today

* TODO: check out GitLab for our own build pipeline

* Reading
  * Continuous Deployment
    * Agile "fail quickly"
    * 2-day deploy
* Code troubleshooting
* How to spin up your servers w/expanded variables in BASH
* Mail server or DNS server? Load balancer?

### final
use python or bash to spin up each of your severs w/dependencies conserved

getent host

ip=gcloud compute instances list | grep postgres | awk '{ print $4 }' | tail -1

gcloud compute instances create myinstance --zone us-east1-b
--metadata startup-script="echo 'hello world $ip' > /iwork"

sed -i "s/ldapipaddress/$ipaddress/g" *.*
