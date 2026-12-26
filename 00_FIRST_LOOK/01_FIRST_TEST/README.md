# First Test - Copilot SDK

This directory contains the first Copilot SDK examples with both Python and
TypeScript. Run the Python and TypeScript examples from their own directories.

## 🚀 Quick Start

### Python
```bash
cd 00_PYTHON
python -m pip install -r requirements.txt
python first_agent.py
```

### JavaScript/TypeScript
```bash
cd 01_JAVASCRIPT
npm ci
npm run dev
```

## Contents

- [00_PYTHON](00_PYTHON/README.md) - Python asyncio-based Copilot SDK example
- [01_JAVASCRIPT](01_JAVASCRIPT/README.md) - TypeScript Copilot SDK example

Both examples demonstrate how to:
- Initialize a Copilot client session
- Send prompts and handle responses
- Manage async/await patterns
- Handle events from the Copilot service
