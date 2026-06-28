# LLM Eval AI Eng — Shinu AI Labs

**Shinu AI Labs** 
LLM Eval Series: a three-subsystem playground for evaluating LLM-powered apps end-to-end with [DeepEval](https://github.com/confident-ai/deepeval).

**LLM Evaluation & Trustworthy AI Engineering Series**
| Part | Topic                                |
| ---- | ------------------------------------ |
| 1    | Building a RAG Assistant             |
| 2    | Inside the RAG Pipeline              |
| 3    | Why LLM Evaluation Matters           |
| 4    | DeepEval Introduction                |
| 5    | Faithfulness                         |
| 6    | Hallucinations                       |
| 7    | Context Precision                    |
| 8    | Context Recall                       |
| 9    | Bias & Toxicity                      |
| 10   | PII Leakage                          |
| 11   | Helpfulness                          |
| 12   | G-Eval                               |
| 13   | Building an Evaluation Dashboard     |
| 14   | Lessons Learned                      |
| 15   | The Future of AI Quality Engineering |

```
Subsystem A (Chatbot)  →  Subsystem B (RAG Explorer)  →  Subsystem C (DeepEval Framework)
   the app under test       the app under test              the evaluator + dashboard
```

## Subsystems

| Folder | Subsystem | What it is |
|--------|-----------|------------|
| [01_Chatbot/](01_Chatbot/) | A — ShinuShopSphere Chatbot | React (Vite) + FastAPI + Groq e-commerce support chatbot |
| [02_RAG_Explorer/](02_RAG_Explorer/) | B — RAG Explorer | FastAPI app exposing every RAG stage: ingest → chunk → embed (Ollama/Nomic) → store (ChromaDB) → retrieve → answer (Groq) |
| [03_DeepFramework/](03_DeepFramework/) | C — DeepEval Framework | pytest + DeepEval test suite with a switchable judge LLM (OpenAI / Groq / Ollama) and an evaluation dashboard |

## Ports

| Service | Port |
|---------|------|
| Chatbot backend (FastAPI) | 8201 |
| Chatbot frontend (Vite) | 5173 |
| RAG Explorer | 8202 |
| DeepEval dashboard | 8203 |

## Quick start

```bash
# 1. Subsystem A — chatbot backend
cd 01_Chatbot/shopeasy_chatbot/01_chatbot/backend
pip install -r requirements.txt
export GROQ_API_KEY=gsk_...
uvicorn app:app --reload --port 8201

# 2. Subsystem A — chatbot frontend
cd 01_Chatbot/shopeasy_chatbot/01_chatbot/frontend
npm install && npm run dev

# 3. Subsystem B — RAG Explorer
cd 02_RAG_Explorer/02_rag_explorer
pip install -r requirements.txt
ollama pull nomic-embed-text
uvicorn app:app --reload --port 8202

# 4. Subsystem C — DeepEval framework (run once A and B are up)
cd 03_DeepFramework
pip install -r requirements.txt
export JUDGE_PROVIDER=groq
export GROQ_API_KEY=gsk_...
python run_all.py
```

Each subsystem has its own README with full setup details — see the links in the table above.
## Medium Articles 
https://medium.com/@shinulearning/ai-quality-engineering-series-part-1-1216405bc3f3

https://medium.com/@shinulearning/ai-quality-engineering-series-part-2-18a11bc14efe

https://medium.com/@shinulearning/ai-quality-engineering-series-part-3-43581e648766
## Other folders

- [04_Images/](04_Images/) — screenshots and diagrams used across the series.

---
© Shinu AI Labs — LLM Eval Series
