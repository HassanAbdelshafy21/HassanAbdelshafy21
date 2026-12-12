```python
pipeline = ["listen", "understand", "act", "speak"]
for problem in world.unsolved():
    build(solution_for(problem), deploy=True)
# running...
```

<h1>Hassan Abdelshafy</h1>

**AI Engineer · Speech AI**<br>
Egyptian Arabic and code-switched speech recognition, LLM serving, RAG and agents.

&nbsp;
<table><tr>
<td><b>🎙 Speech AI (ASR · TTS)</b></td>
<td><b>🤖 LLM Engineering, RAG & Agents</b></td>
</tr></table>

![Whisper](https://img.shields.io/badge/Whisper-%231D9E75?style=flat-square)
![LoRA / PEFT](https://img.shields.io/badge/LoRA%20%2F%20PEFT-%230F6E56?style=flat-square)
![Arabic ASR](https://img.shields.io/badge/Arabic%20ASR-%23BA7517?style=flat-square)
![vLLM](https://img.shields.io/badge/vLLM-%23D85A30?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-%23378ADD?style=flat-square)
![RAG Pipelines](https://img.shields.io/badge/RAG%20Pipelines-%23993C1D?style=flat-square)
![Multi--agent](https://img.shields.io/badge/Multi--agent%20Systems-%237F77DD?style=flat-square)
![Cairo](https://img.shields.io/badge/Cairo%2C%20EG-%23888780?style=flat-square)

---

## // What I'm working on

I'm an AI engineer at **Tapi**, building LLM microservices for an enterprise collaboration platform aimed at the MENA market: FastAPI services, async job queues with ARQ and Valkey, retrieval on PostgreSQL with pgvector, and self-hosted model serving with vLLM.

Alongside that I'm doing an **M.Sc. in Computer Science at AASTMT**. My thesis is on **Egyptian Arabic–English code-switched speech recognition**: it tests which parts of Whisper-large-v3-turbo to adapt with LoRA (encoder, decoder, cross-attention, or all layers) when training on synthetic code-switched speech on a single 16 GB GPU. A second part builds a GraphRAG layer over the research, so an LLM can answer questions about the topic from real sources instead of guessing.

I also work as a teaching assistant in computer science at MTI and AASTMT.

---

## // Featured Projects

### 🎙 [Quran ASR for Kids](https://github.com/HassanAbdelshafy21/Quran-ARS) &nbsp;`Speech AI`

A recitation-grading service for children. It transcribes the recitation **with diacritics**, so it captures the vowels the child actually said, then grades it against the target verse. Needleman-Wunsch alignment marks each word as correct, wrong, skipped or extra, and a separate harakat grader checks short vowels with tolerances for waqf, shadda and implicit sukun, so normal recitation rules aren't marked as mistakes. The child gets spoken Arabic feedback. It runs as an async FastAPI service (job id + webhook) and deploys with Docker Compose, Modal or RunPod Serverless.

`Cohere-Speech-Tashkeel-2B` `Transformers` `FastAPI` `edge-tts` `Docker` &nbsp;·&nbsp; **Word accuracy: 0.98 clean · 0.93 phone noise · 0.88 children**

---

### 🤖 [Financial AI Agents](https://github.com/HassanAbdelshafy21/financial-ai-agents) &nbsp;`AI Agents`

Multi-agent financial assistant built on LangGraph with 9 specialized tools. Persistent conversation memory, PDF report generation, and context awareness across multi-step financial queries.

`LangGraph` `OpenAI GPT` `SQLAlchemy` `Docker` &nbsp;·&nbsp; **9 tools · persistent memory**

---

## // Stack

| | |
|:--|:--|
| **Speech AI** | Whisper · LoRA / PEFT · Hugging Face Transformers · TTS · Arabic ASR · PyTorch |
| **LLMs & RAG** | vLLM · RAG · pgvector · LangGraph · OpenAI API |
| **Backend** | FastAPI · Async Python · ARQ · Valkey / Redis · PostgreSQL · MySQL · SQLAlchemy |
| **DevOps** | Docker · Git · CI/CD · Alembic |

---

## // Currently Learning

- Code-switched and dialectal Arabic ASR (thesis work)
- Expressive and real-time TTS
- Multi-modal AI: audio + video pipelines
- Production inference with ONNX & TensorRT

---

## // Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hassan%20Abdelshafy-%230C447C?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hassanabdelshafy/)

---

<sub>→ I build systems that listen, understand, and speak — and agents that act on what they hear.</sub>
