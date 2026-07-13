# Hi, I'm Navneet Singh

Software Developer moving into Applied AI Engineering, with 2+ years of experience building data-driven applications and a current focus on production-style LLM systems, RAG pipelines, AI agents, evaluation, and full-stack AI products.

I like building AI systems that go beyond simple demos: systems with retrieval, structured outputs, evaluation, observability, human review, guardrails, and deployable APIs. My recent work includes GraphRAG, LangGraph multi-agent workflows, MCP tool servers, fine-tuned model experiments, and full-stack GenAI applications.

## Current Focus

- Applied AI engineering
- Retrieval-Augmented Generation
- GraphRAG and hybrid retrieval
- LangChain and LangGraph agents
- LLM evaluation and observability
- Human-in-the-loop AI workflows
- FastAPI, Next.js, Docker, and cloud deployment

## Tech Stack

### Languages
Python · SQL · JavaScript · TypeScript

### AI and LLM Engineering
LangChain · LangGraph · OpenAI API · Nebius · Whisper · Embeddings · RAG · GraphRAG · MCP · LLM-as-Judge · Prompt Engineering

### Backend and Full Stack
FastAPI · Django · Node.js · Express · REST APIs · Server-Sent Events · Next.js · React

### Data and Machine Learning
scikit-learn · pandas · NLP · Isolation Forest · Feature Engineering · Model Evaluation · LoRA/Fine-Tuning Experiments

### Databases and Retrieval
PostgreSQL · SQLite · Firebase · Neo4j · ChromaDB · Vector Search · Cypher

### DevOps and Deployment
Git · GitHub · CI/CD · Docker · Vercel · Render · Cloud Deployment

### Visualization and BI
Power BI · Tableau · Excel · Plotly · Streamlit

## Featured Projects

### CLARA - Credit Loan Analysis & Review Agent

LangGraph · LangChain · FastAPI · Next.js · Python · TypeScript · MCP · LangSmith-ready tracing

Built a production-style multi-agent AI system for small-business loan review. CLARA coordinates specialist agents for term extraction, compliance checking, credit risk scoring, contradiction detection, counterfactual explanations, and human review packet generation.

- Implemented a compiled LangGraph workflow with parallel specialist review and structured agent state.
- Added human-in-the-loop governance with audit logs, reviewer rationale, escalation rules, and PDF review packets.
- Designed evaluation workflows using controlled gold sets, ablations, judge agreement, calibration, drift checks, and failure analysis.
- Improved live evaluation metrics from 98% to 100% final outcome, compliance, and risk-band accuracy after targeted calibration.
- Added reliability and safety controls including request timeouts, upload validation, explicit failure events, API rate limiting, and conservative fallback behavior.
- Built a read-only MCP evidence server for external agent/tool inspection of cases, policies, gold labels, and pipeline traces.

Live Demo: https://clara-web-beta.vercel.app/

### CohortBrain - GraphRAG Learning Intelligence System

Python · LangChain · LangGraph · Neo4j · ChromaDB · Nebius · Streamlit · MCP

Built a hybrid GraphRAG and Vector RAG system that converts 6 weeks of Agentic AI Bootcamp material into a searchable learning graph and vector index.

- Processed live session transcripts, guest lectures, assignments, student questions, and office hours Q&A.
- Built a Neo4j graph with 10,577 nodes, 35,305 relationships, and 2,669 vector documents.
- Implemented routing between GraphRAG for relationship questions and Vector RAG for source-grounded explanations.
- Designed graph entities for weeks, lectures, segments, student questions, guest speakers, companies, concepts, tools, projects, and resources.
- Exposed the system as an MCP server with tools for hybrid Q&A, transcript search, graph lookup, read-only Cypher, and corpus stats.
- Evaluated GraphRAG vs Vector RAG across representative questions, documenting latency, retrieved rows, sources, and retrieval strengths.

### TicketRouter Ops Console

Python · Streamlit · Qwen · LoRA · PEFT · Model Evaluation

Built a fine-tuning and evaluation project for IT support ticket routing across 7 resolver queues.

- Fine-tuned Qwen3-1.7B with a LoRA adapter for ticket classification.
- Improved routing accuracy from a 24.8% baseline to 77.8% in the selected run.
- Compared controlled experiment runs and documented failure modes by class.
- Built a Streamlit ops console for single-ticket routing, batch routing, confidence thresholds, human review, run comparison, and model-card reporting.

### RAG-Based AI Teaching Assistant

Python · LangChain · Whisper · Embeddings · Streamlit · Local LLMs

Built a local RAG assistant that converts video lectures into an interactive Q&A system.

- Transcribed video lectures with Whisper and converted segments into searchable chunks.
- Used embeddings and cosine similarity to retrieve relevant transcript context.
- Generated answers using local LLM workflows for privacy-conscious learning support.
- Added timestamp-aware retrieval so answers can be traced back to lecture moments.

### Credit Card Fraud Detection Web App

Python · Django · scikit-learn · REST APIs · Render

Developed and deployed a real-time fraud detection web application.

- Built REST APIs for transaction processing and ML inference.
- Implemented anomaly detection using Isolation Forest.
- Deployed on Render with version-controlled ML artifacts and CI testing.

Repo: https://github.com/navneet-singh2907/Fraud_Capstone

## Professional Experience

### Software Developer | DITS

Jan 2019 - Dec 2020

- Developed scalable web applications using React, TypeScript, and Firebase.
- Designed role-based authentication and secure access control.
- Integrated backend services with Firestore for real-time data handling.
- Collaborated with cross-functional teams to deliver production-ready features.

## Achievements

- Taught Python and web development to 50+ underprivileged students.
- Gold medalist in Boxing.

## Let's Connect

Email: navnitgujjar@gmail.com  
LinkedIn: https://www.linkedin.com/in/navneet-singh2907/  
Portfolio: https://Navneetdatax.com  
GitHub: https://github.com/navneet-singh2907
