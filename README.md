<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Ganesh R — AI Engineer building production LLM inference, RAG, and multi-agent systems" src="./assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://portfolio-kappa-flax-34.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Live_Site-111827?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/rganesh13"><img src="https://img.shields.io/badge/LinkedIn-rganesh13-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://doi.org/10.1109/ICDSBS69077.2026.11634774"><img src="https://img.shields.io/badge/IEEE_Xplore-2_Papers-00629B?style=flat-square&logo=ieee&logoColor=white" alt="IEEE Xplore"></a>
  <a href="mailto:ganesh.rare@gmail.com"><img src="https://img.shields.io/badge/Email-ganesh.rare%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  Building production <b>LLM inference pipelines</b>, <b>multi-agent security systems</b>, <b>RAG architectures</b>, and <b>edge computer vision</b>.<br>
  M.Tech CSE @ SRM · BS Data Science @ IIT Madras · Previously built AI systems at SISA, Intel &amp; IOCL.
</p>

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/drgeekg/SentryScan"><b>SentryScan</b></a><br>
      <sub>Autonomous Multi-Agent SOC &amp; Cyber Risk Platform</sub>
      <br><br>
      Coordinates <b>8 specialized agents</b> via Contract Net Protocol (CNP) auctions and BDI reasoning, with live topology dashboards and automated NIST / ISO 27001 / SOC 2 PDF reporting (164 automated tests).
      <br><br>
      <code>Python</code> <code>FastAPI</code> <code>React 19</code> <code>WebSockets</code> <code>Multi-Agent</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/drgeekg/aiot-edge-surveillance"><b>AIoT Edge Surveillance</b></a><br>
      <sub>Edge-to-Server CV Anomaly Detection &amp; Triage</sub>
      <br><br>
      NMS-free <b>YOLO26n (ONNX)</b> running at <b>27.6 ms CPU (~36 FPS)</b> with a dual-mode rule engine, ~97% bandwidth reduction, async LangGraph triage, and HMAC-signed Telegram alerts.
      <br><br>
      <code>YOLO26n</code> <code>ONNX</code> <code>FastAPI</code> <code>LangGraph</code> <code>React</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/drgeekg/GuardPay"><b>GuardPay</b></a><br>
      <sub>Real-Time AI Fraud Desk for Merchants · Razorpay AI Buildathon '26</sub>
      <br><br>
      Watches live Razorpay transaction streams to flag card testing, multi-BIN rotation, and bot bursts with <b>zero LLM latency on the detection path</b> and one-click reversible mitigations.
      <br><br>
      <code>Python</code> <code>Fraud Detection</code> <code>Streaming</code> <code>AI Risk</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/drgeekg/Security-Log-Analyser"><b>Security-Log-Analyser</b></a><br>
      <sub>Hybrid NLP + Local Ollama Level-1 SOC Analyst</sub>
      <br><br>
      Pairs a deterministic NLP parser for instant attack metrics with a local <b>Ollama LLM</b> streaming real-time SOC incident summaries — 100% local with zero external data transfer.
      <br><br>
      <code>Python</code> <code>NLP</code> <code>Ollama</code> <code>SOC</code> <code>Streaming</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/drgeekg/IOC-GPT"><b>IOC-GPT</b></a><br>
      <sub>Air-Gapped On-Premise Enterprise RAG Assistant</sub>
      <br><br>
      Zero-cloud conversational assistant indexing <b>1,000+ internal SOPs &amp; manuals</b> for secure on-premise retrieval, cutting query resolution time by 65%.
      <br><br>
      <code>LLaMA 3.2</code> <code>Ollama</code> <code>Langflow</code> <code>PostgreSQL</code> <code>FAISS</code> <code>Docker</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/drgeekg/ADL_Project"><b>Real-Time Pose Estimation</b></a><br>
      <sub>Modular Multi-Stream YOLOv8-Pose Pipeline</sub>
      <br><br>
      Threaded webcam, video, and RTSP ingestion with auto-reconnect, <b>YOLOv8-Pose</b> inference, IoU-based persistent person tracking, and COCO 17-keypoint skeleton rendering.
      <br><br>
      <code>Python</code> <code>YOLOv8-Pose</code> <code>OpenCV</code> <code>RTSP</code> <code>Tracking</code>
    </td>
  </tr>
</table>

---

### Research & Publications

| Work | Focus | Venue / Status |
| :--- | :--- | :--- |
| [**Domain LLM Distillation**](https://doi.org/10.1109/ICDSBS69077.2026.11634774) | Temporal RAG-to-distillation over 15k+ legal chunks; 10k synthetic QA pairs & QLoRA fine-tuning of 4 sub-10B LLMs on a single 16GB T4 GPU | IEEE Xplore · ICDSBS 2026 (NUS) |
| **vMF-SABER** | Von Mises-Fisher novelty detection to gate reflection depth in LLM agents (`vLLM` + `tau-Bench`) | Ongoing Research |
| [**Wheels of Burden**](https://doi.org/10.1109/ICDSBS69077.2026.11634657) | Statistical modeling of economic pressure, mental health, and road safety risk among gig economy workers in India | IEEE Xplore · ICDSBS 2026 (NUS) |

---

### Toolbox

| Area | Stack |
| :--- | :--- |
| **LLMs, RAG & Agents** | `PyTorch` `QLoRA` `vLLM` `Ollama` `LangChain` `LangGraph` `tau-Bench` |
| **Backend & Data** | `Python` `FastAPI` `asyncio` `WebSockets` `PostgreSQL` `Elasticsearch` `Redis` `Docker` `React` |
| **Vector Search & CV** | `FAISS` `ChromaDB` `YOLOv8` `YOLO26` `ONNX Runtime` `OpenCV` |
| **Dev Workflow** | `Git` `GitHub` `Claude Code` `GPT Codex` `GitHub Copilot` |
