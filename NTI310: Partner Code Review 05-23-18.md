1. *Where is it failing?*

Both of us had issues crop up which we didn't previously expect(and in different parts of our code!) Whereas my Postgres server code ran fine, I had issues when it came to running the Django code; I hadn't thought through the testing of not having my own user account on the computer which was running the code. As a result, there were issues with being able to access the directory which Django was being run from as anything other than root (and this was definitely *not* automated!) When I attempted to run the `sudo -u codes -E sh -c`, user `codes` didn't exist, and so the automation script failed at this point. Ted's Postgres server code seemed to work fine, until he was unable to actually login to the server (which is the same issue we're having in class the prior week.)

2. *Where is it succeeding?*

For Postgres, I seem to have gotten around the login issue that was cropping up in class a week prior to our testing by putting in a lot of effort to ensure that my code would actually work with the steps that were required. I got stuck on this really infinitesimally small bug which I couldn't even see: either I didn't have enough spaces, or I'd used tabs in a configuration file, which resulted in my added configuration not being read, and thus was unable to connect my Django and Postgres instances. Once I got that issue resolved it was pretty smooth sailing. Ted's Postgres server code appears to work fine except for not being able to login. and startup script did run, but was unable to find the resources it needs to succeed.

3. *How can it be changed to work?*

On my end, I need to add a user inside of my script which has read access to the Django directory structure and is able to initialize the virtualenv. On Ted's end, I think he needs to refactor his puppetmaster code to properly fetch the resources it needs to run properly.

4. *What different design decisions did each of you make and why?*

Ted chose to make a puppetmaster script which actually ran the GCloud API via a cloud instance that he span up.
