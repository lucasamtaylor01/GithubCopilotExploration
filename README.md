# GitHub Copilot Exploration 🤖

## 📝 Description
Small, runnable examples for learning the GitHub Copilot SDK with Python and
TypeScript. Each step builds on the previous one: start with the basic client,
then study prompt contracts and finally explore hooks.

## ⚙️ Installation

### Prerequisites

- Python 3.11 or newer
- Node.js 20.19+ (or 22.12+) for the TypeScript example
- GitHub Copilot CLI installed and authenticated

The SDK examples call Copilot and therefore require an authenticated Copilot
account. The educational Python scripts in `101_examples/` do not.

### Python environment

Clone the repository and create the virtual environment from its root.

```bash
git clone https://github.com/lucasamtaylor01/GithubCopilotExploration.git
cd GithubCopilotExploration
```

**Linux or macOS**
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

**Windows (PowerShell)**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## 🧭 Learning path

1. Read the [prompt-writing guide](00_FIRST_LOOK/00_IMPORTANT_DOCS/copilot-sdk-prompt-best-practices.md).
2. Run the [basic Python and TypeScript examples](00_FIRST_LOOK/01_FIRST_TEST/README.md).
3. Study the [agentic prompt patterns](00_FIRST_LOOK/02_AGENTIC_PROMPT_PATTERNS/README.md).
4. Use the [environment and setup guide](00_FIRST_LOOK/03_SETTING_UP_THE_COPILOT_SDK_ENVIRONMENT/README.md)
   to review the required tools and authentication.

## 📁 Repository structure

```text
00_FIRST_LOOK/
├── 00_IMPORTANT_DOCS/                 # Concepts and best practices
├── 01_FIRST_TEST/                     # Minimal Python and TypeScript clients
├── 02_AGENTIC_PROMPT_PATTERNS/        # Validation and hook examples
└── 03_SETTING_UP_THE_COPILOT_SDK_ENVIRONMENT/
```

Examples are intentionally small. Read the folder README before running an
example so that required dependencies and expected behavior are clear.

