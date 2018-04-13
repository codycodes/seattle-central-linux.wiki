1) *What is NFS?*

  NFS, or Network File System, is a protocol which was introduced by Sun Microsystems in 1984. This protocol allows you to share file systems among computers in a way which is nearly transparent to users. The original use for NFS was to act as a substitute filesystem for diskless clients; due to the utility of the protocol it ended up being a useful way to enable file sharing on a network. If an NFS server goes down, files are not lost and when the server comes back up clients will be able to reconnect to it. The NFS protocol itself is an open standard which is documented in multiple RFCs.

2) *What is Samba?*

  Samba is an add-on package which enables the Linux OS to communicate with the SMB, or Server Message Block protocol. As a fun fact, the creator of Samba derived its name from running the Unix command `grep` through the system dictionary, looking for words that contained the letters `S`, `M`, and `B`, in that order. If you would like to do this command for yourself, you can run it like so: `grep -i '^s.*m.*b' /usr/share/dict/words`

>I have included output for the words that come up before Samba by running the above command (no wonder it was chosen...)
>
>>saccharometabolic  
>>saccharometabolism  
>>sacrilumbal  
>>sacrilumbalis  
>>sacrolumbal  
>>sacrolumbalis  
>>sacrolumbar  
>>salambao  
>>salmonberry  
>>saltimbanco  
>>saltimbank  
>>saltimbankery  
>>samba  


3) *When would you use an NFS system and when would you use a SMB system for your network?*

4) *What is the purpose of centralizing files on a network file system?*

5) *How does LDAP integrate with NFS?*

6) *What does "stateful" mean?  What about "stateless"?*

7) *What are some of the benefits of using NFS4 over NFS3?*

8) *What do nfsstat and netstat each do?*

9) *What is automounting?  Why is it used?*
