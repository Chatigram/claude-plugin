# Setting up a Canvas

Part of [Agent Canvas](agent-canvas.md). Change these things when the user asks for them, one at a time.

## Work at fixed times or on an event

canvas_add_agent_start_v2 gives an agent the same request again and again. Its kind is SCHEDULE (every so many minutes), MESSAGE (a new message on a line), RECORD (a new, changed or deleted row) or WORKFLOW (a workflow finished). Repeat to the user what will happen and when, and add it after they agree.

A plan that only reads or keeps notes and files runs at once. A plan that changes something waits for the user. Whether an agent may work without that review is the user's own choice, made on the Canvas page.

canvas_list_agent_starts_v2 shows the starts with their next time and last problem. canvas_set_agent_start_enabled_v2 switches one on or off, canvas_set_agent_start_timezone_v2 sets its time zone, canvas_set_agent_start_limit_v2 limits its tasks in a day, and canvas_remove_agent_start_v2 removes it.

## An agent that answers customers

Such an agent has a MESSAGE start on a line. The ready-made job customer-chat makes the line and the agent together. The captain can't be this agent.

It needs the user's policy: what it may tell customers and what never. Propose a few plain lines that fit the business. For example: prices and opening hours may be told; an order only after two matching details; other customers' details never. Save what the user agreed to with canvas_set_customer_policy_v2. Each answer to a customer is checked against it.

Several such agents can work side by side, one for each department, and pass a conversation to each other.

## The captain on the user's phone

The user can talk to the captain from Telegram, WhatsApp or another line. canvas_pair_agent_line_v2 gives a one-time code that the user sends from their own account. Give the code to nobody else.

## Files

What agents make is kept under Outputs. canvas_list_outputs_v2 lists the files and canvas_read_output_v2 reads a text file. canvas_import_output_v2 copies a file from a public address the user gave. A file attached in this chat can't be passed on: ask the user to put it in the Files tab of the Application in Chatigram's Studio. canvas_copy_output_to_application_v2 puts a file into an Application's Files.

Ask before canvas_remove_output_v2: it deletes the file with its earlier versions.

## Notes of a Canvas

Each Canvas has notes that the user reads and writes with the Notes button. They record what was asked, decided and built. canvas_search_notes_v2 and canvas_read_note_v2 show them, and canvas_list_canvases_v2 says how many there are. When a larger job ends, offer to write it down with canvas_create_note_v2, or bring the note that is already about it up to date with canvas_update_note_v2. Keep keys, card details and customers' private details out. A note is a record and approves nothing.

## Canvases and models

canvas_create_canvas_v2 makes a new Canvas with its own captain, for example to keep one business apart from another. canvas_rename_canvas_v2 renames it.

canvas_set_agent_model_v2 chooses an agent's model from what is already connected for it: OpenAI, Anthropic (Claude), Google (Gemini), Groq, OpenRouter or another provider the owner set. canvas_read_agent_profile_v2 says in plain words what an agent can and can't do.

canvas_archive_agent_v2 and canvas_archive_canvas_v2 put away what is no longer needed. Ask before either.
