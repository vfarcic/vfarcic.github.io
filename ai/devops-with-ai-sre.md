<!-- .slide: class="statement" -->

### AI SRE Agents
## In Production

Note:
Everything I described so far is about agents doing what we ask them to do. That's one side of the story. The other side is agents that nobody asked. They watch what's going on in production, notice that something is wrong, figure out why, and either propose a fix or apply it without waiting for anyone.


<!-- .slide: class="statement" -->

## Diagnosis is reading.<br>Remediation is <mark>changing production.</mark>

Note:
That's already happening, and the results are mixed. Agents are getting good at the investigation part: correlating signals, digging through logs, narrowing down where the problem might be. Fixing is a different story. Diagnosis is reading. Remediation is changing production, and the cost of being confidently wrong is very different.


<!-- .slide: class="statement" -->

## Error budgets were always <mark>autonomy budgets.</mark>

Note:
So, how much should a watcher agent be allowed to do on its own? We already have a mechanism for questions like that, and it comes from SRE. Error budgets. If a service is within its error budget, the team can release faster and take more risk. If it's burning through it, releases freeze until reliability is back. In a way, error budgets were always autonomy budgets. They decided how much freedom a team had. With agents, the same idea gets finer and faster. While a service is healthy, watcher agents act on their own within their mandate. As the budget burns, they're reduced to proposing fixes, and, eventually, to only observing. No meeting to declare a freeze. The moment the burn rate changes, so does what agents are allowed to do.
