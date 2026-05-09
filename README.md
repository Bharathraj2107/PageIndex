# Vectorless RAG with PageIndex 🌲

A hands-on tutorial notebook that builds a **Vectorless RAG** pipeline over `spotify.pdf` using [PageIndex](https://pageindex.ai) — no embeddings, no vector DB, just an LLM reasoning over a document tree.

> 👨‍🏫 **By Thiru**
> 📺 YouTube: [AI with Thiru](https://www.youtube.com/@aiwiththiru)
> 📸 Instagram: [@ai_with_thiru](https://instagram.com/ai_with_thiru)

---

## 🧠 What's Inside

`pageindex_tutorial.ipynb` walks through:

1. Why traditional Vector RAG fails on structured PDFs
2. The PageIndex idea — **Tree instead of Vectors**
3. Uploading `spotify.pdf` and building a tree index
4. Inspecting the document tree (the smart TOC)
5. **LLM Tree Search** — reasoning instead of similarity
6. A full end-to-end Vectorless RAG in ~30 lines
7. Asking real questions about Spotify

### Core idea

```
Vector RAG   → chunk → embed → cosine similarity → hope it's relevant
PageIndex    → tree  → LLM reasons over tree     → picks the exact section
```

`Similarity ≠ Relevance`. PageIndex lets the LLM act like a human expert scanning a Table of Contents.

---

## 🚀 Quick Start

### 1. Clone

```bash
git clone https://github.com/Thirumurugan240/vectorless_rag_pageindex.git
cd vectorless_rag_pageindex
```

### 2. Create a virtual environment (using [uv](https://github.com/astral-sh/uv))

```bash
uv venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
uv pip install pageindex openai python-dotenv ipykernel
python -m ipykernel install --user --name vectorless --display-name "Python (vectorless)"
```

### 4. Set up your API keys

```bash
cp .env.example .env
```

Then edit `.env` and drop in your real keys:

- 🔑 PageIndex → https://dash.pageindex.ai/api-keys
- 🔑 OpenAI → https://platform.openai.com/api-keys

### 5. Open the notebook

```bash
jupyter notebook pageindex_tutorial.ipynb
```

Select the **Python (vectorless)** kernel and run the cells top to bottom.

---

## 📁 Files

| File | Purpose |
|------|---------|
| `pageindex_tutorial.ipynb` | Main tutorial notebook |
| `spotify.pdf` | Sample PDF used throughout the tutorial |
| `.env.example` | Template for your API keys |
| `pyproject.toml` | Project metadata |

---

## 🙌 Liked the Tutorial?

If this repo helped you, the best way to support is:

- 📺 **Subscribe** → [AI with Thiru](https://www.youtube.com/@aiwiththiru)
- 📸 **Follow** → [@ai_with_thiru](https://instagram.com/ai_with_thiru)
- ⭐ **Star this repo** and drop a comment with the PDF you want broken down next!

— *Thiru* 🚀
