# email-assistant

A Gmail assistant that sends email summaries to Telegram and lets you ask questions about your mailbox. It uses Flask, Gmail IMAP, Gemini on Vertex AI, and LangGraph for conversation and tool calling.

- Poll recent inbox mail and receive a separate summary for each new message, including key points, actions, and deadlines.
- Search All Mail using Gmail search syntax, ask follow-up questions, or reply to a summary to discuss that email.
- Request the complete email text or compose and revise an email draft preview.
- Optionally search indexed email by meaning using Postgres and pgvector.

The bot reads mail without marking it as read. It cannot send, delete, or modify Gmail messages, and draft previews are not saved to Gmail. Only the configured Telegram chat can use the conversational agent.

## Prerequisites

- **Python 3.12**, matching the Docker image and CI environment.
- **Gmail IMAP access** and a [Google app password](https://myaccount.google.com/apppasswords) for the account. Mailbox questions and backfills require the All Mail folder to be available over IMAP.
- **A Telegram bot** created with [@BotFather](https://t.me/BotFather), its bot token, and your chat ID. Send the bot a message, then inspect `https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/getUpdates` to find the ID before registering a webhook.
- **A Google Cloud project** with Vertex AI enabled and credentials authorized to use it. The code uses `gemini-2.5-flash` for summaries, chat, and drafting, and `gemini-embedding-001` for semantic search.
- **Optional: Postgres with pgvector** for persistent chat memory and the semantic search index. Basic Gmail search and draft previews also work without a database.

## Local setup

Run commands from the repository root so `.env` and local state are found consistently.

### 1. Install dependencies

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

On macOS or Linux, activate the environment with `source venv/bin/activate` instead.

### 2. Configure credentials and environment

Create `.env` in the repository root and replace the example values:

```dotenv
GMAIL_IMAP_USER=you@gmail.com
GMAIL_APP_PASSWORD=your-google-app-password
TELEGRAM_BOT_TOKEN=your-botfather-token
TELEGRAM_CHAT_ID=your-chat-id
POLL_TOKEN=replace-with-a-random-secret
TELEGRAM_WEBHOOK_SECRET=replace-with-another-random-secret
GOOGLE_CLOUD_PROJECT=your-project-id
GOOGLE_CLOUD_LOCATION=us-central1
GOOGLE_APPLICATION_CREDENTIALS=service-account.json

# Optional: persistent chat memory and semantic search
# DATABASE_URL=postgresql://user:password@host:5432/dbname

# Optional: delivery tracking and Telegram reply mapping (default: state.db)
# STATE_DB=state.db
```

For local service-account authentication, place your credential JSON at `service-account.json`. The `GOOGLE_APPLICATION_CREDENTIALS` setting above tells the Google client where to load it; naming the file alone does not configure authentication. If you already use Application Default Credentials, omit that setting. On Cloud Run, use the runtime service account with the required Vertex AI permissions.

Keep `.env` and credential JSON files private and out of Git. Both example filenames are gitignored. Configure secrets separately in a deployed environment; the Docker build excludes these files.

### 3. Start the server

```powershell
python server.py
```

The development server listens on port 8080. Open `http://localhost:8080/` to check that it responds. To chat directly with the agent in a terminal using real Gmail and Gemini, run `python agent.py` instead; Telegram and a public webhook are not needed for this mode.

### 4. Trigger a poll

In another terminal, send a **POST** request with the configured `POLL_TOKEN`:

```powershell
curl.exe -X POST "http://localhost:8080/poll?token=<POLL_TOKEN>"
```

On macOS or Linux, use `curl` in place of `curl.exe`. Opening the poll URL in a browser sends GET and does not trigger a poll.

The service has no built-in polling schedule. Configure a scheduler to POST to the deployed `/poll` endpoint at your desired interval.

## First-run behavior and delivery tracking

Polling checks the last three days of **INBOX**, including both read and unread messages. It deduplicates deliveries using Gmail's permanent message IDs stored in SQLite.

On the first poll that finds recent inbox messages, the service records them as a baseline and sends no summaries. It creates `baseline_established_v2` in the working directory. If the inbox has no matching messages, the baseline is deferred until a later poll finds some. After the baseline, newly discovered messages within the polling window are summarized and sent.

Removing the baseline file makes the next nonempty poll establish a fresh baseline; it does not replay the backlog. Mail older than the polling window is not sent by `/poll`, though it can still be searched through All Mail.

Delivery tracking and Telegram message-to-email mappings live in `STATE_DB` (default `state.db`). The baseline file is separate. Preserve both for consistent behavior across restarts. Cloud Run's local filesystem is ephemeral: Postgres chat memory does not make these local files durable, so cold starts or new instances can lose delivery and reply context.

## Chatting with your email

Once the Telegram webhook is registered, try:

- "What did John ask me to do?"
- "Summarize emails from John this month."
- Reply to a summary with "full" or "When is the meeting?"
- "What was the previous email about?" followed by "What's the deadline in it?"

The agent searches All Mail, including archived mail, and can retrieve an email's body for details. Complete-email requests return the extracted text directly rather than asking Gemini to rewrite it; this does not include attachment downloads or the original HTML layout. Long conversational replies are split into Telegram-sized messages.

With `DATABASE_URL`, LangGraph stores chat checkpoints in Postgres. Otherwise, conversation memory lives in the server process and is lost on restart. Each model call uses at most the last 20 user turns. Turns older than two days are removed from active conversation state when the next message arrives; this is not a scheduled database-retention policy.

### Draft previews

Ask "Draft an email to John saying I'll send it tomorrow," reply to a summary with "Draft a reply saying I'll send it tomorrow," or follow up with "Make it more formal."

The bot returns a plain-text preview with To, Subject, and Body fields, labeled "preview only - not sent." A recipient name is enough; the agent is instructed not to invent an email address. It asks for missing recipient or message details. Drafts stay in the conversation and are neither sent nor saved to Gmail.

### Register the Telegram webhook

Telegram needs a publicly reachable HTTPS server; it cannot call your local `localhost` address. After deployment, register the webhook using the same token and secret configured on the server:

```powershell
curl.exe -X POST "https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/setWebhook" --data-urlencode "url=https://<your-deployed-host>/telegram-webhook" --data-urlencode "secret_token=<TELEGRAM_WEBHOOK_SECRET>"
```

Repeat registration if the deployed URL or secret changes. The server verifies Telegram's `X-Telegram-Bot-Api-Secret-Token` header and ignores messages from chats other than `TELEGRAM_CHAT_ID`.

## Optional semantic search and backfill

Set `DATABASE_URL` before starting the process to enable the `semantic_search` tool and indexing after successful poll deliveries. The same database holds both conversation checkpoints and the email index. It must support pgvector, and the application needs permission to create its checkpoint tables, the vector extension, and the `email_chunks` table and indexes.

Semantic search combines vector similarity and Postgres full-text results. It covers only indexed mail; Gmail keyword search remains available for mail outside the index. Newly delivered poll messages are indexed automatically, but the initial baseline is not. Indexing errors are handled separately and do not undo a successful Telegram delivery.

To index past All Mail:

```powershell
python backfill_index.py --months 6
```

The backfill treats each month as 30 days and skips already-indexed message IDs, so it can resume after an interruption. It fetches up to the first 200 KB of each raw message and indexes extracted text, with quoted history and signatures stripped where recognized. It does not index attachment contents. Backfilling calls the embedding model and consumes its quota.

The index stores stripped email text, headers, and embeddings in Postgres indefinitely. Chat-history expiry does not purge it, and it does not automatically remove mail deleted from Gmail. Manage database access and retention accordingly.

## HTTP endpoints

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/` | Returns `Email summarizer is running`; does not check upstream dependencies. |
| POST | `/poll?token=<POLL_TOKEN>` | Checks recent inbox mail, sends summaries, and optionally indexes delivered mail. Invalid token: 403. An overlapping poll in the same process: 409. |
| POST | `/telegram-webhook` | Handles text from the configured chat after verifying the secret header. Invalid secret: 403. Other chats and non-text updates are ignored with 200. |

`/poll` handles failures per email, so an `OK` response does not mean every email was delivered or indexed. Check server logs when troubleshooting.

## Deployment

The Dockerfile uses Python 3.12, runs as a non-root user, and starts one Gunicorn worker on port 8080 with a 120-second timeout. SQLite defaults to `/data/state.db` inside the container; the baseline still lives in the application's working directory.

Supply environment variables and Google credentials at runtime. A scheduler must trigger polling, and the Telegram webhook must point at the deployed HTTPS host. The polling lock is local to one process; adding workers or instances does not provide a shared lock or shared SQLite state.

The GitHub Actions [deployment workflow](.github/workflows/deploy.yml) is manually triggered and deploys to Cloud Run using the `GCP_SA_KEY` repository secret. It currently targets a project and region specified in that file. Review those values for your deployment and configure runtime secrets, service-account permissions, and scheduler/webhook access separately; the workflow does not provision them.

## Checks

CI runs the following scripts on Python 3.12:

```powershell
python test_agent.py
python test_webhook.py
python test_extract_body.py
python test_drafting.py
python state.py
python test_rag.py
```

The agent, webhook, MIME extraction, and drafting checks use mocked external calls. The SQLite self-check uses a temporary database. `test_rag.py` checks retrieval helpers offline and additionally exercises Postgres when `DATABASE_URL` is set, using an `email_chunks_test` table that it drops afterward.

For an isolated offline run, use dummy Vertex project/region settings like CI and leave `DATABASE_URL` unset. The application loads `.env`, so run without a real `.env` or override its database setting with an empty environment value to avoid enabling the database check.

For a live evaluation after backfilling, run `python test_rag.py --live`. This uses real Gmail, Gemini, and the index rather than the offline test path.

## Code map

| File | Responsibility |
| --- | --- |
| [server.py](server.py) | Flask endpoints, Telegram delivery, reply context, and poll orchestration. |
| [gmail.py](gmail.py) | IMAP polling, All Mail search, message retrieval, and MIME text extraction. |
| [summarizer.py](summarizer.py) | Gemini summaries, chat model, draft generation, embeddings, and prompts. |
| [agent.py](agent.py) | LangGraph tool loop, conversation memory, and verbatim email/draft responses. |
| [tools.py](tools.py) | Gmail retrieval and draft-preview tools exposed to the agent. |
| [rag.py](rag.py) | Email text processing, pgvector/full-text indexing, and hybrid search. |
| [backfill_index.py](backfill_index.py) | Resumable indexing of past All Mail. |
| [state.py](state.py) | SQLite delivery deduplication and Telegram message-to-email mappings. |
