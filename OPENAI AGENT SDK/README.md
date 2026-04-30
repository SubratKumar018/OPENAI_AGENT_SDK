# OpenAI Agents SDK — Learning Project

A hands-on, six-session walkthrough of the [OpenAI Agents SDK](https://github.com/openai/openai-agents-python), built from scratch as a self-paced curriculum. Each notebook introduces one core primitive, builds a working example, and ends with a challenge exercise.

The final notebook is a multi-agent customer support system that combines every concept in the SDK — tools, handoffs, guardrails, sessions, and tracing — into a single end-to-end project.

## Curriculum

| # | Notebook | Concept |
|---|---|---|
| 1 | `session1_hello_agent.ipynb` | Agents, instructions, the runner loop |
| 2 | `session2_tools.ipynb` | `@function_tool` — giving agents callable Python functions |
| 3 | `session3_handoffs.ipynb` | Multi-agent handoffs (triage + specialists) |
| 4 | `session4_guardrails.ipynb` | Input guardrails with Pydantic-typed structured refusal |
| 5 | `session5_sessions.ipynb` | `SQLiteSession` for persistent conversation memory |
| 6 | `session6_capstone.ipynb` | Tracing + capstone (v1) |
| 6.5 | `session6_capstone_v2.ipynb` | Capstone with three production bug fixes |

`session*_challenge.ipynb` files are the completed exercises from each session.

## Capstone — Smart Customer Support Desk

The v2 capstone (`session6_capstone_v2.ipynb`) ties everything together:

- **Tools** — `lookup_user_status(email)` and `get_current_date()`
- **Specialists** — `Billing`, `TechSupport`, `Sales`, `GeneralAssistant`
- **Triage agent** — routes each turn to the correct specialist with hardened instructions to prevent context bleed
- **Input guardrail** — rejects off-topic messages with structured Pydantic reasoning
- **`SQLiteSession`** — multi-turn memory across the conversation
- **Tracing** — every interaction grouped under one named trace, viewable on the OpenAI traces dashboard
- **Snapshot/restore session hygiene** — refused messages are scrubbed from history so they cannot contaminate future turns

## Three production bugs surfaced and fixed in v2

1. **Context bleed** — a follow-up question ("Also I can't log in") was routed to the previous turn's specialist instead of being re-classified. Fixed by hardening triage instructions to classify every turn independently.
2. **Refused-message contamination** — a message blocked by the guardrail was still persisted to the session, causing a later specialist to retroactively answer it. Fixed by snapshotting and restoring the session around every run.
3. **Triage answering itself** — when no specialist clearly fit, triage broke its own "do not answer" rule. Fixed by adding a `GeneralAssistant` specialist so triage always has a valid handoff target.

## Setup

```bash
git clone <your-repo-url>
cd openai-agents-learning

python -m venv .venv
.venv\Scripts\activate                  # Windows
# source .venv/bin/activate              # macOS / Linux

pip install openai-agents jupyter pydantic
```

Set your OpenAI API key (get one at https://platform.openai.com/api-keys):

```powershell
setx OPENAI_API_KEY "sk-..."             # Windows (PowerShell)
```
```bash
export OPENAI_API_KEY="sk-..."           # macOS / Linux (add to ~/.zshrc or ~/.bashrc to persist)
```

Close and reopen your terminal so the variable takes effect, then launch Jupyter:

```bash
.venv\Scripts\activate
jupyter notebook
```

Open `session1_hello_agent.ipynb` to begin.

## How to follow along

1. Run cells top to bottom — each notebook is self-contained.
2. Read the markdown cells. They explain *why* before *what*.
3. Try each session's challenge in your own `_challenge.ipynb`.
4. After Session 6, open the OpenAI traces dashboard at https://platform.openai.com/traces to inspect what your agents are doing under the hood.

## Tech stack

- Python 3.10+
- [`openai-agents`](https://github.com/openai/openai-agents-python) — the Agents SDK
- [Pydantic](https://docs.pydantic.dev/) — structured output schemas for guardrails
- Jupyter Notebook

## Key takeaways

- An agent is an LLM wrapped in a loop that calls tools and produces a final answer.
- Tools return data; handoffs transfer control. They are not interchangeable.
- Instructions shape behavior probabilistically. Guardrails enforce it deterministically.
- Sessions provide the illusion of memory by replaying transcripts into every prompt.
- Most agent bugs in production are not SDK bugs — they are prompt design, state hygiene, and architectural choices.
- Tracing is the primary debugging tool. Use named traces from day one.

## License

MIT
