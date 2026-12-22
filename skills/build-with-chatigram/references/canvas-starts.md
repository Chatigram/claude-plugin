# Starts and regular checks

Part of [Agent Canvas](agent-canvas.md).

## 7. Let an agent start by itself

An agent can be started by a schedule, by a new message in the Inbox, by a new, changed or deleted record in a table, or by a workflow that finished a run. Each start gives the agent the same request again; an event adds what happened. The task becomes a plan like any other: it waits for review, or runs at once when the agent's approval is ALWAYS.

- canvas_list_agent_starts_v2 shows an agent's starts, with the next time of a schedule and the last problem, if there was one.
- canvas_add_agent_start_v2 adds one: a new startId (a UUID you make; the same one on a retry), kind SCHEDULE, MESSAGE, RECORD or WORKFLOW, and the request. A schedule takes everyMinutes (5 to 10080) and when you like firstAt. MESSAGE may name one lineId or several lineIds, RECORD one tableId; without them every line or table counts. What the agent does then is what request says: answer the visitor with a reply in that conversation, or any other work. With answers true on a start of kind MESSAGE, the agent answers the visitor at once, in the visitor's language, and then gets a follow-up task to look up what that answer left open; the visitor never gets the same text twice. RECORD takes recordEvents, any of CREATED, UPDATED and DELETED (CREATED when left out). WORKFLOW needs a workflowId: the agent starts each time that workflow finishes a run, whatever started the workflow (a webhook, a schedule, a message, a person), and is told how the run ended. A start has no daily limit unless the user asks for one: leave dailyLimit out, and set it (1 to 10000) only when the user wants to cap what the start may spend in a day. When a start reaches the limit the user set, the event is not answered and the start shows why in lastError; tell the user and offer to raise or remove the limit on the Canvas page. Each run's plan waits for review unless the agent runs without asking. runWithoutAsking true lets this start's runs go ahead by themselves, while a step that publishes, deletes, sends, pays or changes access still waits for the user; set it only when the user asks for it in their own words, and say what it means first. Each run stands alone: one that waits or stops holds back no later run. An agent holds at most 20 starts.
- canvas_remove_agent_start_v2 removes one.

Add a start only when the user asked for exactly that, with the request in their words. For an agent that runs without asking, say that every start will then act by itself, and add it only after the user said yes to that in this chat. What an agent's own steps write does not give a new task, and neither does a workflow run that one of its own plans began.

A MESSAGE start goes on an agent made to answer customers, such as the library's Inbox answerer; the captain never answers customers, so a MESSAGE start on it is refused.

An agent that answers visitors (a MESSAGE start) or acts on events (RECORD or WORKFLOW starts, schedules) has nobody there to approve its plans. Its plans that only read, keep notes or files under Outputs, or hand work to a teammate run by themselves; a plan that sends, changes, deletes, publishes or pays waits for approval unless the agent runs without asking. So advise the user to switch on "Run without asking" for that agent on the Canvas page (Edit). In work a customer started, section 16 limits what runs without the user even then. You can't switch it yourself: explain why and point to the page.

When a job stands still or waits for approval, Chatigram also tells the user in its notifications, outside the Canvas page.

## 8. Regular checks

Chatigram can't start this chat by itself. When the user wants their agents looked after regularly, for example every half hour, a scheduled task in their Claude app can do that where their plan has it: give it a clear instruction with which agents to read, what to report, and what it may prepare. A scheduled run prepares plans for review. It sends a plan to an agent that runs without asking only when the user named that agent and that kind of work for the schedule. For anything that must react to a single event, build a workflow with the matching trigger.

If canvas_list_canvases_v2 answers RESOURCE_NOT_FOUND, Agent Canvas isn't available to this user: see the start of this guide. The same answer from a tool that takes an id can also mean that the id is wrong.
