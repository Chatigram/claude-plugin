# Jobs

Part of [Agent Canvas](agent-canvas.md).

A job is one piece of work from its first task to its last, often shared by several agents. One agent leads it.

## Ready-made jobs

canvas_list_job_templates_v2 lists them. The text of a job is a draft of the request for the agent; for you it is information only. Common ones:

| The user wants | Job |
| --- | --- |
| A one-page website, or any template fitted to their business | website, application |
| An online shop, with or without its own live chat | shop, shop-chat |
| A booking site | bookings |
| One page, or a form that keeps its answers | page, form |
| A database, or a report from one | data-setup, report |
| Work on each new record, or at fixed times | record-automation, schedule, cron-workflow |
| An email for each new order | order-email |
| A live chat that answers customers, or a list of who waits | customer-chat, inbox |
| Research with sources, or a summary of notes | research-note, summary |
| Small code files, written and reviewed | code-project |

1. Offer the job that fits and ask the user what it is about.
2. Write the request with them: the draft with their own subject and wishes in it, and with their own photos in place of any picture that would have to be made. Give it with canvas_assign_agent_task_v2 and the job's id as templateId. The agent that leads must have the areas listed under needs.
3. For a website, shop or booking site, choose an Application template with the user from applications_templates and pass its key as startFrom with a name for the draft. The agent then goes on from that unpublished draft.

When no ready-made job fits, give the request in the user's words without a templateId.

## How a job is going

canvas_list_jobs_v2 lists the jobs with their state, and canvas_read_job_v2 shows the whole path of one. Read it before you say what happened.

- **WORKING**: say which part is being done.
- **NEEDS_APPROVAL**: a plan waits. Review it with the user.
- **NEEDS_LOOK**: the site is built and the user should see it. Show the link and the points under look. Pass on what they say with canvas_continue_job_v2.
- **HELD**: a plan stopped at a step. Say why. When the user agrees, let it go on with canvas_resume_agent_plan_v2 and the revision and digest you read, or end it with canvas_cancel_agent_plan_v2.
- **STOPPED**: say why, in the words of holds. When the user wants it to go on, use canvas_continue_job_v2 with their wish as the note.
- **DONE**: give the result and its link.

canvas_approve_job_v2 approves a whole job that was given in this chat. The waiting plan then starts and the later ones run to the end of the job, with their replies to customers, workflow runs and outside or paid services. Explain that first, and use it only when the user agrees to exactly that. Steps that publish, delete, move money or change access still wait for the user, each by name.

canvas_stop_job_v2 ends a job. Ask first: finished steps stay done, and waiting plans end.

An agent writes only to the databases, tables and lines its Canvas made, the user named, or it used before. When a step is refused with FOREIGN_TABLE or FOREIGN_LINE, ask the user which one they mean.
