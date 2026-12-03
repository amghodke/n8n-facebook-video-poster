# n8n Facebook Video Poster

Automated daily video publishing to a Facebook Page using a self-hosted
[n8n](https://n8n.io) workflow, a Google Sheet as the content queue, and
Google Drive as video storage.

> Built as a portfolio project by Amitkumar Ghodke (iOS Software Lead).

## What it does

Every day at a fixed time (IST), the workflow picks the next pending video from
a Google Sheet queue, downloads it from Google Drive, publishes it to a
Facebook Page through the Graph API, and writes the result back to the sheet.

## Architecture

```mermaid
flowchart LR
    A[Schedule Trigger<br/>daily, IST] --> B[Google Sheets<br/>read next pending row]
    B --> C[Google Drive<br/>download video]
    C --> D[HTTP Request<br/>POST Graph API /videos]
    D --> E[Google Sheets<br/>update status, date, post id]
    D -. on error .-> F[Error branch<br/>log failure + alert]
```

## Tech stack

- n8n (self-hosted, Community Edition) running locally via `npx`
- Google Sheets + Google Drive (OAuth2 via a Google Cloud project)
- Meta Graph API (Facebook Page video publishing)

## Queue sheet schema

See [docs/sheet-schema.md](docs/sheet-schema.md).

## Setup

1. **Run n8n**
   ```bash
   export GENERIC_TIMEZONE=Asia/Kolkata
   npx n8n
   ```
   Open http://localhost:5678.
2. **Google credentials**: create a Google Cloud project, enable the Sheets and
   Drive APIs, create an OAuth client, and connect it in n8n.
3. **Meta credentials**: create a Meta developer app, get a Page ID and a Page
   access token, and store the token in an n8n credential (never in the workflow
   JSON or this repo).
4. **Create the queue sheet** using the schema in `docs/sheet-schema.md`.
5. **Import the workflow**: n8n > Workflows > Import from File >
   `workflow/facebook-video-poster.json`, then re-select your own credentials,
   Sheet ID and Drive folder.
6. **Test** with one row, then activate the workflow.

## Security notes

- No tokens, IDs or secrets are committed. See `.env.example` for what you need.
- Credentials live in n8n's credential store, not in node parameters.
- Exported workflow JSON is checked for leftover tokens before every commit.

## Roadmap

- [x] Daily scheduled Facebook video post
- [x] Status written back to the sheet
- [ ] Error branch with failure alerts
- [ ] Instagram and YouTube Shorts
- [ ] LinkedIn
- [ ] LLM-generated captions

## Screenshots
![Workflow canvas](docs/workflow-canvas.png)
![Successful run](docs/successful-run.png)
![Telegram error alert](docs/telegram-error-alert.png)
Add screenshots of the workflow canvas and a successful run in `docs/`.
