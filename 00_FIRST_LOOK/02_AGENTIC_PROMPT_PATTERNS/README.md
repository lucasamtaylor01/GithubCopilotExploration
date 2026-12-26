# Agentic Prompt Patterns

These examples build on the minimal client by showing two practices that make
agent output safer and more useful.

## Examples

### `agent_test.py`: strict output contract

The example sends a scoped repository description, requests strict JSON, and
validates every response field before printing it. Start here if you want to
connect a prompt to application code.

```bash
python agent_test.py
```

For a line-by-line explanation of the prompt and validation strategy, read the
[prompt best-practices guide](../00_IMPORTANT_DOCS/copilot-sdk-prompt-best-practices.md).

### `hooks_demo.py`: observe and restrict tool use

This example registers hooks for session start and tool calls. Its pre-tool hook
allows only a small read-only tool set and blocks a requested write operation.

```bash
python hooks_demo.py
```

### `guardrails_test.py`: timeout, logs, and validation

This example demonstrates a more defensive workflow. It offers normal, timeout,
and invalid-response scenarios so that each guardrail can be observed
separately.

```bash
python guardrails_test.py --scenario normal
python guardrails_test.py --scenario timeout
python guardrails_test.py --scenario validation-failure
```

## Setup

From the repository root, activate the Python environment and install the
dependencies:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
copilot login
```

Then change to this directory before running an example. Both examples require
network access and Copilot authentication.
