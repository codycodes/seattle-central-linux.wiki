*1) list at least one major difference between an RPM and .Deb package?*

  One major difference between an RPM and .deb package is the an RPM package cannot be installed and used on a Debian system, and .deb package cannot be installed and used on a RedHat based distribution. This is because RPMs are derived from RedHat-based distros (e.g. CentOS), whereas the .deb package is derived from debian-based distros (e.g. Ubuntu).

*2) What's the difference between a package manager like yum or apt and an rpm or .deb?*

  The difference between a package manager and a package can be thought of as the difference between a high level of details which are meta-package, and a lower level of what comprises and how to interact with the package itself. A further distinction, though partially incorrect, would actually be that a package manager deals issues that arise with multiple packages, whereas tools which interact with individual packages, or even the packages themselves, are dealt with on a singular basis. A package manager is able to "know how to find and download packages from the Internet, analyze inter-package dependencies, and upgrade all the packages on a system," whereas the package itself is interfaced via a program like dpkg or RPM, and contains commands to query, install, upgrade, and erase packages.

*3) Why do we use packages?*

  We still use the time-tested compiling of source archives today, but there is also an included inconvenience in compiling source-code manually, which is why we also use packages today.
  The goals of using packages are to simplify in addition to facilitate the process of managing software. A package contains all the necessary files in order to run a given piece of software, including precompiled binaries, dependency information, and customizable configuration file templates. Packages are also made as atomic as possible: if an error occurs during installation of a package, the installation can be backed-out or reapplied. Installing new versions of packages are accomplished with a simple package update.

*4) How do you list installed packages on both Ubuntu (uses .deb) and Centos (uses rpm)*

  To list installed packages on Ubuntu, use the `dpkg -l` command.
  To list installed packages on CentOS, use the `rpm -qa` command.

*5) What is a package repository and who is allowed to create one?*

  A package repository can be local to your network or a part of the Internet.
  Being able to locally create a repository enables you to develop your own internal software distribution system. This means that anyone is able to create a package repository; for repositories which are distributed via the Internet, we call these people Linux distributors. These are the people who work together with the chosen package management systems and stand-up and/or configure FTP or web servers which are under the distributors' control.

*6) What file do you edit to add a repository on Centos?  On Ubuntu?*

  Since APT can install both RPM and .deb, on Ubuntu or CentOS you're able to edit the file /etc/apt/sources.list to configure repositories (given APT is installed on the machine); you'll then want to run the apt-update command for the changes to take effect.

  A RedHat or CentOS exclusive, for YUM you'll want to edit the file /etc/yum.repos.d/ to configure repositories.
