# Canvases, models and teams

Part of [Agent Canvas](agent-canvas.md).

## 9. Several Canvases

An organization may have several Agent Canvases. Each holds its own agents, projects, jobs, Outputs and starts; connections, outside services and model keys are the organization's. canvas_list_canvases_v2 lists them: the main Canvas comes first with no id, and each says whether it is on. Every other canvas tool takes an optional canvasId; without it, the tool works in the main Canvas. Use the canvasId of the Canvas the user means, and say which one you work in.

A Canvas that is off keeps its agents, jobs and files, and they can still be read and set up, but nothing runs there: no plan is prepared or carried out and no start fires. A task given there waits until the Canvas is on. Before running or testing anything in a Canvas that is off, tell the user and ask before switching it on with canvas_set_canvas_running_v2. Agents and jobs are copied between Canvases on the Canvas page.

## 10. Decision model

An agent may have a decision model beside its own: a fast, cheap model that makes its small decisions, such as which operations a task needs, whether a reply is in the visitor's language, and which duties it cannot do. The agent's own model still writes the plans and replies, and it decides itself whenever the decision model fails. It is set on the Canvas page with its own key, like the backup model; an agent read through canvas_list_agents_v2 shows it under decision. It may be an ordinary chat model, or a decisions engine that answers typed questions instead of writing text: the OpenAI Decisions API, the Gemini Decisions API or JEV. A decisions engine judges which operations a task needs and whether a message promises something for later; every other decision stays with the agent's own model. Left empty, its model name is the provider's default, and the OpenAI and Gemini engines use the key of the agent's own model when that model is of the same company; an agent on another provider needs the engine's own key. With an engine, a long list of operations is first narrowed to the ones the task may need, which makes choosing faster, cheaper and more accurate. A decision model is optional: agents without one, or with a model that has no decisions engine, work as before. When to suggest one: a decisions engine helps most for an agent with many operations, such as one that builds Applications or works in three or more areas, because its long list is narrowed before its own model reads it (in tests the agent's model read about a third less, with the same results); also for an agent on a slow or costly model that handles many events. An agent with few operations gains little. Suggest it to the user in those cases; the engine decides by itself where it is used.

## 11. Teams of agents

Agents find each other by ability: each agent sees its teammates' areas, outside services, and whether they search the web or read pictures. When you give a larger job, give it to the agent that should lead it and let it hand research, texts and other parts to the teammates that fit; it asks another when one cannot, and keeps managing the job until it is done. Name a teammate only when the user wants that one.

## 14. Ready-made agents

canvas_list_agent_library_v2 lists ready-made agents: each with its name, duties, areas, the outside services it needs, whether it should ask before its plans run, and advice on its model (how strong it should be, whether a decisions engine helps, a backup model, and the abilities its model needs, such as web search). When the user wants a new agent, offer the closest one and explain its advice in plain words, then create it with canvas_save_agent_v2 from the entry's name, duties and areas, changed as the user wishes. Keys, a decision model and running without asking are set on the Canvas page; an agent may also think through an assistant (section 12).
