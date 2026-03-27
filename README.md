# 🤖 Repo AI Agent

An AI-powered agent that can understand and answer questions about any GitHub repository.

---

## 🚀 What it does

- Downloads repository data
- Extracts markdown documentation
- Splits large documents into smaller chunks
- Builds a search system (text + semantic)
- Answers user questions based on repo content

---

## 🧠 How it works

1. **Ingest** → Download repo as ZIP
2. **Process** → Extract `.md` / `.mdx` files
3. **Chunk** → Split large content
4. **Search** → Find relevant information
5. **Answer** → Return results to user

---

## 🛠️ Tech Stack

- Python
- `requests`
- `python-frontmatter`
- `sentence-transformers`
- `minsearch`

---

## 📦 Setup

```bash
pip install uv
uv init
uv add requests python-frontmatter sentence-transformers minsearch
uv add --dev jupyter
```

Run:

```bash
uv run jupyter notebook
```

---

## 📌 Example Use Case

Ask:
```
How to use this library?
```

Agent:
```
Finds relevant docs → returns answer
```

---

## 🎯 Goal

To learn how AI agents work:

- ✅ Data ingestion
- ✅ Chunking
- ✅ Search systems
- ✅ Retrieval-based AI

---

## 🚧 Status

Work in progress (learning project)
