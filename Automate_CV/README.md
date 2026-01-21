# 🤖 AI ATS – CV Screening & Candidate Scoring 

> **Objective**: Build an AI-powered Applicant Tracking System (ATS) using **n8n**, **Ollama (LLM)** and **JavaScript logic** to automatically analyze CVs, score candidates against a target role, and produce a deterministic hiring recommendation.

---

## 🎯 Lab Goals

This lab focuses on:
- Parsing **raw CV text** using a local LLM
- Producing a **strict, structured JSON** output
- Applying a **deterministic scoring engine** (skills, experience, seniority)
- Separating **AI reasoning** from **business logic**
- Building a foundation for a real-world ATS system

---

## 🧠 Global Architecture

```
Chat Trigger
   ↓
AI Agent (LLM – Extraction & Structuring)
   ↓
Code Node (JavaScript – Scoring Engine)
   ↓
Final ATS Decision (JSON)
```

---

## ⚙️ Tools & Stack

- **n8n** – Workflow orchestration
- **Ollama** – Local LLM runtime
- **Redis Chat Memory**
- **JavaScript Code Node** – ATS scoring engine

---

## 🧩 Step 1 – AI Agent (CV Extraction)

The Agent:
- Receives raw CV text
- Optionally receives a target role
- Extracts structured data
- Outputs strictly valid JSON

No scoring is done here.

---

## 🧮 Step 2 – JavaScript Scoring Engine

The Code node:
- Matches skills against role requirements
- Scores experience relevance
- Evaluates seniority alignment
- Produces an explainable recommendation

---

## 📊 Scoring Model

| Category    | Max |
|------------|-----|
| Skills     | 50  |
| Experience | 30  |
| Seniority  | 20  |
| **Total**  | 100 |

---

## ✅ Final Output

```json
{
  "score": 79,
  "recommendation": "Hire"
}
```

---

## 🏗️ What We Built

- AI CV parser
- Deterministic ATS engine
- Recruiter-ready JSON output

---
![mini_ATS_V1.PNG](https://www.dropbox.com/scl/fi/8jzox2oe4n4biiol9dof7/mini_ATS_V1.PNG?rlkey=r4lqdh2e4rzxbxmq4x351vd35&dl=0&raw=1)

