<div align="center">

# Hassan Abdelshafy

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=1D9E75&center=true&vCenter=true&width=620&lines=AI+Engineer+%C2%B7+Speech+AI;Egyptian+Arabic+%26+code-switched+ASR;LLM+serving+%C2%B7+RAG+%C2%B7+Agents" alt="AI Engineer · Speech AI" />

**I build systems that listen, understand, and speak — and agents that act on what they hear.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hassan%20Abdelshafy-%230C447C?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hassanabdelshafy/)
[![Email](https://img.shields.io/badge/Email-hassan.abdelshafy14%40gmail.com-%23534AB7?style=flat-square&logo=gmail&logoColor=white)](mailto:hassan.abdelshafy14@gmail.com)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-HassanAbdelshafy1-%23BA7517?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/HassanAbdelshafy1)
![Cairo](https://img.shields.io/badge/Cairo%2C%20EG-%23888780?style=flat-square)

</div>

---

```python
class Hassan:
    role     = "AI Engineer · Speech AI"
    focus    = ["Arabic & code-switched ASR", "TTS", "LLM serving", "RAG & agents"]
    now      = ["M.Sc. CS @ AASTMT: Egyptian Arabic–English code-switched ASR",
                "LLM microservices @ Tapi"]
    pipeline = ["listen", "understand", "act", "speak"]

    def run(self, world):
        for problem in world.unsolved():
            build(solution_for(problem), deploy=True)  # running...
```

## 🧭 What I'm working on

**Tapi** · I build LLM microservices for an enterprise collaboration platform aimed at the MENA market: FastAPI services, async job queues with ARQ and Valkey, retrieval on PostgreSQL with pgvector, and self-hosted model serving with vLLM.

**M.Sc. thesis** · Egyptian Arabic–English code-switched speech recognition. I'm testing which parts of Whisper-large-v3-turbo to adapt with LoRA (encoder, decoder, cross-attention, or all layers) when training on synthetic code-switched speech on a single 16 GB GPU. A second part builds a GraphRAG layer over the research, so an LLM answers questions about the topic from real sources instead of guessing.

**Teaching** · Teaching assistant in computer science at MTI and AASTMT.

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🎙 [Quran ASR for Kids](https://github.com/HassanAbdelshafy21/Quran-ARS)
`Speech AI`

Grades children's Quran recitation. It transcribes **with diacritics**, so it hears the vowels the child actually said, aligns each word to the target verse (correct, wrong, skipped, extra), and checks harakat with tolerances for waqf, shadda and implicit sukun. Spoken Arabic feedback; async FastAPI service on Docker, Modal or RunPod.

**Word accuracy** 0.98 clean · 0.93 phone noise · 0.88 children

`Cohere-Speech-Tashkeel-2B` `FastAPI` `edge-tts`

</td>
<td width="50%" valign="top">

### 🗣 [fusha2masry](https://github.com/HassanAbdelshafy21/fusha2masry)
`Arabic NLP`

Translates Modern Standard Arabic into Cairo Egyptian Arabic. AraT5v2 fine-tuned on the MADAR corpus plus 6,026 synthetic pairs generated with Gemma, aimed at fewer hallucinations on short fragments and wider everyday coverage. Published on [Hugging Face](https://huggingface.co/HassanAbdelshafy1/fusha2masry).

**MADAR test (multi-ref)** BLEU 27.41 · chrF 53.83

`AraT5v2` `Transformers` `sacrebleu`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 [Financial AI Agents](https://github.com/HassanAbdelshafy21/financial-ai-agents)
`AI Agents`

Multi-agent financial assistant built on LangGraph with 9 specialized tools, persistent conversation memory, PDF report generation, and context awareness across multi-step financial queries.

**9 tools · persistent memory**

`LangGraph` `OpenAI GPT` `SQLAlchemy` `Docker`

</td>
<td width="50%" valign="top">

### 🔬 M.Sc. thesis (in progress)
`Speech AI · Research`

Where should LoRA go in Whisper for code-switched speech? A budget-matched comparison of encoder, decoder, cross-attention and full-attention adapters on Egyptian Arabic–English, evaluated with WER, CER and code-switching-aware metrics, plus a GraphRAG layer over the research.

**Whisper-large-v3-turbo · single 16 GB GPU**

`Whisper` `LoRA / PEFT` `GraphRAG`

</td>
</tr>
</table>

## 🛠 Stack

| | |
|:--|:--|
| **Speech AI** | ![Whisper](https://img.shields.io/badge/Whisper-%231D9E75?style=flat-square) ![LoRA](https://img.shields.io/badge/LoRA%20%2F%20PEFT-%230F6E56?style=flat-square) ![TTS](https://img.shields.io/badge/TTS-%231D9E75?style=flat-square) ![Arabic ASR](https://img.shields.io/badge/Arabic%20ASR-%230F6E56?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Transformers-%23BA7517?style=flat-square&logo=huggingface&logoColor=white) |
| **LLMs & RAG** | ![vLLM](https://img.shields.io/badge/vLLM-%23D85A30?style=flat-square) ![RAG](https://img.shields.io/badge/RAG%20Pipelines-%23993C1D?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-%23D85A30?style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-%237F77DD?style=flat-square) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-%23534AB7?style=flat-square) |
| **Backend** | ![Python](https://img.shields.io/badge/Python-%23378ADD?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-%23378ADD?style=flat-square&logo=fastapi&logoColor=white) ![ARQ](https://img.shields.io/badge/ARQ-%23185FA5?style=flat-square) ![Valkey / Redis](https://img.shields.io/badge/Valkey%20%2F%20Redis-%23185FA5?style=flat-square&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23378ADD?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-%23185FA5?style=flat-square&logo=mysql&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-%23378ADD?style=flat-square) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-%23444441?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-%23444441?style=flat-square&logo=git&logoColor=white) ![CI/CD](https://img.shields.io/badge/CI%2FCD-%23444441?style=flat-square) ![Alembic](https://img.shields.io/badge/Alembic-%23444441?style=flat-square) |

## 📚 Currently Learning

Code-switched and dialectal Arabic ASR · Expressive, real-time TTS · Audio + video multi-modal pipelines · Production inference with ONNX & TensorRT

---

<div align="center">
<sub>listen → understand → act → speak</sub>
</div>
