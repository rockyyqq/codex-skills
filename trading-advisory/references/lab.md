# The lab

Everything here is outside the family plan. Nothing in this file is a plan input.

## Where it lives

The lab is a separate workspace, not part of this skill repository or the family
plan. Set `$env:TRADINGLAB_ROOT` to its location before running a job. Do not
put a machine-specific path in the skill.

| Item | Path |
|---|---|
| Lab root | `$env:TRADINGLAB_ROOT` |
| Tool source | `$env:TRADINGLAB_ROOT\TradingAgents\` - shallow clone of `TauricResearch/TradingAgents`, Apache-2.0 |
| Runs and reports | `$env:TRADINGLAB_ROOT\runs\` - where the household reads output |
| Run log and the wall | `$env:TRADINGLAB_ROOT\README.md` |
| Python environment | `%LOCALAPPDATA%\tradinglab\venv\` - deliberately outside OneDrive, because a synced virtual environment wastes bandwidth and can corrupt itself |

Keep the lab root outside the plan workspace. The separation is what prevents
stream output from becoming a plan input.

## State of an installation

Record the installed `tradingagents` version, Python version, installation date,
and provider/model used for each run. Until an end-to-end run has succeeded on
that installation, call the pipeline unverified. An installation record is not
evidence that analysis works.

## What a run needs

**A model provider.** One of these, set in the lab's environment:

| Provider | Variable |
|---|---|
| OpenAI | `OPENAI_API_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |
| Google | `GOOGLE_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| Qwen | `DASHSCOPE_API_KEY` or `DASHSCOPE_CN_API_KEY` |
| GLM (Zhipu) | `ZHIPU_API_KEY` or `ZHIPU_CN_API_KEY` |
| MiniMax | `MINIMAX_API_KEY` or `MINIMAX_CN_API_KEY` |
| Groq, Mistral, Moonshot, OpenRouter, NVIDIA, xAI | the matching `*_API_KEY` |
| A local model | no key needed - run Ollama and set `llm_provider: "ollama"` |

Optional: `FRED_API_KEY` for macro series, `ALPHA_VANTAGE_API_KEY` for a second price source,
`SEC_EDGAR_USER_AGENT` so the SEC can reach the household rather than the project.

**Where the data comes from.** Yahoo Finance for prices and for non-US statements, SEC EDGAR for US
filings, FRED for macro, StockTwits and Reddit for sentiment. This is the same free-data layer
`investment-review` in its price-only technical mode already documents - the tool is not distinctive in what it fetches, only
in what it does with it. Hong Kong (`.HK`) and mainland (`.SS`, `.SZ`) tickers are supported.

## Running a job

Point output at the lab so runs stay together:

```powershell
$labRoot = $env:TRADINGLAB_ROOT
if (-not $labRoot) { throw 'Set TRADINGLAB_ROOT to the TradingLab workspace before running.' }
$env:TRADINGAGENTS_DATA_DIR = Join-Path $labRoot 'runs'
```

Then either the interactive CLI (`tradingagents`, from the lab venv) or, for something repeatable, a
scripted run with the flags supplied up front:

```powershell
$env:TRADINGAGENTS_LLM_PROVIDER = 'openai'
$env:TRADINGAGENTS_QUICK_THINK_LLM = '<fast model>'
$env:TRADINGAGENTS_DEEP_THINK_LLM = '<reasoning model>'
& "$env:LOCALAPPDATA\tradinglab\venv\Scripts\tradingagents.exe" `
    --ticker 0941.HK --date 2026-10-02 `
    --analysts market,news,fundamentals `
    --save --no-show
```

Pin the model IDs rather than accepting a moving default, so the note can say what produced it. A
model name that resolves to something different next month makes the record worthless.

## What a run costs, and how to spend less

Every run spends tokens on the provider's account. The bill scales with the number of analysts, the
debate rounds, the risk rounds, and how much text each step reads. To spend less: fewer analysts, one
debate round, one risk round, a cheaper quick-think model, and a narrower question. Decide the budget
before a batch, not after.

## When a run fails

- **No key, or the wrong variable name for the chosen provider** - the run stops before it starts.
  This is the expected state until the household supplies one.
- **Started without a terminal and missing an answer** - the run stops and names the flag or variable
  to set. Set it rather than guessing.
- **Provider rate limits or timeouts** - retry, then record the failure as the run's outcome. A run
  that did not complete produced no view, and the note says that.
- **Data gaps.** Yahoo cannot date a statement by when it was published, so a past-dated run is told
  non-US statements are withheld rather than being served a figure that may not have existed yet.
  Treat a thin report as a data limit, not as a signal.

Record every failed run in the log too. A log that only contains successes is a backtest with the
losers deleted.

