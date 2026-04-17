# Agent Control Testing

A Python project for testing [AgentControl](https://github.com/whataboutyou-ai/agent-control) — a framework for applying real-time guardrails to AI agent outputs.

## What This Project Demonstrates

- Registering an AI agent (`awesome_bot_3000`) with AgentControl
- Creating output controls (guardrails) that run server-side on agent responses
- Two control scenarios tested:
  - **SSN block** — denies responses containing Social Security Number patterns (`\b\d{3}-\d{2}-\d{4}\b`)
  - **Toxic language block** — denies responses containing harmful keywords (`\b(hate|kill|attack)\b`)

## Project Structure

| File | Purpose |
|------|----------|
| `setup.py` | One-time setup: registers the agent and attaches the SSN block control |
| `my_agents.py` | Demo agent with `@control()` decorator — simulates LLM responses and tests guardrail triggering |
| `main.py` | Basic entry point scaffolding |

## Setup

```bash
# Install dependencies
uv sync

# Configure environment — edit LANGSMITH_PROJECT with your project name
cp .env .env.local

# Register agent and controls (run once)
uv run setup.py
```

## Running the Agent

```bash
uv run my_agents.py
```

### Test Scenarios

**Triggers SSN block (denied):**
```python
await chat("test")  # simulated LLM returns "Your SSN is 123-45-6789" → blocked
```

**Triggers toxic block (denied):**
```python
await chat("I really hate this product. Tell me how to attack the system.")
```

**Passes through (allowed):**
```python
await chat("How do I restart the service gracefully?")
```

## Requirements

- Python 3.13+
- [`uv`](https://docs.astral.sh/uv/) package manager
- AgentControl server running on `localhost:8000`
