# EventBuddy AI – Intelligent Event Assistant

EventBuddy AI is an n8n-based conversational assistant for event attendees. It helps people discover sessions, learn about speakers, receive session recommendations, and get answers to event logistics questions using natural language.

> **Project status:** MVP workflow starter. The workflow has been exported, but has not been executed against live n8n credentials. The included CSV files contain synthetic demonstration data, not a real event schedule.

## MVP capabilities

- Search event sessions by title, date, time, topic, track, level, room, or speaker.
- Look up speaker profiles, roles, expertise, and biographies.
- Answer event FAQ questions about registration, Wi-Fi, accessibility, and support.
- Maintain short conversational context through n8n's buffer memory.
- Recommend sessions based on the attendee's stated interests and experience level.

Personalized agenda persistence, attendee accounts, calendar synchronization, and organizer analytics are not implemented in this MVP.

## Repository layout

```text
EventBuddy-AI/
├── README.md
├── workflow/
│   └── EventBuddy_AI_n8n_workflow.json
├── data/
│   ├── EventBuddy_Sessions.csv
│   ├── EventBuddy_Speakers.csv
│   └── EventBuddy_FAQs.csv
└── docs/
    └── SETUP.md
```

## Quick start

1. Create a Google spreadsheet with three tabs named exactly `Sessions`, `Speakers`, and `FAQs`.
2. Import the matching CSV from `data/` into each tab, keeping the header row unchanged.
3. In n8n, import `workflow/EventBuddy_AI_n8n_workflow.json`.
4. Configure an OpenAI Chat Model credential on the **OpenAI Chat Model** node.
5. Configure Google Sheets OAuth credentials on **Search Sessions**, **Find Speakers**, and **Event FAQs**.
6. Replace `REPLACE_WITH_GOOGLE_SHEET_ID` in each Google Sheets node with the spreadsheet ID. Confirm each tab name and the Google Sheets operation in your n8n version.
7. Open the Chat Trigger's test chat and try the prompts below.

See [docs/SETUP.md](docs/SETUP.md) for detailed configuration and troubleshooting.

## Example prompts

- “Show beginner-friendly sessions.”
- “What sessions are happening after lunch?”
- “Who is presenting Practical Data Visualization?”
- “What is the speaker's area of expertise?”
- “Where is registration?”
- “Recommend an AI session for someone new to machine learning.”

## Data model

- **Sessions:** session ID, event/date/time, title, description, track, level, speaker, and room.
- **Speakers:** speaker ID, name, role, organization, expertise, biography, and associated session IDs.
- **FAQs:** category, question, and answer.

The sample schedule is dated December 12, 2026 and is deliberately synthetic. Replace it with verified event information before using the assistant for a real event.

## Security and operations

- Never commit API keys, OAuth tokens, credentials exports, or attendee personal data.
- Use n8n's credential store rather than embedding secrets in workflow JSON.
- Review access permissions on the Google spreadsheet and n8n instance.
- The included workflow is inactive by default; test it before deploying a production chat endpoint.

## License

No license is specified yet. Add a license before permitting reuse or redistribution.
