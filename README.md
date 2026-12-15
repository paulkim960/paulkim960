## Digital asset research and AI

I write about Bitcoin markets and liquidity on Korean exchanges. I also build tools that help researchers check numbers, publish reports in two languages, and track how the press covers their work.

### Six projects to try

<table>
<tr>
<td width="50%" valign="top">
  <strong><a href="https://github.com/paulkim960/ai-document-review">AI Document Review</a></strong><br><br>
  <a href="https://paulkim960.github.io/ai-document-review/"><img src="docs/clause-review.jpg" width="480" alt="Fee, payment term and permission changes highlighted across two drafts."></a><br>
  <a href="https://paulkim960.github.io/ai-document-review/">Check a quote</a> · Compare five revised clauses and see what happens when a fee is misquoted.
</td>
<td width="50%" valign="top">
  <strong><a href="https://github.com/paulkim960/ai-research-pipeline">AI Research Pipeline</a></strong><br><br>
  <a href="https://paulkim960.github.io/ai-research-pipeline/"><img src="docs/briefing.jpg" width="480" alt="Four fictional feeds narrow from 12 headlines to three stories."></a><br>
  <a href="https://paulkim960.github.io/ai-research-pipeline/">Build a Korean brief</a> · Adjust the score and publisher limit to recover a story that missed the cut.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <strong><a href="https://github.com/paulkim960/ai-research-analyst">AI Research Analyst</a></strong><br><br>
  <a href="https://paulkim960.github.io/ai-research-analyst/?q=q03"><img src="docs/price-chart.jpg" width="480" alt="A January 12 lookup highlights the Bitcoin price at $42,817.43."></a><br>
  <a href="https://paulkim960.github.io/ai-research-analyst/?q=q03">Compare two runs</a> · On 12 Bitcoin questions, a local model passed 4 checks directly and 10 with Python tools.
</td>
<td width="50%" valign="top">
  <strong><a href="https://github.com/paulkim960/bitcoin-treasury-dashboard">Bitcoin Treasury Dashboard</a></strong><br><br>
  <a href="https://paulkim960.github.io/bitcoin-treasury-dashboard/"><img src="docs/treasury.jpg" width="480" alt="Three fictional companies’ equity values relative to their Bitcoin holdings."></a><br>
  <a href="https://paulkim960.github.io/bitcoin-treasury-dashboard/">Change the assumptions</a> · Move the Bitcoin price, exchange rate and share count to see when equity and BTC values match.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <strong><a href="https://github.com/paulkim960/coverage-review-queue">Coverage Review Queue</a></strong><br><br>
  <a href="https://paulkim960.github.io/coverage-review-queue/"><img src="docs/press-desk.jpg" width="480" alt="The same nine clips yield six, eight or seven placements."></a><br>
  <a href="https://paulkim960.github.io/coverage-review-queue/">Review nine clips</a> · Decide which updates and reprints count as separate placements.
</td>
<td width="50%" valign="top">
  <strong><a href="https://github.com/paulkim960/research-data-checks">Research Data Checks</a></strong><br><br>
  <a href="https://paulkim960.github.io/research-data-checks/"><img src="docs/check-log.jpg" width="480" alt="The CSV checker reports four issues in one file and none in the other."></a><br>
  <a href="https://paulkim960.github.io/research-data-checks/">Inspect the report</a> · Trace the missing minus sign that turns a $300,000 outflow into an inflow.
</td>
</tr>
</table>

<sub>Bitcoin price chart from [Coin Metrics](https://github.com/paulkim960/ai-research-analyst#data-credit) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)</sub>

<details>
<summary>Why did the model still miss two Bitcoin questions?</summary>

It returned the date of the price peak when asked for the price on the last day. It also confused a transaction count with ETF flows. Both mistakes are visible in the saved runs.

[Inspect the date error](https://paulkim960.github.io/ai-research-analyst/?q=q09) · [Inspect the ETF error](https://paulkim960.github.io/ai-research-analyst/?q=q10) · [Reproduce the results](https://github.com/paulkim960/ai-research-analyst#replay-offline)

</details>

### Case studies

I define the review criteria and use AI coding tools to implement and test them. These examples use public or fictional material. Internal systems and data stay private.

- [Enterprise AI automation](https://github.com/paulkim960/paulkim960/blob/main/cases/enterprise-ai-automation.md) · When should an AI suggestion require approval?
- [Research publishing](https://github.com/paulkim960/paulkim960/blob/main/cases/research-publishing-platform.md) · What can go wrong when a translation preserves every number?
- [Research pipeline](https://github.com/paulkim960/paulkim960/blob/main/cases/research-pipeline.md) · How do I check a claim before it enters a briefing?
- [Media intelligence](https://github.com/paulkim960/paulkim960/blob/main/cases/media-intelligence.md) · When are two matching headlines separate placements?

### Selected writing at Bitplanet Research Lab

- [What drove the Bitcoin sell-off?](https://research.bit-planet.kr/en/r/bitcoin-buying-support-gave-way-20261209) · December 2026
- [Liquidity and trading costs on Korean exchanges](https://research.bit-planet.kr/en/r/korean-exchange-liquidity-lp-20261014) · October 2026
- [AI Data Center Map of Korea](https://research.bit-planet.kr/en/r/ai-data-center-map-korea-20260917) · [한국 AI 데이터센터 지도](https://research.bit-planet.kr/r/ai-data-center-map-korea-20260917) · September 2026

**Tools** · Python, JavaScript, llama.cpp, GitHub Pages

**Connect** · [LinkedIn](https://www.linkedin.com/in/twk8910/)
