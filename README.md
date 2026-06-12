# Docter – AI‑Powered Medical Triage Assistant

## Overview

**Docter** is a lightweight AI‑driven medical triage assistant built with the **LangChain** and **LangGraph** frameworks and powered by **Google Gemini (gemini-2.5‑flash)**.  The notebook `docter_agent.ipynb` demonstrates a conversational agent that:

1. Asks the patient a series‑of focused questions (max 5) to gather symptom details.
2. Summarises the reported symptoms.
3. Provides a short list of possible conditions (non‑diagnostic).
4. Recommends the appropriate level of care (e.g., seek emergency care).

The agent is deliberately **concise, empathetic, and safety‑oriented** – it stops asking questions once sufficient information is collected and never replaces professional medical advice.

## Key Features

- **Single‑question flow** – one question at a time, up to five interactions.
- **Dynamic prompting** – selects the most valuable next question based on prior answers.
- **Safety checks** – detects emergency‑level symptoms and instantly advises urgent care.
- **Extensible** – built on LangGraph, so you can augment the workflow with additional tools (e.g., symptom‑lookup APIs, EMR integration).

## Architecture

```
[User Input] → LangGraph Agent (stateful) → LLM (Gemini) → Response
```

- **State management** – `InMemorySaver` stores the conversation history for the current thread.
- **LLM** – `ChatGoogleGenerativeAI` (model="gemini-2.5-flash").
- **System Prompt** – defines the triage behavior and constraints (max 5 questions, emergency handling, summary format).

## Prerequisites

| Requirement | Reason |
|-------------|--------|
| Python ≥ 3.9 | Compatible with LangChain & LangGraph |
| `pip`       | Package installation |
| Google Gemini API key | Needed for `langchain_google_genai` to call Gemini |

## Installation

1. **Clone the repository** (or copy the `docter` folder)
   ```bash
   git clone <repo‑url>
   cd docter
   ```
2. **Create a virtual environment** (optional but recommended)
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # on Windows: .venv\Scripts\activate
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   The `requirements.txt` pins the core libraries used by the notebook.

## Running the Notebook

1. **Open `docter_agent.ipynb`** in Jupyter, VS Code, or Google Colab.
2. **Provide your Gemini API key** – the notebook reads it from the Colab `userdata` store:
   ```python
   from google.colab import userdata
   # Set the key once (Colab UI → ‘Add secret’)
   userdata.set("key", "YOUR_GEMINI_API_KEY")
   ```
   If you run locally, replace the `userdata.get("key")` call with a direct string or an environment variable.
3. **Execute the cells** sequentially. The conversational loop will start after the cell containing the `while True:` loop.
4. **Interact** – type patient statements at the prompt. Type `End` to finish the session.

## Customisation

- **Change the model** – edit the `model=` argument in `ChatGoogleGenerativeAI`.
- **Add tools** – supply a list of tool instances to `create_agent(..., tools=[...])` for things like symptom‑search APIs or medication databases.
- **Persist state** – replace `InMemorySaver` with a durable checkpoint (e.g., SQLite, Redis) for long‑running deployments.

## License & Disclaimer

The code is provided **as‑is** under the MIT License.  It is a **demonstration** and **does not replace professional medical advice**.  Deployers must ensure compliance with local regulations and include appropriate liability notices.

---

# `requirements.txt`

```
langchain>=1.3.0
langgraph>=1.2.0
langchain-google-genai>=4.0.0
```

These packages will pull in all required transitive dependencies (e.g., `google-auth`, `httpx`, `pydantic`).
