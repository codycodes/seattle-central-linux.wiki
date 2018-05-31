### Read the sections and pick two monitors to describe

The monitors I'm choosing to describe are `check_ftp` and `check_ssh`

## 1. `check_ftp`

*How does it work?*

The plugin for `check_ftp` really just acts as a symbolic link to the `check_http` plugin. We know that ftp uses TCP ports 20 and 21 as the data and control ports, respectively. Hinging off of the functionality that we receive from `check_http`, we're able to simply pass in parameters to the `check_ftp` which check the correct port and sees what the response is when a TCP connection is made to that port. We can use the command by simply running `./check_ftp -H your.hostname.here`


*What does it check?*

`check_ftp` works by initiating a TCP connection on port 21, and then waits for a response. As default, if it is unable to connect to the remote server's port in 10 seconds, it will exit as the destination host's port (and potentially the host itself) is unreachable. If a connection is made, then a response will be transmitted and Nagios will be able to inspect that response. If the status code **220** is found inside of the response, then Nagios will be able to determine that the ftp is able to successfully connect on the remote host and will exit cleanly. `check_ftp` does its exit by sending the `QUIT\r\n` sequence, where `\r\n` is a carriage feed + new line character.


*Is it compiled code or scripted code?*

The symbolic link of `check_ftp` to `check_http` is scripted code (the `ln -s` command), but the compilation step is very much more up for debate. When I checked `check_ftp`, I learned that this is written in Perl, which has different interpretations which can each be argued (see [this Stack Overflow post](http://bit.ly/2J4NUkv)). I would say that Perl is interpreted, since at its core in versions of Perl <=5 there's no "translation" step of going from human-readable code to byte-code; it's just interpreted. Perl 6 on the other hand, **is** compiled to byte-code.


## 2. `check_ssh`

*How does it work?*


*What does it check?*


*Is it compiled code or scripted code?*


### Reflection

*What have you learned from the study of these monitors that you can use to create your own?*
