1. When we used the `diffchecker` to compare the similarities and differences in our code, we're able to get some fundamental information on how our scripts functioned. While most of the code was there for the LDAP clients and their respective location in the scripts, there were significant differences between both Carlos' code and mine. Mine worked and Carlos' needed to be worked on. It was a situation where Carlos code didn't work and I didn't know why, and my code worked and I didn't know why. We only got to test the client code because we wanted to both have it working. We tested his code and it didn't work, updated it and it didn't work, tested mine and it worked. We then debugged more but were unable to come up with a solution. We never got to testing NFS.

2. Only got to test LDAP client and server on Carlos side. On my side I didn't spin up any servers but had used the same machines which I'd run my script on over the weekend. Everything works.

3. Carlos PHPLDAPadmin is working. On my side everything was tested and working, including:
 * phpldapadmin login works
 * getent for my account and group I created on phpldapadmin
 * show mount properly shows all three mounted directories on my client machines

4. We couldn't exactly figure out what was missing in all from Carlos' code, but I did find some typos and consistency issues from the documentation he used to write his script.
