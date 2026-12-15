<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Mono&weight=500&size=22&pause=1000&color=FFFFFF&center=true&vCenter=true&width=600&lines=Hi%2C+I'm+Vansh+Kamra;ML+%26+AI+Engineer;Evaluation+%C2%B7+LLMs+%C2%B7+Financial+data" alt="Typing SVG" />
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/vanshkamra12" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:vanshkamra27@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://vanshkamra.me" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-252525?style=for-the-badge&logo=mac&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://huggingface.co/vanshkamra12" target="_blank">
    <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  </a>
  <a href="https://www.kaggle.com/vanshkamra" target="_blank">
    <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" />
  </a>
</p>

---

### About

- **Studying:** B.Sc. Computer Science, Scaler School of Technology (degree from BITS Pilani), graduating 2027
- **Focus:** applied ML that can be checked: leak-free evaluation, held-out splits, confidence intervals, and results that admit when there's no effect
- **Domains:** financial data (filings, market news, transactions), computer vision, LLM fine-tuning
- **Recent:** 🥇 1st place, Synapse ML track, Ascent Builders TechFest, May 2026
- **How I work:** I build with AI coding agents (Claude Code) and say so

---|:---|
| **Studying** | B.Sc. Computer Science, Scaler School of Technology (degree from BITS Pilani), graduating 2027 |
| **Focus** | Applied ML that can be checked: leak-free evaluation, held-out splits, confidence intervals, and results that admit when there's no effect |
| **Domains** | Financial data (filings, market news, transactions), computer vision, LLM fine-tuning |
| **Recent** | 🥇 1st place, Synapse ML track, Ascent Builders TechFest, May 2026 |
| **How I work** | I build with AI coding agents (Claude Code) and say so. |

---

### Featured work

| Project | What it shows | Stack |
|---------|---------------|-------|
| **[filament-seg-2026](https://github.com/vanshkamra12/filament-seg-2026)** | **Solar filament instance segmentation, IEEE BigData Cup 2026.** U-Net with scSE attention and three encoders (EfficientNet-B3, ResNet34, ConvNeXt-Tiny), 5-fold CV grouped by observation week to stop leakage, soft multi-annotator targets, and a gradient-boosted rescorer derived from the Panoptic Quality metric. CV PQ 0.446 with a full ablation table; treats a 0.01 leaderboard gap as sampling noise (±0.013). | `PyTorch`, `segmentation`, `scikit-learn` |
| **[india-market-news-analyzer](https://github.com/vanshkamra12/india-market-news-analyzer)** | **Indian market news ingestion and a pre-registered event study.** 222k articles from 47 regulator, exchange and press feeds, deduplicated into stories and events with no ML in the pipeline. Event study of Nifty and India VIX around RBI and FOMC decisions: about 440 tests with Benjamini–Hochberg correction and a power analysis. Headline result: no reliable effect, reported as such. | `Python`, `SQLite`, `statistics` |
| **[fingrounded](https://github.com/vanshkamra12/fingrounded)** | **Evidence-grounded QA over SEC filings (FinanceBench).** Financial-glossary query expansion raised page hit@5 from 41% to 63% on held-out companies; routing to the right filing first raised cross-filing hit@5 from 21% to 56%. Company-level bootstrap CIs. LLM citation and abstention stage in progress. | `Python`, `BM25`, `RAG`, `evaluation` |
| **[FraudShield-MLOps](https://github.com/vanshkamra12/fraudshield-mlops)** | **Transaction fraud detection (streaming demo).** LightGBM on 590k IEEE-CIS transactions with a time-based split: ROC-AUC 0.907, PR-AUC 0.516 against a 3.5% base rate. FastAPI scoring of Kafka-streamed transactions, MLflow, Airflow retraining DAG, Evidently drift checks. | `LightGBM`, `Kafka`, `FastAPI`, `MLflow` |
| **[CyberThreat-Intel-LLM](https://github.com/vanshkamra12/CyberThreat-Intel-LLM)** · [🤗 Demo](https://huggingface.co/spaces/vanshkamra12/CyberThreat-Intel-Analyzer) | **Domain fine-tuning.** Phi-3-mini (3.8B) with 4-bit QLoRA and Unsloth on one T4: 29.8M trainable parameters (0.78%), 471 instruction pairs built from NIST NVD records, generating structured CVE reports with ATT&CK mappings. | `PyTorch`, `Transformers`, `QLoRA` |
| **[GradeSense](https://github.com/vanshkamra12/gradesense)** | **Evidence-grounded grading.** Scores answer scripts against a marking scheme and links each score to the page region that supports it. | `TypeScript` |

<details>
<summary><b>Systems and other work</b></summary>
<br>

- **[InferGate-API-Gateway](https://github.com/vanshkamra12/InferGate-API-Gateway)**: AI request router across 5 services, Redis sliding-window rate limiting, MongoDB quota guards, request tracing.
- **[DataWarehouseOps-Env](https://github.com/vanshkamra12/DataWarehouseOps-Env)**: Gym-compatible RL environment for data-engineering agents, with three task tiers and shaped rewards.
- **[codebase-analyzer-cli](https://github.com/vanshkamra12/codebase-analyzer-cli)**: static analysis that extracted 31k+ functions and 182k call-graph edges from Django.
- **[bolke-likho](https://github.com/vanshkamra12/bolke-likho)**: Hindi voice exam scribe for blind and low-vision students.

</details>

---

### Tools

**ML & stats:** PyTorch, scikit-learn, LightGBM, Transformers, QLoRA/Unsloth, segmentation models, bootstrap CIs, multiple-testing correction, power analysis <br>
**Retrieval & LLMs:** BM25, FAISS, ChromaDB, RAG, LangGraph <br>
**Data & MLOps:** SQL, SQLite, PostgreSQL, Kafka, MLflow, Airflow, Evidently <br>
**Engineering:** Python, TypeScript, C++, FastAPI, Node.js, Redis, Docker, Linux, GitHub Actions <br>
