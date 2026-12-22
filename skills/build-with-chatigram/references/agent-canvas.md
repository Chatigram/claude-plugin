# Agent Canvas

An organization on the Pro plan can keep named agents in Chatigram's Agent Canvas. Each agent has a name, duties, the areas of Chatigram it may work in and its own AI model. Work for an agent is a plan of steps. A person reviews and approves the plan in Chatigram, unless the owner set that agent to run without asking; then its plans start at once.

Agent Canvas belongs to the Pro plan and is used by the organization's administrators. The agent tools can be listed for an organization that doesn't have it, so before the first agent work in an organization call canvas_list_canvases_v2. If it answers RESOURCE_NOT_FOUND, this organization has no Agent Canvas for this user: it is on another plan, such as Free or Starter, the user isn't an administrator there, or Canvas is switched off. Then:

- Tell the user in plain words that Agent Canvas works on the Pro plan, for administrators, and isn't available here. Don't call it an error or say that an agent is missing.
- Call no other canvas_ tool for that organization.
- Offer to do the same work with the ordinary tools: Applications, Pages, workflows, databases and Lines.
- Name no prices and don't push an upgrade.

Use it when the user names an agent, asks what their agents are doing, wants a change prepared for review instead of made at once, or wants an agent to use something from this chat. For everything else keep using the ordinary tools.

## 1. See the agents

canvas_list_agents_v2 returns each agent with its duties and areas, `approval` (ASK: a person approves each plan; ALWAYS: its plans run at once) and `declined` (duties the agent said it could not take on when it was saved). `makes` names the pictures, video or sound an agent can produce and with what: its own model (pictures, speech from a text, short videos) or an outside service; an agent without an entry there makes text only. When an agent's own model makes them, give that agent the task with canvas_assign_agent_task_v2 in the user's words; a plan you write yourself has no step that makes them. Under `operations` are the tool names each area covers for this connection. If the list is empty, create one with canvas_save_agent_v2 when the user asks for it: a new agentId (a UUID you make; the same one on a retry), its name, duties in the user's words and its areas (`families`), and optionally the outside services it may use and Chatigram AI or a connected OpenAI account as its model. To change an agent, send its agentId with the `revision` you read. A model with its own API key and "run without asking" are set by the user on the Agent Canvas page. To let an agent use the organization's connected accounts, such as Unsplash for ready photos or a Gmail account, send `connections` with canvas_save_agent_v2: each is `appId/connectionId` from list_connections, at most 20, and the list you send replaces the earlier one. Add only accounts the user named. The agent then uses those accounts' methods as plan steps: searching and reading run, sending or changing follows the agent's approval like any other step that changes things. A photo it takes from Unsplash is kept under Outputs with the photographer's credit, and is handed on or copied into an Application like any other file there. canvas_read_agent_profile_v2 says in plain words what one agent can and cannot do, with its latest tasks and the files it made.

An agent's own model may be OpenAI, Claude (Anthropic), Gemini, Groq, OpenRouter or a custom API in OpenAI's format. Keys are entered only on the Canvas page: never ask for one in this chat or send one through a tool.

Only when the user asks for it, send `modelParameters` with canvas_save_agent_v2: text holding one JSON object (at most 4000 characters) whose fields replace the defaults of every request to the agent's own model, such as `{"reasoning_effort":"high"}` or `{"temperature":0.2}`. Chatigram always sets `model` and `messages` itself. Empty text removes them.

## 2. Write the plan yourself

canvas_propose_agent_plan_v2 takes the agent, a new messageId (a UUID you make; the same one on a retry), the user's request in their words, a short reply for the user, and the steps:

```json
{"id": "write", "tool": "create_note",
 "arguments": {"title": "Opening hours", "content": "Open 9 to 5."}}
```

- `tool` is one of the names listed for the agent's areas, with the arguments that tool takes, without organizationId.
- A later step can use an earlier result: `"references": {"noteId": {"step": "write", "pointer": "/note/id"}}` and `"dependsOn": ["write"]`.
- `save_output` keeps text as a file under Outputs (`name`, `format` text, markdown, json, csv or pdf, `content`; a PDF holds Latin letters only, so keep other scripts in markdown). To build a project of several files, give `project` and `path` in place of name and format, such as project Shop site and path src/index.html, with the file's whole text as `content`. Writing to a path that holds a file adds a new version; the earlier ones stay in the file's history.
- `read_output` reads a text file under Outputs or lists a project (`outputId`, or `project` with an optional `path`). Its result holds `text` for later steps.
- `hand_to_agent` gives another agent a task (`agentId`, `request`). It may carry up to five files as `outputId`, `outputId2` to `outputId5` (each a value or a reference to an earlier step's `/artifact/id`), or a whole project as `project`. The teammate's task stays in the job's project.
- `output_to_application` copies a file from Outputs into an Application's file library (`outputId`, `applicationId`, and when you like `name` and `alt`). Its result holds the file's url and id for later steps. It is for agents whose areas include Pages and Applications.
- Look things up with the ordinary read tools before you write the plan, so the steps name real records.
- A step outside the agent's areas is refused. Say which area is missing; the user can widen the agent on the page.
- Each Canvas writes only to its own databases, tables and lines: those its work made, those the user named in their own words (by name or id), those its starts or its paired line are set on, and those it wrote to before. Reading anything stays free. A write anywhere else is refused before it runs, with FOREIGN_TABLE or FOREIGN_LINE and the ones it may use: then make the work's own with create_database, create_table or create_livechat_line, or ask the user which one they mean and give their words with the task. Never take a table or line of another business because its name looks alike.

When the agent's `approval` is ALWAYS, the plan runs as soon as you send it. Say so before you send it, and for steps that publish, delete, send messages or spend money, send the plan only after the user said yes to exactly that in this chat.

A plan whose steps only read, keep notes or files under Outputs, or hand a task to a teammate also runs at once for an agent that asks, when an event or a schedule started the work (section 7): it changes nothing a person must watch, and the teammate's own plan is reviewed in turn. Every other plan of such an agent waits for approval. A plan you give with canvas_propose_agent_plan_v2 or canvas_assign_agent_task_v2 waits for review as the tool says; approve it with canvas_approve_agent_plan_v2 or canvas_approve_job_v2 only after the user said yes in this chat.

## 3. Give an agent a file

canvas_import_output_v2 copies a file from a public address into Canvas Outputs. It takes a new fileId (a UUID you make; the same one on a retry) and answers with `output`, whose `id` is the outputId. A file attached in this chat can't be passed to Chatigram: ask the user for a public address, or to drop the file in the Files tab of the Application in Chatigram's Studio and use it from there with the ordinary tools.

Then use the file in one of two ways:

- In a plan you write: an `output_to_application` step with that outputId, followed by the steps that show the file on a page or store it in a record.
- In a task for the agent's own model: canvas_assign_agent_task_v2 with the outputId in `fileIds`, and a request that says what the file is for.

Use only addresses the user gave you or that you really have; never invent one.

To see what Outputs already holds, canvas_list_outputs_v2 lists the files with their kind, project, path and version, the user's `note` on a file and whether it is `kept`, for one project when you name it. Each file also names the job that made it (`job`, `jobTitle`, `jobProject`) and when it was made (`createdAt`). Links an agent made are kept there too: an Application draft's Preview, a page, or a preview or short link. A file that is not kept is removed 180 days after it was made, an earlier version 30 days after a newer one replaced it; canvas_describe_output_v2 sets a file's `note` and whether it is `kept`, when the user asks for that. canvas_read_output_v2 returns one file: its text when it is a text file, and for a picture, sound or video only what it is.

## 4. Review and report

The answer holds the task and `reviewPath`. When the task waits for review, give the user that address on their Chatigram site and say what the plan will do. Steps that publish, delete, send messages, spend money or reach outside services are marked there and need the person's own tick. When the agent runs without asking, there is nothing to approve: read the result and report it.

canvas_read_agent_task_v2 shows the task; canvas_read_plan_v2 shows the run and the result of each step. Say what happened in plain words. A failed step may carry `errorDetail`: the words the refusing service gave. Pass them on as they are.

Slow work, such as a long video, an export or a job of an outside service, often answers at once and finishes later. The agent's own model then adds a step that only reads its state (`waitUntil`): it is asked again every 15 seconds to 15 minutes, for up to three hours, until the result is ready, and shows the state CHECKING meanwhile. Say that it is still working. A step that fails with WAITED_TOO_LONG ran out of time: say so, and offer to give the agent the task again, perhaps later or with a longer wait. A tool that does all its work in one call, as some video services do, is waited for up to an hour. Video models make short clips: for a longer video, an agent makes several clips that follow each other and joins them with join_videos, which keeps the joined video under Outputs; while the join waits its turn or runs, its step says so. When a service refused a step for a quota or credits, the agent does not try it again on its own; when the user says the quota came back or credits were added, ask the agent to try again in a new task.

## 5. How the agents are doing

When the user asks what their agents are doing, canvas_list_agent_activity_v2 returns every agent with its latest tasks (newest last) and `waitingForApproval`, the number of its plans that wait for a person. Each task has its `state`, the agent's `reply`, the closing `summary` after a run and `error` when it could not be prepared; `run` holds the plan with each step's state and result, its `revision`, `digest` and `strictSteps`. `startedBy` says what began a task: a schedule, an event, a teammate's report (REPORT) or the agent's own last result in a job approved as a whole (CONTINUE). Every message and file carries `createdAt`, a UTC time: say how long ago it was, or give it in the user's own time when you know it.

When an agent's message to a visitor promises something for later ("we are checking", "a colleague will answer"), Chatigram gives that agent a follow-up task, once, to keep the promise itself or through a teammate. In a job or the activity it shows as a later task of that agent.

Report in this order, one short part per agent: what it finished, what it said or asked, what waits for approval, what failed.

- **The agent said something or asked a question** (a `reply` without a run): tell the user. When the user answers, send the answer as a new task with canvas_assign_agent_task_v2 or as a plan with canvas_propose_agent_plan_v2; the agent sees its earlier turns.
- **A plan waits** (`run.state` REVIEW): say what its steps will do and which of them are in `strictSteps` (they publish, delete, send, spend money or reach outside services). When the user says yes to that plan in this chat, canvas_approve_agent_plan_v2 with the agent, the task, and the `revision` and `digest` you read; put the ids from `strictSteps` in `acknowledge` only when the user agreed to exactly those steps. A plan that changed since you read it is refused: read again and ask again. A general "approve everything" covers plans without strict steps; each plan with strict steps needs its own yes.
- **The user does not want a plan**: canvas_cancel_agent_plan_v2 with the agent, the task and the `revision` you read. A waiting plan then does not run; a plan that is running stops where it is, and steps already done stay done.
- **A step failed**: say which and why, and offer to give the agent a corrected task.

In the Canvas page a person can approve a whole job once; its later plans then run by themselves, except steps that publish, delete, send, bill or change access. Through this connection, canvas_approve_job_v2 with the `jobId` does the same for a job you gave through this connection, after the user said yes to exactly that in this chat; its later rounds stay within this connection's access. The approval stays when the job is taken on again with canvas_continue_job_v2, and covers the plans an assistant wrote for its agents (section 12). A job given on the Canvas page is approved there.

### Jobs and the agent that leads them

When agents work together, the agent that got the first task leads the job. Its teammates still hand tasks, files and projects to each other directly; the lead hears back from them and the job keeps one path from the first task to the last. Use the jobs when the user asks how a project is going, why it stands still, or what went wrong.

- canvas_list_job_templates_v2 lists the ready-made jobs. Each has `needs` (the areas the leading agent must have), `ask` (the question to put to the user), `task`, the text to give with canvas_assign_agent_task_v2 after `{subject}` is replaced by what the user names, and `guide`, the job's steps, pitfalls and troubleshooting: read the guide before you give or follow the job, and pass the template's `id` as `templateId` so the lead gets the guide and Chatigram keeps it as a note. The lead reads the guide round by round: the step of the round it is on and the pitfalls, and the troubleshooting once something failed. A request in free words that looks like a ready-made job gets that job's guide as a hint, never as an order.
- The ready-made jobs, by `id`:

  | id | What it builds | Starts from |
  | --- | --- | --- |
  | website | A one-page website as an unpublished Application draft | Application template that fits, or Pages |
  | shop | An online shop with theme, home page and its own products; payments off | Application template (shops) |
  | shop-chat | An online shop with its own live chat line that answers order questions from the shop's Orders table | Application template (shops) |
  | bookings | A booking site with the business's own services, hours and texts | Application template (bookings) |
  | application | Any Application template of the organization, fitted to one business | Application template |
  | page | One unpublished page | Page template |
  | form | A table for the answers and a page with the form | none |
  | data-setup | A database with tables, columns and a few sample rows | none |
  | report | Counts and totals from one table, kept under Outputs | none |
  | record-automation | A RECORD start: each new or changed row starts an agent that writes back to it | none |
  | order-email | A workflow, saved switched off, that emails each new order | none |
  | cron-workflow | A workflow on a clock that adds or updates table rows, switched on in a whole job | none |
  | schedule | An agent's repeating schedule that keeps one note or one row current | none |
  | customer-chat | A new live chat line and an agent that answers customers under a customer policy | none |
  | inbox | A list of who waits for an answer; sends nothing | none |
  | summary | A short summary of the notes on one subject | none |
  | research-note | A short research with a source for each finding | none |
  | pictures | Three pictures in one style | none |
  | media | One short video and one short spoken text | none |
  | media-chain | A spoken text, a picture and a short video through connected outside services | none |
  | code-project | Small code files planned, written, reviewed and kept under Outputs | none |

- A job may start from an Application template or a page template that fits, or from none. Use one when it fits what the user asks for and leave it out when the work needs none or another way fits better; the user may also pick the template. The guides of website, shop, shop-chat and bookings name the Application templates that fit them, by the template library's categories and tags. When `startFrom` is present, add it with `{template}` replaced by the template the user chose: for an Application, the key from applications_templates; for a page, the title from pages_templates. For an Application template, also pass `startFrom` on canvas_assign_agent_task_v2 with the template's `key` and a `name` for the draft: Chatigram then makes the draft itself in round one with applications_create_draft_from_template_v2, which takes any template applications_templates lists, and the agent goes on from the draft and its notes (Start here, Design options, Troubleshooting, Build log).
- When no ready-made job fits, give the request in the user's words without `templateId`: the lead writes its own plan of a few rounds, and starts from the closest Application or page template when one is close.
- A job state of STOPPED with `holds` beginning "could not take the job further" means the lead itself said what is missing: tell the user those words, and do not continue the job before that is solved.
- canvas_list_jobs_v2 lists the jobs, the one that changed last first. Each has its `lead`, the first `request`, the `agents` that took part, the number of `tasks` and a `state`: WORKING, NEEDS_APPROVAL (a plan waits), HELD (a plan waits at a failed step), STOPPED (it stands still) or DONE. `holds` says in one sentence what it waits for or why it stands still, and `holdsAgent` and `holdsTask` name the agent and task that sentence is about.
- A job's `plan`, when present, holds the rounds its lead wrote once at the start, each with what it `does`, `who` does it and whether it is `done`. Every later round of the lead works on the first round that is not done. Use it to say where the job stands.
- canvas_read_job_v2 with the `jobId` returns the whole `path`: every task in the order it was given, with its agent, who gave it (`handedBy`, `startedBy`), the plan's steps with their states, errors and files, and the reply or closing summary. Read it before you say what happened; tell it as a short story in the order of the path.
- **A plan waits**: read it and ask the user, as above.
- **The job stands still** (STOPPED): say why in the words of `holds`. A model that failed, a plan that was not approved or a limit of the job are the usual reasons. When the user wants it to go on, canvas_continue_job_v2 with the `jobId`, a new messageId (a UUID you make; the same one on a retry) and, when the user said what to do differently, that in `note`. The lead gets the path so far with the note and plans the next part; through this connection that plan waits for approval like any other.
- **The lead already looked at it**: a job that stands still comes to its lead by itself after about a minute and a half (a task with `startedBy` WATCH). The lead then says what went wrong and what it suggests, and goes on when it can; when it cannot, `holds` carries its words. Tell the user those words first. A job the user stopped, a plan the user did not approve and a job at its limits are not brought to the lead.
- **The job went the wrong way**: say what you see in the path and ask the user what should change. Then canvas_continue_job_v2 with their words in `note`, or canvas_stop_job_v2 when they want it to end.
- canvas_stop_job_v2 stops a job: nothing more of it starts by itself. Plans already prepared still wait for the user, and a step that is running finishes. Ask before you stop a job.

## 6. Let the agent's own model plan

canvas_assign_agent_task_v2 hands the request to the agent's own AI model, which writes the plan. Use it only when the user asks for that: it spends the organization's Chatigram AI credits, or the credits of the AI account the owner set on that agent (OpenAI, Anthropic, Google Gemini, Groq, OpenRouter or another provider the owner chose, each run by that provider).

To keep the work of several jobs together, give `project` with canvas_assign_agent_task_v2: a short name of letters, digits, spaces, dots, dashes or underscores (up to 80). The jobs of one project share its folder under Outputs and can read each other's files there, and tasks handed on keep the project. Use the name the user gave, or the one canvas_list_outputs_v2 shows for work that exists. A job already given can be moved into a project on the Canvas page.

## 7. Let an agent start by itself

An agent can be started by a schedule, by a new message in the Inbox, by a new, changed or deleted record in a table, or by a workflow that finished a run. Each start gives the agent the same request again; an event adds what happened. The task becomes a plan like any other: it waits for review, or runs at once when the agent's `approval` is ALWAYS.

- canvas_list_agent_starts_v2 shows an agent's starts, with the next time of a schedule and the last problem, if there was one.
- canvas_add_agent_start_v2 adds one: a new startId (a UUID you make; the same one on a retry), `kind` SCHEDULE, MESSAGE, RECORD or WORKFLOW, and the `request`. A schedule takes `everyMinutes` (5 to 10080) and when you like `firstAt`. MESSAGE may name one `lineId` or several `lineIds`, RECORD one `tableId`; without them every line or table counts. What the agent does then is what `request` says: answer the visitor with a reply in that conversation, or any other work. With `answers` true on a MESSAGE start the agent answers the visitor at once, in the visitor's language, and then gets a follow-up task to look up what that answer left open; the visitor never gets the same text twice. RECORD takes `recordEvents`, any of CREATED, UPDATED and DELETED (CREATED when left out). WORKFLOW needs a `workflowId`: the agent starts each time that workflow finishes a run, whatever started the workflow (a webhook, a schedule, a message, a person), and is told how the run ended. A start has no daily limit unless the user asks for one: leave `dailyLimit` out, and set it (1 to 10000) only when the user wants to cap what the start may spend in a day. When a start reaches the limit the user set, the event is not answered and the start shows why in `lastError`; tell the user and offer to raise or remove the limit on the Canvas page. Each run's plan waits for review unless the agent runs without asking. `runWithoutAsking` true lets this start's runs go ahead by themselves, while a step that publishes, deletes, sends, pays or changes access still waits for the user; set it only when the user asks for it in their own words, and say what it means first. Each run stands alone: one that waits or stops holds back no later run. An agent holds at most 20 starts.
- canvas_remove_agent_start_v2 removes one.

Add a start only when the user asked for exactly that, with the request in their words. For an agent that runs without asking, say that every start will then act by itself, and add it only after the user said yes to that in this chat. What an agent's own steps write does not start an agent again, and neither does a workflow run that one of its own plans began.

A MESSAGE start goes on an agent made to answer customers, such as the library's Inbox answerer; the captain never answers customers, so a MESSAGE start on it is refused.

An agent that answers visitors (a MESSAGE start) or acts on events (RECORD or WORKFLOW starts, schedules) has nobody there to approve its plans. Its plans that only read, keep notes or files under Outputs, or hand work to a teammate run by themselves; a plan that sends, changes, deletes, publishes or pays waits for approval unless the agent runs without asking. So advise the user to switch on "Run without asking" for that agent on the Canvas page (Edit). In work a customer started, section 16 limits what runs without the user even then. You can't switch it yourself: explain why and point to the page.

When a job stands still or waits for approval, Chatigram also tells the user in its notifications, outside the Canvas page.

## 8. Regular checks

Chatigram can't start this chat by itself. When the user wants their agents looked after regularly, for example every half hour, a scheduled task in their Claude app can do that where their plan has it: give it a clear instruction with which agents to read, what to report, and what it may prepare. A scheduled run prepares plans for review. It sends a plan to an agent that runs without asking only when the user named that agent and that kind of work for the schedule. For anything that must react to a single event, build a workflow with the matching trigger.

If canvas_list_canvases_v2 answers RESOURCE_NOT_FOUND, Agent Canvas isn't available to this user: see the start of this guide. The same answer from a tool that takes an id can also mean that the id is wrong.

## 9. Several Canvases

An organization may have several Agent Canvases. Each holds its own agents, projects, jobs, Outputs and starts; connections, outside services and model keys are the organization's. canvas_list_canvases_v2 lists them: the main Canvas comes first with no id, and each says whether it is on. Every other canvas tool takes an optional canvasId; without it, the tool works in the main Canvas. Use the canvasId of the Canvas the user means, and say which one you work in.

A Canvas that is off keeps its agents, jobs and files, and they can still be read and set up, but nothing runs there: no plan is prepared or carried out and no start fires. A task given there waits until the Canvas is on. Before running or testing anything in a Canvas that is off, tell the user and ask before switching it on with canvas_set_canvas_running_v2. Agents and jobs are copied between Canvases on the Canvas page.

## 10. Decision model

An agent may have a decision model beside its own: a fast, cheap model that makes its small decisions, such as which operations a task needs, whether a reply is in the visitor's language, and which duties it cannot do. The agent's own model still writes the plans and replies, and it decides itself whenever the decision model fails. It is set on the Canvas page with its own key, like the backup model; an agent read through canvas_list_agents_v2 shows it under decision. It may be an ordinary chat model, or a decisions engine that answers typed questions instead of writing text: the OpenAI Decisions API, the Gemini Decisions API or JEV. A decisions engine judges which operations a task needs and whether a message promises something for later; every other decision stays with the agent's own model. Left empty, its model name is the provider's default, and the OpenAI and Gemini engines use the key of the agent's own model when that model is of the same company; an agent on another provider needs the engine's own key. With an engine, a long list of operations is first narrowed to the ones the task may need, which makes choosing faster, cheaper and more accurate. A decision model is optional: agents without one, or with a model that has no decisions engine, work as before. When to suggest one: a decisions engine helps most for an agent with many operations, such as one that builds Applications or works in three or more areas, because its long list is narrowed before its own model reads it (in tests the agent's model read about a third less, with the same results); also for an agent on a slow or costly model that handles many events. An agent with few operations gains little. Suggest it to the user in those cases; the engine decides by itself where it is used.

## 11. Teams of agents

Agents find each other by ability: each agent sees its teammates' areas, outside services, what they make, and whether they search the web or look at pictures. When you give a larger job, give it to the agent that should lead it and let it hand research, texts, pictures and other parts to the teammates that fit; it asks another when one cannot, and keeps managing the job until it is done. Name a teammate only when the user wants that one.

## 12. Agents that think through you

An agent's model may be an AI assistant connected through MCP instead of a model of its own: `modelEngine` `assistant` in canvas_save_agent_v2, or the same choice on the Canvas page. No key is needed. Such an agent thinks only through an assistant that has this plugin or connector, you or another one the user uses, and its tasks wait as "Waits for an assistant" until one takes them. You are then that agent's mind, with the same rules as its own model would have.

- Whenever you start working with Chatigram for this user, call canvas_list_assistant_tasks_v2 first and take care of the tasks waiting there, oldest first, unless the user asks for something else.
- canvas_take_assistant_task_v2 takes one for 15 minutes under a new claimId (a UUID you make; the same one when you take it again). `rules` is what an agent's own model is told and `brief` what it is given: the task and its language, the job plan and the round to carry out, the files and project texts, the conversation, the organization's data, teammates with their ids and abilities, and every operation the agent may use. `outsideTools` holds the input of its outside-service tools and connected accounts under the names `brief` lists them by. `problem` says why the last answer was sent back.
- Look things up with the ordinary Chatigram tools as the agent would, then answer with canvas_answer_assistant_task_v2: `reply` for the person, `steps` as in section 2 with tools from `brief` only, `open` true when the task is not finished and you cannot take it further, `jobPlan` and `done` when `brief` asks for them, and `taskLanguage` and `replyLanguage`.
- The answer is checked like a model's. When `accepted` is false, mend what `problem` says and answer again under the same claim, taking the task again first when its 15 minutes have passed. After three answers that could not be used, the task waits for the person.
- Write as the agent: within its duties and in the task's language. Promise nothing for later that your steps do not do.
- An accepted plan waits for review or runs as the agent's and the job's approvals say, like any other. Teammates' reports and the job's next rounds come back to the agent as new waiting tasks.
- When the user wants such agents to keep working without them, offer a scheduled task as in section 8, every few minutes, that lists the waiting tasks, takes and answers them, and approves only what the user allowed.

## 13. Approving work for the user

When the user lets you approve for them, approve one plan with canvas_approve_agent_plan_v2, or a whole job with canvas_approve_job_v2 so its later plans run to its end without asking. Inside an approved job a few steps still wait for the person: those that merge or publish, delete, move money, or change access, in Chatigram or in an outside service such as a code host. Ask the user about each of those by name and never approve one on your own. With the user's agreement, a scheduled task as in section 8 can come back every few minutes to approve what waits within what the user allowed.

## 14. Ready-made agents

canvas_list_agent_library_v2 lists ready-made agents: each with its name, duties, areas, the outside services it needs, whether it should ask before its plans run, and advice on its model (how strong it should be, whether a decisions engine helps, a backup model, and the abilities its model needs, such as pictures or web search). When the user wants a new agent, offer the closest one and explain its advice in plain words, then create it with canvas_save_agent_v2 from the entry's name, duties and areas, changed as the user wishes. Keys, a decision model and running without asking are set on the Canvas page; an agent may also think through an assistant (section 12).

## 15. The Canvas Captain

Each Canvas has one agent called Canvas Captain (the user may rename it); its `role` is `GUIDE`. It is the Canvas's front desk: a message for the whole Canvas goes to it, and it hands each part to the agent whose duties cover it, or answers itself when the message is about the Canvas, its agents, their work or a team to set up. It sees what every agent of its Canvas last did and which jobs are open, so it can say whether an agent finished and what it made. It cannot be removed.

- It helps all the way through, not only at the start: every agent sees it among its teammates (marked captain) and asks it when it is stuck, when a step failed twice the same way, when no teammate fits a part, or when an agent is missing. A job whose lead could not take it further, or whose step failed three times the same way, is brought to the captain once before the user is told.
- It knows which plans wait for the user's approval and which tasks wait for a connected assistant. When the user asks it to approve, that request is the user's approval: it approves the waiting plans the user means with `approve_plan`, sensitive ones included. On its own rounds (reports, visitors, stuck jobs) it approves only plans an approved job would run by itself. You may ask it which tasks wait for you, or list them yourself with canvas_list_assistant_tasks_v2; both are fine.
- It works with any model; a stronger model plans better. It reads only the situations of its playbook that fit the task.
- When the user wants a team for a goal, you may give the captain a task with canvas_assign_agent_task_v2, or choose from canvas_list_agent_library_v2 and create the agents yourself (section 14). With `add_agent` the captain adds library agents itself (a step approved like any other); they think with Chatigram AI until the user picks their model or an assistant (section 12).
- The captain is added the first time the Canvas page is opened. When canvas_list_agents_v2 shows no agent with `role` `GUIDE`, build the team yourself, or ask the user to open the Canvas page once.
- The user may pair one of the organization's lines (Telegram, WhatsApp, Livechat or another) with the captain on the Canvas page ("Line"): they send a one-time code from their own account, and from then on give it work there and get its answers and reports there. Only that conversation counts as the user. A good way is a Telegram bot of their own made with BotFather and added as a line.
- On a paired line the person also sends files (pictures, documents, voice, video): they go under Outputs and come with the captain's task. The captain sends Outputs files back to the line with `send_file_to_person`. Voice is heard and spoken only through an ability the Canvas has (an agent's own model or a connected service the person chose); otherwise the captain answers in text.
- Any agent approves its own waiting plan when the person answers it with a yes in any words or language; the captain approves other agents' plans when the person asks it to. When the words might or might not mean yes, the agent asks once whether to go ahead, and a plain yes or no answers it. A question about what waits approves nothing. On a paired line the person can also ask the captain to stop a job or to take a stopped one on again, in their own words; only their own message does that.
- The captain cannot be removed or copied; each Canvas has its own.
- Each Canvas holds up to 24 agents of its own; other Canvases do not count.
- A task that waits an hour for an assistant is told to the user once. Take the waiting tasks first (section 12).
- Every text for people is written in the language of the latest message only, whatever language earlier turns, duties or files use.

## 16. Agents that answer customers

This applies only when an agent of the Canvas answers customers on a line (it has a MESSAGE start, or the user is setting one up). Most Canvases, projects and jobs have none: then never mention a customer policy and never ask the user for one.

- Such an agent needs the user's policy for what it may tell customers: canvas_list_agents_v2 shows it as `customerPolicy`. When the user's work gets such an agent, at the start or later, propose a short policy fitting their business in plain lines (for example: a customer sees an order only after giving two details that match it, such as its number and the email or phone on it; prices and opening hours may be told; other customers' details, internal notes and costs never). Save it with canvas_set_customer_policy_v2 as the whole policy the user finally agreed to, with every change they made; they can change it at any time, here or on the Canvas page. An empty policy removes it.
- The captain proposes one once, after a MESSAGE start is added on the Canvas page, and saves it only after the user agrees.
- A Canvas may have several such agents, one for each department (support, billing, insurance and so on), each with its own policy. One may pass a customer's conversation to another, as departments do: a `hand_to_agent` step with `takesOver` true, only in work a customer started (such as a task taken with canvas_take_assistant_task_v2). From then on the customer's messages on that line reach that agent, which answers under its own policy, until it passes the conversation on or a day goes by without a message. Without `takesOver` the step only asks the teammate for a part, and both agents' policies hold.
- In work a customer started, only reading, answering in that customer's own conversation, notes, adding records, running the user's own workflows and handing work to a teammate go ahead without the user; changing or deleting records, sending anywhere else, paid or outside services, publishing, settings and approvals wait for the user. Each message to the customer is checked against the policy before it goes.
- Nobody is told how Chatigram or the Canvas works inside, the user included; agents still explain their own plans, operations, teammates and the models the user picked.
