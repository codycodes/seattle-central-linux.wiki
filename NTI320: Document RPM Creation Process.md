## How we created our first RPM in NTI-320


### Commands to spin up our build server:

Begin by installing the correct programs for building & dependencies we'll need:
`yum -y install rpm-build make gcc git`

We need to wget things from the web:
`yum -y install wget`

Use this command to configure our top directory we're building in (in this case */root/rpmbuild*)
`echo '%\_topdir %(echo $HOME)/rpmbuild' > ~/.rpmmacros`

Create the directory structure we'll use for our build process:
`mkdir -p -v /root/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}`
 `-p` does parent directories recursively , `-v` prints the directories it creates


### Explanation about directory structure and where each file goes:

>> BUILD - is for BUILDs  
>> RPMs - outputs your RPM binary here
>> SOURCES - the place for your source code to build
>> SPECS - for your builds' spec file  
>> SRPMS - SRPMs are like RPMs but partly human-readable  

In our case, we used the directories as follows:

`/rpmbuild/SOURCES` contains the contents of `helloworld-0.1.tar.gz`

it also contains the little wrapper script used in the process of building the program. That code looks like this:
> #!/bin/bash  
> /usr/bin/helloworld  

`rpmbuild/SPECS` contains the SPEC file for our package, which is called `hello.spec`

`rpmbuild/BUILD` will contain the outputted RPM for the helloworld package we're building!

### The commands we use to compile our source-code-based RPM:

* `rpmbuild` allows you to build your own RPMs
* `make` is part of the build process
* `gcc` is our compiler

#### Commands in the process of configuring our `helloworld` RPM:

Fill the `SOURCES` directory with the appropriate tar-balled source code:
`wget -P $HOME/rpmbuild/SOURCES https://raw.githubusercontent.com/nic-instruction/NTI-320/master/rpm-info/hello_world_from_source/helloworld.sh`

We'll now fill the `SPECS` folder with the appropriate SPEC file:
`wget -P $HOME/rpmbuild/SPECS/ https://raw.githubusercontent.com/nic-instruction/NTI-320/master/rpm-info/hello_world_from_source/hello.spec`

Now that we have this code, we're able to build a binary with the following command:
`rpmbuild -v -bb --clean $HOME/rpmbuild/SPECS/hello.spec`

We install the resulting RPM from the preceding command, which we see has the NAME-VERSION-RELEASE naming convention:
`yum install $HOME/rpmbuild/RPMS/x86_64/helloworld-0.1-1.el7.centos.x86_64.rpm`

Success! It's installed. You'll be able to see by running `ls -l` on your `$HOME` directory and looking for the new file called `itworked`.

And to remove the `helloworld` RPM, use the command:
`yum -y remove helloworld`
