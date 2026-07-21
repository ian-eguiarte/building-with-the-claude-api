# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo tracks progress through Anthropic's "Building with the Claude API" Skilljar course. Work is done primarily in Jupyter notebooks, numbered sequentially by lesson (e.g. `001_requests.ipynb`).

## Setup

- Python virtual environment lives in `.venv/`.
- Dependencies are installed inline in notebooks via `%pip install <package>` rather than tracked in a requirements file — currently `anthropic` and `python-dotenv`.
- API credentials go in `.env` (gitignored) as `ANTHROPIC_API_KEY=...`. Notebooks load it with `load_dotenv()` from `python-dotenv` before constructing the client.

## Code pattern

Notebooks follow this setup sequence before making requests:

```python
from dotenv import load_dotenv
load_dotenv()

from anthropic import Anthropic
client = Anthropic()
model = "claude-sonnet-5"
```

## GitHub integration

The Claude GitHub App is installed on this repo — `@claude` mentions in issue/PR comments trigger a Claude Code run via GitHub Actions, authenticated with `ANTHROPIC_API_KEY` stored as a repo secret (separate from the local `.env`).
