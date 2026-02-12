# Capstone Lab: Supplementary Materials

This document provides additional guidance for the Data Platform Capstone lab.

---

## ⚠️ In-Class vs Take-Home Work

> **Important:** You are not expected to complete all five parts during the 60-minute lab session.

| Part | Focus | Complete During Lab? |
|------|-------|---------------------|
| **Part A** | RAG-Powered Support Bot | ✅ **Yes - Priority 1** |
| **Part B** | Feature Store (Feast) | ❌ Homework |
| **Part C** | Containerization (Docker) | ✅ **Yes - Priority 2** |
| **Part D** | Infrastructure (Terraform) | ❌ Homework |
| **Part E** | Monitoring & Security | ❌ Homework |

**Minimum Viable Capstone:** Complete Parts A and C during the lab. Parts B, D, and E should be completed before your final presentation.

---

## LLM API Alternatives

If you don't have access to OpenAI or Anthropic API keys, you can use these free alternatives:

### Option 1: HuggingFace Inference API (Free Tier)

```python
from langchain_community.llms import HuggingFaceHub

llm = HuggingFaceHub(
    repo_id="google/flan-t5-large",
    huggingfacehub_api_token="your_token_here"
)
```

Sign up at: https://huggingface.co/join

### Option 2: Ollama (Local, Free)

Run models locally on your machine:

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull llama2

# Use in code
from langchain_community.llms import Ollama
llm = Ollama(model="llama2")
```

Download at: https://ollama.com

### Option 3: Local Embeddings Only

If you only need embeddings (not full LLM), use sentence-transformers:

```python
from langchain_community.embeddings import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(
    model_name="all-MiniLM-L6-v2"
)
```

This runs entirely locally with no API key required.

---

## Architecture Diagram Tools

For your final presentation, create a proper architecture diagram using one of these tools:

| Tool | Best For | Link |
|------|----------|------|
| **draw.io** | General diagrams, free | https://draw.io |
| **Excalidraw** | Sketch-style, collaborative | https://excalidraw.com |
| **Mermaid** | Code-based diagrams | https://mermaid.live |
| **Lucidchart** | Professional diagrams | https://lucidchart.com |

---

## Reference Your Previous Labs

You've already built all the components needed for this capstone. Refer back to your completed labs:

| Component | Reference Lab |
|-----------|---------------|
| RAG Pipeline | Lab 10 (LangChain + ChromaDB) |
| Feature Store | Lab 11 (Feast) |
| Docker | Lab 12 (Containerization) |
| Terraform | Lab 13 (Infrastructure as Code) |
| Monitoring | Lab 14 (Prometheus + Logging) |

Use your lab code as a starting point and adapt it for the DataMart scenario.

---

## Submission Checklist

Before your final presentation, ensure you have:

- [ ] Working RAG pipeline (Part A)
- [ ] Docker containerization (Part C)
- [ ] At least one of: Feature Store (B), Terraform (D), or Monitoring (E)
- [ ] GitHub repository with all code
- [ ] README documentation (use template provided)
- [ ] Architecture diagram
- [ ] Presentation slides (5-10 slides)
