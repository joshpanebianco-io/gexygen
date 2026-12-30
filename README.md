<p align="center">
  <img src="docs/media/gexygen-icon.png" alt="GEXYGEN logo" width="120" height="120">
</p>

<h1 align="center">GEXYGEN</h1>

<p align="center">
  <strong>A research and trading platform for US equities and index futures.</strong><br>
  Day-trading setups ranked across the whole US market, daily swing plans, long-term research built on company filings<br>
  and a map of where options dealers hedge, with the macro picture beside them.
</p>

<p align="center">
  <a href="#stock-scanner">Scanner</a> ·
  <a href="#swing">Swing</a> ·
  <a href="#investing">Investing</a> ·
  <a href="#gex-dealer-gamma">GEX</a> ·
  <a href="#futures">Futures</a> ·
  <a href="#macro">Macro</a><br>
  <a href="#market-pulse">Market Pulse</a> ·
  <a href="#sectors">Sectors</a> ·
  <a href="#dashboard">Dashboard</a> ·
  <a href="#ask-gexyai">Ask Gexy.AI</a> ·
  <a href="#mobile">Mobile</a> ·
  <a href="#architecture">Architecture</a>
</p>

![The Stock Scanner, ranking the US market's setups for the session](docs/media/scanner.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

## Overview

GEXYGEN is an application for researching and trading US stocks and the index, metal and energy futures around them, on a desktop and [on an iPhone](#mobile). It collects raw data (quotes, intraday bars, option chains, company filings, economic releases and news) and computes every level, signal, score, grade and gamma figure itself. It does not relay another service's signals or ratings.

It is built around four tools, one for each horizon:

| Tool | Horizon | Purpose |
|---|---|---|
| **[Stock&nbsp;Scanner](#stock-scanner)** | Minutes&nbsp;to&nbsp;hours | Finds the US stocks with the highest-probability setups to day trade, ranked for each part of the session |
| **[Swing](#swing)** | Days&nbsp;to&nbsp;a&nbsp;month | Lists the daily pullback and breakout plans open across the 500 most-traded US stocks, each with its entry, stop, target and time limit |
| **[Investing](#investing)** | Months&nbsp;to&nbsp;years | Grades every US stock of $2bn and up against its industry, from the company's own filings, to research long-term positions |
| **[GEX](#gex-dealer-gamma)** | Intraday&nbsp;to&nbsp;weekly | Maps where options dealers must hedge, in futures points, to show where the index, metal and energy futures are likely to stall or accelerate |

Around them sit a desk for each futures contract, [the macro picture](#macro) (the news by story, a calendar of everything scheduled, the economy, and the Fed beside six other central banks), [a cross-asset read of risk appetite](#market-pulse), sector rotation and an AI analyst that answers from the live data.

**Principles**

- **Primary sources first.** Company statements come from SEC filings, and economic figures from the agencies that publish them.
- **Nothing is a black box.** Every score shows its parts, and every grade opens onto the figures behind it.
- **Rules, not guesses.** Investing's explanations are written by fixed rules, not a language model, and every figure the AI analyst quotes is checked against the data.
- **Measured.** Every trading signal is logged with its outcome, so the weights can be tested against the record. A rule that tested no better than chance says so where it is shown.

---

## Stock Scanner

**Purpose: find the US stocks with the highest-probability setups to day trade, every session.** The Scanner runs one rules-based strategy, a break and retest of the day's key levels, across the whole US market at once, and ranks the results so the strongest setups sit at the top.

### The strategy

Every stock carries four reference levels: the previous session's high and low (**PDH / PDL**) and today's pre-market high and low (**PMH / PML**, fixed at the 09:30 ET open). A setup is a break of a level, and the entry is its retest. The side comes from the levels alone: through the highs is a long, through the lows a short. News, volume and relative strength change a setup's score, never its side.

| Signal | Fires when |
|---|---|
| **(L)**&nbsp;Level&nbsp;retest | Price returns to the broken level, within a quarter of the 14-period ATR, and holds |
| **(E)**&nbsp;EMA&nbsp;trigger | After an extended run, price pulls back into the 8/9/10 EMA band and breaks the pullback candle |
| **(V)**&nbsp;VWAP&nbsp;retest | After an extended run, price retests VWAP |
| **◆**&nbsp;Breakout | The level itself breaks |

The charts follow the clock: 3, 5 and 10-minute until 10:00 ET, while price moves fastest, then 5 and 10-minute.

### The setup score

In the session each name is scored from 0 to 100: six parts, less penalties.

| Part | Points | Earned by |
|---|---:|---|
| Entry | 25 | A live retest, pullback or approach, on the right side of VWAP |
| Structure | 30 | Through both levels on its side, an *outside day* (30); through one (12); approaching one (7) |
| Catalyst | 20 | A report, guidance, an FDA readout or a deal (20); an upgrade or downgrade (12); a price-target change (3) |
| Market | 15 | The market's bias on the trade's side (11) and a sector tailwind (4) |
| Relative&nbsp;strength | 10 | The move against SPY, in daily ATRs |
| Relative&nbsp;volume | 8 | Volume against the same time of day on prior sessions; 2&times; earns all 8 |

Penalties of 5 to 15 points apply for a failed break, an entry in the last hour, a day's range already spent, a major release within 30 minutes, an offering or bankruptcy filing against a long, earnings after the close and poor option liquidity. In the session an outside day always ranks above a single-level break, and a name trading below its usual volume cannot enter the top ten.

The score is a heuristic rank, not a probability: it orders setups by the conditions under which a break is more likely to follow through.

### One list, ranked for the hour

| Phase (ET) | The list ranks |
|---|---|
| **Pre-market**<br>04:00&ndash;09:30 | How in play each name is going into the open: its gap and pre-market volume against its usual day, fresh news, and Day 2 or Day 3 follow-through |
| **Session**<br>09:30&ndash;16:00 | Setups, by the setup score. From 09:35 the list rotates each minute: a stronger setup off the list replaces its weakest pick |
| **After&nbsp;hours,&nbsp;overnight**<br>16:00&ndash;04:00 | Movers with a report or a story behind them, and the reports due before the next open |

Only liquid names qualify: a price of $10 or more, a daily range of at least 1.5% of the price and $500m traded on an average day. Names barely traded before the bell, takeover targets pinned under a bid and duplicate share classes are left off.

### Working the list

- **Filters:** Top 10, Long, Short, Has News, Gaps, Outside Day, Inside Day, Day 2/3 and Insiders, plus quick lists: MAG 7, the index funds, 0DTE (names with options expiring that day) and favourites.
- **Column sets:** Overview; Levels, with progress toward each of PDH, PDL, PMH and PML; Options, with implied against realised volatility, IV rank, the expected move, skew, liquidity, put/call flow and a suggested 0.60-delta contract with its risk per contract.
- **Pop-out:** a live chart with the strategy's levels, EMAs, VWAP bands, the expected move and every signal; the score with each part ticked or crossed; the top story; and key facts (next report, peers, short interest, insider trades).
- **Charts:** six of the list's top ten on live charts, side by side.
- **Alerts:** a retest of a level, the 8 EMA or VWAP, or the first close beyond a level, on the charts in play. One setup raises one alert, however many charts print it: in-app, sound and desktop, filtered by signal type and minimum score, with the day's behind the bell in the header.

![A name's pop-out: the chart with the strategy's levels, the setup card and its news](docs/media/scanner-detail.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Swing

**Purpose: find the daily charts worth a closer look for a hold of days to a month.** Swing runs one fixed set of rules over the 500 most-traded US stocks above $6bn, once a session after the close, and lists every plan those rules have open.

### The rules

| Setup | What sets it |
|---|---|
| **Pullback** | Within five days the low touched the lower Bollinger band (20 days, 2 deviations), RSI reached 40 or under in an uptrend and one day traded 1.2&times; its normal volume. The entry is the first up close back inside the band, never against the stock's own trend |
| **Breakout** | The first close outside the bands after their tightest tenth of six months, with the trend, RSI between 55 and 80 and volume 1.5&times; normal |

Shorts are the mirror image. The trend is the stock's own: price against its 200-day average, with the 50-day rising or falling. Every plan is complete the day it is set: in at that close, a stop one to three daily ATRs away, a target at twice that risk, and out after 20 sessions at the latest.

### Working the list

- **Each row** shows the plan (entry, stop, target), the price now, the result so far in units of the risk taken (R), the day it is on out of 20, RSI, volume and trend when it was set, the sector, and the next report, in amber when it falls inside the plan's 20 days.
- **Filters:** All, Long, Short, New and Closed, and a sector menu that narrows any list to one of the eleven.
- **Quick lists:** MAG 7, the S&P 500, the Nasdaq 100 and favourites, with every stock in them, plan or none. A stock with no plan shows the setup it is nearest, how many of the five checks it has, and the next thing it needs with the price that is at.
- **Macro now** sits beside the list as context: the growth-and-inflation regime, the S&P 500 against its 200-day average, the dollar, the 10-year yield, the VIX and the Fed's next decision.

![Swing: every open plan, with its entry, stop, target and result so far](docs/media/swing.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

### A stock's swing chart

A row opens a chart of its own on 4-hour, daily and weekly candles, built for a swing trade rather than the day's:

- **On the chart:** Bollinger bands, shaded more strongly where they squeeze; the 50 and 200 averages; volume against normal; RSI with its divergences marked; and last week's, last month's and the 52-week levels. The plan is drawn from the candle that set it, and past plans stay with how each one ended.
- **The Setup card:** the five checks (trend, bands, RSI, volume, trigger) with the figure behind each, the distance to the stop and the target, the first level above and below, and a warning when a report falls inside the plan's 20 days.

![A stock's swing chart: the bands, RSI and its divergences, and the open plan, beside the five checks that set it](docs/media/swing-detail.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

### How far to trust it

The rules were tested on 1,173 large US stocks from 2008 to 2026, after costs. Set against the same trade in every stock on the same day, no setup did better by more than chance, and the macro backdrop made no difference. The tested record is shown beside the list for that reason. Nothing scores it, it raises no alert and it colours no side: it is a list of charts to study, not signals to follow.

---

## Investing

**Purpose: research long-term positions.** Investing grades every US stock of $2bn and up, about 1,950 names, once a day against its own industry, on the families a long-term investor weighs. Every grade opens onto the figures behind it, and the financial statements come from the company's own SEC filings.

![Investing: every US stock of $2bn and up, graded against its industry, with why it ranks and what could be wrong](docs/media/investing.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

### How a stock is graded

| Family | Weight | Measures |
|---|---:|---|
| Profitability | 30 | Return on invested capital and on equity; gross, operating and free-cash-flow margins |
| Value | 25 | Free-cash-flow yield, P/E, forward P/E, EV/EBITDA, price/sales |
| Growth | 20 | Revenue growth over one and five years; EPS growth; this year's forecast EPS against last year's |
| Strength | 15 | Piotroski F-score, Altman Z-score, debt/equity, current ratio, the year's change in the share count |
| Momentum | 10 | The 12-month return excluding the last month; the 6-month return |
| EPS revisions | 10 | How analysts' estimates are moving, once 60 days of estimates are on record |

- **Against its industry.** Each figure is a percentile within the stock's industry (its sector when the industry has fewer than ten names), so a refiner is judged against refiners, and banks, insurers and REITs on the measures that fit them. A company in the S&P 500 is in the index's own sector for it, here and on every other page.
- **Graded, then scored.** Each family is ranked across all stocks and given a letter, from A+ (top 5%) to F (bottom 5%). The score is the weighted average, from 0 to 100.
- **Shown, never scored:** the dividend's grade (yield, payout, five-year growth, streak), Wall Street's consensus and price target, and the next report.

### The Outlook score

A second number, kept apart from the first: a language model's read of what the figures cannot show. It gives five marks out of ten, each with its reason: partnerships and deals (30%), competitive position (25%), analysts and forecasts (20%), risks (15%) and news (10%). The model is given what the platform holds on the company, from a year of deal headlines to estimates, insider trades and filings, and a reason that rests on its own background knowledge is marked. It is labelled an opinion, it never moves the figures score, and the page says how far to trust it.

### Presets, reasons and warnings

| Preset | Screens for |
|---|---|
| **Compounders** | Profitability in the top fifth, growth and strength in the top 40%, revenue up 8%+ a year over five years, not cyclical |
| **Value** | Value in the top fifth, with profitability in the top 60% and strength in the top half |
| **Growth** | Growth in the top fifth, with profitability in the top 60% |
| **Dividend** | A yield of 2.5%+, a dividend graded B or better and strength in the top half |
| **Momentum** | Momentum in the top 15% and a score of 55+ |

Alongside them: Top 25, quick lists for the MAG 7, the S&P 500, the Nasdaq 100 and a watchlist, size bands ($2bn, $10bn and $50bn and up) and a sector filter.

Each row says **why it ranks** (its two biggest strengths against its industry) and **what could be wrong**, read from the company's ten-year record and its filings:

- **From the record:** `Cyclical`, `Peak earnings?` (a cyclical at the top of its cycle reads cheap, profitable and fast-growing at once), `One-off gain?`, `Dilution`, `Past cash burn`, `Negative equity`, `Thin data` (a stock scored on less than the full set of figures).
- **From the SEC:** `Late filing` (NT 10-K/10-Q), `Restatement` (8-K item 4.02), `Auditor change` (8-K item 4.01).
- **From the market:** a steep six-month fall, weak momentum, a stale analyst target.

Warnings never move the score, but Compounders leaves cyclicals out.

### A stock's page

| Tab | Contents |
|---|---|
| **Overview** | A chart over up to ten years, intraday to monthly; the score and grades; why it ranks; key figures; Wall Street's view; the last and next report; returns against the S&P 500; the latest headlines and SEC filings |
| **Outlook** | The model's five marks with their reasons, what it was given, and how far to trust it |
| **Grades** | How the score adds up, each figure against the industry and against the company's own five-year median |
| **Valuation** | Its value at its own usual multiples; the growth its price implies (a ten-year reverse DCF at a 9% discount rate); forward P/E against the industry; PEG; peers side by side |
| **Financials** | The full income statement, balance sheet and cash flow from SEC XBRL data, annual and quarterly, with dividends, buybacks and share count; CSV export |
| **Earnings** | The last four quarters against estimates, and how the estimates have moved |
| **Ownership** | Insiders' open-market trades (Form 4), institutional holders (13F) and short interest (FINRA) |
| **Notes** | A private investment thesis for each stock, with what has moved since it was written |

Market caps are checked against the share counts filed with the SEC, foreign filers are read in their own reporting currency, and institutional holdings are compared like for like through CUSIP changes and splits.

![A stock's page: Microsoft's Overview, with its grades, why it ranks, key figures and Wall Street's view](docs/media/investing-detail.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

![The Outlook tab: the model's five marks for Microsoft, each with its reason, beside the figures score it never moves](docs/media/investing-outlook.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

The other six tabs, for the same stock:

<table>
  <tr>
    <td align="center"><a href="docs/media/investing-grades.png"><img src="docs/media/investing-grades.png" width="100%" alt="The Grades tab: how Microsoft's score adds up, each figure against its industry"></a><br><sub><b>Grades</b> · <i>click to enlarge</i></sub></td>
    <td align="center"><a href="docs/media/investing-valuation.png"><img src="docs/media/investing-valuation.png" width="100%" alt="The Valuation tab: its value at its own usual multiples, the growth its price assumes, and its peers"></a><br><sub><b>Valuation</b> · <i>click to enlarge</i></sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/media/investing-financials.png"><img src="docs/media/investing-financials.png" width="100%" alt="The Financials tab: ten years of results and the full statements from SEC filings"></a><br><sub><b>Financials</b> · <i>click to enlarge</i></sub></td>
    <td align="center"><a href="docs/media/investing-earnings.png"><img src="docs/media/investing-earnings.png" width="100%" alt="The Earnings tab: the last four quarters against estimates, and where the estimates are heading"></a><br><sub><b>Earnings</b> · <i>click to enlarge</i></sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/media/investing-ownership.png"><img src="docs/media/investing-ownership.png" width="100%" alt="The Ownership tab: insiders' trades, institutional holders and short interest"></a><br><sub><b>Ownership</b> · <i>click to enlarge</i></sub></td>
    <td align="center"><a href="docs/media/investing-notes.png"><img src="docs/media/investing-notes.png" width="100%" alt="The Notes tab: a private investment thesis, and what has moved since it was written"></a><br><sub><b>Notes</b> · <i>click to enlarge</i></sub></td>
  </tr>
</table>

### Portfolio

What you hold, kept like a spreadsheet: type each purchase or import a CSV, and the page works out the rest. Each holding shows its value, weight, gain on cost, dividend yield, next ex-dividend day, next report and both scores. Above the sheet are the allocation by holding and by sector against the S&P 500, a year's performance of today's mix against the index, risk (beta, volatility, the worst fall, the Sharpe ratio) and a year of dividends after US withholding tax. Totals read in US or Australian dollars.

---

## GEX: dealer gamma

**Purpose: show where the index, metal and energy futures are likely to stall, pin or accelerate, from the hedging that options dealers are forced to do.**

### What it is and why it works

Market makers who sell options hedge by trading the underlying, and they must re-hedge as its price moves. An option's **gamma** is how fast that hedge changes. **Gamma exposure (GEX)** adds it up across every open contract: the dollar amount dealers must buy or sell for each 1% move.

That hedging is mechanical. It follows open interest and price, not opinion, so it can be estimated in advance, and near large strikes it is big enough to move the market:

- **Positive gamma.** Dealers hedge against the move: they sell rallies and buy dips. Volatility is damped, ranges hold and price tends to pin near large strikes.
- **Negative gamma.** Dealers hedge with the move: they sell declines and buy rallies. Moves extend and volatility rises.

The regime says how far a move is likely to run, not which way. Positive gamma is not bullish and negative gamma is not bearish, so gamma never votes in any bias or score.

### How GEXYGEN computes it

GEXYGEN's own gamma service rebuilds the book about every 30&ndash;40 seconds.

1. **The chain.** Each future reads the option chain of the fund that tracks it: NQ from QQQ, ES from SPY, gold from GLD, silver from SLV and crude from USO.
2. **Gamma, re-priced.** Each expiry is priced on its own forward, read from put&ndash;call parity, with one volatility smile fitted to its quotes. Puts, and calls ahead of a dividend, carry the right to early exercise, as these options do. The chain is 15 minutes old, so the book is valued at the fund's live price.
3. **Exposure per strike.** For every strike within 5% of price:

   ```
   GEX(K) = Σ sign × Γ(S, K, σ, T) × OI × S²       sign = +1 for calls, −1 for puts
   ```

   This is the dollar amount hedged per 1% move, under the standard assumption that dealers are long the calls and short the puts their customers trade.
4. **Futures points.** Strikes are converted at one held ratio of the future's price to the fund's, which moves only for a dividend, so every level plots directly on the futures chart and stays put while the quotes tick.

| Level | Meaning |
|---|---|
| **Call&nbsp;and&nbsp;put&nbsp;walls** | The three strikes with the most positive net gamma (calls) and the three with the most negative (puts): where hedging is heaviest |
| **Gamma&nbsp;flip** | Where net gamma changes sign: the line between damped and amplified trading |
| **Expected&nbsp;move** | One standard deviation to the chosen expiry, from at-the-money implied volatility |

The book can be read for 0DTE, 1DTE, one week, two weeks, one month or a custom set of expiries. Above the map is a readout of the net GEX, the flip, at-the-money IV, the expected move and the put/call ratio. A switch redraws the map from the day's traded volume in place of open interest, which shows contracts opened today that the overnight settlement has yet to count.

![The Strike Map for NQ: net gamma by strike in futures points, with the walls, the flip and the expected move](docs/media/gex-map.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

### Using it on futures

- **The regime sets the playbook.** Above the flip, in positive gamma, moves tend to revert and stall at the walls. Below it, in negative gamma, breaks tend to follow through and ranges widen.
- **Walls are reaction zones.** A call wall overhead tends to cap a rally and a put wall to cushion a fall. A break through one can run once hedging turns with the move.
- **The expected move frames the day:** a realistic range for targets and stops.
- **Net Drift shows each test as it happens.** It records the session's options trading against price: calls less puts traded since the open, each contract weighted by its gamma. When price reaches a wall, it shows which side has traded heavier since price got there and, once price has stayed out of the wall's zone for ten minutes, whether the wall held or broke. It does not forecast the outcome: replayed over five sessions, the trading at the wall did not tell a hold from a break. A Wall Test view zooms in on each test, and every session is stored.

![Net Drift: price against the call and put walls, and calls less puts traded since the open](docs/media/gex-drift.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Futures

One desk for each contract: **NQ**, **ES**, gold (**GC**), silver (**SIL**) and WTI crude (**CL**).

| Card | Shows |
|---|---|
| **Price** | Last price and change, with the contract's month |
| **Bias** | Side, score and grade, opening onto the weighted factors behind it |
| **Gamma** | The regime, net gamma per 1% move and the distance to the flip |
| **Implied vol** | At-the-money IV and the move it prices to the next expiry's close, in points, ranked against its volatility index over five years |
| **Levels** | Outside day, through PDH or PDL, inside day or back inside |
| **Next release** | The next economic release that moves this contract |

Below them: news that reaches the contract; the Asia, London, pre-market and New York session ranges; volume profiles with the value area and point of control; the gamma levels; and a chart with the session levels, anchored VWAPs, the walls, the flip and the expected move.

- **One contract throughout.** The price, bars, VWAP, ranges, profile and levels are read from the same contract month, so a quarterly roll never sets one contract's level beside another's price. A roll is tagged for a week.
- **Alerts.** A contract reaching a wall, the flip or the previous day's high or low raises one, from 04:00 to 17:00 ET. It marks a place, not a trade: it carries no side.

![The NQ futures desk](docs/media/futures.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Macro

**One place for what moves every market.** Five tabs, from what is happening today to the years behind it:

| Tab | Holds |
|---|---|
| **Overview** | Today: the news by story, what moved the indices, earnings, the next releases, the Fed and a cross-asset board |
| **Calendar** | Everything scheduled, a month or a week at a time |
| **Economy** | 121 series to search and draw over one another, the conditions that matter to stocks, and six economies side by side |
| **Fed&nbsp;&&nbsp;Rates** | The Fed's likely next decision and what it does to each market, and a page for each of seven central banks |
| **Markets** | Fifteen markets read for a longer trade, and what speculators hold in twenty-two |

### Overview: today

- **News wire, by story.** About 45 publisher feeds, deduplicated and graded by impact: High (a released number or a decided event), Medium (officials, policy, deals, supply) and Low. The headlines about one event are one row, with how many outlets carry it, and a click opens the rest. An event of the last five days also shows when it broke and what the S&P 500, oil, gold and the dollar have done since.
- **Index movers.** The stocks driving the Nasdaq 100 and the S&P 500, by contribution.
- **Earnings.** Reports from companies of $50bn and up, bellwethers and names on the Scanner. A second view reads the S&P 500 as one company: its price against the next year's earnings, ranked against every month since 1990; what those earnings pay over a 10-year Treasury; and how each season is going. A third shows which sectors the growth comes from.
- **Economic calendar.** The next two weeks by tier and region. US and Australian releases carry the agency's own published figure. CPI and PCE carry the Cleveland Fed's estimate until they print, and each Treasury auction says how well it was bid against its last six.
- **Rates & Fed Policy.** The Fed's target range, its next decision, the path priced from fed funds futures and live Treasury yields, with the RBA and the other central banks on its other sides.
- **Cross-asset board.** Volatility, rates, global indices, currencies, commodities and risk appetite. The same card turns to [Market Pulse](#market-pulse) and its Backdrop.

![Macro's Overview: the news wire by story, index movers, the S&P 500's own earnings, the calendar, Rates & Fed Policy and the cross-asset board](docs/media/macro.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

### Calendar: everything scheduled

A month or a week on one page, any month to the end of 2027, with the chosen day opened in full beside it.

- **What it holds:** economic releases with what was forecast and what came out; central bank decisions, minutes and the Fed's speakers; Treasury auctions and how each was bid; reports from companies of $50bn and up; market holidays and early closes; options expiries, from the monthly to triple witching and the VIX's own; index rebalances; and the futures' rolls.
- **Filters:** by impact, region and sort of event. High is kept for the top US releases and the major central banks' rate decisions. *Mine* keeps what reaches the Nasdaq, S&P 500 and gold futures.
- **How far it reaches:** releases are listed in full about a month ahead. Past that it shows the main US reports, on the days the agencies have set for the year, and each central bank's meetings.

![Macro's Calendar: January 2027, with the releases, central bank decisions, company reports, holidays and expiries, and the day of the Fed's decision opened beside it](docs/media/macro-calendar.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

### Economy: any series over any other

Yields and spreads, inflation, jobs, business surveys, money and credit, the large economies abroad, the markets themselves, or any stock: up to four lines on one chart or stacked, each drawn as its level or its change, turned upside down, or moved on by months to see whether one leads another. Beside the chart:

- **Macro Factors.** Four lists, with 38 comparisons behind them, each marked with what it has done: led, moved together or opposite, not held steady, or no link.
  - *The Seven:* seven conditions for stocks, each a yes or a no.
  - *Also Watch:* jobs, financial conditions, profits, valuations, the consumer, the dollar, oil and geopolitical risk. They are not counted, because none told the S&P 500's good months from its bad beyond luck.
  - *Cycle:* where the US economy stands on the OECD's leading index (expansion, downturn, slowdown or recovery), with eighteen indicators against their normal and four recession signals.
  - *World:* the US, China, the eurozone, Japan, the UK and Australia in one table: growth, inflation against each one's goal, unemployment and the leading index.
- **Asset Rotation.** How often stocks, gold and Treasuries rose after each mix of growth and inflation since 1976, against how often they rise anyway. It finds no reliable switch between them, and says so.

![Macro's Economy tab: series drawn over one another, with Macro Factors and Asset Rotation beside them](docs/media/macro-charts.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

<table>
  <tr>
    <td align="center" width="50%"><a href="docs/media/macro-world.png"><img src="docs/media/macro-world.png" width="100%" alt="The World list: growth, inflation, unemployment and the leading index for the US, China, the eurozone, Japan, the UK and Australia"></a><br><sub><b>World</b> · <i>click to enlarge</i></sub></td>
    <td align="center" width="50%"><a href="docs/media/macro-cycle.png"><img src="docs/media/macro-cycle.png" width="100%" alt="The Cycle list: where the US economy stands on the OECD's leading index, with each indicator against its normal"></a><br><sub><b>Cycle</b> · <i>click to enlarge</i></sub></td>
  </tr>
</table>

### Fed & Rates: the next decision, and what it moves

| Card | Shows |
|---|---|
| **Rates & Fed Policy** | Live Treasury yields with their one-day, one-week and one-month moves; the target range; the next FOMC decision, with its blackout period and whether new projections are due; the path priced from fed funds futures, against the Fed's own dot plot; the 2s10s curve and the real 10-year yield |
| **Fed Outlook** | The Fed's likely next decision with the futures' odds, checked by CME's published method and set beside Kalshi's market and the Atlanta Fed's tracker. Under it the data behind it: inflation and jobs, each scored from dovish to hawkish |
| **Fed Decision Impact** | What each outcome of the next decision would mean for fourteen markets, sized by how much of it is not yet priced, with each market's measured sensitivity to the 2-year yield |
| **Central Banks** | The Fed, the ECB, the Bank of England, the Bank of Japan, the People's Bank of China, the Bank of Canada and the RBA side by side: the rate, the last move, the next decision and what is priced six months out, with seven countries' 2 and 10-year yields. Each also has a page of its own |
| **Liquidity** | The Fed's assets less the Treasury's cash and the overnight reverse repo: how much of the Fed's money is out in the system. And the Fed, the ECB and the Bank of Japan added together in dollars |
| **CPI, Jobs & PCE Impact** | How far each of the fourteen usually moves in the hour CPI, the jobs report, PCE or a decision comes out, against the same hour on an ordinary day |

![Macro's Fed & Rates tab: rates and the Fed path, the likely next decision, what it does to each market, seven central banks, liquidity and the report hours](docs/media/macro-fed.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

**A page for each central bank**, in one design: what it last decided and how its members voted, what those outvoted had wanted, the rate economists had forecast, what its currency did as the decision came out, when it decides next, and inflation against its goal. What a bank does not publish is said: the ECB, the People's Bank of China and the Bank of Canada give no vote.

<table>
  <tr>
    <td align="center" width="50%"><a href="docs/media/macro-bank-us.png"><img src="docs/media/macro-bank-us.png" width="100%" alt="The Federal Reserve's page: its decisions, votes and dissents, and its own projections"></a><br><sub><b>Federal Reserve</b> · <i>click to enlarge</i></sub></td>
    <td align="center" width="50%"><a href="docs/media/macro-bank-uk.png"><img src="docs/media/macro-bank-uk.png" width="100%" alt="The Bank of England's page: its decisions, votes and dissents, and gilt yields"></a><br><sub><b>Bank of England</b> · <i>click to enlarge</i></sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><a href="docs/media/macro-bank-jp.png"><img src="docs/media/macro-bank-jp.png" width="100%" alt="The Bank of Japan's page: its decisions, votes and dissents, and Japanese yields"></a><br><sub><b>Bank of Japan</b> · <i>click to enlarge</i></sub></td>
    <td align="center" width="50%"><a href="docs/media/macro-bank-cn.png"><img src="docs/media/macro-bank-cn.png" width="100%" alt="The People's Bank of China's page: its policy and lending rates, and Chinese yields"></a><br><sub><b>People's Bank of China</b> · <i>click to enlarge</i></sub></td>
  </tr>
</table>

All of it is context. No bias, score or signal reads it.

### Markets: fifteen of them, top down

The stock indices, metals, crude, the 10-year note, the dollar and its main pairs, and bitcoin, each read in the same order:

1. **The economy.** The regime, from the direction of growth (the OECD's index) and of inflation (core PCE), and the Fed's likely next decision.
2. **The market's own record.** How often it has risen in this regime since 1995, its seasonality over twenty years and where the speculators stand, each against that market's usual.
3. **The chart.** The daily and weekly trend, RSI and the Bollinger bands, and one pullback trigger shown with its own back-test on that market.

The page says where this stops: tested month by month from 2005, neither the regime nor the season picked a direction. They are the setting for a trade, not the reason for one.

![Macro's Markets table: fifteen markets against the regime, the season, the speculators, the trend and the bands](docs/media/macro-swing.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

A second view, **COT**, is the CFTC's positioning reports: what speculators, commercials and small traders hold in twenty-two markets, each on its own three-year range.

![Macro's COT view: what speculators, commercials and small traders hold in twenty-two futures markets, on a three-year range](docs/media/macro-cot.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Market Pulse

**How the markets are moving together, read as one pattern.** Stocks, bonds, the dollar, gold, silver, oil and bitcoin each stand for a different part of the market, and they usually offset one another: when stocks fall, money tends to move into bonds and gold. Market Pulse reads the eight markets against each other and names the kind of day it is, including the days when that offset breaks. It is a card on the Dashboard and a view of the Macro page's cross-asset board.

![Market Pulse on a day of forced selling: stocks, metals, oil and bitcoin sold while bonds were bid, with the scale at Fear −22](docs/media/market-pulse.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

**How it is worked out**

- **Each move against its own usual day.** A market's move is divided by its average daily move, up or down, over the last 20 sessions, so a 2% day in silver and a 0.3% day in the 10-year note are read on one scale. A market has moved once it covers half a usual day; one, two or three arrows mark half, one and a half and two and a half usual days.
- **The pattern.** A fixed rule over stocks (the S&P 500 and Nasdaq 100 futures together), bonds (the 10-year Treasury note future, whose price rises as yields fall) and gold, with the dollar as a tiebreak. Stocks set the direction; bonds and gold say which kind of day it is:

  | Stocks | Bonds, gold and the dollar | Pattern |
  |---|---|---|
  | Down | bonds and gold down | **Everything sold**: only cash is holding (unusual) |
  | Down | bonds down | **Rates shock**: yields are driving |
  | Down | gold down, bonds not | **Forced selling**: a haven sold to raise cash (unusual) |
  | Down | bonds, gold or the dollar up | **Risk-off**: money leaving stocks for safety |
  | Up | bonds and gold up | **Everything rally** (unusual) |
  | Up | bonds up | **Rates relief**: falling yields are driving |
  | Up | bonds, gold or the dollar down | **Risk-on**: money leaving safety for stocks |
  | Either | none of them moved | **Stocks alone** |

  Anything else is **Mixed**, or **Quiet** when nothing has moved half a usual day; together those are most days. On a one-day read the card also counts how often the pattern has appeared in recent sessions (8 of the last 51 in the picture), each past day read with the yardstick it had at the time.
- **The fear-to-greed scale.** From −100 to +100, built from stocks (40%), the VIX turned over (25%, since a rising VIX is fear), high-yield credit (20%) and bitcoin (15%), each in its own usual days and capped at three. Fear starts at −20 and extreme fear at −60, and greed mirrors them. Gold, bonds and the dollar are left out on purpose: they decide the pattern, and a haven sold beside stocks would otherwise read as appetite for risk.
- **A week to a year.** The chips give the same read over 1W, 1M, 3M, 6M and 1Y (5 to 252 sessions), each move against that market's usual move over a span of the same length, measured on the spans before it. Over the longer spans credit is read with its payouts, so a year of coupons does not read as selling.
- **Context, never a vote.** Market Pulse feeds neither the market bias nor the Scanner's score. Each day's final read is kept on record, so what followed each pattern can be counted from this platform's own history rather than taken from the textbook.

**Backdrop: where the market stands, not how it moved**

The card has two views: Momentum, the read above, and Backdrop, which reads a state rather than a move. Five inputs are each ranked against their own last two years and weighted equally: the VIX, the VIX against VIX3M (the curve), the high-yield credit spread over Treasuries, Cboe's equity put/call ratio over five days, and how far the S&P 500 stands below its one-year high. The ranks make one score from −100, every input at its two-year worst, to +100, read in the same five words as the scale. The two views are meant to disagree: on 23 November 2026 the S&P 500 rose 4.6% and Momentum read Extreme greed +63, while Backdrop read −92, a relief rally inside a stressed market. Crypto and moving averages are left out on purpose.

![Backdrop at Friday 11 December's close: Extreme fear −73, each input against its own last two years, and the last year's line](docs/media/market-pulse-backdrop.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Sectors

**Where money is moving across the market, and the stocks behind each move.** Sectors ranks the market's groups by their move over a day, a week or a month, against the S&P 500.

| View | Ranks |
|---|---|
| **Sectors&nbsp;&amp;&nbsp;Themes** | The 11 sector funds and 25 theme funds, from semiconductors, software and cybersecurity to gold miners, uranium, regional banks and homebuilders |
| **Industries** | About 90 industries (every group with five or more stocks of $2bn and up), each ranked by its median stock so one outsized move cannot carry it |

- **Each card** shows the group's move, a bar for its distance from the S&P 500, and how many of its stocks of $2bn and up are rising and falling. A fund's price can hide its members (a flat fund may have most of its names up), so the count is read from the stocks themselves. Before the open the cards follow the pre-market.
- **The leader** is drawn large, with how many of its stocks rose and which ones led.
- **Breadth through the levels:** how many stocks of $2bn and up trade above their previous day's high, and how many below its low.
- **The stocks inside.** Choosing a group lists every stock of $2bn and up in it, with its themes, relative volume, the day's and the week's move, gap, volume against an average day, its pre-market and previous-day ranges, the top headline and a sparkline. The Scanner's chips filter the list (Outside Day, Has News, Gaps, Inside Day, Day 2/3), and every column sorts both ways.
- **Rotation in the bias.** In the session, offensive sectors (technology, consumer discretionary, communication services) outrunning defensive ones (staples, utilities, health care), beyond what the S&P 500's own move explains, counts toward a long lean on the index desks, and the reverse toward a short one.

![Sectors: the sector and theme funds ranked against the S&P 500, each with its stocks counted up and down, and the stocks above the previous day's high or below its low](docs/media/sectors.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Dashboard

**The Dashboard** puts the session on one screen: the game plan (index funds, the VIX, the stocks bias, sectors in focus, the day's best setups, reports and releases), breadth across every US stock of $2bn and up, the futures across the Asia, London and New York sessions, the Scanner's top setups, only the news that can move markets, [Market Pulse](#market-pulse) and sector rotation.

- **Market bias.** Each desk carries a bias from &minus;100 to +100, built from families of evidence (intraday structure, rates and the dollar, credit, the day's data, participation and index levels), each weighted for the time of day. Missing data counts as no vote, and a Strong reading needs two families to agree. Dealer gamma, the VIX and moving averages are shown beside it but never vote.

![The Dashboard](docs/media/dashboard.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Ask Gexy.AI

An AI analyst on every page, in a side panel or in a window of its own. It answers from the app's live data rather than from memory: a digest of the page in view, plus 14 tools over the Scanner, Investing, bars, levels, the wire, the calendar, earnings and 52 named panels. Every figure in an answer is checked against the data it was given, and any that does not match is flagged. It runs on Claude Haiku unless another model is picked (Claude Sonnet, Claude Opus or NVIDIA's Nemotron), and suggests questions for each page.

With web search switched on, a model can look up what the platform does not hold, and the sites it read are listed under the answer. Prices, levels and scores still come from the platform's own data.

![Gexy.AI over Investing: the growth NVIDIA's price implies, with the case on both sides](docs/media/ask.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

**In a window.** *Pop Out* lifts the chat off the side of the page into a square in the middle of the screen, to move and resize. It is solid while it is in use and see-through when it is not, by as much as the reader sets, so the page under it can still be read.

![Gexy.AI's window over the Fed & Rates page, with questions suggested for it](docs/media/ask-window.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Interface

One design in 12 colour themes. A real-time price feed from the owner's own Webull account, or the delayed public feeds alone. The header shows the trading session, the New York clock and the day's alerts. The status bar shows each source's health, and a failed source takes down only the panels that depend on it.

**Accounts.** People sign in with an email the owner has approved, and sign out from the status bar. Each account keeps its own favourites, watchlist, notes, portfolio and settings. An admin page, the owner's alone, sets who can sign in and which AI models each person can use.

---

## Mobile

The same desk drawn for an iPhone and added to its Home Screen, with a tab bar the user picks and orders.

<table>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/dashboard.jpg"><img src="docs/media/mobile/dashboard.jpg" width="100%" alt="Dashboard: the game plan, the stocks bias, focus sectors and themes, best setups and the futures"></a><br><sub><b>Dashboard</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/scanner.jpg"><img src="docs/media/mobile/scanner.jpg" width="100%" alt="Stocks: the Scanner's list ranked for the hour"></a><br><sub><b>Scanner</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/charts.jpg"><img src="docs/media/mobile/charts.jpg" width="100%" alt="Stocks: Charts, six of the list's top names side by side"></a><br><sub><b>Charts</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/stock-chart.jpg"><img src="docs/media/mobile/stock-chart.jpg" width="100%" alt="A Scanner name: the chart with the strategy's levels and its setup"></a><br><sub><b>A Scanner name</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/swing.jpg"><img src="docs/media/mobile/swing.jpg" width="100%" alt="Stocks: Swing, every daily plan open with its entry, stop and target"></a><br><sub><b>Swing</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/swing-stock.jpg"><img src="docs/media/mobile/swing-stock.jpg" width="100%" alt="A stock's swing chart: the bands, RSI and its divergences, and the plan drawn on it"></a><br><sub><b>A swing chart</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/investing.jpg"><img src="docs/media/mobile/investing.jpg" width="100%" alt="Stocks: Investing, every US stock of $2bn and up ranked by its Figures and Outlook scores"></a><br><sub><b>Investing</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-overview.jpg"><img src="docs/media/mobile/investing-overview.jpg" width="100%" alt="An Investing stock's Overview: its two scores and its price history"></a><br><sub><b>Overview</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-outlook.jpg"><img src="docs/media/mobile/investing-outlook.jpg" width="100%" alt="An Investing stock's Outlook: a model's read of what the figures cannot show"></a><br><sub><b>Outlook</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-grades.jpg"><img src="docs/media/mobile/investing-grades.jpg" width="100%" alt="An Investing stock's Grades: how its score adds up"></a><br><sub><b>Grades</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-valuation.jpg"><img src="docs/media/mobile/investing-valuation.jpg" width="100%" alt="An Investing stock's Valuation: its worth at its usual multiples"></a><br><sub><b>Valuation</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/futures.jpg"><img src="docs/media/mobile/futures.jpg" width="100%" alt="Futures: NQ's chart with its gamma levels and the bias"></a><br><sub><b>Futures</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/gex-map.jpg"><img src="docs/media/mobile/gex-map.jpg" width="100%" alt="GEX: the Strike Map, net gamma by strike with the walls and the flip"></a><br><sub><b>GEX Strike Map</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/gex-drift.jpg"><img src="docs/media/mobile/gex-drift.jpg" width="100%" alt="GEX: Net Drift, price against the walls and calls less puts traded"></a><br><sub><b>GEX Net Drift</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/gex-tests.jpg"><img src="docs/media/mobile/gex-tests.jpg" width="100%" alt="GEX: the wall tests, each time price reached a wall and what followed"></a><br><sub><b>GEX Wall tests</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-wire.jpg"><img src="docs/media/mobile/macro-wire.jpg" width="100%" alt="Macro: the Wire, the news by story, desk and impact"></a><br><sub><b>Wire</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-calendar.jpg"><img src="docs/media/mobile/macro-calendar.jpg" width="100%" alt="Macro: the Calendar, day by day"></a><br><sub><b>Calendar</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-month.jpg"><img src="docs/media/mobile/macro-month.jpg" width="100%" alt="Macro: the Calendar, a month at a time"></a><br><sub><b>Calendar, a month</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-rates.jpg"><img src="docs/media/mobile/macro-rates.jpg" width="100%" alt="Macro: Fed & Rates, the Fed and its path"></a><br><sub><b>Fed & Rates</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-outlook.jpg"><img src="docs/media/mobile/macro-outlook.jpg" width="100%" alt="Macro: the Fed's likely next decision, its odds and the data behind it"></a><br><sub><b>Fed outlook</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-bank.jpg"><img src="docs/media/mobile/macro-bank.jpg" width="100%" alt="Macro: the central banks side by side, with a page for each"></a><br><sub><b>Central banks</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-board.jpg"><img src="docs/media/mobile/macro-board.jpg" width="100%" alt="Macro: the Board, volatility, rates, indices, FX, energy and metals"></a><br><sub><b>Board</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-movers.jpg"><img src="docs/media/mobile/macro-movers.jpg" width="100%" alt="Macro: Movers, who carried the Nasdaq 100 and the S&amp;P 500"></a><br><sub><b>Movers</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-earnings.jpg"><img src="docs/media/mobile/macro-earnings.jpg" width="100%" alt="Macro: Earnings, the large caps reporting soon"></a><br><sub><b>Earnings</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-spx.jpg"><img src="docs/media/mobile/macro-spx.jpg" width="100%" alt="Macro: the S&amp;P 500 as one company, what its earnings cost and how the season is going"></a><br><sub><b>S&amp;P 500 earnings</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-world.jpg"><img src="docs/media/mobile/macro-world.jpg" width="100%" alt="Macro: Economy, the six large economies in one table"></a><br><sub><b>Six economies</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-swing.jpg"><img src="docs/media/mobile/macro-swing.jpg" width="100%" alt="Macro: Markets, fifteen of them read from the economy down to the chart"></a><br><sub><b>Markets</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/sectors.jpg"><img src="docs/media/mobile/sectors.jpg" width="100%" alt="Sectors: the sector funds against SPY, with their leaders"></a><br><sub><b>Sectors</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/sector.jpg"><img src="docs/media/mobile/sector.jpg" width="100%" alt="A sector: Technology's moves and its industries"></a><br><sub><b>A sector</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/gexy.jpg"><img src="docs/media/mobile/gexy.jpg" width="100%" alt="Ask Gexy.AI, with questions suggested for the page"></a><br><sub><b>Ask Gexy.AI</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/more.jpg"><img src="docs/media/mobile/more.jpg" width="100%" alt="More: the pages, and which four are on the tab bar"></a><br><sub><b>More</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/settings.jpg"><img src="docs/media/mobile/settings.jpg" width="100%" alt="Settings: the colour presets and the price feed"></a><br><sub><b>Settings</b></sub></td>
  </tr>
</table>

<p align="center"><sub><i>Click a screen to enlarge</i></sub></p>

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        O["Option chains"]
        M["Market data<br/>quotes · bars · trades · screener"]
        G["Official sources<br/>SEC · FINRA · CFTC · Treasury · Fed<br/>BLS · BEA · Census · EIA · OECD · Eurostat<br/>ECB · BoE · BoJ · PBoC · BoC · RBA"]
        N["News<br/>~45 publisher feeds"]
    end
    O --> Y["Gamma service<br/>chains → gamma → levels"]
    Y --> D[("Postgres<br/>session record")]
    O --> C
    Y --> C
    M --> C
    G --> C
    N --> C
    C["Collector and engine<br/>levels · signals · scores · grades · bias"] --> W["Web app"]
    C --> L["Language model"]
    W --> L
```

| Component | Role | Built with |
|---|---|---|
| **Web app** | The desktop and phone pages, charts and alerts; signs people in; polls the engine, faster during the session | Next.js 15, React 19, TypeScript (strict), Tailwind CSS 4, Lightweight Charts 5 |
| **Collector&nbsp;and&nbsp;engine** | Polls each source on its own schedule into one in-memory snapshot, so no page waits on a fetch; computes levels, signals, scores, grades and bias, and logs every signal with its outcome | Python 3.11, FastAPI |
| **Gamma&nbsp;service** | Reads the option chains, re-prices gamma, builds the strike book and its levels, and records each session | Python 3.11, FastAPI, Postgres (Supabase) |
| **Language&nbsp;model** | Ask Gexy.AI, Investing's Outlook, and reading major stories for their size and direction | OpenRouter |

### Data

| Data | Source | Timeliness |
|---|---|---|
| US stock quotes, bars and trades | Market data feeds, plus an optional real-time Webull account feed | Real time to 15 minutes delayed |
| Market-wide screen, fundamentals and estimates | Screener data for every US stock of $300m and up | 15 minutes delayed; fundamentals daily |
| Financial statements | SEC EDGAR (XBRL) | As filed |
| Insider trades, institutional holdings, filings | SEC EDGAR (Form 4, 13F, 8-K, NT filings) | As filed |
| Short interest | FINRA | Twice a month |
| Option chains | Listed option chains | 15 minutes delayed |
| Futures | Futures quotes and bars | About 10 minutes delayed |
| Economic releases | Bureau of Labor Statistics, Census Bureau, Bureau of Economic Analysis, Energy Information Administration, Australian Bureau of Statistics | As published |
| Rates and policy | U.S. Treasury (yields and auctions), Federal Reserve, Federal Reserve Banks of New York, Atlanta, Cleveland and St. Louis | As published, with live yields in the session |
| Other central banks | European Central Bank, Bank of England, Bank of Japan, People's Bank of China, Bank of Canada, Reserve Bank of Australia | As published |
| Futures positioning | CFTC Commitments of Traders | Twice a week |
| Economic cycle and other economies | OECD, Eurostat | Monthly and quarterly |
| Geopolitical risk | Caldara and Iacoviello's Geopolitical Risk Index | Daily |
| News | About 45 publisher feeds | As published |
| Index weights and fund members | The fund issuers' published holdings | Daily |

Each session is also archived: the lists with every score, one-minute bars, the gamma book, the headlines and analysts' forecasts for the S&P 500's companies, so a rule can be tested on what was known at the time.

### Quality

4,581 Python tests and 686 TypeScript tests, with strict TypeScript, ESLint and Ruff. Many are pinned to real cases the app once got wrong: a session boundary, a market holiday, a feed's quirk, a stock split, a contract roll. Long and short rules are tested as mirror images of each other, and a clock check flags any card showing the wrong moment.

---

## Limitations

- **Not financial advice.** GEXYGEN is a research tool. Nothing it shows is a recommendation to buy or sell.
- **Scores and grades are judgement.** The weights are set by hand. Investing's grades are relative: an A in value means cheaper than most of its industry, not cheap in absolute terms, and trailing figures can flatter a cyclical at its peak, which is what the warnings are for. The Outlook is a model's opinion and cannot be tested against the past.
- **GEX is a model.** It assumes dealers are long calls and short puts. Real positioning is not public, so the levels are estimates of where hedging sits, and fund option chains stand in for the futures' own options.
- **Delayed where the data is free.** Option chains and the market-wide screen run 15 minutes behind and futures about 10. Tracked stocks trade live.
- **Drawn for two screens.** The desktop pages are for wide screens (1280px and up); the phone version is for an iPhone. It runs on a Windows PC.

---

<p align="center"><sub>GEXYGEN is a private project. This repository documents the application; its source code is not public.</sub></p>
