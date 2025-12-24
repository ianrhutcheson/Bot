# Codex Agent Instructions

This file provides guidance to OpenAI Codex CLI when working with code in this repository.

## Project Overview

Experimental AI trading system orchestrating 48+ specialized agents for crypto market analysis, strategy execution, and risk management. The repo includes multi-exchange integrations and a unified LLM provider abstraction (ModelFactory) supporting Anthropic, OpenAI, DeepSeek, Groq, Gemini, and local models.

## Key Development Commands

```bash
# Install deps (use your preferred env manager; README suggests conda + python 3.10.9)
pip install -r requirements.txt

# Run main orchestrator (multi-agent loop)
python src/main.py

# Run an individual agent standalone
python src/agents/trading_agent.py
python src/agents/risk_agent.py
python src/agents/rbi_agent.py
```

## Repository Layout

```
src/
  agents/        # 48+ agents (standalone scripts)
  models/        # ModelFactory + provider implementations
  strategies/    # User-defined strategies
  scripts/       # Utilities and debugging scripts
  data/          # Agent outputs and state
  config.py      # Global configuration
  main.py        # Orchestrator loop
  nice_funcs*.py # Shared exchange/trading utilities
```

## Development Rules (Keep Close To Upstream)

- Keep agent files under ~800 lines; split into new files if longer.
- Do not move/rename files without asking first (add new files instead).
- If you add any Python dependency, update `requirements.txt` (`pip freeze > requirements.txt`).
- Prefer real market data; avoid synthetic/fake data.
- Minimal error handling: don’t blanket `try/except` and hide failures.
- Never expose secrets: don’t print `.env` values; don’t commit `.env` (use `.env_example` as template).
- Use `src/models/model_factory.py` (ModelFactory) for all LLM calls so providers stay swappable.
- Store agent outputs under `src/data/<agent_name>/` (create directories as needed).

## Safety Defaults

This repo can execute real trades depending on config and API keys. Unless explicitly asked to enable live trading:
- Prefer backtesting / analysis-only changes.
- Avoid introducing behavior that places orders by default.
