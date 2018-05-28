1. *Where is it failing?*

Both of us had issues crop up which we didn't previously expect (and in different parts of our code!) Whereas my Postgres server code ran fine, I had issues when it came to running the Django code; I hadn't thought through the testing of not having my own user account on the computer which was running the code. As a result, there were issues with being able to access the directory which Django was being run from as anything other than root (and this was definitely *not* automated!) When I attempted to run the `sudo -u codes -E sh -c`, user `codes` didn't exist, and so the automation script failed at this point. Ted's Postgres server code seemed to work fine, until he was unable to actually login to the server (which is the same issue we're having in class the prior week.) My code also cannot be run as a startup-script, since it relies on `read` commands being input from the user; this is simply a matter of taste though, as I chose to write my code in a way where it's easy for the user to decide important factors of hooking up servers at runtime (such as the IP address of their `postgres` server, and what they'd like as a password for it.)


2. *Where is it succeeding?*

We're both successful in parts of our code, but not one of us had everything we needed working yet. For `postgres`, I seem to have gotten around the login issue that was cropping up in class a week prior to our testing by putting in a lot of effort to ensure that my code would actually work with the steps that were required. I got stuck on this really infinitesimally small bug which I couldn't even see: either I didn't have enough spaces, or I'd used tabs in a configuration file, which resulted in my added configuration not being read, and thus was unable to connect my Django and Postgres instances. Once I got that issue resolved it was pretty smooth sailing. Ted's Postgres server code appears to work fine except for not being able to login (phpPgAdmin is installed, but cannot be logged into.)


3. *How can it be changed to work?*

On my end, I need to add a user (with `adduser`) inside of my script which has read access to the Django directory structure and is able to initialize the `virtualenv`. On Ted's end, I think he needs to refactor his _puppetmaster_ code (the code he uses to access the `GCloud API`) to properly fetch the resources it needs to run properly, and also to update his `postgres` code to function properly. I would also like to update my code to be able to run from the press of a button so as not to require any user interaction other than pressing that one button to run the _puppetmaster_ script :).

4. *What different design decisions did each of you make and why?*

Ted chose to make a _puppetmaster_ script which actually ran the `GCloud API` via a cloud instance that he span up. On my end, I have scripts which I run on my cloud machines individually, but "talk" to each other by getting IPs via the `metadata server` (which contains a `DNS resolver`). While we run our code in completely different ways, they both seek to serve the same purpose. I believe that Ted wants his code to be more aligned to what we're doing for the final project in this class (one button to setup all the instances), while I wanted to have some code that might be useful for those curious to play around with standing up say a `django` server.
