<h1 align="center">Hi, I'm Sri Harsha Mudumba</h1>
<p align="center">
  <em>AI Engineer @ TechVista | ex-ML Engineer @ Procal Technologies | ex-SWE @ Cognizant Technology Solutions <br>
  MS Computer Engineering, Iowa State University</em>
</p>

I build production AI systems and make them fast and cheap to run: real-time voice agents, LLM agents for enterprise clients, and the inference stack underneath them. I care about two things in every system I ship: what the model costs to run, and keeping its judgment where people can check it.

Open to ML engineering, inference, and applied AI roles in the US, remote or on-site.

---

### What I work on

- **Voice agents (TechVista):** phone agents that take orders and reservations for restaurants on OpenAI Realtime, with ordering and booking rules kept in deterministic code instead of the model.
- **LLM serving and agents (Procal):** distilled and quantized custom LLMs served on vLLM, release checks that catch regressions before customers do, and agents for enterprise telecom clients.
- **Research (Iowa State):** collaborative work on reinforcement learning exit policies that cut inference energy on compute-in-memory hardware.

---

### Featured projects

#### [Claimline](https://github.com/sriharshamudumba/Claimline)
Voice agent for a commercial insurance claims line. Turns the call into a structured claim file and triages it when the call ends. The model runs the conversation, and a deterministic engine owns every coverage judgment. Includes a replay mode that runs without an API key and a test suite.

#### [TorchWeave](https://github.com/sriharshamudumba/TorchWeave_LLM)
Continuous batching LLM inference server built from scratch in PyTorch and FastAPI. Finished requests leave and waiting ones join at every decode step. 4x throughput and 35% lower p95 latency vs sequential serving ([benchmark](https://github.com/sriharshamudumba/TorchWeave_LLM/blob/main/BENCHMARK.md)).

#### [LEXA](https://github.com/sriharshamudumba/LEXA)
Local RAG on TinyLlama 1.1B with confidence-based early exit, so easy inputs skip the remaining layers. Includes a custom CUDA per-layer latency profiler.

#### [ARGUS](https://github.com/sriharshamudumba/ARGUS)
Research assistant over arXiv papers with RAG Q&A and paper recommendations, using Cohere embeddings and two FAISS indexes for short factual and long-form retrieval.

---

### Tech stack

<p align="center">
  <img src="https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/-PyTorch-ee4c2c?style=for-the-badge&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/-CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white"/>
  <img src="https://img.shields.io/badge/-vLLM-30A2FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/-ONNX-00599C?style=for-the-badge&logo=onnx&logoColor=white"/>
  <img src="https://img.shields.io/badge/-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
  <img src="https://img.shields.io/badge/-AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white"/>
  <img src="https://img.shields.io/badge/-MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/-Hugging_Face-FFB500?style=for-the-badge&logo=huggingface&logoColor=black"/>
</p>

---

### Connect

- [LinkedIn](https://www.linkedin.com/in/sriharshamudumba/)
- sriharshamudumba@gmail.com
