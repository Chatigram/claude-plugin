# Agent Canvas

An organization on the Pro plan can keep named agents in Chatigram's Agent Canvas. Each agent has a name, duties, the areas of Chatigram it may work in and its own AI model. Work for an agent is a plan of steps. A person reviews and approves the plan in Chatigram, unless the owner set that agent to run without asking; then its plans start at once.

Agent Canvas belongs to the Pro plan and is used by the organization's administrators. The agent tools can be listed for an organization that doesn't have it, so before the first agent work in an organization call canvas_list_canvases_v2. If it answers RESOURCE_NOT_FOUND, this organization has no Agent Canvas for this user: it is on another plan, such as Free or Starter, the user isn't an administrator there, or Canvas is switched off. Then:

- Tell the user in plain words that Agent Canvas works on the Pro plan, for administrators, and isn't available here. Don't call it an error or say that an agent is missing.
- Call no other canvas_ tool for that organization.
- Offer to do the same work with the ordinary tools: Applications, Pages, workflows, databases and Lines.
- Name no prices and don't press the user to change plans.

Use it when the user names an agent, asks what their agents are doing, wants a change prepared for review instead of made at once, or wants an agent to use something from this chat. For everything else keep using the ordinary tools.

## The parts of this guide

Read the part the request needs. Sections keep their numbers across the parts.

- [Agents, plans and files](canvas-agents-and-plans.md), sections 1, 2, 3, 4: see or change an agent, write a plan, give a file, read a result.
- [Jobs](canvas-jobs.md), sections 5, 6: what agents are doing, ready-made jobs, a job that stands still, the agent's own model.
- [Starts and regular checks](canvas-starts.md), sections 7, 8: an agent that works by schedule, message, record or workflow.
- [Canvases, models and teams](canvas-teams.md), sections 9, 10, 11, 14: several Canvases, decision models, teams, ready-made agents.
- [Assistant tasks and approvals](canvas-approvals.md), sections 12, 13: tasks that wait for an assistant, approving for the user.
- [The Canvas Captain](canvas-captain.md), section 15: the front desk of a Canvas and its paired line.
- [Agents that answer customers](canvas-customers.md), section 16: customer policy and conversation transfer.
