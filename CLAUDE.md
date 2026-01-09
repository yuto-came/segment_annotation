# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python 3.12+ project for segment annotation, managed with [uv](https://github.com/astral-sh/uv).

## Development Setup

This project uses `uv` for dependency management and Python environment handling.

**Install dependencies:**
```bash
uv sync
```

**Run the application:**
```bash
uv run python main.py
```

**Add new dependencies:**
```bash
uv add <package-name>
```

**Add development dependencies:**
```bash
uv add --dev <package-name>
```

## Project Structure

- `main.py` - Entry point for the application
- `pyproject.toml` - Project metadata and dependencies (uv-managed)
- `.python-version` - Python version specification (3.12)

## Python Version

This project requires Python 3.12 or higher. The version is specified in `.python-version` and `pyproject.toml`.
