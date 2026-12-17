# BA Requirements Assistant 
**Bult By Reem Alhawas a Business analyst working with oracle HCM.**
## Project Overview
Business analysts spend hours turning meeting notes into requirements. This project uses **three AI agents** to read meeting notes and produce a requirements list with user stories, priority and a **Fit-Gap analysis against Oracle HCM Cloud**
**Target users:** business analysts working on HR systems.

### Why AI agents?
The work is not one question but a chain of steps: deciding what each line of the notes is, using a tool (searching the Oracle HCM knowledge base), writing, and checking the result. Agents can plan, call tools, and review their own output before it reaches the analyst.

### Why a multi-agent system?
It mirrors a real BA team: one person extracts and plans, one writes, one reviews. Each agent has a single job, so it is simple and testable on its own, and separating the **writer** from the **reviewer** catches vague or hallucinated requirements before they reach the backlog.

## Project Structure
```
BA_Agents_Project.ipynb   # the whole project in one Google Colab notebook (20 steps)
README.md
```

## Architecture Diagram
```mermaid
flowchart LR
    U[Business Analyst] -->|meeting notes| O[LangGraph Orchestrator]
    O --> G[Guardrails<br/>validation · PII masking · injection detection]
    O --> P[Planner Agent]
    O --> W[Writer Agent]
    O --> R[Reviewer Agent]
    W --> T[(RAG tool<br/>ChromaDB: Oracle HCM knowledge base)]
    W -.-> L[(Groq LLM<br/>Llama 3.3)]
    T -.-> L
    O --> M[(Logs · Dashboard · Traces)]
    O --> X[Excel backlog]
```

## Workflow
Built as a LangGraph StateGraph (nodes: guard, planner, writer, reviewer, decide). Conditional edges are the decision points.

```mermaid
flowchart TD
    A([Meeting notes]) --> B[guard: validate, mask PII, remove attacks]
    B -->|invalid input| E1([End])
    B --> C[planner: extract requirements + plan]
    C -->|no requirements| E2([End])
    C --> D[writer: RAG Fit-Gap + user story]
    D --> F{reviewer: approved?}
    F -->|no, rounds left| D
    F -->|yes / max rounds| H{decide: Gap or Integration?}
    H -->|yes| I[Pending analyst approval]
    H -->|no| J[Ready / Needs clarification]
    I --> K{more requirements?}
    J --> K
    K -->|yes| D
    K -->|no| L([Excel backlog])
```

## Agents and Their Roles
| Agent | Role | Pattern |
|---|---|---|
| Planner | Extracts requirements, sets priority and type, plans the tool to use | Plan-and-Execute |
| Writer | Runs the plan (RAG over the Oracle HCM knowledge base) and writes the user story and acceptance criteria | Plan-and-Execute |
| Reviewer | Checks format, vagueness, hallucination and data leakage, and sends work back to the Writer | Reflection |

## Technologies & Tools
Python, **LangGraph**, **LangChain Groq** (Llama 3.3, with retry and fallback), **ChromaDB** (RAG), pandas, matplotlib, Google Colab.

- **Guardrails:** input validation, prompt-injection and jailbreak detection, PII masking, hallucination check (output guardrail), human approval.
- **Monitoring:** logs (with event id and timestamp), dashboard, metrics, traces.
- **Testing:** 14 tests + a penetration test with 5 attacks.

## Installation and How to Run
1. Open `BA_Agents_Project.ipynb` in Google Colab.
2. Add `GROQ_API_KEY` in Colab **Secrets** (key icon) and turn on notebook access.
3. **Runtime → Run all** 


- SDAIA Academy GitHub
https://github.com/SDAIAAcademy