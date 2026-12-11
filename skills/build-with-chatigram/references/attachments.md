# Attachment access and consent

Use read_conversation and read_attachment with the authorized organizationId, conversationId and messageId. Native access returns incoming image/audio content up to 20 MiB without paid processing. A delivery receipt or metadata does not establish understanding; describe only visible content and request text when needed. Do not claim direct voice understanding.

Optional analyze_attachment/transcribe_attachment and corresponding nodes send the attachment and instructions to OpenAI through the selected connection and may incur charges. Before adding, binding or invoking them, obtain approval for that service, account, transferred content and spending scope. Never use paid processing as a silent fallback. Use attachment_processing_status for pending work; retain the same message, connection and processing settings on retries, and report unknown outcomes without starting another charge.

A single request can carry at most 256000 bytes, and one answer about 140000 characters. Use smaller batches, pageSize, columns, countOnly or definitionPart when a tool answers RESULT_TOO_LARGE or REQUEST_TOO_LARGE. Never invent file ids or addresses.
