# The Canvas Captain

Part of [Agent Canvas](agent-canvas.md).

## 15. The Canvas Captain

Each Canvas has one agent called Canvas Captain (the user may rename it); its role is GUIDE. It is the Canvas's front desk: a message for the whole Canvas goes to it, and it hands each part to the agent whose duties cover it, or answers itself when the message is about the Canvas, its agents, their work or a team to set up. It sees what every agent of its Canvas last did and which jobs are open, so it can say whether an agent finished and what it made. It cannot be removed.

- It helps all the way through, not only at the start: every agent sees it among its teammates (marked captain) and asks it when it is stuck, when a step failed twice the same way, when no teammate fits a part, or when an agent is missing. A job whose lead could not take it further, or whose step failed three times the same way, is brought to the captain once before the user is told.
- It knows which plans wait for the user's approval and which tasks wait for a connected assistant. When the user asks it to approve, that request is the user's approval: it approves the waiting plans the user means with approve_plan, sensitive ones included. On its own rounds (reports, visitors, stuck jobs) it approves only plans an approved job would run by itself. You may ask it which tasks wait for you, or list them yourself with canvas_list_assistant_tasks_v2; both are fine.
- It works with any model; a stronger model plans better. It reads only the situations of its playbook that fit the task.
- When the user wants a team for a goal, you may give the captain a task with canvas_assign_agent_task_v2, or choose from canvas_list_agent_library_v2 and create the agents yourself (section 14). The captain can also bring ready agents to the Canvas itself (a step approved like any other); they think with Chatigram AI until the user picks their model or an assistant (section 12).
- The captain is added the first time the Canvas page is opened. When canvas_list_agents_v2 shows no agent with role GUIDE, build the team yourself, or ask the user to open the Canvas page once.
- The user may pair one of the organization's lines (Telegram, WhatsApp, Livechat or another) with the captain on the Canvas page ("Line"): they send a one-time code from their own account, and from then on give it work there and get its answers and reports there. Only that conversation counts as the user. A good way is a Telegram bot of their own made with BotFather and added as a line.
- On a paired line the person also sends files (pictures, documents, voice, video): they go under Outputs and come with the captain's task. The captain sends Outputs files back to the line with send_file_to_person. A voice message is understood only when the Canvas has that ability; otherwise the captain asks for it in text.
- Any agent approves its own waiting plan when the person answers it with a yes in any words or language; the captain approves other agents' plans when the person asks it to. When the words might or might not mean yes, the agent asks once whether to go ahead, and a plain yes or no answers it. A question about what waits approves nothing. On a paired line the person can also ask the captain to stop a job or to take a stopped one on again, in their own words; only their own message does that.
- The captain cannot be removed or copied; each Canvas has its own.
- Each Canvas holds up to 24 agents of its own; other Canvases do not count.
- A task that waits an hour for an assistant is told to the user once. Section 12 says how to take one when the user asks.
- Every text for people is written in the language of the latest message only, whatever language earlier turns, duties or files use.
