# LLM Market Copilot MVP

A lightweight market brief generator built with LangChain, LangGraph, EODHD APIs, and Streamlit. This tool turns stock questions into short, repeatable market briefs backed by real data.

## Features

- **Query-first design**: Ask natural language questions about stocks
- **Tool-backed outputs**: All metrics come from actual API calls, no guessing
- **Consistent formatting**: Markdown briefs with sections (Snapshot, Metrics, What it might mean, Caveats)
- **Two-pane UI**: Brief on left, structured metrics on right
- **Optional parameters**: Force inclusion of fundamentals, risk metrics, or headlines for consistency

## What It Does

You provide:
- A ticker (e.g., `AAPL.US`)
- A time window in trading days (e.g., 60 or 120)
- A free-form query (what you want to know)
- Optional parameters for forcing certain sections

It returns:
1. A short, readable market brief in Markdown
2. A set of tool-backed artifacts (raw metrics) the UI renders

## Prerequisites

- Python 3.10+
- An [EODHD API key](https://eodhd.com/) (free tier available)
- An [OpenAI API key](https://platform.openai.com/)

## Installation

1. **Clone or create the project**:
   ```bash
   cd /Users/chetanreddygr/Documents/LLM\ Market\ Copilot
   ```

2. **Create a Python virtual environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up your API keys**:
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` and fill in your actual API keys:
   ```
   EODHD_API_KEY=your_key_here
   OPENAI_API_KEY=your_key_here
   ```

## Project Structure

```
LLM Market Copilot/
├── copilot.py          # Core engine: tools, agent, run_query()
├── app.py              # Streamlit UI
├── requirements.txt    # Python dependencies
├── .env.example        # Template for environment variables
├── .env                # Your actual API keys (create from .env.example)
└── README.md           # This file
```

### copilot.py - The Engine

Contains everything that makes the copilot work:

- **Helper functions**: `normalize_ticker()`, `_safe_json_loads()`, `get_eod_prices_raw()`
- **Data tools** (LangChain tools):
  - `last_n_days_prices`: Compact price window summary
  - `fundamentals_snapshot`: PE, PB, market cap, sector, beta
  - `latest_news`: Recent headlines
  - `risk_metrics`: Volatility and max drawdown
  - `eod_prices`: Raw OHLCV rows (escape hatch for custom calculations)
- **Agent setup**: ReAct agent with strict system prompt
- **Main API**: `run_query()` function that takes inputs and returns brief + artifacts

### app.py - The UI Shell

A Streamlit application with:

- **Sidebar inputs**: Query text, default ticker, window, optional parameters
- **Two-pane output**: Brief on left, metrics on right
- **Metrics renderer**: Displays price, fundamentals, risk, and headlines in a clean layout

## Usage

### Run the Streamlit app:

```bash
streamlit run app.py
```

This opens an interactive browser interface at `http://localhost:8501`.

### Example queries:

**Baseline brief (return + valuation + headlines)**:
```
For AAPL.US, compute total return over the last 60 trading days. 
Fetch PE and PB. Pull 5 latest headlines. Brief interpretation.
```

**Risk-first workflow (volatility + drawdown, no news)**:
```
For MSFT.US, last 90 trading days. 
Compute annualized volatility and max drawdown. Keep it short. No headlines.
```

**News-only context (themes, no metrics)**:
```
For NVDA.US, pull 7 latest headlines. 
Summarize what changed in 6-8 lines. Reference themes, not every headline.
```

## Technical Architecture

The project follows a clean separation of concerns:

```
┌─────────────────────────────┐
│    Streamlit UI (app.py)    │
│  - Sidebar inputs           │
│  - Two-pane layout          │
│  - Metric rendering         │
└──────────────┬──────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  run_query() function (copilot)  │
│  - Build user prompt             │
│  - Call agent                    │
│  - Extract artifacts             │
│  - Return brief + metrics        │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  LangGraph ReAct Agent           │
│  - Tool selection & execution    │
│  - System prompt enforcement     │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  LangChain Tools (5 total)       │
│  ├─ last_n_days_prices           │
│  ├─ fundamentals_snapshot        │
│  ├─ latest_news                  │
│  ├─ risk_metrics                 │
│  └─ eod_prices                   │
└──────────────┬───────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│  External APIs                   │
│  ├─ EODHD (prices, news, etc)    │
│  └─ OpenAI (LLM)                 │
└──────────────────────────────────┘
```

## Why This Architecture?

1. **Reusability**: The engine in `copilot.py` works independently. You can swap Streamlit for FastAPI later without rewriting core logic.
2. **Testability**: Data tools can be tested in isolation.
3. **Maintainability**: Product logic is in one place, not scattered across a notebook.
4. **Clarity**: Clear separation between "what it computes" (copilot.py) and "how it looks" (app.py).

## Key Design Decisions

### Query-first UI
- Users think in questions, not checkboxes
- Optional parameters are for team enforcement, not the primary input
- Defaults provide guardrails when queries are vague

### Tool-backed artifacts
- No re-fetching APIs inside Streamlit
- The agent already called tools once, we reuse those results
- Metrics are auditable and traceable

### Strict system prompt
- Keeps the agent from drifting into guessing mode
- Forces tool use instead of hallucination
- Consistent output structure

## Common Issues & Fixes

### API errors
- Double-check that your `.env` file has valid API keys
- Make sure you have active subscriptions (especially for EODHD and OpenAI)
- Some tickers may not have news or detailed fundamentals data

### Missing data
- Some older or less-traded tickers may have sparse data
- The tools return helpful error messages when data is unavailable
- The Streamlit UI will show warnings instead of crashing

### Token usage
- The `eod_prices` tool returns raw rows; avoid using it unless necessary
- Wider windows = more tokens. The default 60 days is a good balance

## Small Extensions

These fit naturally into the MVP:

1. **Multi-ticker compare**: Same query logic, return side-by-side summary
2. **Scheduled briefs**: Run daily/weekly for a watchlist, push to Slack
3. **Caching**: Cache results by `(ticker, window)` to avoid repeated API calls
4. **FastAPI wrapper**: Wrap `run_query()` so other apps can call the same backend
5. **Custom indicators**: Use the `eod_prices` tool to add rolling averages, ATR, etc.

## References

- [EODHD API Documentation](https://eodhd.com/financial-apis/)
- [LangChain Documentation](https://python.langchain.com/)
- [LangGraph Documentation](https://github.com/langchain-ai/langgraph)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Original FreeCodeCamp Article](https://www.freecodecamp.org/news/build-an-llm-market-copilot-with-langchain/)

## License

This is an educational project based on the FreeCodeCamp tutorial.

## Notes

- This MVP is designed for internal use. Add authentication and rate limiting if deploying to production.
- Keep your API keys secure. Never commit `.env` to version control.
- The model uses `gpt-4o-mini` for cost efficiency. Adjust in `copilot.py` if needed.
