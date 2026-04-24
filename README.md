# Agentic Day 2 — Routing (LangGraph)

Small Python demo that builds a **LangGraph** workflow and **routes** a request based on a detected **user tier**:

- If the first user message contains `"vip"` or `"premium"` → routes to the **VIP** path.
- Otherwise → routes to the **standard** path (and simulates escalation).

The implementation lives in `app.py`.

## Requirements

- Python **3.10+** (recommended: 3.11 or 3.12)

Dependencies are listed in `requirements.txt`.

## Setup

Create and activate a virtual environment, then install dependencies.

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

## How to run

```bash
python app.py
```

You should see output for both flows, similar to:

```text
--- VIP FLOW ---
VIP result: vip False

--- STANDARD FLOW ---
Standard result: standard True
```

## What the code does (high level)

- **State**: `SupportState` holds `messages`, `user_tier`, `should_escalate`, etc.
- **Routing**: `route_by_tier()` returns `"vip_path"` or `"standard_path"`.
- **Graph**: `build_graph()` wires nodes and conditional edges, then compiles the graph.
- **Entry point**: `main()` invokes the graph twice to demonstrate both routes.

## Optional development commands

Format:

```bash
python -m black app.py
```

Lint:

```bash
python -m flake8 app.py
```

Quick syntax check:

```bash
python -m py_compile app.py
```

