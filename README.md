# Call Transcription & Sentiment Analytics for a Cake Delivery Company

![Project overview — Call analytics](docs/calls-cover.svg)

**Which issue drew the most negative calls this week?** A manager can ask in Telegram and get a breakdown by topic and sentiment. In the case study test, a report on previously processed calls took **under 30 seconds**. Audio transcription runs separately.

[Watch on Loom](https://www.loom.com/share/5abec8dc136b49bb8ac7a2c5f70484c4) · [Screenshot gallery](docs/demo.md) · [Six n8n workflows](workflows) · [Setup guide](workflows/SETUP.md)

## The problem

The team had to listen to recordings and tally complaints by hand. A delivery delay and a cake quality issue need different follow-up, but both can sound like an unhappy customer. Each call therefore gets two labels — how the customer felt and what they discussed.

## One processed call

| Duration | Words | Sentiment | Topic | Transcription | OpenAI | Estimated total |
|---:|---:|---|---|---:|---:|---:|
| 59 s | 117 | Positive | Cake quality | $0.002786 | $0.000085 | $0.002871 |

[View the original calculation](docs/05.png). The workflow estimates cost from audio duration and token usage. Provider invoices may differ.

## How it works

~~~mermaid
flowchart TD
  A[Google Drive MP3] --> B[Google Sheets queue]
  B --> C[AssemblyAI transcription]
  C --> D[GPT-4o mini classification]
  D --> E[Google Sheets metrics]
  D --> F[n8n Data Table]
  F --> G[Date range statistics]
  H[Telegram manager request] --> G
  G --> I[Telegram report]
  J[n8n error trigger] --> K[Sheets error log and Telegram alert]
~~~

| Workflow | Responsibility |
|---|---|
| [01 · Import](workflows/01-import.json) | Watch a Drive folder and register MP3 files in Sheets. |
| [02 · Submit](workflows/02-submit.json) | Submit Ukrainian audio to AssemblyAI with speaker labels and save the job ID. |
| [03 · Analyze](workflows/03-analyze.json) | Check transcription status, classify completed calls and store metrics and reviews. |
| [04 · Statistics](workflows/04-stats.json) | Count positive, neutral and negative calls by category for a processing date range. |
| [05 · Telegram](workflows/05-telegram.json) | Turn a question into a date range, call the statistics tool and summarize the result. |
| [06 · Errors](workflows/06-errors.json) | Log failed executions in Sheets and notify an operator. |

## What the manager sees

![Telegram reporting workflow with an OpenAI agent and call statistics tool](docs/07.png)

The report covers cake quality, delivery quality, customer service, pricing, ordering and other feedback. It highlights the category with the **highest number of negative calls**. A high-volume topic can lead this count even if another topic has a higher negative percentage.

## Try it with a test recording

Follow the [setup guide](workflows/SETUP.md) to connect your own credentials and storage. The exported workflows are inactive. No customer audio or transcripts are included. See the [full gallery](docs/demo.md) for the transcription request, cost calculation and example error alerts.
