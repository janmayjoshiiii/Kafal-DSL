
# Quickstart

This quickstart takes you from **zero** to your **first Kafal backtest** in a few minutes.

You will:

- Install Kafal.
- Run a demo strategy from the CLI.
- Embed Kafal in Python.
- Understand the `run()` outputs (plots, strategy, features).
- See how to plug in your own OHLCV data.

---

## 1. Install Kafal

### 1.1 Using pip

```bash
pip install kafal
```

This installs:

- The Kafal runtime (interpreter, strategy engine, portfolio engine).
- The `kafal` CLI tool.

### 1.2 Check the install

```bash
kafal version
```

You should see a version string like:

```text
kafal 1.0.0
```

If this fails, double‑check your Python environment and make sure the `kafal` script is on your PATH.

---

## 2. Your first script with the CLI

The CLI is the fastest way to see something work.

### 2.1 Create a new script from the EMA template

```bash
kafal new ema_demo
```

This creates `ema_demo.kf` containing a simple EMA crossover strategy:

```kf
Simple EMA crossover strategy template
lenfast 10
lenslow 30

fast ema(close, lenfast)
slow ema(close, lenslow)

plot(close) - title Close
plot(fast)  - title Fast EMA color rgba(0,255,0,0.9)
plot(slow)  - title Slow EMA color rgba(255,0,0,0.9)

longcond  crossover(fast, slow)
shortcond crossunder(fast, slow)

// Modern trading API
trade.long(longcond,  size = 1.0)
trade.short(shortcond, size = 1.0)
```

You can open this file in any editor and tweak it.

### 2.2 Run the script on demo OHLCV data

```bash
kafal run ema_demo.kf
```

What this does:

- Loads the `.kf` script.
- Uses a built‑in synthetic OHLCV DataFrame:
  - 200 bars of hourly data.
  - Gently trending close.
  - Fixed spread between high and low.
- Runs in **strategy** mode.
- Prints a **brief stats summary**, for example:

```text
File ema_demo.kf
Mode strategy
netprofit     1234.56
maxdrawdown   -345.67
winrate       0.54
trades        42
exposure      0.78
sharpe        1.23
```

If there is a runtime error, the CLI prints a clear “Kafal msg ...” line and exits non‑zero so you can catch it in scripts or pipelines.

### 2.3 Validate a script without running a full backtest

Use `check` to validate syntax and sandbox rules:

```bash
kafal check ema_demo.kf
```

This:

- Runs the script on a tiny DataFrame.
- Ignores outputs.
- Reports syntax and safety errors, then prints:

```text
ema_demo.kf OK
```

if everything is valid.

---

## 3. Embedding Kafal in Python

Most real usage flows through Python, with your app providing the data and rendering charts or stats.

### 3.1 Minimal single‑symbol backtest

```python
import pandas as pd
from kafal.core.interpreter import KafalInterpreter

# 1) Load your OHLCV DataFrame
# DataFrame must have a datetime index and at least a 'close' column.
# 'open', 'high', 'low', 'volume' are optional but recommended.
df = load_ohlcv_for_symbol("SYM")  # your loader

# 2) Read a Kafal script from disk
code = open("ema_demo.kf", "r", encoding="utf-8").read()

# 3) Create the interpreter
intr = KafalInterpreter(
    initial_equity   = 100_000.0,
    commission_perc  = 0.0005,    # 5 bps per trade
    slippage         = 0.0,
    pyramiding       = 1,
    execution_mode   = "backtest",  # or "realistic"
)

# 4) Run in strategy mode
result = intr.run(code, df, mode="strategy")

strategy = result["strategy"]
equity   = strategy["equity"]    # pd.Series
pnl      = strategy["pnl"]       # pd.Series
position = strategy["position"]  # pd.Series
trades   = strategy["trades"]    # list[dict]
stats    = strategy["stats"]     # dict

print(stats)
```

Interpretation:

- `equity`: equity curve over time.
- `pnl`: per‑bar PnL (equity change).
- `position`: net position size per bar.
- `trades`: list of executed trades with fields like:
  - symbol, entry_time, exit_time, size, entry_price, exit_price, pnl, commission, bars_held, reason.
- `stats`: summarized performance:
  - netprofit, maxdrawdown, sharpe, winrate, trades, exposure.

### 3.2 Running in chart/research mode

Kafal supports three `mode` options:

- `mode="chart"`:
  - Focus on **visuals** (plots, shapes, fills, bgcolors, alerts, tables).
  - You can ignore strategy payload if you want.
- `mode="strategy"`:
  - Same visuals as chart.
  - Includes **strategy** payload (equity, pnl, trades, stats).
- `mode="research"`:
  - Focus on **features** (Series you register with `feature` in the script).
  - Visuals and strategy payload may be ignored by your host.

Example:

```python
# Chart mode: for indicators and overlays
chart_result = intr.run(code, df, mode="chart")
plots   = chart_result["plots"]    # list of plot definitions
fills   = chart_result["fills"]
alerts  = chart_result["alerts"]
tables  = chart_result["tables"]
meta    = chart_result["meta"]
inputs  = chart_result["inputs_schema"]

# Research mode: for factor pipelines
research_result = intr.run(code, df, mode="research")
features = research_result["features"]  # dict[str, pd.Series or scalar]
```

Your host app would:

- Map `plots` to chart lines.
- Map `fills` to shaded regions.
- Map `alerts` to notifications or markers.
- Read `inputs_schema` to build UI inputs (sliders, toggles, etc.).
- Use `features` for downstream analytics (factor backtests, ML features).

---

## 4. Anatomy of `run()` outputs

Every call to `KafalInterpreter.run` returns a dictionary:

```python
result = intr.run(code, df, mode="strategy")

print(result.keys())
# dict_keys([
#   "plots", "shapes", "hlines", "bgcolors",
#   "alerts", "fills", "tables",
#   "strategy", "meta", "inputs_schema",
#   "features", "mode"
# ])
```

### 4.1 Visuals layer

- `plots`: list of items like:

  ```python
  {
      "kind":  "plot",
      "value": pd.Series,    # what to plot
      "title": "Fast EMA",
      "color": "rgba(0,255,0,0.9)",
      "width": 2,
      # ... other style keys
  }
  ```

- `fills`: shaded areas between two Series:

  ```python
  {
      "kind":  "fill",
      "top":   pd.Series,
      "bottom": pd.Series,
      "color": "green",
      "alpha": 0.12,
      "title": "Band"
  }
  ```

- `shapes`, `hlines`, `bgcolors`, `alerts`, `tables`:
  - Structure depends on the corresponding DSL calls.
  - You parse these in your host app to draw on charts or show alerts.

### 4.2 Strategy payload

In `mode="strategy"`:

```python
strategy = result["strategy"]

equity   = strategy["equity"]      # pd.Series
pnl      = strategy["pnl"]         # pd.Series
position = strategy["position"]    # pd.Series
trades   = strategy["trades"]      # list[dict]
stats    = strategy["stats"]       # dict
```

These come from the underlying StrategyState or PortfolioState engines.

### 4.3 Inputs and meta

- `inputs_schema`:
  - Built from `input` lines in your script.
  - Example schema item:

    ```python
    {
        "name": "len_fast_int",
        "type": "int",
        "min": 2,
        "max": 100,
        "step": 1,
        "default": 10,
        "title": "Fast EMA length",
    }
    ```

  - Your host can use this to generate UI controls.

- `meta`:
  - Built from `define` lines in your script.
  - Typically includes `name`, `shortname`, and any other metadata you `define`.

---

## 5. Plugging your own OHLCV data

Kafal is designed so your app controls data access.

### 5.1 Single‑symbol (direct DataFrame)

The simplest path: pass a DataFrame with the symbol already selected.

Requirements:

- Index: datetime.
- Columns:
  - `close` required.
  - `open`, `high`, `low`, `volume` optional but strongly recommended.

Scripts can then directly use `open`, `high`, `low`, `close`, `volume` in expressions.

```python
df = load_ohlcv_for_symbol("AAPL")  # returns a DataFrame for AAPL only
result = intr.run(code, df, mode="strategy")
```

### 5.2 Multi‑symbol via host API (`request_ohlcv` / `requestsecurity`)

For portfolio strategies and cross‑symbol research, define host API functions.

A common pattern:

```python
import pandas as pd
from kafal.core.interpreter import KafalInterpreter

def request_ohlcv(symbol: str, timeframe: str) -> pd.DataFrame:
    # Return OHLCV DataFrame for the symbol/timeframe
    return load_ohlcv(symbol, timeframe)  # your own function

hostapi = {
    "request_ohlcv": request_ohlcv
}

intr = KafalInterpreter(
    initial_equity   = 100_000.0,
    commission_perc  = 0.0005,
    slippage         = 0.0,
    pyramiding       = 1,
    execution_mode   = "backtest",
)

df    = load_primary_frame()  # main timeline DataFrame, could be one symbol or index
code  = open("multi_symbol_strategy.kf", "r", encoding="utf-8").read()
result = intr.run(code, df, hostapi=hostapi, mode="strategy")
```

Inside the `.kf` script you can then write:

```kf
a_close requestsecurity("AAPL", "1D", "close")
b_close requestsecurity("MSFT", "1D", "close")
```

or, depending on your host and future API, use more advanced OHLCV requests.

---

## 6. Safety model: what scripts can and cannot do

Kafal scripts are **untrusted**. The runtime enforces a strict sandbox:

- No file I/O, no network, no OS access inside scripts.
- No Python `import` in expressions.
- No attribute access (`x.y`) or indexing (`x[0]`) in expressions.
- Only a **whitelisted set of functions** and operators is allowed.

The safe evaluator:

- Parses the expression AST.
- Blocks:
  - Attributes.
  - Subscripts.
  - Lambdas and comprehensions.
  - Imports.
- Enforces length and complexity limits on expressions.

If a script violates these rules, you get a clear error message with a `KAFAL-EXPR-*` code (for example `KAFAL-EXPR-ATTR` for blocked `.attr` access), which you can surface in your UI or logs.

---

## 7. Execution realism knobs

For backtests, the interpreter exposes key execution settings:

- `initial_equity`: starting capital.
- `commission_perc`: proportion of notional per trade.
- `slippage`: per‑unit slippage.
- `pyramiding`: how many entries in the same direction are allowed.
- `execution_mode`: `"backtest"` or `"realistic"`.
- `intrabar_model`: `"none"` or `"random_walk"`.
- `intrabar_steps`: number of synthetic intrabar price steps.

Example configuration:

```python
intr = KafalInterpreter(
    initial_equity   = 50_000.0,
    commission_perc  = 0.001,      # 10 bps
    slippage         = 0.01,       # e.g. 1 cent per share
    pyramiding       = 3,
    execution_mode   = "realistic",
    intrabar_model   = "random_walk",
    intrabar_steps   = 10,
)
```

Use:

- `backtest` + `intrabar_model="none"` when you want speed and a simple fill story.
- `realistic` + `intrabar_model="random_walk"` when you care about same‑bar order interactions and more realistic stop/limit behavior.

---

## 8. Quick mental checklist

When something does not work as expected, check:

1. **DataFrame shape**
   - Index is datetime.
   - `close` column exists.
   - `open`, `high`, `low`, `volume` correctly named.
2. **Mode**
   - Are you using `"chart"`, `"strategy"`, or `"research"` as intended?
3. **Host API**
   - If using `requestsecurity` / `request_ohlcv`, ensure those functions return a proper pandas DataFrame or Series with matching index.
4. **Sandbox errors**
   - Look at the error code (`KAFAL-EXPR-*`, `KAFAL-EXEC-*`, `KAFAL-HOST-*`) for hints.
5. **Execution settings**
   - Commission, slippage, pyramiding, leverage, and execution_mode can all change results.

Once this quickstart works end‑to‑end, you can move on to:

- `Strategy_cookbook.md` for more complex strategies.
- `Portfolio_backtesting.md` for multi‑symbol portfolios.
- `Execution_models.md` for a deep dive into how orders fill and how equity is computed.
