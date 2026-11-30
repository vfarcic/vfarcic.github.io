<!-- .slide: class="statement" -->

### Before AI
## DevOps and Platform Engineering

Note:
Let's quickly go through how we got here.


<!-- .slide: class="quote" -->

> You build it, you run it.

Note:
There was a time when developers wrote code and threw it over the wall to operations. Ops ran it, without knowing much about it, and developers didn't care much about how it ran. When something broke, each side blamed the other. DevOps was supposed to fix that by removing the wall. You build it, you run it.


<!-- .slide: class="statement" -->

## Platform engineering made DevOps work <mark>at scale.</mark>

Note:
The problem was that running things is hard, and not every team can be an expert in Kubernetes, networking, databases, security, observability, and whatever else production needs. That's where platform engineering came in. A platform team builds services that other teams consume on their own, without opening tickets and waiting. In a way, platform engineering is what made DevOps work at scale. They're two sides of the same idea, and, for the rest of this talk, I'll treat them as one.


<!-- .slide: data-background="img/devops-with-ai/3am-alert.jpg" data-background-size="contain" data-background-color="black" -->

Note:
So, the job, whatever we called it, looked roughly like this. We wrote infrastructure as code, pipelines, and manifests. We built platforms that others consumed through a CLI, an API, or a portal with a bunch of forms. When an alert fired at three in the morning, we glanced at dashboards someone designed months earlier, and then dug through metrics, logs, and traces, trying to figure out what was going on. Changes went through reviews and approvals. When something broke, we wrote a postmortem with action items for people.
Every single part of that is changing.
