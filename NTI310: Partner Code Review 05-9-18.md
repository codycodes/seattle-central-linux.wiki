### Initial changes we noticed in our code

Here's what a *diff* between our code looks like:

<p align="center">
<img src="https://github.com/codycodes/Linux_at_SCC_NTI/blob/master/resources/chuan_cody_diffcheck.png" alt="Chuan + Cody diffcheck" />
</p>

The main differences/similarities we noticed in our code are as follows:

* Chuan `wget`s her `sql` file, while I keep mine inside the script
* Our syntax is generally different with regards to where we place options/flags in our commands etc
* We use the same `sed` statement

### Summary of our testing process

I tested Chuan's code this time around, and did it in a way which optimized the process of doing so. Since Chuan and I had worked together previously, I had an idea that she had all the components in place. Surprisingly, our *diffcheck* showed that there were a decent amount of differences between our code. After we did a thorough review and compared/contrasted the differences between our code, we decided that the best way to test would be to simply run each other's automation scripts. For the sake of efficiency, we just decided to run each others' automation scripts and thus build on top of each others' code. This meant that if the partners' code didn't work, things built on top of it also may not work. Thankfully we're confident in each others' code and everything worked out for the better (saving time in the process)!
