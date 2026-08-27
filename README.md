# 🤖 AI Resume Automation

An AI-powered resume automation workflow built with **n8n, Gmail, Ollama, and Qwen 2.5 7B**.

It automatically analyzes job-related emails, tailors a master resume to the job requirements, converts it into a PDF, and sends the tailored resume back via email.

## ⚙️ Workflow

```text
Gmail
  ↓
Extract Job Requirements
  ↓
Load Master Resume
  ↓
AI Resume Tailoring
  ↓
Generate HTML
  ↓
Convert to PDF
  ↓
Send Resume via Gmail
```

## 🛠️ Tech Stack

- **n8n** — Workflow automation
- **Gmail** — Email processing & delivery
- **Ollama + Qwen 2.5 7B** — Local AI
- **JavaScript** — Data processing
- **HTML/CSS** — Resume generation
- **PDF Converter** — PDF creation

## ✨ Key Feature

The AI tailors the resume based on the specific job while avoiding the invention of skills, experience, or qualifications.

## 📂 Files

- `workflow.json` — n8n workflow

## 👨‍💻 Author

**Tanmay Pratap**
