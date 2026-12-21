# StudyBuddy – 14 Days of AI Agents 🤖

An AI study assistant built for **Data Analytics Core Fundamentals**—covering data cleaning & preparation, SQL querying, and BI reporting/visualization.

Built as part of the **14 Days of AI Agents** challenge organized by **Indian Data Club** and **Codebasics** (Dec 21, 2026 – Jan 3, 2027).

---

## 🎯 What StudyBuddy Does

Over 14 days, StudyBuddy evolves from a simple prompt workflow into a production-grade RAG agent:

- **Explains core concepts** at my chosen level and turns them into short revision points
- **Generates structured flashcards and quizzes** with validated answers
- **Remembers conversation history** using controlled context trimming
- **Runs as an interactive Streamlit web app** (`v0.1`)
- **Reads and summarizes my public analytics notes** (PDF, text, and web pages)
- **Answers strictly from my notes with source citations** and says *"I don't know"* when a topic isn't covered (`v0.2`)
- **Automates workflows as an n8n AI Agent** powered by a persistent Vector DB and NVIDIA NIMs (`v1.0`)

---

## 📚 Study Scope & Reference Docs (`data/`)

All documents stored in `data/` are public-safe references covering three pillars:

1. **Data Cleaning & Preparation** – Handling missing values, duplicates, data-type standardization, and validation rules.
2. **SQL & Relational Querying** – Joins, aggregations, deduplication, and window functions.
3. **BI Reporting & Data Visualization** – Star schema modeling, fact vs. dimension tables, and dashboard design.

---

## 🗂️ Repository Structure

```text
studybuddy-14days/
├── studybuddy/        # Core Python modules (llm, chains, schemas, chat, loaders, kb, rag)
├── n8n/               # Exported n8n workflow JSONs (Days 12–14)
├── data/              # Public reference docs for RAG (Days 8–14)
├── daily/             # Daily learning notes (day01.md – day14.md)
├── app.py             # Streamlit web app
├── requirements.txt   # Python dependencies
├── .env.example       # API key names only (no secrets)
├── .gitignore         # Keeps .env and local vector DBs out of the repo
└── README.md
