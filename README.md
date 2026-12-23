# Hi, I'm Kavay 👋

**AI Engineer. I build LLM backends that don't lose messages, and the transformer models that rank search.**

I've shipped a tool-calling LLM assistant to production at **Bain & Company**, built multitask transformer ranking models over millions of search queries at **Meesho**, and now evaluate frontier LLMs and AI coding agents, producing RLHF preference data.

📍 Bengaluru, India · Open to AI Engineer roles · [LinkedIn](https://www.linkedin.com/in/kavay-khurana-50097a230/) · [work.kavay25@gmail.com](mailto:work.kavay25@gmail.com)

## Featured: LLM Gateway

**[Live demo](https://llm-gateway-vwms.onrender.com)** · **[Code](https://github.com/Kavayk29/LLM-Gateway)** · FastAPI · PostgreSQL · Redis · Docker · Gemini

A production-style chat service on Google Gemini, built to keep working when things break:

- **Never loses a message.** Questions go into a PostgreSQL queue (`SKIP LOCKED`, leases, fencing tokens), so they are answered in order and survive closed tabs, worker crashes and deploys.
- **Live on every device.** Tokens stream through Redis Streams and server-sent events; a refreshed page or a second phone catches up mid-answer.
- **Memory inside a token budget.** Old messages are folded into a rolling summary.
- **Handles a flaky LLM.** Retries with backoff and jitter, idempotent sends, and a paused chat instead of silent failure.
- **Observable.** JSON logs with one request id from the API through the worker, and latency, tokens and cost per answer.
- **Tested and gated.** 29 tests on GitHub Actions; Render deploys only after they pass. Google OAuth and per-user API keys.

<img src="https://raw.githubusercontent.com/Kavayk29/LLM-Gateway/main/docs/production.svg" alt="LLM Gateway production architecture: one Render container with the API and the worker, Neon Postgres, Upstash Redis, Gemini, and GitHub Actions gating each deploy" width="100%">

## AI engineering work

| Where | What I did |
| --- | --- |
| **Bain & Company**, Software Engineering Intern (GenAI) | Built and deployed to production an LLM assistant with tool calling (Custom GPT Actions over Microsoft Graph APIs) for calendar, email and Microsoft 365. Tool-execution backend on Azure Functions, exposed through FastAPI. |
| **DataAnnotation**, AI Model Evaluator | Evaluate frontier LLMs and AI coding agents on real repositories: their architecture choices, feature designs and bug fixes, checked with diffs and sandboxed test runs, scored into RLHF preference data. |
| **Meesho**, Data Scientist | PRISMv2, a multitask FT-Transformer for search ranking: **+9% NDCG@1**, and calibration error cut from 100–200% to **0–3%**. |

## Projects

| Project | What it is | Result |
| --- | --- | --- |
| [**Mini-GPT**](https://github.com/Kavayk29/mini-gpt) | GPT-style decoder-only transformer from scratch in PyTorch: multi-head self-attention, causal masking | 800K-parameter character-level LM on Tiny Shakespeare |
| [**Claude Deck**](https://github.com/Kavayk29/claude-deck) | Run and manage all your Claude Code sessions on one screen, with voice input | Developer tool for AI coding agents |
| [**Two-tower recommender**](https://github.com/Kavayk29/two-tower-recsys) | Transformer user tower, FAISS retrieval, FastAPI serving, MLflow, CI tests | **Recall@50 = 0.60** on MovieLens-1M |
| [**Speech command recognition**](https://github.com/Kavayk29/Speech-Recognition-using-TDNN-and-Data-Augmentation) | Time-delay neural network on MFCCs with noise and pitch augmentation | Test accuracy 82% → **85%** |

More: [stock volatility](https://github.com/Kavayk29/stock-volatility-prediction) (XGBoost + FastAPI + Docker) · [carbon credit MRV](https://github.com/Kavayk29/Carbon_credits_mvp) (satellite data pipeline) · [Quora duplicate questions](https://github.com/Kavayk29/Quora-Duplicate-Question-Pair) (LSTM)

## Tools

- **LLMs / GenAI:** Gemini API, OpenAI GPTs, tool / function calling, prompt engineering, summary memory, token streaming (SSE), LLM evaluation, RLHF data, Hugging Face Transformers
- **Backend / infra:** Python, FastAPI, asyncio, PostgreSQL, Redis, OAuth 2.0, Docker, GitHub Actions, pytest, Azure Functions, Render
- **ML / DL:** PyTorch, transformers, multitask learning, learning-to-rank, calibration, TensorFlow, scikit-learn, XGBoost
- **Data / MLOps:** SQL, PySpark, Databricks, MLflow

## Recognition

- **17th of 20,000 teams**, Amazon ML Challenge (India)
- **Winner**, ACM HACKLIPSE 3.0, out of 100+ teams
- B.E. Computer Engineering, Thapar Institute, 2025
