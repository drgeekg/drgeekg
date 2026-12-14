<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Ganesh R — AI Engineer building production LLM inference, RAG, and multi-agent systems" src="./assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://linkedin.com/in/rganesh13"><img src="https://img.shields.io/badge/LinkedIn-rganesh13-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://portfolio-kappa-flax-34.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Live_Site-111827?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:ganesh.rare@gmail.com"><img src="https://img.shields.io/badge/Email-ganesh.rare%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://doi.org/10.1109/ICDSBS69077.2026.11634774"><img src="https://img.shields.io/badge/IEEE_Xplore-2_Papers-00629B?style=flat-square&logo=ieee&logoColor=white" alt="IEEE Xplore"></a>
</p>

Final-year M.Tech (Integrated) CSE (Data Science) student at **SRM University** (`8.98/10`) and pursuing a **BS in Data Science and Applications at IIT Madras**. Previously built production AI tooling across internships at **SISA Information Security**, **Intel Corporation**, and **Indian Oil Corporation Limited**. Two peer-reviewed **IEEE Xplore** papers presented at **ICDSBS 2026 (NUS Singapore)**.

> [!NOTE]
> **Availability:** Graduating July 2027. Open to 6-month Jan–Jul 2027 internships (converting to full-time) and 2027 new-grad roles in AI/GenAI Engineering, Agentic Systems, Applied Research, Forward-Deployed Engineering, or Backend/SWE.

---

### What I Work On

- **Production LLM & RAG Infrastructure:** High-throughput serving with `vLLM`, async `FastAPI` services, `Redis` layered caching, `Elasticsearch`, `FAISS`, and `ChromaDB`.
- **Autonomous Multi-Agent Systems:** Agent coordination protocols (`CNP`, `BDI`), `LangGraph` triage workflows, and reflection control evaluated on `tau-Bench`.
- **Model Compression & Edge AI:** `QLoRA` distillation into sub-10B LLMs, synthetic data generation, and CPU-optimized `YOLO26` + `ONNX Runtime` pipelines.
- **Agentic Engineering Workflow:** Daily development and automated verification with `Claude Code`, `GitHub Copilot`, and `GPT Codex`.

---

### Featured Systems & Research

| Project | What It Does | Key Stack | Proof / Metrics |
| :--- | :--- | :--- | :--- |
| [**SentryScan**](https://github.com/drgeekg/SentryScan) | Dual-product autonomous agentic SOC and cyber risk platform coordinating 8 specialized agents via CNP task auctions and BDI reasoning, with live topology dashboards and NIST/ISO 27001/SOC 2 PDF reports. | `FastAPI` `React 19` `WebSockets` `Python` | 8 agents, 164 automated tests |
| [**AIoT Edge Surveillance**](https://github.com/drgeekg/aiot-edge-surveillance) | Edge-to-server computer vision anomaly detection pipeline with NMS-free YOLO26n (ONNX), dual-mode rule engine, async LangGraph triage, and HMAC-signed Telegram alerts. | `FastAPI` `YOLO26n` `ONNX` `LangGraph` `React` | ~97% bandwidth cut, 27.6 ms CPU (~36 FPS), 26 tests |
| [**Domain LLM Distillation**](https://doi.org/10.1109/ICDSBS69077.2026.11634774) | Temporal RAG-to-distillation pipeline over 15,000+ Indian legal chunks; generated 10,000 synthetic QA pairs and QLoRA fine-tuned 4 sub-10B LLMs on a single 16GB T4 GPU. | `PyTorch` `QLoRA` `DeepSeek` `Qwen` `RAG` | 12 teacher-student pairs; IEEE Xplore |
| **vMF-SABER** *(Ongoing)* | Von Mises-Fisher novelty detection to gate reflection depth in LLM agents, evaluated with deterministic grading and local vLLM serving. | `Python` `vLLM` `tau-Bench` | Active research |
| [**IOC-GPT**](https://github.com/drgeekg/IOC-GPT) | 100% air-gapped on-premise conversational LLM assistant built during my IOCL internship for secure internal SOP and manual retrieval with zero cloud dependency. | `LLaMA 3.2` `Ollama` `Langflow` `Docker` `PostgreSQL` `FAISS` | 1,000+ SOPs indexed, 65% faster resolution |

---

### Industry Experience

- **AI/ML Intern, SISA Information Security** *(Jul 2025 – Aug 2026, Bengaluru)*
  Built async FastAPI + Elasticsearch SOC shift handover summarization (**80% less manual prep** for a 15-person team), a real-time asyncio + Redis health-scoring agent (**60% fewer redundant queries**), and **3x higher LLM throughput** via vLLM async batching.
- **Project Intern (Unnati), Intel Corporation** *(Feb 2025 – Apr 2025, Remote)*
  Cut adaptive-feedback latency by **40%** with async FastAPI endpoints; benchmarked OpenAI and open-source models across quality, latency, and DSA accuracy.
- **AI Development Intern, Indian Oil Corporation Limited** *(Dec 2024, Barauni)*
  Architected an air-gapped Dockerized LLaMA 3.2 assistant and a PostgreSQL + FAISS RAG pipeline across **1,000+ SOPs** (**65% faster query resolution**).

---

### Publications (ICDSBS 2026, NUS Singapore)

1. **Ganesh R** (2026). *Distilling Domain Knowledge into Smaller LLMs using RAG-Assisted Fine-Tuning.* IEEE Xplore, Generative AI Track. [DOI: 10.1109/ICDSBS69077.2026.11634774](https://doi.org/10.1109/ICDSBS69077.2026.11634774)
2. **Co-author** (2026). *Wheels of Burden: A Statistical Analysis of Economic Pressure, Mental Health, and Road Safety Risk Among Gig Economy Workers in India.* IEEE Xplore, Business Analytics Track. [DOI: 10.1109/ICDSBS69077.2026.11634657](https://doi.org/10.1109/ICDSBS69077.2026.11634657)

---

### Technical Stack

| Area | Tools & Technologies |
| :--- | :--- |
| **LLMs, RAG & Agents** | PyTorch, QLoRA, Knowledge Distillation, vLLM, Ollama, LangChain, LangGraph, tau-Bench |
| **Backend & Systems** | Python, FastAPI, asyncio, WebSockets, SQL, PostgreSQL, Elasticsearch, Redis, Docker, React |
| **Vector Search & CV** | FAISS, ChromaDB, YOLOv8, YOLO26, ONNX Runtime, OpenCV |
| **Cloud & AI Tooling** | Oracle Cloud Infrastructure (GenAI Pro Certified), Git/GitHub (Foundations Certified), Claude Code, GPT Codex, GitHub Copilot |

---

### Community & Leadership

- **Joint Vice President, Team SRM Hackathon:** Co-lead organizing SRM Hackathon 10.0 and Semicolon; previously led a 6-member logistics team for Hackathon 9.0.
- **LeaderBoard Member & Former Secretary, Qwiklabs Developer Club SRMIST:** Upskilled 500+ students in Google Cloud, AI/ML, and cloud computing; ran HackRush 1.0 (~150 participants).
