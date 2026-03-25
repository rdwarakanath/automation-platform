# Automation Platform
An automation platform that integrates LLMs, APIs, and event-driven workflows to automate real-world tasks such as email processing, scheduling, and knowledge retrieval.

## What it does

- Summarizes daily event emails into structured reports  
- Answers queries using RAG over stored documents  
- Schedules meetings via Telegram with automated email and calendar integration  

## Overview

This repository contains a collection of production-oriented automation workflows designed to handle real-world tasks involving communication, information retrieval, and scheduling. The system integrates LLM-based processing, vector search, and external APIs to automate workflows across email and messaging platforms.

The project is structured around three independent yet interoperable workflows:

* Email summarization and classification
* Retrieval-Augmented Generation (RAG) using vector search
* Telegram-based scheduling and event management


## Architecture

The system architecture illustrates how user inputs, external services, and AI components interact across workflows.

![Architecture](docs/mermaid-diagram.png)

Key architectural characteristics:

* Decoupled workflows for scalability and maintainability
* Centralized use of LLM (Ollama) for both generation and embeddings
* Integration with external APIs (Gmail, Google Calendar, Telegram)
* Vector-based retrieval using Supabase

---

## Usage

1. Import workflows into n8n  
2. Configure API credentials (Gmail, Telegram, Supabase)  
3. Trigger workflows via webhook, schedule, or bot commands  

## Tech Stack

- n8n (workflow orchestration)  
- Ollama (LLM + embeddings)  
- Supabase (vector database)  
- Gmail API, Google Calendar API, Telegram Bot API  

## Workflows

### 1. Email Summary Workflow

Processes incoming emails and extracts actionable event information.

**Functionality:**

* Fetches emails received within the last 24 hours
* Classifies emails into event-related and non-event categories
* Filters relevant emails containing event details
* Uses an LLM to generate a consolidated summary
* Outputs structured information including:

  * Event name
  * Venue
  * Contact details
  * Registration link
* Sends the summarized report via Gmail

**Technologies:**

* Gmail API
* Ollama (LLM for summarization)

---

### 2. RAG Pipeline (Supabase Vector DB + Ollama)

Implements a retrieval-augmented generation pipeline for querying document data.

**Functionality:**

* Accepts user queries
* Generates embeddings using Ollama
* Searches a Supabase vector database containing chunked PDF data
* Retrieves relevant context
* Generates responses grounded in retrieved content

**Technologies:**

* Supabase Vector Store
* Ollama (Embeddings + LLM)

---

### 3. Telegram Bot Workflow

Automates scheduling and communication through a conversational interface.

**Functionality:**

* Accepts user commands for scheduling meetings or creating events
* Extracts structured details from user input
* Sends notification emails via Gmail API
* Creates corresponding events in Google Calendar

**Technologies:**

* Telegram Bot API
* Gmail API
* Google Calendar API

---

## Project Structure

```
AUTOMATION-PLATFORM/
│
├── docs/
│   └── mermaid-diagram.png      # System architecture diagram
│
├── workflows/
│   ├── email_summary.json       # Email processing workflow
│   ├── rag_supabase.json        # RAG pipeline configuration
│   └── telegram_bot.json        # Telegram automation workflow
│
└── README.md
```

---

## Design Considerations

* **Modularity:** Each workflow is self-contained and can be extended or replaced independently.
* **Scalability:** Separation of concerns allows horizontal scaling of individual components.
* **Reusability:** Shared use of LLM and APIs across workflows reduces redundancy.
* **Extensibility:** The architecture supports adding new workflows (e.g., additional bots, data pipelines).

---

## Future Improvements

* Deployment of workflows as independent services
* Addition of a user interface for monitoring and control
* Integration with cloud-based vector databases for scalability
* Logging and observability for workflow execution
* Persistent storage for workflow history and analytics

---

## Notes

This project focuses on practical automation using LLMs and APIs rather than building models from scratch. The emphasis is on system design, integration, and real-world applicability.
