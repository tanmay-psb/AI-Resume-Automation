# 🤖 AI Resume Automation

An AI-powered resume automation system built with **n8n, Gmail, Ollama, and a local LLM**.

The system monitors incoming emails, identifies job/resume-related requests, extracts the job requirements, and automatically tailors a master resume to better match the specific role. It then generates a PDF version of the tailored resume and sends it back through Gmail.

---

## 🚀 Overview

Applying to different job roles often requires modifying a resume according to the requirements of each position.

This project automates that process.

Instead of manually reading every job email and editing the resume, the workflow:

1. Receives a job-related email.
2. Extracts the email content and job requirements.
3. Sends the master resume and job information to an AI agent.
4. Tailors the resume according to the role.
5. Converts the tailored resume into HTML.
6. Converts the HTML into a PDF.
7. Sends the generated resume as an email attachment.

---

## ✨ Features

- 📧 Gmail email monitoring
- 🧠 AI-powered job requirement analysis
- 🎯 Role-specific resume tailoring
- 📄 Master resume stored as structured JSON
- 📝 Dynamic HTML resume generation
- 📑 Automatic PDF generation
- 📤 Automatic email delivery
- 🔄 Fully automated n8n workflow
- 🏠 Local LLM processing using Ollama

---

## ⚙️ How It Works

```text
Incoming Gmail
      │
      ▼
Get Email
      │
      ▼
Identify Job/Resume Request
      │
      ▼
Extract Job Requirements
      │
      ▼
Load Master Resume
      │
      ▼
AI Resume Tailoring Agent
      │
      ▼
Generate Tailored Resume JSON
      │
      ▼
Generate HTML
      │
      ▼
Convert HTML → PDF
      │
      ▼
Send PDF via Gmail
