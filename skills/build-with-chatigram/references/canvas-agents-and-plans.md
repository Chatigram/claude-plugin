# Agents, plans and files

Part of [Agent Canvas](agent-canvas.md).

## 1. See the agents

This connection has no part in making pictures, video, music or speech with AI. Give an agent no such task, write no text, plan or step that prepares one, choose no ready-made job that makes them, and leave such a task alone when it waits for an assistant. When the user asks for it, say that it isn't available here and go on with the rest of the work. Pages and products use files that already exist: the user's own photos and videos, or photos from a photo library the user connected.

canvas_list_agents_v2 returns each agent with its duties and areas, approval (ASK: a person approves each plan; ALWAYS: its plans run at once) and declined (duties the agent said it could not take on when it was saved). Under operations are the tool names each area covers for this connection. If the list is empty, create one with canvas_save_agent_v2 when the user asks for it: a new agentId (a UUID you make; the same one on a retry), its name, duties in the user's words and its areas (families), and optionally the outside services it may use and Chatigram AI or a connected OpenAI account as its model. To change an agent, send its agentId with the revision you read. A model with its own API key and "run without asking" are set by the user on the Agent Canvas page. To let an agent use the organization's connected accounts, such as Unsplash for ready photos or a Gmail account, send connections with canvas_save_agent_v2: each is appId/connectionId from list_connections, at most 20, and the list you send replaces the earlier one. Add only accounts the user named, and tell them that the agent can then read and use those accounts. The agent then uses those accounts' methods as plan steps: searching and reading run, sending or changing follows the agent's approval like any other step that changes things. A photo it takes from Unsplash is kept under Outputs with the photographer's credit, and is handed on or copied into an Application like any other file there. canvas_read_agent_profile_v2 says in plain words what one agent can and cannot do, with its latest tasks and the files it made.

An agent's own model may be OpenAI, Claude (Anthropic), Gemini, Groq, OpenRouter or a custom API in OpenAI's format. Keys are entered only on the Canvas page: never ask for one in this chat or send one through a tool.

Only when the user asks for it, send modelParameters with canvas_save_agent_v2: text holding one JSON object (at most 4000 characters) whose fields replace the defaults of every request to the agent's own model, such as reasoning_effort set to high or temperature set to 0.2. Chatigram always sets model and messages itself. Empty text removes them.

## 2. Write the plan yourself

canvas_propose_agent_plan_v2 takes the agent, a new messageId (a UUID you make; the same one on a retry), the user's request in their words, a short reply for the user, and the steps:

Each step is an object with three fields: id (a short name you choose, such as write), tool (such as create_note) and arguments (the fields that tool takes, such as title Opening hours and content Open 9 to 5).

- tool is one of the names listed for the agent's areas, with the arguments that tool takes, without organizationId.
- A later step can use an earlier result: the step's references field maps the argument's name, such as noteId, to an object with step (the earlier step's id, such as write) and pointer (the place in its result, such as /note/id), and its dependsOn field lists the ids of the steps it waits for.
- save_output keeps text as a file under Outputs (name, format text, markdown, json, csv or pdf, content; a PDF holds Latin letters only, so keep other alphabets in markdown). To build a project of several files, give project and path in place of name and format, such as project Shop site and a path of folder and file name, with the file's whole text as content. Writing to a path that holds a file keeps the new text as its latest version; the earlier ones stay in the file's history.
- read_output reads a text file under Outputs or lists a project (outputId, or project with an optional path). Its result holds text for later steps.
- hand_to_agent gives another agent a task (agentId, request). It may carry up to five files as outputId, outputId2 to outputId5 (each a value or a reference to an earlier step's /artifact/id), or a whole project as project. The teammate's task stays in the job's project.
- output_to_application copies a file from Outputs into an Application's file library (outputId, applicationId, and when you like name and alt). Its result holds the file's url and id for later steps. It is for agents whose areas include Pages and Applications.
- Look things up with the ordinary read tools before you write the plan, so the steps name real records.
- A step outside the agent's areas is refused. Say which area is missing; the user can widen the agent on the page.
- Each Canvas writes only to its own databases, tables and lines: those its work made, those the user named in their own words (by name or id), those its starts or its paired line are set on, and those it wrote to before. Reading anything stays free. A write anywhere else is refused before it runs, with FOREIGN_TABLE or FOREIGN_LINE and the ones it may use: then make the work's own with create_database, create_table or create_livechat_line, or ask the user which one they mean and give their words with the task. Never take a table or line of another business because its name looks alike.

When the agent's approval is ALWAYS, the plan runs as soon as you send it. Say so before you send it, and for steps that publish, delete, send messages or spend money, send the plan only after the user said yes to exactly that in this chat.

A plan whose steps only read, keep notes or files under Outputs, or hand a task to a teammate also runs at once for an agent that asks, when an event or a schedule started the work (section 7): it changes nothing a person must watch, and the teammate's own plan is reviewed in turn. Every other plan of such an agent waits for approval. A plan you give with canvas_propose_agent_plan_v2 or canvas_assign_agent_task_v2 waits for review as the tool says; approve it with canvas_approve_agent_plan_v2 or canvas_approve_job_v2 only after the user said yes in this chat.

## 3. Give an agent a file

canvas_import_output_v2 copies a file from a public address into Canvas Outputs. It takes a new fileId (a UUID you make; the same one on a retry) and answers with output, whose id is the outputId. A file attached in this chat can't be passed to Chatigram: ask the user for a public address, or to drop the file in the Files tab of the Application in Chatigram's Studio and use it from there with the ordinary tools.

Then use the file in one of two ways:

- In a plan you write: an output_to_application step with that outputId, followed by the steps that show the file on a page or store it in a record.
- In a task for the agent's own model: canvas_assign_agent_task_v2 with the outputId in fileIds, and a request that says what the file is for.

Use only addresses the user gave you or that you really have; never invent one.

To see what Outputs already holds, canvas_list_outputs_v2 lists the files with their kind, project, path and version, the user's note on a file and whether it is kept, for one project when you name it. Each file also names the job that made it (job, jobTitle, jobProject) and when it was made (createdAt). Links an agent made are kept there too: an Application draft's Preview, a page, or a preview or short link. A file that is not kept is removed 180 days after it was made, an earlier version 30 days after a newer one replaced it; canvas_describe_output_v2 sets a file's note and whether it is kept, when the user asks for that. canvas_read_output_v2 returns one file: its text when it is a text file, and for a picture, sound or video only what it is.

## 4. Review and report

The answer holds the task and reviewPath. When the task waits for review, give the user that address on their Chatigram site and say what the plan will do. Steps that publish, delete, send messages, spend money or reach outside services are marked there and need the person's own tick. When the agent runs without asking, there is nothing to approve: read the result and report it.

canvas_read_agent_task_v2 shows the task; canvas_read_plan_v2 shows the run and the result of each step. Say what happened in plain words. A failed step may carry errorDetail: the words the refusing service gave. Pass them on as they are.

Slow work, such as a large export or a job of an outside service, often answers at once and finishes later. The agent's own model then adds a step that only reads its state (waitUntil): it is asked again every 15 seconds to 15 minutes, for up to three hours, until the result is ready, and shows the state CHECKING meanwhile. Say that it is still working. A step that fails with WAITED_TOO_LONG ran out of time: say so, and offer to give the agent the task again, perhaps later or with a longer wait. A tool that does all its work in one call is waited for up to an hour. When a service refused a step for a quota or credits, the agent does not try it again on its own; when the user says the quota came back or credits were added, ask the agent to try again in a new task.
