# Research pipeline

I work on automating the first pass through research sources. That includes collecting news, grouping repeated stories and preparing short summaries. A useful briefing lets the reader trace a claim back to its source and see when the evidence runs out.

The [headline selection demo](https://paulkim960.github.io/ai-research-pipeline/) shows a different failure earlier in the process. A story about power delays at an AI campus misses the briefing. Lower the minimum score to 55 and allow two stories per publisher to see it appear in the Korean edition.

## The right number in the wrong column

In my [public Bitcoin experiment](https://paulkim960.github.io/ai-research-analyst/?q=q10), I asked for net ETF inflows on January 12, 2024. The [source table](https://github.com/paulkim960/ai-research-analyst/blob/main/source.json) covers only Bitcoin prices and transaction counts. The appropriate response is to withhold the figure.

The model chose the transaction lookup. Python correctly returned 367,870 transactions. Reporting this as a dollar flow would change both the unit and the meaning of the observation. The reference check rejected the answer before the model selected facts for the briefing.

| Stage | What the public experiment checks |
| --- | --- |
| Ingest | The snapshot contains one BTC observation per UTC day in the selected period. |
| Query | The model chooses an operation. Python records the result and its source date. |
| Verify | A separately specified reference checks the expected value and date, or requires an abstention. |
| Summarize | The model orders verified observations. Each sentence links to the question behind it. |

The 12 questions have predefined checks. For a new research question, a reviewer still has to identify the correct source, unit and comparison period. The experiment runs independently of the news workflow.

[Review the code and both runs](https://github.com/paulkim960/ai-research-analyst) · [Back to profile](https://github.com/paulkim960)
