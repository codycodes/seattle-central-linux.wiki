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
>>sacrolumbar  
>>salambao  
>>salmonberry  
>>saltimbanco  
>>saltimbank  
>>saltimbankery  
>>samba  

3) *When would you use an NFS system and when would you use a SMB system for your network?*

  The decision of whether to use an NFS system and an SMB system is purely up to the person making that decision, but there are some general ideas which most people follow. Since SMB is the protocol for file sharing which is used on Windows and macOS, in networks with hybrid Operating Systems which use Linux, it is best to use Samba for compatibility. As Windows and macOS don't officially support NFS, I'd think you're better off using Samba. That being said, if you're using Linux predominantly in your organization, NFS may be the best route.

4) *What is the purpose of centralizing files on a network file system?*

  I believe that the main purpose of centralizing files on a network file system has to do with security. Using a centralized server to handle authentication and storage/access to files ensures that authentication and storage/access are possible. As stated in the book, “The bottom line is that no client can be trusted to authenticate itself sanely, so a trusted, central system must verify identities and approve access to files.”

5) *How does LDAP integrate with NFS?*

  LDAP integrates with NFS in order to provide authentication to access/store files on an NFS server. Without some form of authentication, it would not be possible to authorize a host to mount a resource on the network. By using LDAP with NFS, we are able to accurately enforce consistency of authentication and authorization with regard to network resource access.

6) *What does "stateful" mean?  What about "stateless"?*

  Deciding between stateful and stateless means thinking about whether you need to track the state of your files or not. There are benefits and drawbacks to using one approach over another. If a server is "stateful," it is said to be able to keep track of every file which is open across the network. In doing so complexity is introduced; the drawbacks of keeping track of state is that in order to recover when a server goes down, reconciling the last known state of the connection is required. This makes recovery difficult and slow. This drawback is absent when using stateless, where the state of files isn't tracked; the drawback of course being that files' state won't be tracked. The benefit of tracking state is that you're able to know when a file is being access and who is accessing that file. The benefit of using stateless is that you don't need to do this tracking, making it easier to recover when the file server goes down.

7) *What are some of the benefits of using NFS4 over NFS3?*

NFSv3 was developed and released in the early 1990s while NFSv4 dates back to 2003. The fourth version of NFS includes many enhancements and bug fixes from the previous versions. Some of these changes in version four include:

  * UNIX/Windows client support
  * TCP-only operation
  * Stateful operation & maintains information about open files & locks
  * Replication and migration support
  * Ability to configure ACLs, or Access control lists
  * Security bolstering
  * Unicode filenames support  

8) *What do `nfsstat` and `netstat` each do?*

Most plainly, “Running `nfsstat` and `netstat` occasionally and becoming familiar with their output helps you discover NFS problems before your users do.” `nfsstat` and `netstat` are both tools which are useful in the monitoring of NFS processes on your client and server. `nfsstat` is used for dumping NFS statistics. For instance, you can use the `nfsstat -c` switch to see output for the client and the `nfsstat -s` switch to see output for the server. In general, “Run `nfsstat` regularly to check for performance problems that might be associated with the number of `nfsd` threads.” By running `netstat` you're able to check networking protocol data structures such as UDP and TCP. This can be useful to troubleshoot whether the correct services to use NFS are actually running or not; on the whole, `netstat` is a very powerful command which has many options which can be used to troubleshoot your network.

9) *What is automounting?  Why is it used?*

Automounting, or automatic mounting, is a feature which simplifies the need to maintain the `fstab` file on multiple different hosts by mounting and unmounting filesystems as necessary and can also include the ability to create read-only replicas. This makes the process of provisioning mounts to clients scalable and makes it more efficient. An automounter actually creates a software interface which virtualizes the filesystems it mounts; when a client attempts to mount a filesystem, the virtualized filesystem intercepts the call and then determines whether to mount the filesystem the client is attempting to reach. This abstracts the process of mounting and unmounting filesystems. In general, the `automount` command reads configuration files and uses these to setup necessary `autofs` mounts then exits. But if it is passed an argument, it's also able to dynamically generate automounting information for a client. Though you can write a script to decode this configuration, “Some systems come with a handy `/etc/auto.net` executable map that takes a hostname as a key and mounts all exported filesystems on that host.” And because these scripts run dynamically, they can live in a centralized location on the NFS server. All of these automation tools can come together to make the process of mounting file systems easier and more efficient.
