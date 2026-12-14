# MLOps Lab 7 - Local RAG

Simple and advanced RAG apps using ChromaDB, Ollama (`gemma3:4b` and `nomic-embed-text`), and Gradio.

## Setup

```bash
pip install -r requirements.txt
ollama pull gemma3:4b
ollama pull nomic-embed-text
```

## Simple RAG

Uses `docs/company_policy.txt` with `all-MiniLM-L6-v2` embeddings.

```bash
python src/ingest_simple.py
python app/main_simple.py
```

Runs on `http://127.0.0.1:8000`.

## Advanced RAG

Ingests *Frankenstein* from Project Gutenberg using `nomic-embed-text` embeddings and retrieves the top 3 chunks.

```bash
python src/ingest_advanced.py
python app/main_advanced.py
```

Runs on `http://127.0.0.1:8001`.
