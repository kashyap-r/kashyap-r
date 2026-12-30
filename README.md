![Kashyap Rajpurohit: messy data in, clear answers out](assets/banner.svg)

# Hi, I'm Kashyap 👋

**Engineer with 20+ years in Data, Python, SQL, Snowflake and AWS, now building AI platforms: RAG, LLM tooling and MLOps.**

I learn by building, and I write down the design decisions as I go.

**Jump to:** [🤖 AI](#-ai-engineering) · [🔧 Data](#-data-engineering) · [📊 ML](#-machine-learning-and-statistics) · [💻 Programming](#-programming) · [📐 Design](#-software-design-and-architecture) · [🧪 Experiments](#-experiments) · [🎲 Pop quiz](#-pop-quiz)

**Status:** 🟢 built · 🟡 in progress · 🔵 in design · ⚪ planned

## 🤖 AI engineering

### 🟡 [RAG Platform](https://github.com/kashyap-r/kr-ai-workshop/tree/main/rag-platform)
A RAG pipeline built without a framework, from document ingestion to hybrid search, reranking and context assembly. *Answer generation in progress.*
[Architecture](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/rag-platform/architecture) · [Design decisions](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/rag-platform/decisions)

[![RAG Platform architecture](https://raw.githubusercontent.com/kashyap-r/kr-tech-docs/main/diagrams/rag-platform.png)](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/rag-platform)

### 🟢 [Multi-Provider LLM Client](https://github.com/kashyap-r/kr-ai-workshop/tree/main/multi-provider-llm-client)
One interface for Ollama, Gemini and Groq, with retries, common error types, metrics and structured logs.

[![LLM client architecture](https://raw.githubusercontent.com/kashyap-r/kr-tech-docs/main/diagrams/multi-provider-llm-client.png)](https://github.com/kashyap-r/kr-ai-workshop/tree/main/multi-provider-llm-client)

### More AI projects

| Project | What it will do | Status | Architecture |
|---|---|---|---|
| **[Intent Detection & Routing](https://github.com/kashyap-r/kr-tech-docs/tree/main/pocs/intent-routing)** | Decide whether a request needs keyword search, RAG, SQL, a workflow or an agent. | 🔵 | [<img src="https://raw.githubusercontent.com/kashyap-r/kr-tech-docs/main/pocs/intent-routing/intent-routing.png" width="380" alt="Intent routing design">](https://github.com/kashyap-r/kr-tech-docs/blob/main/pocs/intent-routing/intent-routing.png) |
| **[LLM SQL Generation](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/llm-sql-generation)** | Turn plain-English business questions into safe SQL. | 🔵 | *Coming soon* |

## 🔧 Data engineering

| Project | What it will do | Status | Architecture |
|---|---|---|---|
| **[PayFlow](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/payflow)** | Load payment events and settlement files, handle duplicates and late data, and reconcile the two. | 🔵 | [<img src="https://raw.githubusercontent.com/kashyap-r/kr-tech-docs/main/diagrams/payflow.png" width="380" alt="PayFlow architecture">](https://github.com/kashyap-r/kr-tech-docs/blob/main/diagrams/payflow.png) |
| **[Feature Engineering Platform](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/feature-engineering-platform)** | Create and share features for ML models. | 🔵 | *Coming soon* |

## 📊 Machine learning and statistics

| Project | What it does | Status | Architecture |
|---|---|---|---|
| **[Financial Statistics Lab](https://github.com/kashyap-r/kr-data-ml-projects/tree/main/p13-statistics-and-modelling)** | Shows which statistical test to use and when, on synthetic financial data. | 🟡 | |
| **[Real-Time Ad Personalization](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/ad-personalization)** | Pick and rank sponsored products while a shopper browses. | 🔵 | [<img src="https://raw.githubusercontent.com/kashyap-r/kr-tech-docs/main/diagrams/ad-personalization.png" width="380" alt="Ad personalization architecture">](https://github.com/kashyap-r/kr-tech-docs/blob/main/diagrams/ad-personalization.png) |

**🎓 MTech AI/ML group projects**

- **[Edge-based image retrieval](https://github.com/kashyap-r/kr-bits-mtech-aiml/tree/main/Semester-3/03ComputerVision/Assignment-1)**: finds similar images by comparing their edge features.
- **[Financial text sentiment](https://github.com/kashyap-r/kr-bits-mtech-aiml/tree/main/Semester-2/02_NaturalLanguageProcessing/Assigment-2)**: NLP analysis of the FinancialPhraseBank dataset.
- **[Ad click-through with multi-armed bandits](https://github.com/kashyap-r/kr-bits-mtech-aiml/tree/main/Semester-2/02_DeepReinforcementLearning/Assignment-1)**: reinforcement learning applied to choosing ads.

## 💻 Programming

| Language | What I've worked on |
|---|---|
| **Python** | [Data structures and algorithms](https://github.com/kashyap-r/krp-python-dsa-notebooks/tree/main/03%20DSA) · [Puzzles and LeetCode](https://github.com/kashyap-r/krp-python-dsa-notebooks/tree/main/04%20Python%20Puzzles%20and%20Problems) · [Recursion and dynamic programming](https://github.com/kashyap-r/krp-python-dsa-notebooks/tree/main/05%20Recursion%2C%20Backtracking%20and%20Dynamic%20Programming) · [asyncio](https://github.com/kashyap-r/kr-ai-workshop/tree/main/python/src/asyncio-demo) · [Object-oriented Python](https://github.com/kashyap-r/kr-data-ml-projects/tree/main/python-design-patterns-data) |
| **TypeScript** | [Language basics](https://github.com/kashyap-r/kr-ai-workshop/tree/main/typescript/src/basics) · [Data structures](https://github.com/kashyap-r/kr-ai-workshop/tree/main/typescript/src/dsa) · [Error handling](https://github.com/kashyap-r/kr-ai-workshop/tree/main/typescript/src/error-handling) · [Agent runtime](https://github.com/kashyap-r/kr-ai-workshop/tree/main/ts-agent-runtime) *(early)* |

## 📐 Software design and architecture

| Area | What's there | Status |
|---|---|---|
| **[Design case studies](https://github.com/kashyap-r/kr-tech-docs/tree/main/system-design#design-case-studies)** | Document search, payment reconciliation, ad ranking and request routing | 🟡 |
| **[System design problems](https://github.com/kashyap-r/kr-tech-docs/tree/main/system-design#system-design-problems)** | Requirements, scale, trade-offs and failure modes, one problem at a time | ⚪ |
| **[Reference architectures](https://github.com/kashyap-r/kr-tech-docs/tree/main/diagrams#ai-platform-reference-architectures)** | 14 study diagrams: agents, LLM gateways, evaluation, observability and MLOps | 🟢 |

## 🧪 Experiments

| Experiment | The question | Status |
|---|---|---|
| **[FastAPI payment events](https://github.com/kashyap-r/kr-ai-workshop/tree/main/research/src/fastapi-poc)** | How do you reject bad payment data and store repeated events only once? | 🟢 |
| **[Embedding models](https://github.com/kashyap-r/kr-ai-workshop/blob/main/rag-platform/notebooks/experiments/embeddings_expt.ipynb)** | Which local model suits an HR document corpus? | 🟢 |
| **[Vector store](https://github.com/kashyap-r/kr-ai-workshop/blob/main/rag-platform/notebooks/experiments/vectorstore_expt.ipynb)** | How does ChromaDB store and search embeddings? | 🟢 |
| **[Polite web scraper](https://github.com/kashyap-r/kr-ai-workshop/blob/main/rag-platform/notebooks/experiments/web_scraper_poc.py)** | How do you crawl a site without overloading it or fetching pages twice? | 🟢 |
| **[Threads, processes, asyncio](https://github.com/kashyap-r/kr-tech-docs/blob/main/learning/python/multithreading-multiprocessing-asyncio.md)** | Which one fits which kind of work? | 🟢 |

🔬 **[See all experiments](https://github.com/kashyap-r/kr-tech-docs/tree/main/pocs)**

## 🎲 Pop quiz

Pick an answer before you peek.

<details>
<summary><b>1. A RAG chatbot gives a confident, wrong answer. What do you check first?</b></summary>
<br>

**Whether it found the right passage at all.** If the answer was never retrieved, no prompt can fix it. [See how I handle retrieval](https://github.com/kashyap-r/kr-tech-docs/blob/main/projects/rag-platform/architecture/08-hybrid-retrieval.md).
</details>

<details>
<summary><b>2. The same payment event arrives three times. How many rows should you store?</b></summary>
<br>

**One.** A unique event ID turns the repeats into harmless no-ops. [That's one of PayFlow's goals](https://github.com/kashyap-r/kr-tech-docs/tree/main/projects/payflow).
</details>

<details>
<summary><b>3. Five downloads take 2 seconds each. How long with five threads?</b></summary>
<br>

**About 2 seconds, not 10.** Downloads mostly wait, and threads can wait together. [Threads vs processes vs asyncio](https://github.com/kashyap-r/kr-tech-docs/blob/main/learning/python/multithreading-multiprocessing-asyncio.md).
</details>

## 📚 All repositories

| Repository | What's inside |
|---|---|
| **[kr-ai-workshop](https://github.com/kashyap-r/kr-ai-workshop)** | AI engineering code: RAG platform, LLM client, TypeScript |
| **[kr-tech-docs](https://github.com/kashyap-r/kr-tech-docs)** | Architecture, system design, experiments and learning notes |
| **[kr-data-ml-projects](https://github.com/kashyap-r/kr-data-ml-projects)** | Data and ML projects, from feature engineering to payments |
| **[kr-aws-data-ml-labs](https://github.com/kashyap-r/kr-aws-data-ml-labs)** | Hands-on AWS course labs: CloudFormation, serverless, SageMaker, Bedrock agents |
| **[kr-bits-mtech-aiml](https://github.com/kashyap-r/kr-bits-mtech-aiml)** | MTech AI/ML assignments: ML, deep learning, NLP, reinforcement learning, computer vision |
| **[krp-python-dsa-notebooks](https://github.com/kashyap-r/krp-python-dsa-notebooks)** | Python fundamentals, data structures and algorithms, and LeetCode practice |

<!-- Add your contact line here, for example:
📫 [LinkedIn](https://www.linkedin.com/in/your-handle)
-->
