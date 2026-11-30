<!-- .slide: class="statement" -->

### AI Agents Are
## The New Interface

Note:
Think about how you interact with systems today. If you're already using agents like Claude Code, Codex, or OpenCode, you probably noticed that you open web UIs and type commands less and less. You tell an agent what you want. The agent figures out which commands to run, which APIs to call, which files to change. It does the work and reports back.


<!-- .slide: data-background="img/devops-with-ai/02-01.png" data-background-size="contain" data-background-color="black" -->

Note:
That makes the agent the interface. Not the web UI. Not the CLI. Not the portal we spent months building. People...


<!-- .slide: data-background="img/devops-with-ai/02-02.png" data-background-size="contain" data-background-color="black" -->

Note:
...tell agents what they want...


<!-- .slide: data-background="img/devops-with-ai/02-03.png" data-background-size="contain" data-background-color="black" -->

Note:
...agents talk to platforms...


<!-- .slide: data-background="img/devops-with-ai/02-04.png" data-background-size="contain" data-background-color="black" -->

Note:
...and then they report back what happened.
If that's true, and I believe it is, platform engineering changes. We're building platforms for agents, not for people. The platform's primary user is now a process that reads schemas, calls APIs, and doesn't care how pretty the forms are.


<!-- .slide: data-background="img/devops-with-ai/02-05.png" data-background-size="contain" data-background-color="black" -->

Note:
And we can't simply hope that process will behave, so the rules have to be enforced by the platform itself.


<!-- .slide: data-background="img/devops-with-ai/02-06.png" data-background-size="contain" data-background-color="black" -->

Note:
And the agent doesn't talk to AWS, Azure, Google Cloud, or your own datacenter directly. The platform does. The agent never gets cloud credentials, so it can't go around the rules, even if it wanted to.


<!-- .slide: class="points" -->

### What a platform for agents needs

- Tell agents what's possible
- Accept intent, not steps
- Show what would happen
- Refuse what shouldn't be done
- Keep reality matching intent

Note:
So, what does a platform built for agents need? It needs to tell agents what's possible, so that they discover what they can do instead of guessing. It needs to accept intent, what we want, rather than a sequence of steps describing how to get there. It needs to show what would happen before anything happens. It needs to refuse what shouldn't be done, no matter who's asking or how nicely. And it needs to keep making reality match that intent, long after the agent moved on to something else.


<!-- .slide: class="points" -->

### That's <mark>Kubernetes</mark>

- Discoverable APIs
- Declarative desired state
- Dry runs
- Admission policies
- Controllers that never stop reconciling

Note:
Now, let's give each of those needs its technical name. Discoverable APIs. Declarative desired state. Dry runs. Admission policies. Controllers that never stop reconciling. That's Kubernetes. We built all of that for people and for automation, long before agents showed up, and it turns out to be exactly what agents need. Whether an agent reaches the platform through MCP, a CLI, or raw API calls matters much less than whether the platform has those properties.


<!-- .slide: class="statement" -->

## People are managers.<br>Agents are the <mark>developers and the operators.</mark>

Note:
The same goes for everything else, not only for creating resources. Upgrades, migrations, scaling, dealing with issues. A person asks an agent, the agent talks to the platform, the work gets done, and the agent reports back. That person is no longer an operator. That person is a manager, and agents are the developers and the operators.
