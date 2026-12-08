# AI Engineering Journey

My structured journey from Python fundamentals to production-grade AI engineering. I learn one topic at a time, write the code myself, and commit it here.

**Goal:** become a job-ready AI engineer (APIs, RAG, LLM evaluation, PR-review tooling) and land a remote AI engineering internship by May 2027.

## Roadmap progress

**Foundation (done):** Python, OOPs, logging, custom exceptions, Docker basics, Git/GitHub, NumPy, Pandas, PyTest, ML workflow, FastAPI, vector databases, RAG basics.

| Phase | Dates | Focus | Status |
|-------|-------|-------|--------|
| 1 | Dec 5 – Dec 19 | Ask the Repo polish, LangGraph, PatchAI setup | 🔄 Current |
| 2 | Dec 20 – Jan 30 | PatchAI v0.1: core reliability (webhooks, SQL dedup, tests, CI, deploy) | ⏳ |
| 3 | Feb 7 – Mar 6 | PatchAI evaluation (precision, recall, F1 on curated PR diffs) | ⏳ |
| 4 | Mar 7 – Apr 3 | PatchAI v0.2 hardening + Ask the Repo evaluation (Recall@k, MRR) | ⏳ |
| 5 | Apr 11 – May 31 | Interview prep and portfolio lock | ⏳ |

Optional, only if time allows: LoRA / QLoRA fine-tuning, MCP, Redis caching.

## Flagship projects

| Project | What it does | Stack |
|---------|--------------|-------|
| [Ask the Repo](https://github.com/kaseraaryan5-star/ask-the-repo) | Ask questions about any Python codebase. RAG with AST chunking and file:line citations | FastAPI, Qdrant, Gemini |
| PatchAI (in progress) | Async GitHub PR diff reviewer with SQL deduplication and a curated evaluation set | FastAPI, webhooks, SQL, LLM |
| [Insurance-premium-api](https://github.com/kaseraaryan5-star/Insurance-premium-api) | End-to-end ML app that predicts insurance premiums | FastAPI, Uvicorn, Streamlit |

## What I have covered

| Area | Topics |
|------|--------|
| Python | Variables, loops, functions, data structures, OOPs (classes, inheritance), file I/O |
| Production habits | Logging (app.log), custom exceptions, Git branching, PyTest basics |
| Data | NumPy fundamentals and tricks, Pandas Series and DataFrames, MultiIndex, GroupBy, merging and joining, string and datetime ops |
| Visualisation | Matplotlib (basic and advanced), Seaborn |
| Machine learning | End-to-end ML workflow, EDA (univariate, bivariate), Pandas Profiling, feature engineering, scaling, encoding, ColumnTransformer, sklearn Pipelines |
| Deep learning | Perceptron, MLP, forward propagation, loss functions, gradient descent, backpropagation (concepts and notes) |
| Transformers | Studied: self-attention, multi-head attention, positional encoding, layer normalization, encoder-decoder (concepts) |
| GenAI | LangChain, vector databases and embeddings (ChromaDB, Qdrant), RAG pipelines |
| Experiments | LoRA / QLoRA fine-tuning of Llama 2 (exploratory, see `11_Fine_Tunning.py`) |
| Backend and tools | FastAPI basics, serving ML models with FastAPI, Docker |

## Repository structure

| Folder / File | Content |
|---------------|---------|
| 01_Python_Basics | Core Python, file I/O |
| 02_Object_Oriented_Programming | Classes, inheritance, logging and exception utilities |
| 03_Advanced_Python_&_Logging | Production-style logging and custom exceptions |
| 04_NumPy | Array operations and tricks |
| 05_Pandas | Data cleaning, profiling, analysis |
| 06_Data_Visualisation | Matplotlib and Seaborn plots |
| 07_Machine_learning.py | ML pipelines and preprocessing |
| 08_Deep_Learning.py | Neural networks, backpropagation |
| 09_RAG_Pipeline.py | Retrieval-augmented generation pipeline |
| 10_Generative_AI_Langchain.py | LangChain and tool-using agents |
| 11_Fine_Tunning.py | LoRA fine-tuning experiments |
| src/ | Reusable source code |

## Related projects

- [learning-fastapi](https://github.com/kaseraaryan5-star/learning-fastapi): FastAPI endpoints (async, caching), in progress
- [docker-testapp](https://github.com/kaseraaryan5-star/docker-testapp): containerizing a Python app with Docker
- [ai-content-extractor](https://github.com/kaseraaryan5-star/ai-content-extractor): ask questions about any YouTube video using Gemini

## Open-source contributions

- [Noggimigo (Hugging Face): add ratios_proportions lesson module](https://huggingface.co/Noggin-Labs/Noggimigo/discussions/2): merged. Added a new curriculum module to `curriculum.py` with a structured question, answer format and hint for the math tutor.

## Currently building (Phase 1)

- [ ] Ask the Repo: README (9 sections) and demo link
- [ ] LangGraph learning repo (graph state, nodes, edges, conditional routing)
- [ ] patch-ai repo skeleton (pytest, logging, clean folder structure)
- [ ] Next open-source PR (listed above only after it is merged)

## Setup

```bash
git clone https://github.com/kaseraaryan5-star/ai-engineering-journey.git
cd ai-engineering-journey
pip install -r requirements.txt
cp .env.example .env   # then add your own API keys
```

API keys are read from a local `.env` file, which is never committed.

## Connect

[LinkedIn](https://www.linkedin.com/in/aryan-kasera-ai) | [X @KaseraAryan](https://x.com/KaseraAryan)