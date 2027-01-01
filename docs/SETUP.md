# EventBuddy AI – n8n setup guide

## 1. Prepare the data source

Create one Google spreadsheet and add these tabs:

| Tab | CSV source |
|---|---|
| `Sessions` | `data/EventBuddy_Sessions.csv` |
| `Speakers` | `data/EventBuddy_Speakers.csv` |
| `FAQs` | `data/EventBuddy_FAQs.csv` |

Import each CSV into its corresponding tab. Keep the first row as column headers. Do not rename columns unless you also update the workflow and agent instructions.

Copy the spreadsheet ID from its URL. It is the value between `/d/` and `/edit`.

## 2. Import the workflow

In n8n, create a workflow and use **Import from File** to import `workflow/EventBuddy_AI_n8n_workflow.json`.

The workflow contains:

- **When chat message received:** starts a chat execution.
- **EventBuddy AI Agent:** interprets attendee questions and selects tools.
- **OpenAI Chat Model:** generates responses.
- **Conversation Memory:** keeps a short window of conversation context.
- **Search Sessions:** reads the `Sessions` tab.
- **Find Speakers:** reads the `Speakers` tab.
- **Event FAQs:** reads the `FAQs` tab.

## 3. Configure credentials and spreadsheet references

1. Open **OpenAI Chat Model** and select/create an OpenAI credential.
2. Open each Google Sheets tool and select/create a Google Sheets OAuth2 credential.
3. In each Sheets tool, replace `REPLACE_WITH_GOOGLE_SHEET_ID` with the same spreadsheet ID.
4. Confirm the sheet/tab names are `Sessions`, `Speakers`, and `FAQs` respectively.
5. Verify each Sheets tool is configured to read rows (Get Row(s) in current n8n versions). Node UI and operation labels can vary by n8n version; verify the imported node settings before testing.
6. Save the workflow.

Credentials are intentionally not included in the exported workflow. OpenAI API usage is billed separately from a ChatGPT subscription.

## 4. Test

Use the Chat Trigger's test chat and try:

- “Show beginner-friendly sessions.”
- “Who is presenting Build Your First RAG App?”
- “What sessions are in Room B?”
- “Where is registration?”
- “Suggest a session about AI security.”

Confirm the assistant consults the relevant Google Sheets tool and does not invent missing data.

## 5. Known limitations

- The CSVs contain synthetic example data. Replace them before any real event use.
- The sample event date is December 12, 2026; update dates and schedules for the target event.
- Agenda saving is not configured. The agent is instructed not to claim that a session was saved.
- No user authentication, attendee profiles, calendar integrations, or organizer dashboard are included.
- n8n node versions and Google Sheets tool settings may differ between n8n releases. Validate imported node configuration in your instance.

## 6. Production hardening checklist

- Use a managed database (for example, Supabase/Postgres) for multi-event and attendee-specific data.
- Add authenticated attendee identity before storing personal agendas.
- Add write operations with explicit confirmation for agenda changes.
- Add timezone-aware conflict detection and calendar export.
- Add rate limits, error handling, logging, and a documented data-retention policy.
- Test prompt injection and ensure answers are grounded in the event data.
