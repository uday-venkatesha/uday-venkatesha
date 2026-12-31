<!--
  Profile README for github.com/uday-venkatesha
  HTML comments like this one are invisible on GitHub, so they're safe places for notes to yourself.
-->

<h1 align="center">Uday Venkatesha</h1>

<!-- Typing animation. To change the text, edit the lines= part at the end of the URL
     (lines are separated by ;  and spaces are written as %20). -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1400&color=2F81F7&center=true&vCenter=true&width=640&height=40&lines=ML%20Engineer%20%C2%B7%20RAG%20%C2%B7%20LLM%20inference%20%C2%B7%20real-time%20features;Now%3A%20humanoid%20robots%20%2B%20policy%20evaluation%20%40%20Dream%20Labs;Before%3A%20robotics%20eval%20%26%20data%20quality%20%40%20OpenAI;spreadsheets%20%E2%86%92%20fraud%20models%20%E2%86%92%20LLMs%20%E2%86%92%20robots" alt="ML Engineer · RAG · LLM inference · now working with humanoid robots at Dream Labs" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/uday-venkatesha"><img src="https://skillicons.dev/icons?i=linkedin" width="36" alt="LinkedIn" /></a>&nbsp;
  <a href="mailto:uday.venkatesha666@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" width="36" alt="Email" /></a>
</p>

---

### Hi, I'm Uday.

I'm an ML engineer with 2+ years of building production data and ML systems: RAG assistants, LLM routers, fraud models, and the pipelines and services underneath them. My work so far has gone from spreadsheets to fraud models to LLMs, and now to humanoid robots.

These days I'm at **Dream Labs** in San Francisco. I teleoperate humanoid robots, evaluate trained robot policies, and work out why a model checkpoint succeeds on one run and fails on the next. Before that I ran robotics evaluations at **OpenAI**. I like working right where models meet the physical world.

```python
class Uday:
    based_in  = "San Francisco, CA"
    right_now = "Robotics Technician @ Dream Labs — teleoperation + robot policy evaluation"
    degree    = "M.S. Data Science, Illinois Institute of Technology (GPA 3.72)"

    good_at = [
        "RAG pipelines that get evaluated, not just demoed",   # RAGAS + guardrails
        "LLM classification & routing",                        # ~92% routing accuracy
        "ML models people can actually interpret",             # XGBoost + SHAP
        "turning robot failures into feedback engineers can act on",
    ]

    def debugging_style(self):
        return "reproduce it, write it down, then fix it (usually with Claude Code)"
```

### `git log --career`

```text
* 4f2c9e1 (HEAD -> main)  Dec 2026   Dream Labs · Robotics Technician
|                         teleoperate humanoids · evaluate trained policies · debug hardware + control software
|
* b81d07a                 Aug 2026   OpenAI · Data Specialist, Robotics Evaluation & Data Quality
|                         SOP-driven evals on robot arms · failure + edge-case reports · trained new operators
|
* 9e3a5c2                 Jun 2025   Saayam for All · Full Stack Engineer
|                         LLM routing (~92%) · production RAG assistant · semantic volunteer matching (+11%)
|
* 2d7f1b8 (tag: ms-ds)    May 2025   Illinois Tech · M.S. Data Science
|
* 61ac4e0                 Oct 2024   Hamilton Digital Assets · Data Scientist
|                         XGBoost fraud detection on ~480K transactions · 0.87 AUC · SHAP explanations
|
* 0a1b2c3                 Aug 2023   init: started M.S. Data Science in Chicago
```

### Things I've built

| What | How | Result |
|---|---|---|
| **LLM request router**: sorts incoming aid requests into 6 service categories | GPT-4o + Llama 3, few-shot prompting | **~92%** routing accuracy |
| **Production RAG assistant** over program docs & FAQs | LangChain, pgvector, RAGAS retrieval evals, guardrails | fewer hallucinated answers |
| **Semantic matching**: ranks volunteer ↔ request matches by skill, location, availability | sentence-transformers embeddings in pgvector | **+11%** second-match participation |
| **Fraud detection** with per-transaction explanations | XGBoost, SHAP, FastAPI, MLflow | **0.87 AUC**, 0.74 precision in the top 5% risk band |
| **Data consolidation**: 3 source systems into one model | PostgreSQL, pandas, SQLAlchemy | replaced a manual spreadsheet process that took close to a full day |
| **Model serving & monitoring** | containerized FastAPI microservices, MLflow, Evidently AI drift monitoring | reproducible retraining, drift alerts |

### Featured project: Enterprise AI Knowledge & Automation Platform

A multi-tenant knowledge assistant with role-based access across 4 user tiers. Documents flow through Celery + Redis into pgvector. Retrieval combines BM25 and vector search, followed by cross-encoder reranking. A LangGraph agent decides which tool to use, and a human approves before anything is acted on. CI/CD runs on GitHub Actions.

<!-- GitHub draws this diagram automatically from the text below. -->
```mermaid
flowchart LR
    docs["Documents"] -- "Celery + Redis ingestion" --> store[("pgvector + BM25")]
    user["User (4 role tiers)"] --> agent{"LangGraph agent"}
    store -- "hybrid retrieval, cross-encoder rerank" --> agent
    agent --> sum["Summarize"]
    agent --> cmp["Compare policies"]
    agent --> sql["Natural language to SQL (PostgreSQL)"]
    sum --> hitl["Human-in-the-loop approval"]
    cmp --> hitl
    sql --> hitl
```

<sub>Stack: Python · LangGraph · pgvector · FastAPI · Celery · Redis · Docker · Kubernetes · GitHub Actions</sub>

### Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,fastapi,postgres,redis,kafka,docker,kubernetes,githubactions,aws,azure,gcp,bash,git&perline=8" alt="Python, PyTorch, TensorFlow, scikit-learn, FastAPI, PostgreSQL, Redis, Kafka, Docker, Kubernetes, GitHub Actions, AWS, Azure, GCP, Bash, Git" />
</p>

| | |
|---|---|
| **ML** | PyTorch · TensorFlow · scikit-learn · XGBoost · LightGBM · pandas · NumPy · A/B testing |
| **LLMs & agents** | LangChain · LangGraph · LlamaIndex · Hugging Face Transformers · sentence-transformers · vLLM · Claude Code |
| **Evaluation** | RAGAS · LangSmith · robot policy evaluation · human-in-the-loop evaluation · prompt engineering · tool calling |
| **Retrieval** | pgvector · Pinecone · Weaviate · FAISS |
| **Data & MLOps** | PostgreSQL · SQL Server · Snowflake · Airflow · dbt · Kafka · PySpark · Feast · MLflow · Evidently AI · Docker · Kubernetes |
| **Cloud** | AWS (SageMaker, Bedrock, S3, Lambda) · Azure OpenAI · GCP Vertex AI |

### Right now

- Running humanoid robots through task workflows and model checkpoints, checking task completion, motion, and repeatability
- Writing up policy failures and edge cases so robotics engineers can change behavior, arm movements, and motor performance
- Using Claude Code as my first stop when hardware or control software breaks

### Ask me about

RAG evaluation · LLM routing · fraud model explainability · what makes robot data "good"

---

<!-- Contribution snake. The images come from the "output" branch, which .github/workflows/snake.yml
     regenerates every 12 hours. They show up after that workflow has run at least once. -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/uday-venkatesha/uday-venkatesha/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/uday-venkatesha/uday-venkatesha/output/github-snake.svg" />
    <img alt="Snake animation eating my GitHub contribution graph" src="https://raw.githubusercontent.com/uday-venkatesha/uday-venkatesha/output/github-snake.svg" />
  </picture>
</p>

<p align="center"><sub>Always happy to talk about ML systems, robots, or anywhere the two meet. <a href="mailto:uday.venkatesha666@gmail.com">Say hi.</a></sub></p>
