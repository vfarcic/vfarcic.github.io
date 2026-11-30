<!-- .slide: class="statement" -->

### AI Agents vs
## Human Teams

Note:
If you look at everything I said so far, you might notice something. Mandates, delegation, accountability, approvals that don't scale. None of that is new.


<!-- .slide: class="statement" -->

## Running agents at scale is <mark>organization design.</mark>

Note:
Running agents at scale is organization design. And that's bad news for most of us. Software engineers rarely design organizations. We're on the receiving end of them.


<!-- .slide: data-background="img/devops-with-ai/org-chart.jpg" data-background-size="contain" data-background-color="black" -->

Note:
The CEO tells the CTO, the CTO tells the managers, the managers tell the leads, and, eventually, someone tells us what to do. Now we're the ones who have to decide who does what, what each of them is allowed to do on its own, how work and context get handed from one to another, when and to whom problems get escalated, how much each of them can spend, and when one should be replaced with another. The only consolation is that we've all been on the receiving end long enough to know what it feels like when it's done badly. Vague instructions, approvals that take forever, someone looking over our shoulder all the time. That's not a design skill, but it's a place to start.


<!-- .slide: class="points" -->

### What makes agents different

- Agents are faster

Note:
To make it harder, not everything about organizations made of people applies to organizations made of agents. There are a few things that make agents different.
The first difference is that agents are faster. Much faster than people. Any process that depends on a person keeping up breaks sooner. We already talked about approvals, and the same goes for reviews. Agents produce more code and more changes than anyone can read, line by line. Review is moving away from reading everything, but not to reading nothing. We review the harness. We read the pull requests that touch something critical, carefully. And we don't have to find those ourselves. With the right harness, agents tell us which ones need a person, the same way risk decides what needs approval. For everything else, we demand evidence like tests, dry runs, and the effect on SLOs, and maybe sample some of it now and then.


<!-- .slide: class="statement" -->

## What matters is how much <mark>each change</mark> hurts.

Note:
Speed is also what most of the research on AI in software delivery ends up measuring. I won't walk you through it, since it's outdated by the time it's published. But the pattern has held for years, across very different tools. Teams ship more, and checking all that output becomes the bottleneck. You'll see headlines saying that AI causes more incidents. It does, but it also produces much more change, and more incidents from much more change can still be an improvement. What matters is how much each change hurts.


<!-- .slide: class="points" -->

### What makes agents different

- Agents are faster <!-- .element: class="dim" -->
- Agents amplify

Note:
The second difference is that agents amplify whatever you already have. People push back on bad processes. They complain, they find workarounds, they escalate, and, eventually, some of them quit. Agents don't. They follow a bad process just as diligently as a good one, only much faster. That's why organizations with bad processes and practices get worse when they adopt agents, and those with good ones get better, especially those that keep adapting how they work.


<!-- .slide: class="points" -->

### What makes agents different

- Agents are faster <!-- .element: class="dim" -->
- Agents amplify <!-- .element: class="dim" -->
- Agents fail together

Note:
The third difference is that agents fail together. Different agents get different instructions, so they don't do the same things. But they don't fail differently just because they do different things. Most of them run on the same few models, with the same blind spots, misreading the same ambiguous signal in the same way. They share skills, tools, and policies, and a bug in one of those reaches every agent that uses it, at the same time.


<!-- .slide: data-background="img/devops-with-ai/model-upgrade.jpg" data-background-size="contain" data-background-color="black" -->

Note:
And then there are model upgrades. Change one model version, and a thousand of your "employees" behave differently the next morning. There's no human equivalent. You can't swap everyone's brain on a Tuesday. A model upgrade is a fleet-wide deployment. Treat it like one, with canaries and a way back.


<!-- .slide: class="points" -->

### What makes agents different

- Agents are faster <!-- .element: class="dim" -->
- Agents amplify <!-- .element: class="dim" -->
- Agents fail together <!-- .element: class="dim" -->
- Agents trust what they read

Note:
The fourth difference is that agents trust what they read. People get phished too, so the category is not new. The scale is. An agent that watches production reads logs, alerts, and tickets, and then acts. All of those are inputs someone outside might control. A carefully crafted log line is a prompt injection with production credentials behind it. And when a payload works on a model, it works on every agent running that model, not only on the one unlucky person who clicked a link. Identity, least privilege, and treating everything agents read as untrusted input are not side topics. They're a core part of the job.


<!-- .slide: class="points" -->

### What makes agents different

- Agents are faster <!-- .element: class="dim" -->
- Agents amplify <!-- .element: class="dim" -->
- Agents fail together <!-- .element: class="dim" -->
- Agents trust what they read <!-- .element: class="dim" -->
- Agents are easy to correct

Note:
The last difference is a good one: agents are easy to correct. When a person makes a mistake, you give feedback and hope it sticks. When an agent makes a mistake, you change the harness, and the behavior changes. That's the reason the harness is where our effort should go.
