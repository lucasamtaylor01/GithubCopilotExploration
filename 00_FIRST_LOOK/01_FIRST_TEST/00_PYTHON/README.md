# Python Examples - Copilot SDK

This directory contains Python examples demonstrating how to use the GitHub Copilot SDK with async/await patterns.

## 🚀 Quick Start

```bash
python -m pip install -r requirements.txt
python first_agent.py
```

## Files

- **first_agent.py** - Main example showing:
  - Async Copilot client initialization
  - Event handling for assistant messages
  - Session management
  - Understanding async/await with asyncio

- **101_examples/** - Basic educational examples:
  - `asyncio_example.py` - Asyncio basics
  - `partial_example.py` - functools.partial usage

## Setup

1. From this directory, install the Python dependency:
   ```bash
   python -m pip install -r requirements.txt
   ```

2. Authenticate the GitHub Copilot CLI:
   ```bash
   copilot login
   ```

## Running Examples

```bash
python first_agent.py
```

## Running Educational Examples

```bash
# Learn asyncio basics
python 101_examples/asyncio_example.py

# Learn functools.partial
python 101_examples/partial_example.py
```

## Key Concepts

- **async/await**: demonstrates coroutines and event loop usage
- **Event handling**: reacts to assistant and idle events
- **Session management**: creates and cleans up a Copilot client session

The main example requires network access and Copilot authentication. The files
in `101_examples/` use only the Python standard library and can run offline.
