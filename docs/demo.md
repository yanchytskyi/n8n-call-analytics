# From MP3 to a Telegram report

[Project overview](../README.md) · [Setup](../workflows/SETUP.md) · [Watch on Loom](https://www.loom.com/share/5abec8dc136b49bb8ac7a2c5f70484c4)

These screenshots come from the case study. Recording links, job identifiers and execution details are masked. The final three images show a simulated failure.

## 1. Capture a call

Drive detects a new file. Only MP3 files enter the Calls sheet.

![Capture a call](01.png)

## 2. Queue a transcription

The scheduled workflow marks a row as Processing before it submits the recording.

![Queue a transcription](02.png)

## 3. Track the job

AssemblyAI returns a job ID. The next workflow uses it to retrieve the transcript.

![Track the job](03.png)

## 4. Classify the transcript

The completion check gates the sentiment and category prompt.

![Classify the transcript](04.png)

## 5. Estimate cost per call

This 59-second sample contains 117 words. The estimated transcription and model costs add up to $0.002871.

![Estimate cost per call](05.png)

## 6. Count reviews by date

The statistics tool reads stored reviews and counts sentiment by category.

![Count reviews by date](06.png)

## 7. Answer a manager in Telegram

The bot handles /start separately from reporting questions.

![Answer a manager in Telegram](07.png)

## 8. Pass a date range

The agent supplies startDate and endDate to the statistics workflow.

![Pass a date range](08.png)

## 9. Route failures

The error workflow writes to Sheets and alerts a Telegram chat.

![Route failures](09.png)

## 10. Format an example failure

The formatter extracts the workflow, failing node, error and execution details.

![Format an example failure](10.png)

## 11. Keep an error log

A sample row shows what an operator can look up later.

![Keep an error log](11.png)

## 12. Notify the operator

The alert includes the failing step and a link to the execution.

![Notify the operator](12.png)
