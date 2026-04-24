# No-Hype News: AI-Powered Clickbait Remover

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://no-hype-news.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.10-blue)](https://www.python.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-green)](https://openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Most tech news headlines are written to maximise clicks, not convey information. 
I built this to fix that — an automated pipeline that scrapes 1,300+ daily articles, 
rewrites sensationalised headlines into factual ones using GPT-4o, and deduplicates 
stories using vector embeddings + DBSCAN clustering.

Live demo: [no-hype-news.streamlit.app](https://no-hype-news.streamlit.app/)

---

## What it does

1. **Scrapes** 1,300+ daily articles from 15+ tech sources (The Verge, Wired, TechCrunch)
2. **Rewrites** clickbait headlines using a GPT-4o agent with Chain-of-Thought prompting
3. **Deduplicates** stories by clustering semantically similar articles with DBSCAN — 
   so the same Apple event doesn't appear 10 times in your feed

## Architecture

```mermaid
graph LR
    A[RSS Feeds] -->|Scraper| B(Raw Data)
    B -->|LLM Processor| C{GPT-4o Agent}
    C -->|Extract Facts| D[Clean Titles]
    D -->|Embeddings| E[Vector Space]
    E -->|DBSCAN| F[Clustered Stories]
    F -->|Streamlit| G[User Dashboard]
```