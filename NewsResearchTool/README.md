# News Research Tool

Streamlit app that ingests up to three news article URLs, builds a FAISS vector store with OpenAI embeddings, and answers user questions with sources.

## Features

- Load news article content from URLs
- Split article text into chunks
- Build embeddings and FAISS index
- Ask natural language questions against processed content
- Show answer and source references

## Prerequisites

- Python 3.10+ (project currently uses 3.12 in local setup)
- OpenAI API key

## Setup

1) Clone and enter project

```bash
cd /path/to/NewsResearchTool
```

2) Create environment file

Create `.env` in the project root:

```env
OPENAI_API_KEY=your_api_key_here
```

3) Install dependencies

Option A (recommended if you use uv):

```bash
uv sync
```

Option B (venv + pip):

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the app

Use one of these from the project root:

```bash
uv run streamlit run apps/main.py
```

or

```bash
./.venv/bin/python -m streamlit run apps/main.py
```

Then open the local URL shown in terminal (usually `http://localhost:8501`).

## How to use

1) Paste up to 3 article URLs in the sidebar
2) Click `Process URLs`
3) Wait for indexing to complete
4) Ask a question in `Question:`
5) Read answer and sources

## Troubleshooting

- `ModuleNotFoundError: No module named 'langchain'`
  - You are likely running Streamlit with the wrong Python interpreter.
  - Run using the environment that has dependencies:
    - `uv run streamlit run apps/main.py`, or
    - `./.venv/bin/python -m streamlit run apps/main.py`

- If import warnings remain in editor
  - Set your IDE Python interpreter to `.venv/bin/python`
  - Restart the Python language server/type checker

## Notes

- This code uses legacy `langchain` imports compatible with `langchain==0.0.284`.
- The vector store is saved locally as `faiss_store_openai.pkl`.
