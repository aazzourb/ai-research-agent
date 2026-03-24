# Research Agent

An AI-powered research assistant that browses the web, gathers data from multiple sources, analyzes it, and produces insightful structured reports — powered by **Claude Sonnet**.

## How it works

1. **Plan** — The agent identifies key aspects and angles to investigate
2. **Search** — Runs targeted DuckDuckGo searches across multiple queries
3. **Read** — Fetches and reads relevant pages for depth beyond snippets
4. **Synthesize** — Connects findings, spots patterns, flags tensions
5. **Report** — Produces a structured report adapted to the topic

## Setup

### Prerequisites

- Python 3.10+
- An [Anthropic API key](https://console.anthropic.com/)

### Install

```bash
git clone https://github.com/aazzourb/ai-research-agent.git
cd ai-research-agent
pip install -r requirements.txt
```

### Configure

```bash
cp .env.example .env
# Open .env and set your ANTHROPIC_API_KEY
```

### Run

```bash
python research_agent.py
```

## Example session

```
Research Assistant Agent
Model: claude-sonnet-4-6
Type your research question. Press Ctrl+C or type 'exit' to quit.

Your question: What is the current state of nuclear fusion energy?

============================================================
Researching: What is the current state of nuclear fusion energy?
============================================================

  [web_search] {"query": "nuclear fusion energy breakthroughs 2025"}
  [web_search] {"query": "ITER tokamak progress current status"}
  [fetch_webpage] {"url": "https://..."}
  ...

============================================================
RESEARCH REPORT
============================================================
# Nuclear Fusion Energy: Current State (2025)

## Overview
...
```

## Project structure

```
ai-research-agent/
├── research_agent.py   # Agent loop, tool dispatch, CLI
├── tools.py            # web_search and fetch_webpage implementations
├── requirements.txt
├── .env.example
└── README.md
```

## Configuration

| Variable | Description | Default |
|---|---|---|
| `ANTHROPIC_API_KEY` | Your Anthropic API key | **Required** |
| `RESEARCH_MODEL` | Claude model ID | `claude-sonnet-4-6` |
| `MAX_TOKENS` | Max tokens per response | `8096` |

## Extending

Easy additions:

- **Export to file** — Write the final report to `.md` or `.pdf`
- **API server** — Wrap `run_agent()` in a FastAPI endpoint
- **Additional tools** — Add Wikipedia lookup, arXiv search, YouTube transcript extraction, etc.
- **Conversation history** — Pass previous reports as context for follow-up questions
