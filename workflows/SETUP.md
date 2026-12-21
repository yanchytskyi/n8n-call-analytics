# Set up call analytics in n8n

[Overview](../README.md) · [Screenshots](../docs/demo.md)

Import each JSON file as a separate workflow. Keep triggers off until the connections and destinations are set. Use synthetic calls for testing.

## Storage

Create a Google spreadsheet with two tabs. Paste each tab-separated line into A1 of the matching tab.

**Calls**

~~~text
File Name	Recording URL	Status	Transcript ID	Category	Tone	Total Cost (USD)	LLM Cost (USD)	Transcription Cost (USD)	Word Count	Call Duration (sec)	Processed At
~~~

**Errors**

~~~text
Error Time	Workflow Name	Node Name	Error Message	Execution URL	Execution ID
~~~

Create an n8n Data Table with text columns `tone`, `category`, `file_name` and a date/time column `processed_at`. Select it in both 03 and 04. Select your spreadsheet in every Sheets node and refresh the column mappings.

## Connect the workflows

1. **Import** — connect Google Drive and Sheets. Select a dedicated Drive folder and use unique MP3 filenames.
2. **Submit** — configure AssemblyAI Header Auth with the header name `authorization` and your API key in n8n credentials. The download URL must be accessible to AssemblyAI. Use a controlled upload mechanism for private recordings. Keep customer folders private.
3. **Analyze** — reuse AssemblyAI credentials, connect OpenAI and Sheets, and check the language setting in 02 (Ukrainian). Review the pricing constants in Calculate AI Costs & Metrics before using estimates.
4. **Stats** — test with startDate and endDate in YYYY-MM-DD format. The filter uses processing dates, inclusive, with a fixed UTC+02:00 offset. Adjust for local daylight saving rules if needed.
5. **Telegram** — connect a test bot and OpenAI. In Get call stats, select the imported 04 workflow and confirm both date inputs. Restrict incoming chat IDs before using real data.
6. **Errors** — set YOUR_ALERT_CHAT_ID, connect Telegram and Sheets, then select 06 as the error workflow in the settings of 01–05. Restrict access to execution links and error logs.

## Check one call

Enable the intake and polling workflows. Add one short Ukrainian MP3. Check that the Calls row moves from blank to Processing, Transcribing and Done. Verify one matching review in the Data Table. Enable the Telegram trigger, send /start and ask for totals covering that processing date. Compare the reply with the stored review.

Both polling schedules run every two minutes. In 03, a non-completed response routes to Stop and Error. Check the job status before resubmitting audio. For production, separate pending jobs from failed jobs and add a bounded retry policy.
