# Documentation Agent

A PydanticAI agent that answers questions about the [Evidently](https://github.com/evidentlyai/docs) documentation with RAG. It comes with a Streamlit chat UI, Logfire tracing and an evaluation pipeline.

This is the AI Engineering Buildcamp code as of the end of module 6 (evaluation).

## Requirements

- Python 3.13
- [uv](https://docs.astral.sh/uv/)
- An OpenAI API key (the agent uses `gpt-4o-mini`)
- A Logfire write token

## Setup

Install the dependencies:

```bash
uv sync
```

Create a `.env` file in the project root:

```bash
OPENAI_API_KEY=sk-...
LOGFIRE_TOKEN=...
# only needed for notebooks/logfire_data_export.ipynb
LOGFIRE_READ_TOKEN=...
```

`app.py` calls `logfire.configure()` at startup. Without `LOGFIRE_TOKEN` (or a local `logfire auth` login) it fails with "You are not logged into Logfire".

## Running

### Streamlit chat UI

```bash
make streamlit
# or
uv run streamlit run app.py
```

Then open http://localhost:8501.

To make it reachable from other machines (for example on a server):

```bash
uv run streamlit run app.py --server.address 0.0.0.0 --server.port 8501 --server.headless true
```

### Command-line chat

```bash
make run
# or
uv run python main.py
```

Type `stop` to exit.

### First run

On the first start the agent downloads the Evidently docs from GitHub, builds a search index and saves it to `.cache/documentation_tools.pkl`. Later starts load the cache. To rebuild the index, delete `.cache/documentation_tools.pkl`.

## Tests

```bash
make tests        # all tests
make tests-judge  # LLM-judge tests, 4 workers in parallel
```

The tests call the OpenAI API, so they need `OPENAI_API_KEY`.

## Evaluations

See [evals/README.md](evals/README.md). In short:

```bash
# Manual (human-labeled) evaluation
uv run python -m evals.manual.run --limit 5
uv run streamlit run evals/manual/app.py

# Synthetic evaluation
uv run python -m evals.synthetic.run --limit 10
uv run streamlit run evals/synthetic/app.py
```

## Project layout

| Path | What it is |
| --- | --- |
| `doc_agent.py` | Agent config, system prompt, run helpers |
| `tools.py` | Docs download, search index, search tools |
| `models.py` | Structured output (`RAGResponse`) |
| `app.py` | Streamlit chat UI |
| `main.py` | Command-line chat |
| `cost_tracker.py` | LLM cost tracking |
| `evals/` | Manual and synthetic evaluations, LLM judges |
| `tests/` | Agent and judge tests |
| `trace_replay/` | Converts Logfire traces back into agent messages |
| `notebooks/` | Logfire data export |
