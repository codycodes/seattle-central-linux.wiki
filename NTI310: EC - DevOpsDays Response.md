### Response to [DevOpsDays Seattle 2017: The Top Things I’ve Learned Since The Phoenix Project Came Out by Gene Kim](https://www.youtube.com/watch?v=yIlNTnA-zUs)

* DevOps movement is urgent.
  * Technology value when you apply LEAN principles.

The surprise of how much high performers are massively outperforming their peers: 200x more frequent deployment, and 2500x faster lead times than their peers, with 1/3 the rate of failure to boot. When things go wrong, it takes the performers 1/24 of the time to recover. The goal is smaller deployments more frequently.

Better able to control unplanned work as a result, which I can definitely relate to the Phoenix Project.

DevOps is mutually beneficial to developers as much as it is to operations.

Chat is an O(n^3) - Took them a year to make FB Chat
They'd deploy to trunk in the middle of the day, every day. Every chat session was a test session so that they'd be able to simulate the load while they're building the application. Facebook did a dark launch which allowed users to go from 0 to 70 million overnight.

Deploy every day. Code deployment time went from 14 days to one day. 1pm on day one. And the customer gets the feature in half the time! We found that when we

Dev and Ops, we're both engineers.

Deploys per day vs. lead time

Best indicator of internal quality, external customer satisfaction, and employee happiness.
Mfg. how fast can we go from materials to goods finishing the plants?
For code: how long does it take to go from code committed to code successfully running in production? And testing needs to be able to get the feedback to the coders so that they're able to fix the issues. The lower the lead time the faster the feedback loop is able to occur.

Conway's Law: fully empower developers to make changes that wouldn't break things. As a result reliability went up and lead time went down. The realization is that the organization and the architecture of our software must be congruent; reduce handoffs

While designing perfectly safe conditions is potentially impossible, we are close to being able to achieve safe systems. We must see problems as they occur. We must swarm and solve problems to create new knowledge. We must then spread new knowledge throughout the organization. Finally, leaders create new leaders.


### Response to [DevOpsDays Seattle 2017: Continuous Delivery Sounds Great But It Won’t Work Here by Jez Humble](https://www.youtube.com/watch?v=NNLBmbaZgkI)

  What I got out of this presentation is that the biggest affect one can have on critical delivery is architecting for it. There are no magical DevOps fairies, but you are able to incrementally improve your company to reach that architecture. Also it's not the people that are the problem; it's the system itself. Fundamentally, you want to ensure that the bad product doesn't go downstream, because that causes problems. You also want a time to be able to actually think about the process you're doing and attempt to improve it. Here's what John Shook, a former Toyota manager says about Toyota of Japan's process of building cars: “...the way to change culture is not to first change how people think, but instead to start by changing how people behave--what they do...” In fact, Toyoda (now Toyota's) first product was a machine which automatically detected when a loom wasn't functioning properly. By automating this process for the correct result, it was possible for one person to manage many looms, rather than a single one. The same process happens in *Continuous Integration* with automated testing; when software doesn't work properly, it comes back down. By implementing practices, we're able to better culture and get the results we want. Jez Humble states ”..at the end, ask people who hate you at work one thing that would make their jobs better, and do that thing. If all of us did the one thing that makes these people's lives a little bit better, that would be the way to implement DevOps effectively.”
