# Stock Trading & Analysis Prompts: The Essential Playbook

---

### 01 Getting the Full Picture of the Company
* **Applicability:** When researching a stock for the first time.
* **Prompt:**  
  > "Please give [Stock Name/Ticker] a comprehensive fundamental health check: How does it make money? Is its growth sustainable? Is there any fluff/distortion in its net profit? Can its cash flow keep up?"
* **Response Requirements:**  
  First, provide a one-sentence characterization/definition of the company. Next, list the two most compelling strengths/tailwinds, followed by the two most critical risks/concerns to watch out for. Cite sources and timestamps for all data points; if certain information cannot be verified, state so explicitly.
* **Tip:** Having the AI explicitly distinguish between *verified historical performance* and *unverified future expectations* will yield much more reliable insights.

---

### 02 Gauging Price & Valuation (Cheap vs. Expensive)
* **Applicability:** When looking to establish a position at a favorable entry point.
* **Prompt:**  
  > "Is [Stock Name/Ticker] currently expensive? Select an appropriate valuation metric suited to its industry, and compare it against both its own historical levels and its industry peers."
* **Response Requirements:**  
  Provide a definitive preliminary verdict first (undervalued / fairly valued / overvalued). Follow up with the core rationale supporting this judgment and detail the conditions under which this conclusion would no longer hold. Note the effective date of the share price and the data sources used.
* **Tip:** Look at growth metrics for tech stocks and PB for banks/insurance—never use a single metric across every sector.

---

### 03 Should I Chase the Rally?
* **Applicability:** When tempted by a surging stock price.
* **Prompt:**  
  > "[Stock Name/Ticker] has gained significantly recently, and I plan to hold it for [Time Horizon]. Based on price action, trading volume, and recent announcements, please determine whether this rally is driven by fundamentals or market sentiment."
* **Response Requirements:**  
  List the reasons for "getting in right now" versus "waiting for a pullback" separately. Provide specific confirmation signals (bullish validation) and invalidation signals (bearish warning flags). Note the exact timestamp of market data used; if any information is incomplete, ask me to provide it.
* **Tip:** Having the AI provide both a "confirmation signal" and an "invalidation signal" is far more actionable than receiving a single, one-sided verdict.

---

### 04 Should I Buy the Dip?
* **Applicability:** When trapped in a pullback or experiencing unrealized losses.
* **Prompt:**  
  > "I hold [Stock Name/Ticker], which accounts for approximately [Percentage]% of my total portfolio, and it has been dropping recently. Please evaluate whether its earnings expectations, cash position, or valuation multiples have deteriorated, and clarify whether the drop is caused by broader market drag or company-specific issues."
* **Response Requirements:**  
  List the conditions suitable for averaging down (adding to the position) along with non-negotiable stop/cut-off signals. Highlight portfolio concentration risks—do not claim a stock is 'cheap' simply because it fell below my original cost basis.
* **Tip:** Before buying the dip, always ask: *"Has the core investment thesis changed?"* If the thesis is broken, no discount makes it a bargain.

---

### 05 When to Take Profits (Lock in Gains)
* **Applicability:** When wrestling with whether to stay or exit after seeing unrealized gains.
* **Prompt:**  
  > "I am currently up [Percentage/Gain Amount]% on [Stock Name/Ticker]. My initial thesis for buying was [Thesis/Reason], and my original plan was to hold until [Timeframe/Date]. Please help me conduct a post-investment review."
* **Response Requirements:**  
  Evaluate whether the original thesis has played out, whether the current valuation already prices in future growth, and whether any new risks have surfaced. Provide clear justifications for three distinct scenarios: holding, taking partial profits, and liquidating the entire position—do not base the recommendation solely on how much money was made.
* **Tip:** Base profit-taking on whether the fundamental thesis remains valid, not on the size of your paper gains.

---

### 06 Choosing Between Two Stocks
* **Applicability:** When capital is limited and you need to pick one over the other.
* **Prompt:**  
  > "Please compare [Stock A] and [Stock B]. Using the same reporting period and normalized (like-for-like) metrics, evaluate them side-by-side across growth quality, profitability, cash flow, economic moat, and valuation. Explain the primary drivers behind their price difference."
* **Response Requirements:**  
  Create a clear summary table highlighting the respective strengths and weaknesses of each, and outline under what specific conditions to choose A versus B. Explicitly flag any areas where the accounting or reporting standards diverge.
* **Tip:** Always enforce matching reporting periods and consistent accounting criteria—differing data scopes will inevitably lead to distorted conclusions.

---

### 07 How Much Fluff Is in the Financials?
* **Applicability:** Quick risk-screening during earnings season.
* **Prompt:**  
  > "I have uploaded the [Earnings Report / Performance Announcement]. Please evaluate the true quality of this report card: Was the profit generated by the core business or propped up by one-off gains? Do the cash flows match the reported profits? Is there an abnormal buildup in accounts receivable or inventory?"
* **Response Requirements:**  
  Summarize genuine bright spots, easily overlooked red flags/issues, and forward-looking verification indicators to monitor closely. Cite the exact page numbers from the original source document.
* **Tip:** Attractive reported earnings accompanied by poor operating cash flow is the most common "earnings trap."

---

### 08 Is the News Real or Rumor?
* **Applicability:** Fact-checking when seeing rumors or market chatter.
* **Prompt:**  
  > "Please help me verify this piece of news regarding [Stock Name/Ticker]: [News / Link]. First, distinguish which details are confirmed facts versus what is merely market speculation or rumor."
* **Response Requirements:**  
  If verified, analyze how it will impact revenue, earnings, or valuation, and roughly how long it will take to materialize. Evaluate pre- and post-announcement price action to determine whether the news has already been priced in. Cite all sources, and do not equate good news directly with a price increase.
* **Tip:** Only news that hasn't already been priced in carries real information value; a heavily anticipated positive catalyst that has already run up can often become a risk.
