# 📄 AI Sales Proposal Generator (RAG + Zoho CRM)

An n8n system that writes a personalised commercial proposal for a Zoho CRM lead automatically. It grounds the text in real past cases and objection-handling answers (RAG), and sends it to the client only after a manager approves it in Telegram.

## Problem

Writing proposals by hand takes managers a lot of time. They copy old documents, forget relevant success stories, and the quality depends on who writes it.

## Solution

```mermaid
flowchart LR
    Z[Zoho CRM<br/>button / workflow rule] --> W[Webhook<br/>lead_id]
    W --> L[Get lead from Zoho]
    L --> Q1[Qdrant: similar cases]
    L --> Q2[Qdrant: likely objections]
    Q1 & Q2 --> AI[LLM writes proposal]
    AI --> D[Google Doc]
    D --> T{Telegram:<br/>manager approves?}
    T -- ✅ --> P[Export PDF] --> G[Gmail to client] --> S[Zoho: status = sent]
    T -- ❌ --> R[Keep doc for manual edit]
```

The repository contains two workflows:

| File | Purpose |
|---|---|
| `workflow.json` | Main flow: lead → RAG search → proposal → Google Doc → Telegram approval → PDF + Gmail → Zoho status |
| `rag-ingestion.json` | Loads the *Cases* and *Objections* tables from Google Sheets into two Qdrant collections (manual run or on a schedule) |

## Technical highlights

- **RAG on two collections**: similar client cases and typical objections are retrieved separately, then merged into one context
- **Human-in-the-loop**: a Telegram bot with ✅ / ❌ inline buttons, so nothing reaches the client without approval
- **Bonus — objection coach**: a manager can send a client objection to the same bot and get a suggested answer based on the objections knowledge base
- Full document cycle: Google Docs → PDF via Google Drive → Gmail attachment → link and status written back to Zoho
- The ingestion workflow clears each collection before loading, so there are no duplicate vectors

## Tech stack

n8n · Zoho CRM · Qdrant (vector DB) · OpenAI embeddings and chat model · Google Sheets / Docs / Drive · Gmail · Telegram Bot

## How to use

1. Import both JSON files into n8n
2. Create credentials: Zoho CRM OAuth2, Qdrant, OpenAI, Google (Sheets, Docs, Drive, Gmail), Telegram
3. Run `rag-ingestion.json` once to fill Qdrant (set your Google Sheet ID and Qdrant URL)
4. In Zoho CRM, add a button or workflow rule that POSTs `{"lead_id": "..."}` to `/webhook/kp-generate`
5. Set the Telegram chat ID and the Google Drive folder for proposals

> All API keys, IDs and personal data in this export have been replaced with placeholders (`YOUR_VALUE`, `YOUR_ID`).

---

Built by [Hryhorii Hutkovskyi](https://github.com/hutkovskyi-ai) · AI Automation Specialist
