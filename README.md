<p align="center">
  <img src="docs/media/gexygen-icon.png" alt="GEXYGEN logo" width="120" height="120">
</p>

<h1 align="center">GEXYGEN</h1>

<p align="center">
  <strong>A research and trading platform for US equities and index futures.</strong><br>
  Day-trading setups ranked across the whole US market, long-term stock research built on company filings,<br>
  and a map of where options dealers hedge, with the macro picture beside them.
</p>

<p align="center">
  <a href="#stock-scanner">Scanner</a> ·
  <a href="#investing">Investing</a> ·
  <a href="#gex-dealer-gamma">GEX</a> ·
  <a href="#futures">Futures</a> ·
  <a href="#macro">Macro</a> ·
  <a href="#market-pulse">Market Pulse</a> ·
  <a href="#sectors">Sectors</a> ·
  <a href="#dashboard">Dashboard</a> ·
  <a href="#ask-gexy">Ask Gexy</a> ·
  <a href="#architecture">Architecture</a>
</p>

![The Stock Scanner, ranking the US market's setups for the session](docs/media/scanner.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

## Overview

GEXYGEN is a desktop application for researching and trading US stocks and the index, metal and energy futures around them. It collects raw data (quotes, intraday bars, option chains, company filings, economic releases and news) and computes every level, signal, score, grade and gamma figure itself. It does not relay another service's signals or ratings.

It is built around three tools, one for each horizon:

| Tool | Horizon | Purpose |
|---|---|---|
| **[Stock&nbsp;Scanner](#stock-scanner)** | Minutes&nbsp;to&nbsp;hours | Finds the US stocks with the highest-probability setups to day trade, ranked for each part of the session |
| **[Investing](#investing)** | Months&nbsp;to&nbsp;years | Grades every US stock of $2bn and up against its industry, from the company's own filings, to research long-term positions |
| **[GEX](#gex-dealer-gamma)** | Intraday&nbsp;to&nbsp;weekly | Maps where options dealers must hedge, in futures points, to show where the index, metal and energy futures are likely to stall or accelerate |

Around them sit a desk for each futures contract, the economic calendar and a graded news wire, rates and Fed policy, [a cross-asset read of risk appetite](#market-pulse), sector rotation and an AI analyst that answers from the live data.

**Principles**

- **Primary sources first.** Company statements come from SEC filings, and economic figures from the agencies that publish them.
- **Nothing is a black box.** Every score shows its parts, and every grade opens onto the figures behind it.
- **Rules, not guesses.** Investing's explanations are written by fixed rules, not a language model, and every figure the AI analyst quotes is checked against the data.
- **Measured.** Every trading signal is logged with its outcome, so the weights can be tested against the record.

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

Signals are read on the 3, 5 and 10-minute charts, and each setup raises one alert.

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

Penalties of 5 to 15 points apply for a failed break, the first 30 minutes and the last hour, a day's range already spent, a major release within 30 minutes, an offering or bankruptcy filing against a long, earnings after the close and poor option liquidity. In the session an outside day always ranks above a single-level break, and a name trading below its usual volume cannot enter the top ten.

The score is a heuristic rank, not a probability: it orders setups by the conditions under which a break is more likely to follow through.

### One list, ranked for the hour

| Phase (ET) | The list ranks |
|---|---|
| **Pre-market**<br>04:00&ndash;09:30 | How in play each name is going into the open: its gap and pre-market volume against its usual day, fresh news, and Day 2 or Day 3 follow-through |
| **Session**<br>09:30&ndash;16:00 | Setups, by the setup score. From 09:35 the list rotates each minute: a stronger setup off the list replaces its weakest pick |
| **After&nbsp;hours,&nbsp;overnight**<br>16:00&ndash;04:00 | Movers with a report or a story behind them, and the reports due before the next open |

Only liquid names qualify: a price of $10 or more, a daily range of at least 1.5% of the price and $500m traded on an average day. Names barely traded before the bell, takeover targets pinned under a bid and duplicate share classes are left off.

### Working the list

- **Filters:** Top 10, Long, Short, Has News, Gaps, Outside Day, Inside Day, Day 2/3 and Insiders, plus one-click MAG 7, index-fund and favourites lists.
- **Column sets:** Overview; Levels, with progress toward each of PDH, PDL, PMH and PML; Options, with implied against realised volatility, IV rank, the expected move, skew, liquidity, put/call flow and a suggested 0.60-delta contract with its risk per contract.
- **Pop-out:** a live chart with the strategy's levels, EMAs, VWAP bands, the expected move and every signal; the score with each part ticked or crossed; the top story; and key facts (next report, peers, short interest, insider trades).
- **Charts:** the top six names on live charts, side by side.
- **Alerts:** in-app, sound and desktop, filtered by signal type and minimum score.

![A name's pop-out: the chart with the strategy's levels, the setup card and its news](docs/media/scanner-detail.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Investing

**Purpose: research long-term positions.** Investing grades every US stock of $2bn and up, about 1,900 names, once a day against its own industry, on the families a long-term investor weighs. Every grade opens onto the figures behind it, and the financial statements come from the company's own SEC filings.

![Investing: every US stock of $2bn and up, graded against its industry, with why it ranks and what could be wrong](docs/media/investing.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

### How a stock is graded

| Family | Weight | Measures |
|---|---:|---|
| Profitability | 30 | Return on invested capital and on equity; gross, operating and free-cash-flow margins |
| Value | 25 | Free-cash-flow yield, P/E, EV/EBITDA, price/sales |
| Growth | 20 | Revenue growth over one and five years; EPS growth; next year's estimated EPS |
| Strength | 15 | Piotroski F-score, Altman Z-score, debt/equity, current ratio, the year's change in the share count |
| Momentum | 10 | The 12-month return excluding the last month; the 6-month return |
| EPS revisions | 10 | How analysts' estimates are moving, once 60 days of estimates are on record |

- **Against its industry.** Each figure is a percentile within the stock's industry (its sector when the industry has fewer than ten names), so a refiner is judged against refiners, and banks, insurers and REITs on the measures that fit them.
- **Graded, then scored.** Each family is ranked across all stocks and given a letter, from A+ (top 5%) to F (bottom 5%). The score is the weighted average, from 0 to 100.
- **Shown, never scored:** the dividend's grade (yield, payout, five-year growth, streak), Wall Street's consensus and price target, and the next report.

### Presets, reasons and warnings

| Preset | Screens for |
|---|---|
| **Compounders** | Profitability in the top fifth, growth and strength in the top 40%, revenue up 8%+ a year over five years, not cyclical |
| **Value** | Value in the top fifth, with profitability in the top 60% and strength in the top half |
| **Growth** | Growth in the top fifth, with profitability in the top 60% |
| **Dividend** | A yield of 2.5%+, a dividend graded B or better and strength in the top half |
| **Momentum** | Momentum in the top 15% and a score of 55+ |

Alongside them: Top 25, MAG 7, a watchlist, size bands ($2bn, $10bn and $50bn and up) and a sector filter.

Each row says **why it ranks** (its two biggest strengths against its industry) and **what could be wrong**, read from the company's ten-year record and its filings:

- **From the record:** `Cyclical`, `Peak earnings?` (a cyclical at the top of its cycle reads cheap, profitable and fast-growing at once), `One-off gain?`, `Dilution`, `Past cash burn`.
- **From the SEC:** `Late filing` (NT 10-K/10-Q), `Restatement` (8-K item 4.02), `Auditor change` (8-K item 4.01).
- **From the market:** a steep six-month fall, weak momentum, a stale analyst target.

Warnings never move the score, but Compounders leaves cyclicals out.

### A stock's page

| Tab | Contents |
|---|---|
| **Overview** | A chart over up to ten years, intraday to monthly; the score and grades; why it ranks; key figures; Wall Street's view; the last and next report; returns against the S&P 500; the latest headlines and SEC filings |
| **Grades** | How the score adds up, each figure against the industry and against the company's own five-year median |
| **Valuation** | Its value at its own usual multiples; the growth its price implies (a ten-year reverse DCF at a 9% discount rate); forward P/E against the industry; PEG; peers side by side |
| **Financials** | The full income statement, balance sheet and cash flow from SEC XBRL data, annual and quarterly, with dividends, buybacks and share count; CSV export |
| **Earnings** | The last four quarters against estimates, and how the estimates have moved |
| **Ownership** | Insiders' open-market trades (Form 4), institutional holders (13F) and short interest (FINRA) |
| **Notes** | A private investment thesis for each stock, with what has moved since it was written |

Market caps are checked against the share counts filed with the SEC, foreign filers are read in their own reporting currency, and institutional holdings are compared like for like through CUSIP changes and splits.

![A stock's page: NVIDIA's Overview, with its grades, why it ranks, key figures and Wall Street's view](docs/media/investing-detail.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

The other six tabs, for the same stock:

<table>
  <tr>
    <td align="center"><a href="docs/media/investing-grades.png"><img src="docs/media/investing-grades.png" width="100%" alt="The Grades tab: how NVIDIA's score adds up, each figure against its industry"></a><br><sub><b>Grades</b> · <i>click to enlarge</i></sub></td>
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
2. **Gamma, re-priced.** Black&ndash;Scholes at the current price, with implied volatility solved from each option's mid price.
3. **Exposure per strike.** For every strike within 5% of price:

   ```
   GEX(K) = Σ sign × Γ(S, K, σ, T) × OI × S²       sign = +1 for calls, −1 for puts
   ```

   This is the dollar amount hedged per 1% move, under the standard assumption that dealers are long the calls and short the puts their customers trade.
4. **Futures points.** Strikes are converted at the ratio of the future's price to the fund's, so every level plots directly on the futures chart.

| Level | Meaning |
|---|---|
| **Call&nbsp;and&nbsp;put&nbsp;walls** | The three strikes with the most positive net gamma (calls) and the three with the most negative (puts): where hedging is heaviest |
| **Gamma&nbsp;flip** | Where net gamma changes sign: the line between damped and amplified trading |
| **Expected&nbsp;move** | One standard deviation to the chosen expiry, from at-the-money implied volatility |
| **Max&nbsp;pain** | The price at which option holders' total payout is smallest: a reference, not a force |

The book can be read for 0DTE, 1DTE, one week, two weeks, one month or a custom set of expiries.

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
| **Price** | Last price and change |
| **Bias** | Side, score and grade, opening onto the weighted factors behind it |
| **Gamma** | The regime, net gamma per 1% move and the distance to the flip |
| **Implied vol** | At-the-money IV and the one-standard-deviation day in points, ranked against its volatility index over five years |
| **Levels** | Outside day, through PDH or PDL, inside day or back inside |
| **Next release** | The next economic release that moves this contract |

Below them: news that reaches the contract; the Asia, London, pre-market and New York session ranges; volume profiles with the value area and point of control; the gamma levels; and a chart with the session levels, anchored VWAPs, the walls, the flip and the expected move.

![The NQ futures desk](docs/media/futures.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Macro

- **News wire.** About 45 publisher feeds, deduplicated and graded by impact: High (a released number or a decided event), Medium (officials, policy, deals, supply) and Low.
- **Economic calendar.** Releases by tier and region, with the Fed's speakers and decisions, Treasury auctions, market holidays and options expiries. US releases carry the agency's own published figure.
- **Rates & Fed Policy.** Live Treasury yields with their one-day, one-week and one-month moves; the target range; the next FOMC decision, with its blackout period and whether new projections are due; the Fed path priced from fed funds futures; year-end pricing against the Fed's own dot plot; the 2s10s curve and the real 10-year yield.
- **Index movers.** The stocks driving the Nasdaq 100 and the S&P 500, by contribution.
- **Earnings.** Reports from companies of $50bn and up, bellwethers and names on the Scanner.
- **Cross-asset board.** Volatility, rates, global indices, currencies, commodities and risk appetite.

![The Macro page: the news wire, the calendar, Rates & Fed Policy and the cross-asset board](docs/media/macro.png)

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

## Ask Gexy

An AI analyst in a side panel beside every page. It answers from the app's live data rather than from memory: a digest of the page in view, plus 14 tools over the Scanner, Investing, bars, levels, the wire, the calendar, earnings and about 40 named panels. Every figure in an answer is checked against the data it was given, and any that does not match is flagged. It runs on Claude Haiku, with NVIDIA's Nemotron as an alternative, and suggests questions for each page.

![Ask Gexy over Investing: the growth NVIDIA's price implies, with the case on both sides](docs/media/ask.png)

<p align="center"><sub><i>Click to enlarge</i></sub></p>

---

## Interface

Two layouts (Quiet and Luminous Glass) and 12 colour themes. A real-time price feed from the user's own Webull account, or the delayed public feeds alone. The header shows the trading session and the New York clock. The status bar shows each source's health, and a failed source takes down only the panels that depend on it.

---

## Mobile

The same desk drawn for an iPhone and installed from the Home Screen, with a tab bar the user picks and orders.

<table>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/dashboard.jpg"><img src="docs/media/mobile/dashboard.jpg" width="100%" alt="Dashboard: the game plan, the stocks bias, focus sectors and themes, best setups and the futures"></a><br><sub><b>Dashboard</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/scanner.jpg"><img src="docs/media/mobile/scanner.jpg" width="100%" alt="Stocks: the Scanner's list ranked for the hour"></a><br><sub><b>Scanner</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/charts.jpg"><img src="docs/media/mobile/charts.jpg" width="100%" alt="Stocks: Charts, the list's top six side by side"></a><br><sub><b>Charts</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/stock-chart.jpg"><img src="docs/media/mobile/stock-chart.jpg" width="100%" alt="A Scanner name: the chart with the strategy's levels and its setup"></a><br><sub><b>A Scanner name</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/investing.jpg"><img src="docs/media/mobile/investing.jpg" width="100%" alt="Stocks: Investing, every US stock of $2bn and up ranked by its Figures and Outlook scores"></a><br><sub><b>Investing</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-overview.jpg"><img src="docs/media/mobile/investing-overview.jpg" width="100%" alt="An Investing stock's Overview: its two scores and its price history"></a><br><sub><b>Overview</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-outlook.jpg"><img src="docs/media/mobile/investing-outlook.jpg" width="100%" alt="An Investing stock's Outlook: a model's read of what the figures cannot show"></a><br><sub><b>Outlook</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-grades.jpg"><img src="docs/media/mobile/investing-grades.jpg" width="100%" alt="An Investing stock's Grades: how its score adds up"></a><br><sub><b>Grades</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/investing-valuation.jpg"><img src="docs/media/mobile/investing-valuation.jpg" width="100%" alt="An Investing stock's Valuation: its worth at its usual multiples"></a><br><sub><b>Valuation</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/futures.jpg"><img src="docs/media/mobile/futures.jpg" width="100%" alt="Futures: NQ's chart with its gamma levels and the bias"></a><br><sub><b>Futures</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/gex-map.jpg"><img src="docs/media/mobile/gex-map.jpg" width="100%" alt="GEX: the Strike Map, net gamma by strike with the walls and the flip"></a><br><sub><b>GEX Strike Map</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/gex-drift.jpg"><img src="docs/media/mobile/gex-drift.jpg" width="100%" alt="GEX: Net Drift, price against the walls and calls less puts traded"></a><br><sub><b>GEX Net Drift</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/gex-tests.jpg"><img src="docs/media/mobile/gex-tests.jpg" width="100%" alt="GEX: the wall tests, each time price reached a wall and what followed"></a><br><sub><b>GEX Wall tests</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-wire.jpg"><img src="docs/media/mobile/macro-wire.jpg" width="100%" alt="Macro: the Wire, the news by desk and impact"></a><br><sub><b>Wire</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-calendar.jpg"><img src="docs/media/mobile/macro-calendar.jpg" width="100%" alt="Macro: the economic Calendar, by day"></a><br><sub><b>Calendar</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-rates.jpg"><img src="docs/media/mobile/macro-rates.jpg" width="100%" alt="Macro: Rates, the Fed and its path"></a><br><sub><b>Rates</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-board.jpg"><img src="docs/media/mobile/macro-board.jpg" width="100%" alt="Macro: the Board, volatility, rates, indices, FX, energy and metals"></a><br><sub><b>Board</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-movers.jpg"><img src="docs/media/mobile/macro-movers.jpg" width="100%" alt="Macro: Movers, who carried the Nasdaq 100 and the S&amp;P 500"></a><br><sub><b>Movers</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/macro-earnings.jpg"><img src="docs/media/mobile/macro-earnings.jpg" width="100%" alt="Macro: Earnings, the large caps reporting soon"></a><br><sub><b>Earnings</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/sectors.jpg"><img src="docs/media/mobile/sectors.jpg" width="100%" alt="Sectors: the sector funds against SPY, with their leaders"></a><br><sub><b>Sectors</b></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><a href="docs/media/mobile/sector.jpg"><img src="docs/media/mobile/sector.jpg" width="100%" alt="A sector: Technology's moves and its industries"></a><br><sub><b>A sector</b></sub></td>
    <td align="center" width="25%"><a href="docs/media/mobile/gexy.jpg"><img src="docs/media/mobile/gexy.jpg" width="100%" alt="Ask Gexy, with questions suggested for the page"></a><br><sub><b>Ask Gexy</b></sub></td>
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
        G["Official sources<br/>SEC · FINRA · Treasury · Fed<br/>BLS · BEA · Census · EIA"]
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
| **Web app** | The pages, charts and alerts; polls the engine, faster during the session | Next.js 15, React 19, TypeScript (strict), Tailwind CSS 4, Lightweight Charts 5 |
| **Collector&nbsp;and&nbsp;engine** | Polls each source on its own schedule into one in-memory snapshot, so no page waits on a fetch; computes levels, signals, scores, grades and bias, and logs every signal with its outcome | Python 3.11, FastAPI |
| **Gamma&nbsp;service** | Reads the option chains, re-prices gamma, builds the strike book and its levels, and records each session | Python 3.11, FastAPI, Postgres (Supabase) |
| **Language&nbsp;model** | Ask Gexy, and reading major stories for their size and direction | OpenRouter |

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
| Economic releases | Bureau of Labor Statistics, Census Bureau, Bureau of Economic Analysis, Energy Information Administration | As published |
| Rates and policy | U.S. Treasury, Federal Reserve, Federal Reserve Bank of New York | As published, with live yields in the session |
| News | About 45 publisher feeds | As published |
| Index weights and fund members | The fund issuers' published holdings | Daily |

### Quality

2,958 Python tests and 323 TypeScript tests, with strict TypeScript, ESLint and Ruff. Many are pinned to real cases the app once got wrong: a session boundary, a market holiday, a feed's quirk, a stock split. Long and short rules are tested as mirror images of each other, and a clock check flags any card showing the wrong moment.

---

## Limitations

- **Not financial advice.** GEXYGEN is a research tool. Nothing it shows is a recommendation to buy or sell.
- **Scores and grades are judgement.** The weights are set by hand. Investing's grades are relative: an A in value means cheaper than most of its industry, not cheap in absolute terms, and trailing figures can flatter a cyclical at its peak, which is what the warnings are for.
- **GEX is a model.** It assumes dealers are long calls and short puts. Real positioning is not public, so the levels are estimates of where hedging sits, and fund option chains stand in for the futures' own options.
- **Delayed where the data is free.** Option chains and the market-wide screen run 15 minutes behind and futures about 10. Tracked stocks trade live.
- **Desktop first.** Built for wide screens (1280px and up) on Windows.

---

<p align="center"><sub>GEXYGEN is a private project. This repository documents the application; its source code is not public.</sub></p>
