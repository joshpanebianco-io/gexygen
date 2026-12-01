<p align="center">
  <img src="docs/media/gexygen-icon.png" alt="GEXYGEN logo" width="120" height="120">
</p>

<h1 align="center">GEXYGEN</h1>

<p align="center">
  <strong>A trading desk for the New York session.</strong><br>
  It ranks the US stocks worth trading at each hour of the day, maps where options dealers hedge,<br>
  and keeps the futures, the economic calendar and a graded news wire beside them.
</p>

<p align="center">
  <a href="#the-stock-scanner">Stock scanner</a> ·
  <a href="#gex-dealer-gamma">GEX</a> ·
  <a href="#futures">Futures</a> ·
  <a href="#macro-and-news">Macro &amp; news</a> ·
  <a href="#dashboard">Dashboard</a> ·
  <a href="#sectors">Sectors</a> ·
  <a href="#ask-gexy">Ask Gexy</a> ·
  <a href="#architecture">Architecture</a>
</p>

![The stock scanner during the New York session](docs/media/stocks.png)

## What GEXYGEN is

GEXYGEN is a single-user application for day-trading US stocks, usually through options, and the index, metal and energy futures around them. It does not relay another service's signals. It collects raw data (quotes, intraday bars, option chains, filings, economic releases and news) and computes every level, signal, score, bias reading and gamma figure itself.

It is organised around the questions a trader asks during the session:

| Question | Where GEXYGEN answers it |
|---|---|
| What should I trade right now? | **Stocks**: one scanner list, ranked differently for each part of the day |
| Where is the index likely to accelerate, and where is it likely to stall? | **GEX**: dealer gamma by strike, in futures points |
| Which way is the market leaning? | A bias reading on every desk, market breadth, sector rotation |
| What could move it today? | **Macro**: the economic calendar, the Fed diary, earnings, expiries and a graded news wire |

### A trading day in GEXYGEN

All times are New York (ET).

| Time | What changes |
|---|---|
| 04:00 | The pre-market opens. The scanner lists the names in play: gap, pre-market volume, reports and fresh news. Each stock's pre-market range starts to form. |
| 09:30 | The open. The pre-market range locks, the list switches to setup scores, signals start printing and GEX starts recording the session's Net Drift. |
| 09:35&ndash;15:45 | Once a minute the list rotates: a stronger setup off the list replaces its weakest pick. |
| 16:00 | The close. The list turns to after-hours movers that have a report or a story behind them, and the day's largest moves. |
| 20:00 | Overnight. The list holds the evening's movers and the reports due before the next open. The futures desk follows Asia and London. |

### Pages

| Page | Purpose |
|---|---|
| [Dashboard](#dashboard) | The session on one screen: the game plan, breadth, futures, the top setups, market-moving news, Market Pulse, sector rotation |
| [Macro](#macro-and-news) | The news wire, the economic calendar, rates and the Fed path, index movers, earnings, a cross-asset board |
| [Sectors](#sectors) | 11 sector and 25 theme funds, 91 industries, and every stock of $2bn and up inside a chosen group |
| [GEX](#gex-dealer-gamma) | Dealer gamma for NQ, ES, gold, silver and crude: a strike map and the session's Net Drift |
| [Stocks](#the-stock-scanner) | The scanner, and six live charts of its top names |
| [Futures](#futures) | One desk per contract: price, bias, gamma, implied volatility, level state, the next release, session ranges, volume profile and a chart |
| [Settings](#settings-and-interface) | Interface, price feed, signal alerts and colour presets |

---

## The stock scanner

The scanner is the core of GEXYGEN; the other pages exist to give its setups context. It runs a break-and-retest strategy, first written as a TradingView Pine script for one chart at a time, across the whole US market at once.

### The strategy

Every stock carries four reference levels:

| Level | Definition |
|---|---|
| **PDH / PDL** | The previous regular session's high and low (09:30&ndash;16:00) |
| **PMH / PML** | Today's pre-market high and low (04:00&ndash;09:30), fixed at the open |

A setup is a break of one of these levels, and the entry is the retest. The side comes from the levels alone: through the highs is a long, through the lows is a short. Relative strength, volume and news change a setup's score but never choose its side.

| Signal | When it fires |
|---|---|
| **(L)** Level retest | Price returns to the level it broke, within a quarter of the 14-period ATR, and holds |
| **(E)** EMA trigger | After an extended run (more than 2.5 ten-minute ATRs past the level): a pullback into the 8/9/10 EMA wave, then a break of that pullback candle |
| **(V)** VWAP retest | After an extended run: a retest of VWAP |
| **◆** Breakout | The break of the level itself |

Signals are read on the 3, 5 and 10-minute charts. Each setup raises one alert, from whichever chart prints it first.

### One list, ranked for the hour

| Phase (ET) | The list holds | Ranked by |
|---|---|---|
| **Pre-market**, 04:00&ndash;09:30 | Up to 30 names in play into the open, each showing both triggers: the nearest level above and the nearest below | The in-play score |
| **Session**, 09:30&ndash;16:00 | Up to 40 tracked names | The setup score |
| **After hours**, 16:00&ndash;20:00 | Up to 30 of the session's and the evening's movers | The evening score |
| **Overnight**, 20:00&ndash;04:00 and weekends | The evening's movers and the reports due before the next open | The evening score |

On half days the session ends at 13:00 and after hours runs to 17:00.

### The setup score

During the session each name is scored from 0 to 100: six parts, less penalties. The score is a heuristic rank, not a probability. Every signal is logged with its outcome, and once ten similar signals are on record the name's detail panel shows how they played out.

| Part | Points | How it is earned |
|---|---:|---|
| Entry | 25 | All or nothing: a live retest, pullback, extended or approaching setup on the right side of VWAP |
| Structure | 20 | Through both levels on its side (20), through one (12), or approaching one (7) |
| Catalyst | 20 | Major news such as a report, a beat, guidance, an FDA readout or a deal (20); an upgrade or downgrade (12); a price-target change (3) |
| Market | 15 | The market's bias on the trade's side (11) and a sector tailwind (4) |
| Relative strength | 10 | The move against SPY measured in daily ATRs, in full at one ATR ahead; at most 5 without a live entry |
| Relative volume | 8 | Volume so far against the same time of day on prior sessions: 2&times; earns 8, 1.5&times; 6, 1.25&times; 3, 1&times; 2 |

Until a name has a relative-volume reading (before the open, and up to 09:45), the volume part is replaced by how in play it is: the gap measured in daily ATRs and pre-market volume against an average day.

| Penalty | Points | Applies when |
|---|---:|---|
| Failed break | &minus;15 | The level broke and price fell back through it |
| Clock | &minus;10 | The signal comes in the first 30 minutes or the last hour |
| Range used | &minus;10 | The day's range has already reached 1.2 daily ATRs |
| Event | &minus;10 | A major US release is due within 30 minutes |
| Bankruptcy filing | &minus;10 | An 8-K bankruptcy filing, against a long |
| Offering | &minus;6 | A share offering has been filed, against a long |
| Earnings | &minus;5 | The company reports after today's close |
| Option liquidity | &minus;5 | The at-the-money spread is graded poor |

A name trading below 1&times; relative volume cannot sit in the top ten, whatever its score.

### The in-play score (pre-market)

Before the bell the list ranks how in play a name is going into the open. The score has a maximum of 32 and is shown as a share of 100. A name needs 4 to be listed.

| Part | Points | How it is earned |
|---|---:|---|
| Gap | up to 12 | 8 at a gap of 0.75 daily ATR, up to 4 more by 3 ATR |
| Pre-market volume | up to 12 | 8 at 4% of an average day's volume, up to 4 more by 40% |
| Catalyst | 3 | A fresh major story (3) or a report (2). A story the language model read as routine earns nothing |
| Day 2 / Day 3 | 3 | The day after a strong move (3), the third day or later (2) |
| Through the range | 2 | Already beyond the previous day's range: both ways (2), one way (1) |

After the close the list is ranked by an evening score: the larger of the after-hours or the day's move in ATRs, plus volume, a report, a major story and whether tomorrow is a Day 2. After-hours moves only count when a report or a story has come out since the close.

### What stays off the list

- **Illiquid names.** A stock needs a price of $10 or more, an average daily range (ATR) of at least 1.5% of its price, and $500m traded on an average day (or $50m already traded before the bell) to be considered.
- **Barely traded before the bell.** A name with less than 0.25% of an average day's volume traded in the pre-market is left off.
- **Buyout targets.** A stock pinned under a takeover bid (trading within 88&ndash;103% of the offer) is left off until a session moves it 0.6 ATR or more.
- **Duplicate share classes.** One listing per company, such as GOOGL rather than both GOOG and GOOGL.

A name kept off the list still opens from search, and its detail panel says why it was left off.

### Live rotation

From 09:35 until 15 minutes before the close, the scanner scores names outside the list once a minute. A candidate has to qualify on two rounds in a row: scoring 40 or more fills an empty slot, and on a full list it replaces the weakest pick if it leads by 10 points or more. At most two names change per round, and a name brought in stays at least ten minutes. SPY, QQQ, IWM, the MAG 7 and the user's favourites are never rotated out.

### Reading the table

The table has three column sets:

| Set | Columns |
|---|---|
| **Overview** | Ticker, most important story, score, relative strength, relative volume, change, gap, pre-market range, previous-day range, volume, sparkline from 04:00, setup with its entry and latest signal |
| **Levels** | Entry, price, volume, change, gap, pre/post-market move, relative strength, relative volume, a progress bar toward each of PDH, PDL, PMH and PML, trend, distance from the 200 EMA, catalysts |
| **Options** | IV30, RV20, IV/RV, IV rank, expected move, weekly expected move, skew, liquidity, flow, suggested contract, risk per contract |

Before the open the volume columns show the pre-market's volume against an average day, and the gap shows where the pre-market stands against the previous close.

- **Filter chips:** Top 10, Long, Short, Has News, Gaps (2% or more), Outside Day, Inside Day, Day 2/3, Insiders (an insider purchase of $100k+, or a sale of $1M+ outside a pre-planned 10b5-1 plan, in the last 30 days).
- **Quick lists:** MAG 7, Index (SPY, QQQ, IWM) and Favourites, each one click.
- **Filters menu:** market cap, relative volume and sector.
- **Stat row:** the current phase (it opens a guide to the day's phases), the market bias, bullish and bearish signal counts, the highest relative volume, the top mover and the next major release.

### The detail panel

Clicking a row opens a panel beside the table.

- **Chart.** 1-minute to daily timeframes. It shows the 8, 20, 50 and 200 EMAs, VWAP from the open with 1&ndash;3&sigma; bands, PDH and PDL, PMH and PML, the expected move, volume, a shaded pre-market and every signal marker. The last candle updates from the live trade stream.
- **Setup.** The score with every part ticked or crossed and its points; relative strength (over the day and the last hour), relative volume, change, gap and volume, and the sector against SPY. It also shows any warnings and the record of similar past signals.
- **Top story.** The most important story of the last day, with key facts: earnings, peers, short interest, insider trades, filings, analyst actions and the last session.
- **Headlines.** The name's recent news.

![A name's detail panel: the chart with the strategy's levels, and the setup card](docs/media/stocks-detail.png)

### Charts

The Charts view puts the list's top names on six live charts, three across and two down, under one shared toolbar. Each chart's header shows the name's rank, price, move, side, score and setup. Any slot can be swapped for another of the top ten, and clicking a chart opens its detail panel.

![Six live charts of the scanner's top names](docs/media/charts.png)

### The options read

From each name's 15-minute-delayed option chain:

| Figure | Meaning |
|---|---|
| IV30 / RV20 | 30-day implied volatility against 20-session realised volatility. An IV/RV ratio under 0.90 reads as cheap, over 1.25 as rich |
| IV rank | Where today's IV sits in the app's own daily IV record (shown after 20 recorded days) |
| Expected move | The at-the-money straddle, for the front expiry and the weekly |
| Skew | 25-delta put IV less 25-delta call IV, on the weekly |
| Liquidity | The at-the-money spread: good under 3%, acceptable under 8% |
| Flow | Put/call volume: 0.7 or less leans to calls, 1.3 or more to puts |
| Contract | A 0.60-delta option, with a debit spread against the 0.30 delta, on the front expiry for the index funds and the weekly for single stocks |
| Risk per contract | The stop distance &times; delta &times; 100 |

### Alerts

Signals arrive on whichever page is open: an in-app notice, a sound and, if allowed, a desktop notification. (L), (E), (V) and breakouts alert by default; "near a level" is optional. Alerts can be limited to setups scoring 40+ or 60+. Clicking one opens the name.

---

## GEX: dealer gamma

### What GEX is

An option's **gamma** is how fast its delta changes as the underlying moves. Market makers who sell options hedge their delta by trading the underlying, and because delta changes with price, they have to re-hedge as price moves. **Gamma exposure (GEX)** adds that need up across every open contract: the dollar amount dealers must buy or sell for each 1% move in the underlying.

- **Positive gamma.** Dealers are long gamma, so their hedging runs against the move: they sell into rallies and buy into dips. Moves tend to be damped, and price tends to pin near large strikes.
- **Negative gamma.** Dealers are short gamma, so their hedging runs with the move: they sell into declines and buy into rallies. Moves tend to extend, and volatility rises.

The regime says how far a move is likely to run, not which way. Positive gamma is not bullish and negative gamma is not bearish, so gamma never votes in GEXYGEN's bias.

### How GEXYGEN computes it

GEX is calculated by GEXYGEN's own gamma service, which recomputes every contract roughly every 30&ndash;40 seconds.

**1. The chain.** Each futures contract reads the options of the fund that tracks it.

| Contract | Option chain |
|---|---|
| NQ (Nasdaq 100) | QQQ |
| ES (S&P 500) | SPY |
| GC (gold) | GLD |
| SIL (silver) | SLV |
| CL (WTI crude) | USO |

**2. Gamma, re-priced.** Gamma is recomputed with Black&ndash;Scholes at the current price. Implied volatility is solved from each option's mid price (or the published IV where the spread is too wide to trust), with a 4% rate and the fund's dividend yield.

**3. Exposure per strike.** For every strike within 5% of price:

```
GEX(K) = Σ sign × Γ(S, K, σ, T) × OI × S²       sign = +1 for calls, −1 for puts
```

The result is in dollars of hedging per 1% move: the 100-share contract multiplier and the 1% move cancel out. The sign follows the standard dealer assumption, that dealers are long the calls and short the puts their customers trade. This is a model of dealer positioning, not observed positioning.

**4. Futures points.** Fund strikes are converted into futures points with the ratio of the future's price to the fund's. When the fund is not trading (outside 09:30&ndash;16:00), the ratio is held at the median of recent synchronised samples and reset at each contract roll.

### The levels

| Level | How it is found |
|---|---|
| **Call walls** | The three strikes with the largest positive net gamma |
| **Put walls** | The three strikes with the most negative net gamma |
| **Gamma flip** | Net gamma is re-priced across &plusmn;7% of price in 0.25% steps; the flip is the zero crossing nearest price, where dealer hedging changes sign |
| **Max pain** | On the nearest expiry, the price at which option holders' total payout is smallest: a watched reference, not a force |
| **Expected move** | Price &times; at-the-money IV &times; &radic;T: one standard deviation to the window's last expiry |
| **Net gamma** | The sum across the window. Above zero, hedging dampens moves; below zero, it amplifies them |

A window of expiries is chosen with one click: **0DTE** (the front expiry), **1DTE** (the front two), **1W**, **2W** and **1M** (every expiry within 7, 14 and 35 days), or a **custom** set. Net Drift also offers the main book: the nearest two expiries plus the nearest monthly.

### Strike Map

Net gamma by strike, in the contract's points with the fund's strike beside each. The scale is centred on zero: calls extend one way and puts the other. A rail tags the three heaviest walls on each side, the gamma flip, max pain and the expected-move band, each with its distance from price.

![The GEX strike map for NQ](docs/media/gex-map.png)

### Net Drift

The session's options trading against price, for the 0DTE book or the main book, in two panels on one 09:30&ndash;16:00 axis:

1. **Price**, with the call wall and put wall in play now: the wall of each kind nearest price, a new one taking over once it has held for ten minutes. Each wall is labelled with its distance from price, hovering shows where the walls stood at that moment, the gamma flip is a dashed line, and the book's strike profile sits at the right edge (calls to the right, puts to the left, the two walls drawn highlighted). A wall far outside the day's range is pinned to the panel's edge instead of squeezing the price line. Price comes from the same option chain as the walls, so the two line up exactly; it can differ from the live futures quote by a few points.
2. **Net Drift**, in one of two modes:

   | Mode | What it shows |
   |---|---|
   | **Volume** | One line: call gamma traded minus put gamma traded since the open, each contract's volume since the previous chain weighted by its gamma. It stays flat while both sides trade evenly, climbs while calls trade heavier and falls while puts do, so a sharp turn as price reaches a wall is one side spiking there. The label at the end says which side is ahead and, while price is at a wall, which side has traded heavier since it got there (otherwise in the last 15 minutes). |
   | **Open Interest** | Calls and puts as two lines: the positions already open, re-priced at each run's price and shown as the change since the session's first run. It shows where dealer hedging builds as price moves, and it moves with price alone. |

A **Session | Wall Test** switch zooms both panels on the latest time price reached a wall (within 0.06% of it, about 16 NQ points). The line starts at zero when price got there, so the side that takes off is the side trading heavier at the wall, and the label says by how much and whether the wall broke or held. Arrows step back through the session's earlier tests.

Green and pink mark calls and puts, not bullish and bearish. Net Drift shows how much traded, not which side: the delayed chain does not say whether a trade was bought or sold. It covers the regular session and, like the chain, runs 15 minutes behind the market. Before the open it shows the last session recorded, and every session is stored in the database.

![GEX Net Drift, the session: price against the call and put walls, and calls less puts traded since the open](docs/media/gex-drift.png)

![GEX Net Drift, a wall test: price holding the 27,169 call wall from 12:56 to 13:18 while calls traded $1.37B more than puts](docs/media/gex-drift-wall.png)

Gamma also appears on the Futures desk: the Gamma card, the gamma levels panel, and the walls and flip as lines on the chart.

---

## Futures

The Futures page has one desk for each contract: **NQ**, **ES**, gold (**GC**), silver (**SIL**) and WTI crude (**CL**). Each desk has six cards across the top:

| Card | What it shows |
|---|---|
| **Price** | Last price and change |
| **Bias** | Side, score and grade on the bias scale; it opens the weighted board of factors behind it |
| **Gamma** | Positive or negative gamma, net gamma per 1% move and the distance to the flip |
| **Implied vol** | At-the-money IV from the tracking fund's chain and the one-standard-deviation day in points, coloured by where its volatility index (VXN, VIX, GVZ, VXSLV, OVX) ranks over five years |
| **Levels** | Outside day, through PDH or PDL, inside day, back inside |
| **Next release** | The next economic release that moves this contract, or one specific to its commodity |

Below them:
- **News** that reaches this contract, high and medium impact.
- **Session ranges**: Asia (20:00&ndash;00:00), London (02:00&ndash;05:00), the pre-market (04:00&ndash;09:30) and New York (09:30&ndash;16:00), on one price axis.
- **Volume profile**: the developing session, the prior session and overnight, each with its value-area low, point of control and value-area high (70% value area).
- **Gamma levels**: the three call walls, three put walls and the flip, from the gamma service.
- **Chart**: PDH/PDL and PMH/PML, VWAP anchored at the 18:00 reopen, London, the New York open or the week, with &sigma; bands, the gamma walls and flip, the expected-move band, and a marker at each 18:00 reopen.

![The NQ futures desk](docs/media/futures.png)

---

## Macro and news

Macro holds the news and the calendar in three columns, with a ticker of high-impact headlines running above them.

**The wire.** About 45 publisher feeds, deduplicated and classified by desk (Markets, Companies, Macro, Policy, Geopolitics, Energy) and by impact:

| Impact | Means |
|---|---|
| **High** | A released number or a decided event: a data print, a rate decision, a strait closed, an exchange of strikes between powers |
| **Medium** | Officials speaking, policy, deals, supply |
| **Low** | Everything else |

The impact tiers combine as filters; the wire opens on High and Medium.

**The calendar.** Economic releases by tier (High, Medium, Low) and region (US, EU, UK, APAC, other), merged with the Fed's speakers and decisions, Treasury auctions, market holidays and options expiries. US releases carry the agency's own published figure.

**Rates & policy.** The Fed path priced from fed funds futures, Treasury yields, the 2s10s curve and the real 10-year yield.

**Index movers.** The stocks driving the Nasdaq 100 or the S&P 500, ranked by contribution (index weight &times; return), as a map or a list.

**Earnings.** Reports from companies of $50bn and up, bellwethers, and names on the scanner.

**Macro board.** Volatility, rates, global indices, FX, energy, metals and agriculturals, and risk appetite, or [Market Pulse](#market-pulse) in the same space.

![The Macro page: wire, calendar and macro board](docs/media/macro.png)

---

## Dashboard

The Dashboard puts the session on one screen.

| Card | What it shows |
|---|---|
| **Today's RTH Game Plan** | SPY, QQQ, IWM and the VIX; the market bias; the sectors and themes in focus; the day's best setups (Day 2/3 names, breaks over the previous day's high, breaks under its low); the day's reports, next release and options expiry. It is live from 04:00 ET to the close |
| **Breadth** | Advancing against declining stocks, by size of move, across every US stock of $2bn and up |
| **Futures** | NQ, ES, gold, silver and crude with price, change and bias, a two-line brief, and their track across the Asia, London, pre-market and New York sessions |
| **Top Setups** | The scanner's top ten: side, level state, setup, most important story, chart and score |
| **High Impact News** | Today's scheduled events, and only the headlines that can move markets (see below). It switches to stock news |
| **Market Pulse** | The cross-asset read, from one day to one year |
| **Sector Rotation** | The 11 sector funds: the day's move and the stocks leading each one |

**High Impact News** keeps two lists:
- **Today**: US releases that matter against their expectations, the Fed's speakers and decisions, reports from the largest companies (beat, missed or met), the day's expiries and major foreign releases.
- **Headlines**: wire stories from the last 12 hours that reach a market-moving topic: the Fed, the ECB, BoJ, BoE or PBoC, US data, trade, oil, the financial system, shipping chokepoints, or war between powers. Each topic shows only one headline.

![The Dashboard](docs/media/dashboard.png)

---

## Sectors

Sectors ranks the 11 sector funds and 25 theme funds (or 91 industries) by their move over the day, the week or the month. Each card has a bar showing its distance from SPY. Before the open the cards show the funds' pre-market moves.

Choosing a sector or theme lists every stock of $2bn and up inside it. Each stock shows its themes, relative volume, change, gap, weekly move, volume against an average day, pre-market and previous-day ranges, top headline and a sparkline. The list has the same chips as the scanner (Outside Day, Has News, Gaps, Inside Day, Day 2/3) and a count of names advancing above their previous-day high or declining below its low.

![The Sectors page](docs/media/sectors.png)

---

## The bias and Market Pulse

### The bias

Every desk (the stock market and each futures contract) has a bias from &minus;100 to +100. It is built from families of evidence: intraday structure, rates and the dollar, credit risk appetite, the day's economic releases, participation (sectors, leaders and rotation) and the index levels. Each desk weighs its families by the session it is in, and the score is taken over the full weight, so missing data counts as no vote rather than being reweighted away.

| Grade | Score | Also requires |
|---|---|---|
| Strong | 50+ | At least 60% of the weight reporting, and two families agreeing |
| Moderate | 30+ | |
| Weak | 10+ | |
| Neutral | under 10 | |

Dealer gamma, the VIX, moving averages and event risk are shown beside the bias but never vote in it.

### Market Pulse

Market Pulse reads stocks, bonds, the dollar, gold, silver, oil and bitcoin against each other. Each market's move is measured against its own usual day, so a 1% move in bonds and a 1% move in bitcoin are not treated as equal.

- **A fear-to-greed scale** of risk appetite, weighted stocks 40, the VIX 25, credit 20 and bitcoin 15.
- **The pattern** the markets make together: risk-on, risk-off, a rates shock, rates relief, forced selling, an everything rally, everything sold, stocks alone, mixed or quiet.
- **Six spans**, from one day to one year, so the day can be read against the month and the year.

It is context only: it feeds neither the bias nor any score.

---

## Ask Gexy

Ask Gexy is an AI analyst in a side panel, opened from the status bar beside any page. It runs on a configurable language model (Claude Haiku in this build), with free models as fallbacks. It answers from the desk itself:

- **What it reads:** a digest of the page it is opened over, plus 13 tools: any scanner row or the whole list, bars, the wire, levels, index heavyweights, event risk, earnings, the calendar, the sessions, and around 40 named panels across the app, including source health. It can use up to six rounds of tools for one answer.
- **Checked figures:** every number in an answer is matched against the data it was given. A figure that does not match is flagged as unverified under the answer.
- **Suggested questions** for each page.

![Ask Gexy answering beside the scanner](docs/media/ask.png)

---

## Settings and interface

- **Three interfaces:** Quiet, Luminous Glass and a sidebar layout. The top bar can show page names or icons.
- **12 colour themes.**
- **Price feed:** a real-time feed from the user's own Webull account, or the free delayed feeds alone, with a line showing the feed's health.
- **Alerts:** on or off, desktop notifications, sound, which signal types alert, a minimum score and a test alert.

**Header.** The current session (Asia, London, the pre-market, New York morning, midday and afternoon, after the close, the Globex halt, weekends and holidays), a countdown to the open or the close, and the New York clock.

**Status bar.** How many data sources are live, each with its state and age, the news feeds, and a clock check that flags any card showing the wrong moment. A failed source takes down only the panels that depend on it.

---

## Architecture

```mermaid
flowchart LR
    subgraph Data
        M["Market data<br/>quotes · bars · trades · screener"]
        O["Option chains"]
        G["Agencies<br/>BLS · BEA · Census · EIA<br/>Treasury · Fed · SEC"]
        N["News<br/>~45 publisher feeds"]
    end
    M --> C
    G --> C
    N --> C
    O --> C
    O --> Y["Gamma service<br/>chains → gamma → levels"]
    Y --> C
    Y --> D[("Postgres<br/>session snapshots")]
    C["Collector and engine<br/>levels · signals · scores · bias"] --> W["Web app"]
    C --> L["Language model"]
    W --> L
```

| Component | Role | Built with |
|---|---|---|
| **Web app** | The pages, charts and alerts; polls the engine, faster during the session | Next.js 15, React 19, TypeScript (strict), Tailwind CSS 4, Lightweight Charts 5 |
| **Collector and engine** | Polls each source on its own schedule into one in-memory snapshot, so no page waits on a fetch. Computes levels, signals, scores, bias and breadth, and logs every signal with its outcome | Python 3.11, FastAPI |
| **Gamma service** | Reads the option chains, re-prices gamma, builds the strike book and its levels about every 30&ndash;40 seconds, and records the session | Python 3.11, FastAPI, Postgres (Supabase) |
| **Language model** | Ask Gexy, and reading major stories for their size and direction | OpenRouter |

### Data

| Data | Source | Timeliness |
|---|---|---|
| US stock quotes, bars and trades | Market data feeds, plus an optional real-time Webull account feed | Streaming to 15 minutes delayed |
| Market-wide stock screen | Screener data for every US stock of $300m and up | 15 minutes delayed |
| Option chains | Listed option chains | 15 minutes delayed |
| Futures | Futures quotes and bars | About 10 minutes delayed |
| Economic releases | Bureau of Labor Statistics, Census Bureau, Bureau of Economic Analysis, Energy Information Administration | As published |
| Rates and policy | U.S. Treasury, Federal Reserve, TreasuryDirect | As published |
| Filings and insider trades | SEC EDGAR | As filed |
| News | About 45 publisher feeds | As published |
| Index weights and fund members | The fund issuers' published holdings | Daily |

### Quality

2,755 Python tests and 246 TypeScript tests, with strict TypeScript, ESLint, Ruff and mypy. Many of the tests are pinned to real cases the app once got wrong: a session boundary, a market holiday, a feed's quirk, a stock split.

---

## Limitations

- **Not financial advice.** GEXYGEN is a research tool. Nothing it shows is a recommendation to buy or sell.
- **Delayed where the data is free.** Option chains and the market-wide screen run 15 minutes behind and futures about 10. Tracked stocks trade live through the stream or a Webull account.
- **GEX is a model.** It assumes dealers are long calls and short puts. Real positioning is not public, so the levels are estimates of where hedging sits.
- **Scores and bias are judgement.** The weights are set by hand and logged against outcomes so they can be tested.
- **Volume profiles are approximate**, built from 5-minute bars.
- **Desktop first.** Built for wide screens (1280px and up) on Windows.

---

<p align="center"><sub>GEXYGEN is a private project. This repository documents the application; its source code is not public.</sub></p>
