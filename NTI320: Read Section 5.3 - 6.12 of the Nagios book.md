### Read the sections and pick two monitors to describe

The monitors I'm choosing to describe are `check_ftp` and `check_pgsql`

## 1. `check_ftp`

*How does it work?*

The plugin for `check_ftp` really just acts as a symbolic link to the `check_http` plugin. We know that ftp uses TCP ports 20 and 21 as the data and control ports, respectively. Hinging off of the functionality that we receive from `check_http`, we're able to simply pass in parameters to the `check_ftp` which check the correct port and sees what the response is when a TCP connection is made to that port. We can use the command by simply running `./check_ftp -H your.hostname.here`


*What does it check?*

`check_ftp` works by initiating a TCP connection on port 21, and then waits for a response. As default, if it is unable to connect to the remote server's port in 10 seconds, it will exit as the destination host's port (and potentially the host itself) is unreachable. If a connection is made, then a response will be transmitted and Nagios will be able to inspect that response. If the status code **220** is found inside of the response, then Nagios will be able to determine that the ftp is able to successfully connect on the remote host and will exit cleanly. `check_ftp` does its exit by sending the `QUIT\r\n` sequence, where `\r\n` is a carriage feed + new line character.


*Is it compiled code or scripted code?*

The symbolic link of `check_ftp` to `check_http` is scripted code (the `ln -s` command), but the compilation step is very much more up for debate. When I checked `check_ftp`, I learned that this is written in Perl, which has different interpretations which can each be argued (see [this Stack Overflow post](http://bit.ly/2J4NUkv)). I would say that Perl is interpreted, since at its core in versions of Perl <=5 there's no "translation" step of going from human-readable code to byte-code; it's just interpreted. Perl 6 on the other hand, **is** compiled to byte-code.


## 2. `check_pgsql`

*How does it work?*

When using `check_pgsql`, you're able to decide whether you're connecting to a local or remote host, the port that you wish to connect on to access that host, the database you're connecting to as well as credentials for authenticating to that database, and options for performance testing and overall timeout for the plugin. The result of this configuration is a command with can automate the process of testing whether your `pgsql` server.

*What does it check?*

`check_pgsql` checks by looking at the parameters you submit for the plugin and then looking at the response from the database. There are some defaults that you can get away with not having to supply parameters for, but it's pretty much required to pass in the correct parameters for your database or you'll receive errors stating the issue that came up (e.g. incorrect database, incorrect user attempting to login to database, etc.) If the parameters supplied work with the database, then you'll receive a response with the plugin that shows *OK - database_name*, and the elapsed time it took reach the database and login.


*Is it compiled code or scripted code?*

The plugin `check_pgsql` is written in *C*, which means that it's compiled code.


### Reflection

*What have you learned from the study of these monitors that you can use to create your own?*

The study of these monitors taught me that in general, for anything that you want to monitor, there's a basis of plugin code that does that. What I mean is that for instance with the `check_ftp` command we're able to utilize the codebase of `check_tcp` with more custom-tailored or fine-tuned options to enable us to get the functionality we want and abstract it to network administrators around the world. I also learned that there's a vibrant community of developers writing the code that gives you the thing that you need in whatever language they want to write it in. In class we've written in *bash*, but today I saw code written in *perl* and *C* that were doing other useful things. All of this is wrapped into *Nagios* and accessible by all who choose to implement the commands that call this code.
