# Meeting AI Agent

An n8n workflow that deploys AI agents into live meetings (Google Meet, Zoom, Teams), controlled entirely through Slack. Built for internal ops teams that need real-time AI support during calls — without switching tools or building a UI.

> **Note:** This is a sanitized version of a workflow I built for a client. The production system includes proprietary integrations and is actively maintained — this export has credentials, domain names, and client-specific references removed. Newer versions are not shareable.

---

## The problem it solves

Ops teams run a lot of calls — client onboarding, QA reviews, training sessions, status syncs. Relevant context lives in Notion pages, internal docs, and past meeting notes, but nobody looks it up mid-call. After the call, summaries are written manually, key questions go unanswered, and decisions aren't recorded.

This workflow puts an AI agent inside the meeting that:
- Listens to everything in real time
- Retrieves relevant context from a knowledge base when triggered
- Responds in Slack or speaks directly into the call via TTS
- Saves a structured transcript automatically

No new interface. The team controls it from Slack, where they already work.

---

## How it works

```mermaid
flowchart TD
    A[Slack Command] -->|/join meeting_url| B[Recall.ai Bot]
    B -->|joins Google Meet / Zoom / Teams| C[Live Meeting]
    C -->|AssemblyAI streaming transcript| D[n8n Webhook]
    D --> E[Transcript Parser]
    E --> F[(Supabase — transcript store)]
    E --> G{Agent Name\nMentioned?}
    G -->|yes| H[Route to Agent]
    G -->|no| F
    H --> I[RAG Retrieval\nSupabase pgvector]
    H --> J[(PostgreSQL\nChat Memory)]
    I --> K[LLM — Gemini]
    J --> K
    K -->|/reply command| L[Slack Message]
    K -->|/ask_meeting command| M[ElevenLabs TTS]
    M -->|audio injection| C

    N[Slack Command] -->|/summary_meeting| O[Aggregate Transcript]
    O --> P[LLM Summarizer]
    P --> L

    Q[Schedule — daily] -->|/sync_memory| R[Embed Articles]
    R --> I
```

---

## Slack commands

| Command | What it does |
|---|---|
| `/join [meeting_url]` | Sends the bot into a live Google Meet, Zoom, or Teams call |
| `/reply [agent] [message]` | Ask a specific agent a question; response posts to Slack |
| `/ask_meeting [id]` | Agent speaks the response as TTS audio inside the meeting |
| `/summary_meeting [id]` | Generates a structured summary of the meeting so far |
| `/sync_memory` | Re-embeds all knowledge base articles (also runs on a daily schedule) |
| `/names` | Lists all configured agents |
| `/help` | Shows available commands |

---

## Architecture

```
Slack (control plane)
  │
  └── Webhook trigger → command parser → router
        │
        ├── /join      → clean URL → Recall.ai API → deploy bot
        │                                            ↓
        │               AssemblyAI streaming ← bot in meeting
        │                      ↓
        │               n8n webhook (secured with rotating token)
        │                      ↓
        │               parse words → build sentence → extract participant
        │                      ↓
        │               save to Supabase (transcripts table)
        │                      ↓
        │               check for agent name mention → route to agent pipeline
        │
        ├── /reply      → fetch transcript context → RAG retrieval → LLM → Slack post
        ├── /ask_meeting → same pipeline → ElevenLabs TTS → Recall.ai audio inject
        └── /summary_meeting → aggregate transcript → LLM summarizer → Slack post

Agent pipeline (per agent)
  ├── Persona system prompt (role, tone, response format, anti-loop rules)
  ├── RAG: query Supabase pgvector with Ollama embeddings
  ├── PostgreSQL chat memory (scoped per session)
  └── LLM call → format → output
```

---

## Stack

| Component | Tool |
|---|---|
| Workflow orchestration | n8n (self-hosted) |
| Meeting bot | [Recall.ai](https://recall.ai) |
| Live transcription | AssemblyAI v3 streaming (via Recall.ai) |
| LLM | Google Gemini |
| Embeddings | Ollama (`nomic-embed-text`) |
| Vector store | Supabase (pgvector) |
| Chat memory | PostgreSQL |
| TTS | ElevenLabs / Google Gemini TTS |
| Control plane | Slack |
| Error alerts | Discord webhook |
| Audio storage | Google Drive |

---

## Security

Webhook endpoints are protected with a rotating secret token validated on every inbound request. Mismatched tokens immediately stop execution before any data is processed. Credential references in the workflow are placeholders — no keys are stored in this repo.

---

## Key design decisions

**Recall.ai for meeting access** — one API handles Google Meet, Zoom, and Teams. No platform-specific SDKs, no browser automation, no maintenance when meeting platforms update their UIs.

**Slack as the only control surface** — no UI to build or maintain. The team already lives in Slack; commands land where they work. The bot also posts errors and status updates back to the same channel.

**Named agent routing** — mentioning an agent's name in the live transcript triggers that agent's pipeline. Multiple agents can be active in the same meeting simultaneously, each with a different persona, knowledge base, and response style.

**Dual output modes** — the agent can respond to Slack (async, visible to the team) or inject TTS audio directly into the meeting (synchronous, audible to all participants on the call). Which mode fires depends on the command used.

**RAG over a curated knowledge base** — articles are embedded on ingest and re-synced daily. Agents don't rely on general LLM knowledge; every response is grounded in what's actually in the knowledge base. Responses include article references on request.

**Anti-loop system prompt protocol** — each agent's system prompt includes an explicit similarity check before generating. If the new response would start with the same phrase as the previous one, the agent must discard it and choose a different argument angle. Prevents repetitive behavior in long meetings.

**Persistent conversation memory** — PostgreSQL-backed chat memory scoped per meeting session. The agent remembers what it already said and can be asked follow-up questions without losing context.

---

## Extending this

The architecture is LLM-agnostic and platform-agnostic. Straightforward extensions include:

- **Swap Gemini for Claude** — replace the LLM node with an Anthropic API call; the agent pipeline is otherwise unchanged
- **Post summaries to ClickUp / Notion** — add a node after the summarizer to create a task or page automatically
- **Trigger on Aircall events** — replace the Recall.ai trigger with Aircall webhooks to process phone call transcripts through the same pipeline
- **HubSpot enrichment** — after a meeting ends, pull CRM context for participants and inject it into the RAG context window before the summary runs
- **QA scoring** — add a scoring node after the transcript aggregation step; score calls against a rubric and post results to a dashboard

---

## Setup

1. Import `workflow.json` into your n8n instance
2. Configure credentials for: Slack, Recall.ai, Supabase, Google Gemini, ElevenLabs, Ollama
3. Set your Slack channel ID and n8n webhook domain in the flagged nodes (sticky notes mark each one)
4. Create the required Supabase tables: `transcripts`, `articles`, `knowledge_base` (pgvector)
5. Deploy and invite the bot to your Slack channel
6. Run `@bot /join [meeting_url]` to send it into a live call

---

## Limitations of this export

- Credential placeholders need to be replaced with your own keys
- Agent persona prompts are present but generic — production prompts are proprietary
- The visual avatar (webpage rendered as bot camera feed) requires a separately hosted page
- Audio output nodes are included but disabled by default
- The `Embedding Calculator` sub-workflow referenced in the sync step is not included in this export
