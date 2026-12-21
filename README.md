# Call transcription and sentiment analytics

Six n8n workflows turn recorded customer calls into searchable feedback and Telegram reports for a cake delivery company.

[Watch the video walkthrough on Loom](https://www.loom.com/share/5abec8dc136b49bb8ac7a2c5f70484c4)

**Tools** · n8n · AssemblyAI · OpenAI · Google Drive · Google Sheets · Telegram Bot API

## Workflow overview

```mermaid
flowchart LR
  A[Google Drive] --> B[AssemblyAI transcription]
  B --> C[OpenAI sentiment and category]
  C --> D[Google Sheets] --> E[Aggregate by period]
  E --> F[Telegram report]
```

## How it works

1. **Process recordings.** Import calls from Google Drive and send the audio to AssemblyAI for transcription.
2. **Classify feedback.** OpenAI assigns a sentiment and topic to each transcript. Google Sheets holds the results for reporting.
3. **Answer reporting questions.** The Telegram bot can summarize a selected period, including the number of negative calls and the category with the highest negative rate. A separate workflow handles errors.

## Results and limitations

The case study reports that a Telegram summary took under 30 seconds in testing. This measures report generation, not audio transcription. The team can use the summary to decide which complaint category to investigate first.

---

This repository documents the project through a case study and video. It contains no importable n8n workflow files.
