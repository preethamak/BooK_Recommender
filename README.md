# 📚 LLM Book Recommender  

A smart book recommendation system that combines **semantic search**, **zero-shot categorization**, and **emotion scoring** — all wrapped in a simple **Gradio web UI**.  

![Python](https://img.shields.io/badge/Python-3.11-blue)  
![LangChain](https://img.shields.io/badge/LangChain-Ready-orange)  
![HuggingFace](https://img.shields.io/badge/Transformers-NLP-yellow)  
![Gradio](https://img.shields.io/badge/Gradio-Web%20UI-brightgreen)  
![ChromaDB](https://img.shields.io/badge/Chroma-Vector%20DB-purple)  

---

## ✨ Features  
- 🔍 **Natural-language search** for books using embeddings + Chroma DB  
- 🏷️ **Optional filters** by category (Fiction / Non-Fiction)  
- 🎭 **Sort by emotions** (joy, surprise, anger, fear, sadness)  
- 🖼️ **Interactive Gradio dashboard** with book covers + short captions  

---

## 🛠️ Tech Stack  
- **Python 3.11**  
- **pandas, numpy**  
- **transformers** (Hugging Face)  
- **LangChain** (core, openai, chroma, text-splitters)  
- **Chroma Vector DB**  
- **Gradio** (UI)  
- **python-dotenv**  

---

## 📦 Setup  

### 1) Clone & Create Virtual Environment  
```bash
git clone https://github.com/preethamak/Book_Recommender.git
cd Book_Recommender/BK/llm-semantic-book-recommender

python3.11 -m venv .venv
source .venv/bin/activate  # macOS/Linux
# or
.venv\Scripts\Activate.ps1  # Windows PowerShell
```

2) Intall Requirements
```bash
pip install -r requirements.txt
```

3) API
```bash
OPENAI_API_KEY=your_api_key_here
```

2) Project Structure
```bash
llm-semantic-book-recommender/
│── gradio-dashboard.py      # Gradio Web UI
│── data-exploration.ipynb   # Data exploration
│── text-classification.ipynb# Zero-shot classification
│── sentiment-analysis.ipynb # Emotion scoring
│── vector-search.ipynb      # Vector DB search
│── requirements.txt
│── README.md
│── cover-not-found.jpg

```
