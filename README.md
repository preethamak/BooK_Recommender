# LLM Semantic Book Recommender

A small project that recommends books using semantic search, zero‑shot categorization, and emotion scoring, with a simple Gradio web UI.


## Features
- Natural‑language book search using embeddings + Chroma vector DB
- Optional filter by category (fiction/non‑fiction)
- Optional sort by tone (joy, surprise, anger, fear, sadness)
- Gradio dashboard to browse results with covers and short captions


## Tech Stack
- Python 3.11
- pandas, numpy
- transformers (Hugging Face)
- LangChain (langchain, langchain-openai, langchain-chroma, langchain-text-splitters)
- Chroma vector DB
- Gradio
- python-dotenv


## Prerequisites
- Python 3.11
- OpenAI API key (for embeddings)


## Setup
1) Create and activate a virtual env
- Linux/macOS
  - python3.11 -m venv .venv
  - source .venv/bin/activate
- Windows (PowerShell)
  - py -3.11 -m venv .venv
  - .venv\Scripts\Activate.ps1

2) Install dependencies
- cd BK/llm-semantic-book-recommender
- pip install -r requirements.txt

3) Configure environment
- Create a file .env in BK/llm-semantic-book-recommender with:
  - OPENAI_API_KEY=your_api_key_here


## Data
The app expects these files in BK/llm-semantic-book-recommender/:
- books_with_emotions.csv (metadata + categories + emotion scores)
- tagged_description.txt (text used to build/query the vector index)
- cover-not-found.jpg (fallback cover image)

You can prepare these via the included notebooks (optional):
- data-exploration.ipynb
- text-classification.ipynb
- sentiment-analysis.ipynb
- vector-search.ipynb


## Run
From BK/llm-semantic-book-recommender:
- python gradio-dashboard.py
- Open the URL shown in the terminal


## Usage
- Enter a free‑text query (e.g., "a story about forgiveness")
- Pick a Category and Tone as needed
- Click "Find recommendations"


## Project Structure
- llm-semantic-book-recommender/
  - gradio-dashboard.py (web UI)
  - data-exploration.ipynb
  - text-classification.ipynb
  - sentiment-analysis.ipynb
  - vector-search.ipynb
  - README.md (subproject reference)
  - requirements.txt
  - cover-not-found.jpg


## Notes
- If you hit device errors with transformers, switch to device="cpu" in the notebooks.
- If Chroma locks or caches conflict, stop other Python sessions using the DB and retry.
