*What does continuous integration give programmers?  What does continuous delivery allow programmers to do?*

**Continuous Integration** gives programmers the ability to combine their code with other members of their team, which reduces the need to reconcile diverged code which occurs after over a long period of independent development. More specifically, it gives programmers these tools:
  * collaborating on a shared codebase
  * merging disparate changes into a version control system
  * automating the testing and build process of said code

**Continuous delivery** allows programmers to directly interact with their recent changes in order to fix their what are termed *regressions*, or bugs, efficiently. At its core, this concept is allowing programmers to reliably upload their code to IT infrastructure in small, incremental batches, after the *Continuous Integration* phase completes.


*What does Automate end-to-end mean in this context?*

Within the context of *CI/CD*, the ability to *automate end-to-end* means having the capability to build, test, and deploy code from start to finish without manual intervention. The two key benefits of doing this are reliable and reproducible updates. We've now learned of two of the three components of this chapter: *Continuous Integration* and *Continuous Delivery*. In order to actually get the code to the users, we need to do what's referred to as *Continuous Deployment*. The idea is to automatically manage the process of deploying this code in an unsupervised fashion: one of the main ideas of this being the sooner that the public discovers potential issues, the sooner they can be fixed. This process can also be triggered with a button per-say, but should itself be automated thereafter. As stated in the book, “Few things are more satisfying than watching a new feature release itself to production without any human intervention.” With these three components in mind, we're able to see the flow of changes go from each individual team member to testing and production, at best automatically, and at worst with a reduced amount of human intervention.


*What's the purpose of a dev, stage and prod server?*

* **dev**
  A server typically dedicated to the technical members of the organization. Most of the time this type of server is used to integrate updates from multiple developers, testing out their infrastructure changes and checking for potential obvious bugs. With *CI/CD*, a dev environment on the server may be torn down and set back up multiple times per day.

* **stage**
  You'll find testers, business stakeholders, and potentially penetration testers in this server reviewing new features and fixes for bugs, or even security checks. This server is used for automated as well as manual testing in addition to serving as location for further vetting of software changes/updates.

* **prod**
  This is the server responsible for implementing service for the actual users. Here security and optimal performance are highly valued as any outage is an emergency for the company.

*What is environment parity?*

An environment parity is what occurs when...
