# AI-Powered Customer Support Agent (LangGraph + RAG)

A customer-support agent for **CloudNest**, a fictional cloud-storage company. It answers questions from the company's own knowledge base, remembers the conversation across turns, and escalates to a human when it should not answer alone.

## Features

| Capability | How it is built |
|---|---|
| **Workflow orchestration** | LangGraph `StateGraph` with nodes for analysis, decision, retrieval, answering and escalation |
| **Query understanding** | LLM with **structured output** (Pydantic): category, sentiment, urgency, security flag, human request, standalone search query |
| **Knowledge retrieval (RAG)** | 5 policy documents split by section → Sentence-Transformers embeddings (`all-MiniLM-L6-v2`) → vector similarity search (top-3) |
| **Grounded answers** | LLM answers only from retrieved sections and cites the source; tone adapts to sentiment |
| **Multi-turn dialogue** | LangGraph checkpointer (`InMemorySaver`) keeps history per `thread_id`; follow-ups are rewritten into standalone queries |
| **Decision logic** | Explicit escalation rules: requested human, security issue, negative + high urgency, or question not covered by the knowledge base |
| **Evaluation** | 20 labelled queries: category accuracy, routing accuracy, retrieval hit rate, escalation recall |

## Workflow

```
START → analyze → decide ─┬─→ retrieve ─┬─→ answer ──────────→ END
                          │             └─→ no_answer → escalate → END
                          └─→ escalate ──────────────────────→ END
```

## Example (multi-turn, abbreviated)

```
Customer: How much does the Pro plan cost?
Agent:    ₹299/month ... (Source: Pro plan)
Customer: And if I pay yearly?
Agent:    ₹2,990/year, two months free ... (Source: Pro plan)
Customer: Is there any discount for students on that?
Agent:    50% off Pro with a college email ... (Source: Student discount)
```

## Project Structure

```
├── customer_support_agent.ipynb   # agent, demos and evaluation
├── knowledge_base/                # company policy documents (RAG source)
│   ├── plans_and_pricing.md
│   ├── billing_and_refunds.md
│   ├── account_and_security.md
│   ├── technical_troubleshooting.md
│   └── company_and_contact.md
├── requirements.txt
├── .env.example
└── .gitignore
```

## How to Run

**Google Colab (easiest):** open the notebook from this repo in Colab, add `GROQ_API_KEY` in the 🔑 Secrets panel, and run all cells. The first cell sets everything up.

**Locally:**

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add an API key. The agent uses LangChain's `ChatOpenAI` with any **OpenAI-compatible API**:
   - `OPENAI_API_KEY` → OpenAI (`gpt-4o-mini`)
   - `GROQ_API_KEY` → Groq's free OpenAI-compatible endpoint (`llama-3.3-70b-versatile`)
3. Run `customer_support_agent.ipynb`.

## Tech Stack

Python, LangGraph, LangChain, OpenAI-compatible Chat API (OpenAI / Groq Llama 3.3), Sentence-Transformers, Pydantic, Pandas

## Next Steps

- Persistent memory (SQLite or Redis checkpointer)
- Tool nodes for order lookup and helpdesk ticket creation
- LLM-as-judge evaluation of answer faithfulness
- FastAPI or Streamlit chat interface
