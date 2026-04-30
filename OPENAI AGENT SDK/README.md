# OpenAI Agents SDK — Learning Workspace (Jupyter)

This folder is your hands-on workspace. We learn in Jupyter notebooks, one session at a time.

## Notebooks you'll create

1. `session1_hello_agent.ipynb` — your first agent  ← **already created for you**
2. `session2_tools.ipynb` — agents that call Python functions
3. `session3_handoffs.ipynb` — teams of specialist agents
4. `session4_guardrails.ipynb` — safety checks
5. `session5_sessions.ipynb` — agents with memory
6. `session6_capstone.ipynb` — final project

## One-time setup (do this before Session 1)

Open a terminal in this folder and run:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install openai-agents jupyter
```

Then set your OpenAI API key (get one at https://platform.openai.com/api-keys):

```bash
setx OPENAI_API_KEY "sk-...your-key..."
```

Close and re-open your terminal so the variable takes effect, then re-activate the venv.

## Launching Jupyter

```bash
.venv\Scripts\activate
jupyter notebook
```

A browser tab will open. Click `session1_hello_agent.ipynb` to begin.
