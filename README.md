---
title: LangGraph Learning
description: Hands-on Python notebooks for learning LangGraph state graphs and conditional routing.
---

## Overview

Explore LangGraph through small portfolio calculation examples. The notebooks
introduce typed state, nodes, edges, graph compilation, visualization, and invocation.
They use fixed calculations rather than language models, so no API keys are required.

## Prerequisites

* Python 3.14 or newer (the project pins Python 3.14 for local development)
* [uv](https://docs.astral.sh/uv/getting-started/installation/) for dependency management
* Jupyter Notebook, or VS Code with the Python and Jupyter extensions

## Setup

Run these commands from the project directory in PowerShell:

```powershell
uv sync
uv run jupyter notebook
```

`uv sync` creates the local virtual environment and installs the dependencies
using [pyproject.toml](./pyproject.toml) and the existing lockfile.
You do not need to activate the environment when using `uv run`.

In VS Code, open a notebook and select the project's `.venv` Python interpreter
as its kernel. Run cells from top to bottom.

## Learning notebooks

### 1. Simple sequential graph

Start with [1_siple_graph.ipynb](./1_siple_graph.ipynb).

* Define a shared portfolio state using `TypedDict`
* Apply an 8% increase to a USD amount
* Convert the result to INR at a fixed rate of 82 INR per USD
* Connect nodes with `START`, sequential edges, and `END`
* Compile and invoke the graph

The included invocation uses an initial amount of 1,000 USD:

```python
graph.invoke({"amount_usd": 1000})
```

Expected result:

```python
{"amount_usd": 1000, "total_usd": 1080.0, "total_inr": 88560.0}
```

### 2. Conditional routing

Continue with [2_graph_condition.ipynb](./2_graph_condition.ipynb).

* Extend the state with a target currency
* Use a routing function and `add_conditional_edges` to select a conversion node
* Convert the increased USD amount to INR or EUR

After running the graph definition cells, invoke it with either supported currency:

```python
graph.invoke({"amount_usd": 1000, "target_currency": "INR"})
graph.invoke({"amount_usd": 1000, "target_currency": "EUR"})
```

This notebook uses fixed rates of 85 INR or 0.92 EUR per USD. The converted
amount is stored in `total`, while `total_usd` retains the increased USD amount.
The rates differ from the first notebook and are illustrative, not live market data.

### Graph visualization

Both notebooks include a cell that renders a Mermaid diagram using
`draw_mermaid_png()`. The default renderer requires internet access and sends
the graph definition to an external rendering service. Skip this cell if you
are offline or cannot share graph definitions; it is not needed to invoke the graph.

## Other files

* [main.py](./main.py) is a placeholder script that prints a greeting.
* [pyproject.toml](./pyproject.toml) declares LangGraph, Jupyter Notebook, and
  python-dotenv as dependencies.
* The current examples do not load environment variables or require configuration.

## Planned learning topics

The following retrieval-augmented generation (RAG) topics are a learning roadmap,
not implemented examples:

1. Semantic RAG
2. Hybrid RAG
3. Hierarchical RAG
4. Graph RAG
5. Multimodal RAG
6. Agentic RAG
7. Corrective RAG
8. Self RAG
9. Adaptive RAG
10. Retrieval-augmented fine-tuning (RAFT)
