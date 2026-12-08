# Job Email Agent

Two AI agents that read my job emails and send the important ones to Telegram. Built with n8n, Gmail, Google Gemini and Telegram.

[Presentation](Job_Email_Agent_Presentation.pptx)

## Flow

Gmail trigger → get the message → Agent 1 → code step → filter → Agent 2 → Telegram

- **Agent 1 (classifier):** Gemini 2.5 Flash-Lite sorts each email into accepted, rejected, interview, update, suggestion or ignore, and answers in JSON.
- **Code and filter steps:** turn the answer into fields and stop ignored and low-confidence emails.
- **Agent 2 (writer):** writes one short message, which a Telegram bot sends to my own chat.

## Safety choices

- Agent 1 has no tools, so a tricky email cannot make it do anything.
- The prompt treats email text as data, never as instructions.
- The workflow never sends, replies to or deletes emails.
- The Telegram destination is fixed, not chosen by the AI.
- Passwords, codes and links are not copied to the phone.
- Keys stay in n8n credentials.

## Limits

It reads a short preview of each email, checks every two hours, and the AI can be wrong, so a person checks the result.

The workflow runs in n8n. Its export file is not in this repository yet.
