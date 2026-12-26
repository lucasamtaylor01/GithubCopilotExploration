# Setting Up the Copilot SDK Environment

Use this guide after cloning the repository to prepare and verify the GitHub
Copilot SDK environment.

## 🚀 Quick Start

### Python
```bash
cd ../01_FIRST_TEST/00_PYTHON
python -m pip install -r requirements.txt
copilot login
python first_agent.py
```

### JavaScript/TypeScript
```bash
cd ../01_FIRST_TEST/01_JAVASCRIPT
npm ci
copilot login
npm run dev
```

## Structure

- `../01_FIRST_TEST/00_PYTHON/` - Python examples using asyncio and the SDK
- `../01_FIRST_TEST/01_JAVASCRIPT/` - TypeScript examples using the SDK

## Getting Started

Each language-specific folder contains its own setup instructions and examples.

For detailed instructions, see the README in each directory:
- [Python README](../01_FIRST_TEST/00_PYTHON/README.md)
- [TypeScript README](../01_FIRST_TEST/01_JAVASCRIPT/README.md)
