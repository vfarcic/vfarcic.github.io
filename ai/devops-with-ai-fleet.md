<!-- .slide: class="statement" -->

### Managing
## Hundreds of AI Agents

Note:
Whether you run one agent or hundreds matters a lot, because it changes what you do.


<!-- .slide: data-background="img/devops-with-ai/one-agent.jpg" data-background-size="contain" data-background-color="black" -->

Note:
With one agent, I'm sitting in front of it. I'm watching what it does, I'm correcting it, I'm making sure only things that should happen do happen. I'm micromanaging. In that mode, I'm a developer or an operator with power tools. Really good power tools, but I'm still the one holding them.


<!-- .slide: class="statement" -->

## I'm no longer an operator.<br>I'm a <mark>tech lead, or a CTO.</mark>

Note:
With hundreds of agents, that's no longer possible. I can't sit in front of all of them. My focus moves from supervising agents to making sure the system works. I'm no longer an operator. I'm a tech lead, or a CTO.


<!-- .slide: data-background="img/devops-with-ai/cto.jpg" data-background-size="contain" data-background-color="black" -->

Note:
That does not mean I stop watching. What I watch changes. It's similar to moving from a monolith to microservices, or from a homelab server to thousands of servers in production. I can't observe thousands of servers the same way I observe one. I need to go to a higher level first. With agents, that means outcomes, SLOs, costs, how often agents escalate, how often their proposals get rejected, and what changed after I changed their instructions. I go down to a single agent and what it did only when something at the higher level tells me that something is off.


<!-- .slide: data-background="img/devops-with-ai/approvals.jpg" data-background-size="contain" data-background-color="black" -->

Note:
Once you're in that position, approvals become a problem. The obvious answer to "agents might do something bad" is "make them ask for approval". That does not work, and it never worked with people either. Imagine one person approving every operation done by a hundred people. That person would be overwhelmed in a day. Agents are faster than people, so that happens even sooner. When there are more approvals than anyone can really evaluate, people start approving mechanically, just to keep up. And then the approvals that truly matter get rubber-stamped along with everything else.


<!-- .slide: class="statement" -->

## People and agents need a <mark>mandate.</mark>

Note:
What both people and agents need is a mandate. A clear definition of what they can do on their own and what needs approval. That definition should come from risk. How easy is it to undo? How much can it break? And it should widen over time based on track record, the same way people earn more autonomy as they prove themselves.


<!-- .slide: class="quote" -->

> If a gate approves everything, it's not a gate.

Note:
Approvals are a scarce resource, and they should be treated like one. Here's a simple test. If a gate approves everything, it's not a gate. If nearly everything that goes through some approval gets approved, that gate is doing nothing except burying the decisions that matter. Either turn the rule into a policy the platform enforces automatically, or narrow it down to what really needs a person.


<!-- .slide: class="statement" -->

## Accountability belongs to whoever owns the <mark>harness.</mark>

Note:
So, who's accountable when an agent screws up? The same people who were always accountable. Managers are supposed to be accountable for what their teams do. In theory, at least. In practice, often not. With agents, it's even clearer, and it depends on who started the work.
When a person gave an agent an intent, that person is accountable for the outcome first. They asked for it, and they accepted the result. But an agent can also do things nobody asked for. Ask it to clean up a test environment, and if it deletes production instead, that was not your intent. That's the harness: the instructions, the context, the tools, the permissions, the policies that let it happen. And when agents act on their own, with nobody giving them an intent, the harness and the mandate are all there is. Either the harness allowed it or the mandate was wrong. Accountability belongs to whoever owns the harness. Often, that's the same person who gives the intents. And, unlike with people, fixing the harness fixes the behavior. Every time.


<!-- .slide: class="points" -->

### Postmortem action items

- <s>"Joe should be more careful"</s> <!-- .element: class="dim" -->
- Changes to the harness

Note:
That's where our jobs are going. We're becoming managers, and the work we do as managers is mostly about harnesses. Making agents better at their jobs, more aligned with how our organization works, more secure, and cheaper to run. When something goes wrong, the postmortem still matters, maybe more than ever. Except that its action items are no longer "Joe should be more careful". They're changes to the harness, so that no agent makes the same mistake again.
