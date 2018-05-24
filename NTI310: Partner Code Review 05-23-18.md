1. *Where is it failing?*

Both of us had issues crop up which we didn't previously expect.

2. *Where is it succeeding?*

Postgres server works and startup script did run, but was unable to find the resources it needs to succeed.

3. *How can it be changed to work?*

On my end, I need to add a user inside of my script which has read access to the Django directory structure and is able to initialize the virtualenv. On Ted's end, I think he needs to refactor his puppetmaster code to properly fetch the resources it needs to run properly.

4. *What different design decisions did each of you make and why?*

Ted chose to make a puppetmaster script which actually ran the GCloud API via a cloud instance that he span up.
