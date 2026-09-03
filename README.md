# Resume Morph

### Context-Aware Resume Engineering & Automated Job Response System

<p align="center">

**Turn one master resume into a role-specific application automatically.**

</p>

<p align="center">

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge)
![Qwen](https://img.shields.io/badge/Qwen%202.5-7B-blue?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Processing-yellow?style=for-the-badge&logo=javascript&logoColor=black)
![Gmail](https://img.shields.io/badge/Gmail-Integration-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-Resume%20Rendering-orange?style=for-the-badge&logo=html5&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</p>

---

# Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [How RoleForge Works](#how-roleforge-works)
- [Key Features](#key-features)
- [Product Walkthrough](#product-walkthrough)
- [Technical Architecture](#technical-architecture)
- [Workflow Architecture](#workflow-architecture)
- [AI System](#ai-system)
- [Resume Data Model](#resume-data-model)
- [Email Processing](#email-processing)
- [Resume Tailoring](#resume-tailoring)
- [Document Generation](#document-generation)
- [PDF Generation](#pdf-generation)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Local Development Setup](#local-development-setup)
- [Configuration](#configuration)
- [Security](#security)
- [Design Decisions](#design-decisions)
- [Future Roadmap](#future-roadmap)
- [Project Outcome](#project-outcome)
- [Author](#author)

---

# Overview

**RoleForge** is an automated resume engineering system that connects email processing, workflow automation, local language models, structured resume data, document generation, and PDF delivery into one pipeline.

The central idea is:

> **Maintain one accurate master resume and automatically forge a role-specific version for every opportunity.**

Instead of manually opening a resume, reading a job description, deciding which skills to highlight, rewriting projects, formatting the document, exporting it as a PDF, and sending it back, RoleForge coordinates the entire process automatically.

The system monitors Gmail for incoming messages.

When a relevant email requests a resume, RoleForge extracts the message, identifies the request, loads the candidate's master resume, and sends both the candidate data and job information to a local LLM.

The LLM then creates a **new structured resume specifically tailored to the target role**.

That structured output is converted into HTML, rendered into a PDF, and automatically returned to the sender through Gmail.

RoleForge also contains a separate path for normal emails, allowing the workflow to act as a general email assistant when a resume is not requested.

---

# The Problem

Traditional resume workflows are highly repetitive.

A candidate may have one master resume containing:

```text
Education
Skills
Projects
Experience
Certifications
Achievements
```

But every job opportunity emphasizes a different subset of those capabilities.

For example:

### AI / ML Role

A relevant resume may emphasize:

```text
Python
Machine Learning
NumPy
Pandas
Data Processing
AI Projects
```

### DevOps Role

A different version may emphasize:

```text
Docker
Git
Automation
Linux
Deployment
Infrastructure
```

### Software Engineering Role

Another version may emphasize:

```text
Programming
DSA
JavaScript
React
Node.js
Software Projects
```

The problem is not simply writing a resume.

The problem is repeatedly performing the entire transformation:

```text
Read Job Description
        ↓
Understand Requirements
        ↓
Compare With Resume
        ↓
Choose Relevant Skills
        ↓
Choose Relevant Projects
        ↓
Rewrite Summary
        ↓
Format Resume
        ↓
Export PDF
        ↓
Send Resume
```

Doing this manually for every opportunity is inefficient.

There is also an important risk:

> An AI system should not invent qualifications simply because a job description asks for them.

If a job requires Kubernetes but the candidate's master resume does not contain Kubernetes, the generated resume should not suddenly claim Kubernetes experience.

This constraint is fundamental to RoleForge.

---

# The Solution

RoleForge separates the problem into independent stages.

```text
                    JOB EMAIL
                        │
                        ▼
                ┌───────────────┐
                │ Email Parsing │
                └───────┬───────┘
                        │
                        ▼
                ┌───────────────┐
                │ Intent Routing│
                └───────┬───────┘
                        │
                 Resume Request
                        │
                        ▼
              ┌───────────────────┐
              │ Master Resume JSON│
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │ Local LLM         │
              │ Resume Tailoring  │
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │ Tailored JSON     │
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │ HTML Resume       │
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │ PDF Rendering     │
              └─────────┬─────────┘
                        │
                        ▼
                  Gmail Response
```

The important architectural decision is that the LLM does **not directly generate the final PDF**.

Instead:

```text
LLM
 ↓
Structured JSON
 ↓
Deterministic HTML Template
 ↓
PDF
```

This keeps content generation and presentation separate.

---

# How RoleForge Works

A complete resume request follows this lifecycle:

```text
1. Gmail receives an email
             ↓
2. n8n starts the workflow
             ↓
3. Gmail message is retrieved
             ↓
4. JavaScript extracts email content
             ↓
5. Sender is checked
             ↓
6. Resume request is detected
             ↓
7. Master resume is loaded
             ↓
8. Job email + resume are provided to Qwen
             ↓
9. Qwen generates tailored resume JSON
             ↓
10. JSON is parsed and normalized
             ↓
11. HTML resume is generated
             ↓
12. HTML is converted into a file
             ↓
13. Chromium renders HTML as PDF
             ↓
14. PDF is attached to Gmail response
             ↓
15. Sender receives tailored resume
```

The entire pipeline is orchestrated by n8n.

---

# Key Features

## Context-Aware Resume Tailoring

RoleForge does not produce the same resume for every job.

The incoming job email becomes the context used to determine which parts of the master resume should receive emphasis.

---

## Master Resume as Structured Data

Instead of treating the resume as an opaque PDF, RoleForge stores the candidate information as structured JSON.

This allows individual sections to be accessed and modified programmatically.

---

## Local LLM Processing

Resume tailoring is performed using:

```text
Ollama
    ↓
Qwen 2.5 7B
```

This provides a locally running LLM layer for the core resume-tailoring process.

---

## Grounded Resume Generation

The master resume acts as the source of truth.

The LLM can:

```text
Reorder
Rewrite
Prioritize
De-emphasize
Select
```

but should not:

```text
Invent Experience
Invent Projects
Invent Technologies
Invent Certifications
Invent Achievements
```

---

## Automatic PDF Generation

The system does not stop at generating text.

The tailored JSON is converted into an actual formatted HTML resume and then rendered as a PDF.

---

## Automatic Gmail Delivery

The generated PDF is automatically attached to the response email.

No manual download, formatting, or attachment step is required.

---

## Normal Email Assistant

Not every incoming email is a resume request.

Messages that do not enter the resume pipeline can be processed by the general AI email assistant.

This creates a second workflow path:

```text
Normal Email
     ↓
AI Email Agent
     ↓
Professional Reply
     ↓
Gmail
```

---

# Product Walkthrough

## Step 1 — Incoming Email

A job-related email arrives in Gmail.

The message may contain:

```text
Target role
Responsibilities
Required skills
Preferred technologies
Application instructions
Resume request
```

RoleForge treats this email as the source of job-specific context.

---

## Step 2 — Email Extraction

Gmail provides a structured message payload.

RoleForge extracts:

```json
{
  "emailId": "...",
  "threadId": "...",
  "subject": "...",
  "from": "...",
  "emailText": "..."
}
```

This normalized representation is passed into the rest of the workflow.

---

## Step 3 — Resume Request Detection

The workflow determines whether the email is requesting a resume/CV.

The detection logic looks for combinations of request terminology and resume-related terminology.

Examples include:

```text
send resume
share CV
provide resume
attach CV
forward resume
```

If the message is not a resume request, it follows the normal email branch.

---

## Step 4 — Master Resume Loading

For resume requests, RoleForge loads:

```text
master_resume.json
```

This contains the candidate's canonical information.

The master resume is not modified.

Instead, it becomes the source from which a tailored version is generated.

---

## Step 5 — AI Resume Tailoring

The job email and master resume are supplied to the specialized resume-tailoring agent.

The agent analyzes:

```text
Target Role
Job Requirements
Required Skills
Responsibilities
Candidate Skills
Candidate Projects
Candidate Background
```

and determines what should be emphasized.

---

## Step 6 — Structured Resume Output

The LLM is instructed to return only valid JSON.

Conceptually:

```text
Master Resume
       +
Job Context
       ↓
Tailoring Model
       ↓
Tailored Resume JSON
```

This allows the following stages to remain deterministic.

---

## Step 7 — HTML Rendering

The tailored JSON is injected into a predefined HTML/CSS resume template.

The template controls the visual presentation.

The AI controls the content.

This creates a clean separation:

```text
CONTENT
  ↓
JSON

PRESENTATION
  ↓
HTML/CSS
```

---

## Step 8 — PDF Rendering

The HTML file is sent to a Chromium-based PDF conversion service.

The browser rendering engine converts:

```text
index.html
```

into:

```text
resume.pdf
```

---

## Step 9 — Automatic Delivery

The PDF is attached to the outgoing Gmail response.

The sender receives the generated resume without any additional manual processing.

---

# Technical Architecture

```text
┌──────────────────────────────────────────────────────┐
│                       Gmail                          │
│                                                      │
│          Incoming Job / Normal Email                │
└───────────────────────┬──────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────┐
│                        n8n                           │
│                                                      │
│  Gmail Trigger                                      │
│       ↓                                              │
│  Get Message                                         │
│       ↓                                              │
│  JavaScript Email Parser                             │
│       ↓                                              │
│  Sender Filter                                       │
│       ↓                                              │
│  Resume Intent Detection                             │
│                                                      │
│       ┌──────────────────┴─────────────────┐         │
│       │                                    │         │
│       ▼                                    ▼         │
│  Resume Pipeline                    Normal Email    │
│       │                                    │         │
│       ▼                                    ▼         │
│  Master Resume                     AI Email Agent    │
│       │                                    │         │
│       ▼                                    │         │
│  Qwen 2.5 7B                             │         │
│       │                                    │         │
│       ▼                                    ▼         │
│  Tailored JSON                       Gmail Reply    │
│       │                                              │
│       ▼                                              │
│  HTML Renderer                                       │
│       │                                              │
│       ▼                                              │
│  PDF Conversion                                      │
│       │                                              │
│       ▼                                              │
│  Gmail + PDF                                         │
└──────────────────────────────────────────────────────┘
```

---

# Workflow Architecture

The n8n workflow contains several logical layers.

## Layer 1 — Ingestion

```text
Gmail Trigger
      ↓
Get a Message
```

Responsible for receiving and retrieving the email.

---

## Layer 2 — Normalization

```text
Code in JavaScript
```

Responsible for:

- Base64 decoding
- MIME traversal
- Header extraction
- Email text extraction
- Data normalization

---

## Layer 3 — Routing

```text
If
 ↓
If1
```

Responsible for deterministic workflow decisions.

---

## Layer 4 — Intelligence

```text
AI Agent
AI Agent1
Ollama
Qwen 2.5 7B
```

Responsible for natural-language understanding and content transformation.

---

## Layer 5 — Document Generation

```text
Tailored JSON
      ↓
HTML
      ↓
Binary HTML
      ↓
PDF
```

Responsible for turning structured AI output into a professional document.

---

## Layer 6 — Delivery

```text
Gmail
```

Responsible for returning the result to the sender.

---

# AI System

RoleForge uses two distinct AI responsibilities.

## General Email Agent

The first AI agent handles normal emails.

Its responsibility is communication rather than resume generation.

It receives:

```text
Incoming Email
```

and produces:

```text
Professional Reply
```

---

## Resume Tailoring Agent

The second AI agent is specialized for resume engineering.

It receives:

```text
MASTER RESUME
+
JOB EMAIL
```

and produces:

```text
TAILORED RESUME JSON
```

The two agents therefore have different responsibilities.

```text
Normal Email
     ↓
Email Assistant

Resume Request
     ↓
Resume Tailoring Agent
```

---

# AI Grounding Strategy

A major concern with generative AI is hallucination.

RoleForge addresses this through prompt-level constraints and structured source data.

The tailoring agent is instructed to:

### Preserve

```text
Name
Email
Phone
LinkedIn
GitHub
Education
Graduation Year
```

### Never Invent

```text
Companies
Experience
Projects
Technologies
Certifications
Achievements
Qualifications
```

### Tailor

```text
Profile
Skills
Project Selection
Project Descriptions
Keyword Emphasis
```

The distinction is important:

> RoleForge changes how existing qualifications are presented rather than creating new qualifications.

---

# Resume Data Model

The master resume follows a structured JSON architecture.

Conceptually:

```json
{
  "personal": {},
  "profile": {},
  "education": [],
  "skills": {},
  "projects": [],
  "experience": [],
  "certifications": [],
  "achievements": []
}
```

This structure provides a stable contract between the AI layer and the rendering layer.

---

# Why JSON Instead of a PDF?

A PDF is designed for humans to read.

JSON is designed for systems to process.

A PDF makes it difficult to selectively manipulate:

```text
One project
One skill category
The profile
Education
Experience
```

Structured JSON makes these fields directly accessible.

Therefore:

```text
Master Resume JSON
        ↓
AI Transformation
        ↓
Tailored JSON
        ↓
HTML Template
        ↓
PDF
```

The source data and presentation format remain independent.

---

# Email Processing

The Gmail message may contain nested MIME structures and encoded content.

RoleForge therefore performs an explicit normalization step.

The JavaScript processing layer handles:

### Base64 Decoding

```javascript
function decodeBase64(data) {
  if (!data) return "";

  data = data.replace(/-/g, "+").replace(/_/g, "/");

  while (data.length % 4) {
    data += "=";
  }

  return Buffer.from(data, "base64").toString("utf8");
}
```

---

### Header Extraction

```javascript
function getHeader(headers, name) {
  if (!headers) return "";

  if (!Array.isArray(headers)) {
    const key = Object.keys(headers).find(
      k => k.toLowerCase() === name.toLowerCase()
    );

    return key ? headers[key] : "";
  }

  const header = headers.find(
    h => h.name?.toLowerCase() === name.toLowerCase()
  );

  return header?.value || "";
}
```

---

### Recursive Message Extraction

```javascript
function extractText(part) {
  if (!part) return "";

  if (part.body?.data) {
    return decodeBase64(part.body.data);
  }

  if (Array.isArray(part.parts)) {
    return part.parts
      .map(extractText)
      .filter(Boolean)
      .join("\n");
  }

  return "";
}
```

This allows RoleForge to normalize Gmail's message structure before it reaches the AI system.

---

# Resume Tailoring

The specialized AI agent follows a controlled transformation process.

```text
              MASTER RESUME
                    │
                    │
                    ▼
          ┌──────────────────┐
          │ Candidate Facts   │
          └────────┬─────────┘
                   │
                   │
JOB EMAIL ─────────┤
                   │
                   ▼
          ┌──────────────────┐
          │ Qwen 2.5 7B      │
          │ Tailoring Agent   │
          └────────┬─────────┘
                   │
                   ▼
          ┌──────────────────┐
          │ Tailored Resume  │
          │ JSON             │
          └──────────────────┘
```

The model can:

- Identify relevant skills
- Prioritize existing skills
- Select relevant projects
- Rewrite project descriptions
- Rewrite the profile
- Improve keyword relevance
- De-emphasize irrelevant information

But it should remain grounded in the master resume.

---

# Document Generation

Once the AI output becomes structured JSON, the workflow no longer needs the LLM to control presentation.

The HTML template handles presentation.

Dynamic expressions populate:

```text
Personal Information
Profile
Education
Skills
Projects
Experience
Certifications
Achievements
```

For example:

```javascript
{{ $json.personal.name }}
```

and:

```javascript
{{ $json.profile.summary }}
```

are used to inject data into the HTML template.

Dynamic collections are rendered using JavaScript expressions such as:

```javascript
$json.education.map(...)
```

and:

```javascript
($json.projects || []).map(...)
```

This means the template can render different resumes without manually editing the document.

---

# PDF Generation

The PDF pipeline is:

```text
Tailored Resume JSON
        ↓
HTML/CSS
        ↓
index.html
        ↓
Chromium Renderer
        ↓
resume.pdf
```

The HTML is converted into binary data before being sent to the PDF service.

The workflow then receives the PDF as binary data under:

```text
pdf
```

This binary object can be passed directly into Gmail as an attachment.

---

# Technology Stack

| Technology | Responsibility |
|---|---|
| **n8n** | Workflow orchestration |
| **Gmail API** | Email ingestion and delivery |
| **Ollama** | Local LLM runtime |
| **Qwen 2.5 7B** | Resume analysis and tailoring |
| **JavaScript** | Data processing and transformation |
| **JSON** | Master resume and AI output structure |
| **HTML** | Resume document generation |
| **CSS** | Resume presentation |
| **Chromium PDF Service** | HTML → PDF rendering |
| **Docker** | Local service/container environment |
| **Git** | Version control |
| **GitHub** | Source-code hosting |

---

# Repository Structure

```text
RoleForge/
│
├── workflow.json
│
├── README.md
│
└── documentation/
    │
    └── AI_Resume_Automation_Documentation.pdf
```

The repository intentionally does not contain private credentials or private candidate data.

---

# Local Development Setup

## 1. Install Docker

RoleForge can be run with a local containerized environment.

Docker is used to simplify running services required by the workflow.

---

## 2. Install n8n

Run n8n locally and open the n8n interface.

The workflow can then be imported using:

```text
workflow.json
```

---

## 3. Install Ollama

Install Ollama locally and download the required model:

```text
Qwen 2.5 7B
```

The local LLM becomes available to n8n through Ollama.

---

## 4. Configure Gmail

Create/configure Gmail OAuth credentials inside n8n.

The Gmail integration is used for:

```text
Receiving Emails
Sending Replies
Sending PDF Attachments
```

---

## 5. Configure Master Resume

Create:

```text
master_resume.json
```

using the expected structured schema.

Place it at the configured path:

```text
/home/node/master_resume.json
```

---

## 6. Configure PDF Rendering

RoleForge uses a Chromium-based PDF conversion service.

The n8n HTTP Request node sends:

```text
index.html
```

to the conversion endpoint and receives:

```text
PDF
```

as binary output.

---

# Configuration

The public workflow should use placeholders for credentials.

For example:

```text
YOUR_GMAIL_CREDENTIAL_ID
YOUR_OLLAMA_CREDENTIAL_ID
YOUR_EMAIL@gmail.com
```

After importing the workflow, configure these values for the local environment.

---

# Security

RoleForge processes potentially sensitive information.

A resume may contain:

```text
Name
Email
Phone
Education
Professional Profiles
Projects
Experience
```

Therefore:

### Never commit credentials

Do not publish:

```text
OAuth Tokens
API Keys
Passwords
Private Keys
```

---

### Keep the master resume private

The public repository should not contain a real personal resume containing private information.

Use a sanitized example when necessary.

---

### Local inference

The resume-tailoring model runs through a local Ollama instance, allowing the core LLM processing to remain within the local environment.

---

# Design Decisions

## Why n8n?

The project requires coordination between multiple services:

```text
Gmail
Filesystem
LLM
JavaScript
HTML
PDF Service
Gmail
```

n8n provides a visual orchestration layer connecting these components.

---

## Why Ollama?

Ollama provides a convenient local interface for running language models.

This makes it suitable for experimentation with local inference without requiring the entire application to be built around a hosted AI API.

---

## Why Qwen 2.5 7B?

The project uses Qwen 2.5 7B as the local language model responsible for:

```text
Job understanding
Resume relevance analysis
Text rewriting
Structured output generation
```

---

## Why JavaScript?

JavaScript is used for deterministic transformations around the AI layer.

Examples include:

```text
Email parsing
Base64 decoding
Header extraction
JSON parsing
Binary file preparation
```

The LLM is therefore not responsible for tasks that can be handled reliably with ordinary code.

---

## Why HTML Before PDF?

Generating HTML before PDF provides control over:

```text
Layout
Typography
Spacing
Page dimensions
Sections
Links
Formatting
```

The HTML becomes the presentation layer while the JSON remains the content layer.

---

# AI vs Deterministic Processing

One of the core architectural principles is deciding what should and should not be handled by AI.

### Deterministic

```text
Email extraction
Base64 decoding
Header parsing
Sender filtering
Resume request detection
JSON parsing
File preparation
PDF request
Email delivery
```

### AI-driven

```text
Job understanding
Relevance analysis
Resume tailoring
Profile rewriting
Project prioritization
Keyword emphasis
Normal email response generation
```

This keeps the AI focused on tasks where language intelligence provides actual value.

---

# End-to-End Execution

A successful resume request looks like:

```text
┌───────────────────────┐
│ Job Email Received    │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ Gmail Message Loaded  │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ Email Normalized      │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ Resume Request?       │
└───────────┬───────────┘
            ↓ YES
┌───────────────────────┐
│ Master Resume Loaded  │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ Qwen 2.5 7B           │
│ Resume Tailoring      │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ Tailored JSON         │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ HTML Resume           │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ Chromium PDF Render   │
└───────────┬───────────┘
            ↓
┌───────────────────────┐
│ Gmail + PDF           │
└───────────────────────┘
```

---

# Screenshots

Screenshots demonstrating the workflow and generated output can be added here.

Recommended structure:

```text
## n8n Workflow

![RoleForge Workflow](docs/images/workflow.png)

## Generated Resume

![Generated Resume](docs/images/generated-resume.png)

## Gmail Delivery

![Gmail Delivery](docs/images/gmail.png)
```

---

# Project Outcome

RoleForge demonstrates an end-to-end application of:

```text
Workflow Automation
        +
Local LLMs
        +
Structured Data
        +
Programmatic Document Generation
        +
Email Integration
```

The project goes beyond simply prompting an LLM to "write a resume."

It creates a complete pipeline in which:

```text
Unstructured Email
        ↓
Structured Context
        ↓
AI Reasoning
        ↓
Structured Resume
        ↓
Deterministic Rendering
        ↓
PDF Document
        ↓
Automated Delivery
```

The result is a system capable of taking a single canonical resume and producing different versions based on the context of the opportunity.

---

# Future Roadmap

Potential future improvements include:

### Resume Intelligence

- ATS compatibility scoring
- Job-to-resume similarity scoring
- Keyword coverage analysis
- Missing-skill detection
- Resume quality evaluation

### Application Automation

- Automated cover letter generation
- Personalized application emails
- Job application tracking
- Application history
- Multiple resume versions

### Document System

- Multiple resume templates
- Template selection based on role
- Custom typography
- Resume version history
- DOCX generation

### AI Improvements

- Larger local models
- Multiple model support
- Structured output validation
- Better hallucination detection
- Resume quality evaluation loop

### Infrastructure

- Execution logging
- Retry mechanisms
- Failure notifications
- Monitoring dashboard
- Queue-based processing
- Containerized deployment

---

# What Makes RoleForge Interesting?

RoleForge combines several different engineering concepts into one working system.

It demonstrates:

```text
API Integration
Workflow Design
LLM Integration
Prompt Engineering
Structured Data
JavaScript Programming
Document Generation
PDF Rendering
Email Automation
Local AI Infrastructure
Containerized Services
```

More importantly, the project demonstrates an architectural pattern that can be applied beyond resumes:

> **Use AI for reasoning and language transformation, while keeping deterministic application logic around it.**

This allows AI to become one component of a larger software system rather than the entire system itself.

---

# Author

## Tanmay Pratap

B.Tech — Information Technology

Focused on:

```text
AI / Machine Learning
Automation
Software Engineering
Data & Algorithms
Local LLM Systems
```

GitHub:

https://github.com/tanmay-psb

---

# License

This project is currently maintained as a personal portfolio project.

A formal open-source license can be added if the repository is later released for public contribution.
