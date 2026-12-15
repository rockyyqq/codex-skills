---
name: investment-review
description: Review one investment end to end or read a listed security's price history on its own. The investment-review mode tests the claim, checkability, valuation, alternatives and existing ownership; the price-only technical mode reads trend, levels, indicators, volume and risk arithmetic, including position sizing only when account and risk inputs are supplied. Use for "is X worth holding", "should I buy X", "what does this chart say", "where are support and resistance", or "how should I size this position". Covers shares, indices, funds, ETFs, deposits, bonds and leveraged products. Not for portfolio construction or allocation (use wealth-advisory), the separate TradingAgents stream (use trading-advisory), or appraising research evidence (use research).
---

# Investment Review

Review one investment. Output is a single document: what the instrument is, what
the case for it claims, what the price history shows, what it is worth against
the alternatives, and whether the household already owns it.

The skill has two modes:

- **Investment-review mode** - a claim or holding decision needs an end-to-end
  instrument, claim, price, valuation and ownership review.
- **Price-only technical mode** - the question is only what price and volume
  history show on a declared timeframe, or how a level, stop and account risk
  translate into a position size. Read
  `references/technical-analysis-workflow.md` before using this mode.

Choose by the question. A pure chart or level question uses the technical mode.
A claim or ownership question uses the full review mode, which still includes a
price reading but reports it separately. Do not turn a technical reading into a
thesis about value, and do not turn a thesis into evidence about price.

In investment-review mode, the review ends by handing the decision to the plan.
It does not make it.

## The rule that holds this together

**Report the case reading and the price reading in separate sections. Never
combine them into a verdict. Where they disagree, name the disagreement and
stop.**

The failure this prevents is **cross-domain false confirmation** - a
beaten-down chart making a weak thesis feel confirmed, or a rigorous-sounding
thesis making a downtrend feel like an opportunity. **Price and narrative
agreeing is one piece of evidence, not two.** It is the same error as stacking
three indicators, extended to fundamentals.

A worked case: the chart showed a year of selling on a tenth of normal volume
while the bull case claimed the market was wrong. **The disagreement was the
finding.** Averaging the two readings would have destroyed the answer.

## Workflow

**0. What is this instrument?** Before anything else. A share, an index, a fund,
a deposit, a bond, a leveraged product - each carries a different bundle of
checks, and two similarly named indices can be entirely different things.
Read `references/instrument-types.md` for the bundle that applies.

**1. The claim.** Source, date, the claimant's own words, restated as
predictions, and whether it is a claim or a decision.
Read `references/claim-intake.md`.

**2. Is it checkable?** Predictions with dates and numbers can be tested. Vague
ones get restated first, and the restatement is labelled as one.

**3. Does it address the price?** A thesis with no valuation is half an
argument, and the missing half decides the return.

**4. Does the mechanism support the conclusion?** One published bull case
argued for both doubled profit *and* a transition to low-capex maturity. Those
cannot both pay you.

**5. The price reading.** Use this skill's price-only technical mode and
`scripts/analyse.py`. Report its output unmodified, under its own heading, with
its timeframe and adjusted/unadjusted basis stated.

**6. Valuation against the alternative.** Earnings yield against the hurdle
rate; the multiple against peers. Read `references/valuation-spreads.md`.

**7. Look-through.** Does the household already own this exposure, through a
fund, an index or another holding? This step ended three separate reviews in one
week with the answer "you already own it".

**8. What this settles, and what it does not.** Name the open questions
explicitly. Then hand the decision to the plan.

## Opening summary block

Eight rows, no score. A rating is a combined verdict, which is the one thing
this review forbids - and a headline number travels without its caveats.

```
| | |
|---|---|
| **Instrument** | What it is, in one line |
| **Claim as stated** | Whose, or "none" |
| **Claim testability** | Checkable / Partly / Unfalsifiable |
| **Evidence verified** | n of 8 sections checked against source |
| **Price reading** | One line, from the technical mode, unmodified |
| **Valuation spread** | vs the hurdle rate, with the hurdle named |
| **Already owned** | Yes/No, with the fund and rank |
| **Action** | None indicated / Available / Blocked by rule |
```

## Non-negotiables

**No claim, no review.** If nobody has stated one, that is the finding, and it
is written first. An absent claim is not a reason to skip section 1 - it is the
most useful thing the review can produce.

**A decision is not a claim.** "Held for life, no exit condition" is a
decision. It stands on a claim, and if that claim is unrecorded the position
cannot be tested, cannot be exited on evidence, and cannot be added to on
principle.

**Include the assistant's own prior claims.** A recommendation made last week is
a claim like any other, with the same requirement for a source and a date. In
one worked example the only stated claim was the assistant's, and the
load-bearing part of it had already been refuted by the household's own
evidence.

**Steelman.** Review the strongest version of the case. Refuting a straw man
costs a page and proves nothing.

**Valuation is relative.** An earnings yield means nothing alone. Name the
hurdle rate and state the spread.

**Declare the adjustment basis before reading any level.** The same security, on
the same day, produced "extremely oversold" from an unadjusted series and
"mid-range" from an adjusted one. An unadjusted series carries an artificial
fall on the ex-dividend date that never happened as a market move.

**Reconcile sources that disagree.** When two feeds give different highs or
different readings, find the cause before reporting either. Dividing the
trailing dividend out of the higher figure is often enough to close the gap.

**Peers are fetched, never recalled.** A multiple quoted from memory is not
evidence.

**Every figure carries a source and a date.** Where a date is unavailable - some
forums serve none to a logged-out browser - say the date is missing rather than
inferring one.

**Sizing is mode-specific.** In investment-review mode, no entry, stop, target,
share count or position size appears in the review. The price-only technical
mode may calculate a size only when the request supplies the account size and
risk per trade. It never enters a plan or overrides the household's mandate.

**Say CANNOT JUDGE when it applies.** No claim, no reachable data, no
statements - say so plainly rather than assembling a thin review that looks
complete.

## Price-only technical mode

Read the chart, then say what it does and does not support. This mode describes
the distribution of past prices; it does not forecast what price will do next.
The full procedure is in `references/technical-analysis-workflow.md`.

1. **Start with real, attributed data.** Never analyse from a remembered price.
   Name the provider and as-of date. Use `scripts/analyse.py` for daily history
   and `references/data-sources.md` when a source fails or a fallback is needed.
2. **Establish structure before indicators.** Declare the timeframe, trend,
   relevant support and resistance, and volume confirmation. Read
   `references/chart-reading.md`.
3. **Choose only indicators that answer the question.** Read
   `references/indicators.md`. A moving average, RSI and MACD are
   transformations of the same price series; agreement among them is not
   independent confirmation.
4. **Size only on request and only with complete inputs.** If the output
   includes an actionable entry and stop, follow `references/risk-and-sizing.md`
   and require the account size and risk per trade. No position size without
   both.
5. **Name the invalidation.** State the price or level at which the reading is
   wrong. "Where is support" has an answer; "will it hold" does not.

Technical-mode non-negotiables: declare the timeframe and adjustment basis;
separate observation from prediction; state that pattern identification is
partly retrospective; never treat a win rate as an edge without payoff; never
claim a strategy works without an out-of-sample record; and never let a price
reading override a plan's agreed limits.

## Boundaries and routing

| Request | Mode or skill |
|---|---|
| Is this investment, or a claim about it, sound? | `investment-review`, full review mode |
| What does the price history show, with no claim attached? | `investment-review`, price-only technical mode |
| Does it belong in this plan, and at what allocation? | `wealth-advisory` |
| What does the separate outside-tool trading stream say? | `trading-advisory` |

Do not put a price reading into the plan's language of limits and targets. A
trend is an observation; the agreed mandate prevails over it.

## Scripts

`scripts/appraise.py` supports full review mode: it builds the spread table -
earnings yield and dividend yield against the hurdle rate, and against a peer
set - and runs the look-through against the household's holdings file. It
records the claim so a later review can check whether the prediction came true.

`scripts/analyse.py` is the technical-mode price reader. It fetches daily OHLCV
and reports trend, moving averages, RSI, MACD, ATR, Bollinger position, volume
against its average, and recent swing levels. It does not rank, score or
recommend.

`scripts/valuation.py` reads official price-earnings and dividend-yield figures
for China index codes from the China Securities Index Company and converts P/E
to earnings yield. `scripts/opend_probe.py` checks whether a broker OpenD gateway
is reachable and reads a snapshot or daily bars when it is. Both follow the
source and failure rules in `references/data-sources.md`.

## References

- `references/instrument-types.md` - the review bundle for each instrument type.
  Read the section for the instrument in front of you.
- `references/claim-intake.md` - the four sources, the three states, and two
  worked examples in full.
- `references/valuation-spreads.md` - earnings yield, dividend yield, the hurdle
  rate, and what a spread over cash means.
- `references/sources.md` - what each data source covers, what it fails on, and
  the traps found by using them in claim and ownership review.
- `references/technical-analysis-workflow.md` - the full price-only technical
  mode: limits, data, structure, indicators, risk and deliverables.
- `references/chart-reading.md` - trend, support and resistance, volume
  confirmation, chart patterns and multiple timeframes.
- `references/indicators.md` - the standard indicator set and common
  misreadings.
- `references/risk-and-sizing.md` - stops, R multiples, expectancy, position
  sizing and why hit rate alone is insufficient.
- `references/data-sources.md` - free price-history and valuation sources, what
  each covers, and how to distinguish a failed fetch from a quiet market.
