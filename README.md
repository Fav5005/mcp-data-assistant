# mcp-data-assistant
# MCP Data Assistant

A beginner-friendly Model Context Protocol (MCP) server built with the official **MCP Python SDK** (`mcp.server.fastmcp.FastMCP`). It exposes four structured analytical tools for inspecting tabular JSON datasets (a list of row dictionaries).

## What's Inside

```text
mcp_data_assistant/
├── server.py              # Official FastMCP server (stdio transport)
├── analytics.py           # Pure-Python analytical functions & input validation
├── sample_datasets.py     # Loader for bundled JSON sample datasets
├── run_sample.py          # Zero-dependency quick runner for all four tools
├── test_analytics.py      # Unit tests for all four tools and error handling
├── data/
│   ├── sales_orders.json
│   ├── student_scores.json
│   └── sensor_readings.json
├── pyproject.toml         # Project metadata and dependencies (PEP 621)
├── requirements.txt       # Pip fallback requirements
└── README.md
```

## Available Tools

| Tool Name | Parameters | Returns |
| --- | --- | --- |
| `profile_dataset` | `dataset: list[dict]` | Row count, column count, dimensions, column names, and inferred column types (including mixed/empty/nullable flags). |
| `calculate_statistics` | `dataset: list[dict]`, `columns?: list[str]` | Descriptive stats (`count`, `missing_count`, `sum`, `mean`, `median`, `std_dev`, `population_std_dev`, `min`, `q1`, `q3`, `iqr`, `max`) for numeric columns plus any skipped non-numeric columns. Booleans are excluded from numeric calculations. |
| `find_missing_values` | `dataset: list[dict]` | Missing counts and percentages per column, total missing cells, and overall missing percentage. Treats `None`/`null`, empty strings `""`, whitespace-only strings `"   "`, and `NaN` as missing. |
| `detect_duplicates` | `dataset: list[dict]`, `subset?: list[str]` | Unique count, duplicate record count, duplicate percentage, 0-based duplicate row indices, and grouped duplicate examples. |

Every MCP tool returns a consistent structured envelope:

```json
{
  "ok": true,
  "tool": "profile_dataset",
  "result": { ... }
}
```

On invalid input, the tool catches `DatasetValidationError` and returns a clean error payload instead of crashing the server:

```json
{
  "ok": false,
  "tool": "profile_dataset",
  "error": {
    "type": "validation_error",
    "message": "Dataset cannot be empty. Provide at least one row."
  }
}
```

## Prerequisites

- Python **3.11 or newer**
- Either [`uv`](https://docs.astral.sh/uv/) (recommended) or `pip` + `venv`

## Installation

### Option 1: Using `uv` (recommended)

```bash
cd mcp_data_assistant
uv venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
uv pip install -e ".[dev]"
```

### Option 2: Using `pip` and `venv`

```bash
cd mcp_data_assistant
python3 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Running the Sample Analytics (No SDK Required)

You can test the four analytical functions immediately using Python's standard library:

```bash
python3 run_sample.py
python3 run_sample.py student_scores
python3 run_sample.py sensor_readings
```

## Running the MCP Server via `stdio` Transport

After installing the dependencies above, start the server using standard input/output (`stdio`):

```bash
python3 server.py
```

How `stdio` transport works:
- An MCP host launches `python3 server.py` as a subprocess.
- JSON-RPC requests arrive on `stdin`, and structured JSON-RPC responses are written to `stdout`.
- Diagnostic logging in `server.py` is explicitly routed to `stderr` so it never corrupts the `stdout` protocol stream.
- The process stays running until the host closes the `stdin` stream or sends an interrupt signal.

### Inspecting Tools Locally with the MCP CLI

Because `requirements.txt` and `pyproject.toml` install `mcp[cli]`, you can launch the official MCP Inspector locally once dependencies are installed:

```bash
mcp dev server.py
```

### Example Local `stdio` Client Configuration (Untested Template)

If you choose to wire this server into a local MCP host that supports `stdio` servers, adapt the following example configuration to your machine's absolute paths:

```json
{
  "mcpServers": {
    "mcp-data-assistant": {
      "command": "/ABSOLUTE/PATH/TO/.venv/bin/python",
      "args": ["/ABSOLUTE/PATH/TO/mcp_data_assistant/server.py"]
    }
  }
}
```

## Running Tests

Using Python's built-in `unittest` runner (zero extra packages needed):

```bash
python3 -m unittest -v test_analytics.py
```

Or with `pytest` after installing dev dependencies:

```bash
pytest -v
```

Note that `TestMCPServerWrappers` automatically runs when the `mcp` package is installed in your active Python environment, and cleanly skips otherwise.

## Testing & Compatibility Scope (Honest Disclosure)

- **Verified in this environment**:
  - `analytics.py`, `sample_datasets.py`, `run_sample.py`, and the `unittest` suite covering all four analytical functions and validation edge cases run on Python 3.11.2.
  - `server.py` passes Python syntax compilation (`python3 -m py_compile server.py`).
- **Not tested in this environment**:
  - Live `mcp` Python SDK runtime execution over `stdio` (because `mcp` and `pip` are not pre-installed in this sandbox).
  - Remote connectivity (HTTP / SSE / Streamable HTTP).
  - Compatibility with any specific external AI client or desktop application.
