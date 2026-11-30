<!-- .slide: class="statement" -->

### Temporary UIs Replace
## Dashboards and Portals

Note:
What about UIs? There are two kinds in our world.


<!-- .slide: class="points" -->

### Two kinds of UIs

- For doing things
- For seeing what's going on

Note:
The first kind is for doing things. Fill in a few fields, press a button, and a database gets created, an application gets deployed, a cluster gets upgraded. Those are on their way out. Why would I fill in a form when I can tell an agent what I want, and it calls the same API that form was calling? The forms in the portal we spent months building become something nobody opens.
The second kind is for seeing what's going on, and those don't disappear. They change, and I think this is one of the more interesting changes. If we're doing things right, we're not staring at dashboards all day. We get an alert when something's wrong. We might glance at a dashboard or two, but finding the cause usually means digging through metrics, traces, and logs with ad-hoc queries. Each query gives us a piece of the picture, scattered across different tools, and we put the whole picture together in our heads. Nobody builds a new view for every investigation. It would take longer than the investigation itself.


<!-- .slide: class="statement" -->

## UIs become <mark>temporary.</mark>

Note:
Agents dig the same way. They run ad-hoc queries too, only faster and more of them. What changes is what happens with the results. When the information an agent gathered becomes hard to digest as text, it can generate a UI designed specifically for that investigation. Not a generic dashboard. A page that puts together exactly what we found, in the context we built together. I go there, see what I need to see, maybe make a decision, and then go back to the agent to continue. UIs become temporary. They live as long as the problem they were made for, and they're thrown away once it's solved.


<!-- .slide: class="points" -->

### Useful, not just pretty

- Every panel shows its query
- A place to act, not only to look
- Temporary, not private

Note:
A few things make those temporary UIs useful rather than just pretty. Every panel should show the query behind it, so that I can take it and keep digging on my own. The most useful ones are not views but places where I act. Here are three possible fixes with their diffs. Pick one, or reject all of them. And temporary should not mean private. I don't think we'll have five people working on the same incident. One person with as many agents as needed is enough. But that person hands the incident over at the end of a shift, or brings in someone who has to decide whether to tell customers. They need to see the same picture, not a new one generated from scratch.
