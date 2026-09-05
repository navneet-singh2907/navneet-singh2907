# Hi, I'm Navneet Singh

Full Stack Engineer focused on Applied AI Engineering. I build LLM applications, RAG systems, agent workflows, evaluation pipelines, and cloud-deployed AI products.

My work is mostly around taking AI ideas past the demo stage: retrieval, structured outputs, citation checks, evals, human review, rate limits, observability, Docker, and AWS/GCP deployment.

## Current focus

- Applied AI engineering
- RAG, GraphRAG, and hybrid retrieval
- LangChain and LangGraph agents
- LLM evaluation and structured outputs
- Fine-tuning with LoRA and PEFT
- Human-in-the-loop AI workflows
- FastAPI, Next.js, Docker, AWS, and GCP

## Tech stack

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

### AI / LLM
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-111827?style=for-the-badge)
![GraphRAG](https://img.shields.io/badge/GraphRAG-111827?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![AWS Bedrock](https://img.shields.io/badge/AWS%20Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex%20AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge)

### Backend / frontend
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

### Data / ML
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Firestore](https://img.shields.io/badge/Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-5B21B6?style=for-the-badge)
![Hugging%20Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

### Cloud / DevOps
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## Featured projects

### CLARA - Credit Loan Analysis and Review Agent

Multi-agent loan review system built with FastAPI, Next.js, LangGraph, AWS Bedrock, Claude Haiku, Docker, and AWS Elastic Beanstalk.

- Built agents for term extraction, compliance checks, credit risk scoring, contradiction detection, counterfactual explanations, and human-review packet generation.
- Added audit logs, reviewer rationale, validated uploads, structured LLM errors, rate limits, and conservative fallback behavior.
- Improved final-outcome, compliance, and risk-band evaluation accuracy from 98% to 100% with zero regressions.

GitHub: https://github.com/navneet-singh2907/CLARA  
Live: https://clara-web-beta.vercel.app/

### FolioAware - Evidence-Grounded RAG Portfolio Assistant

Portfolio RAG assistant that answers only from owner-approved content, returns verified citations, and safely abstains when evidence is weak.

- Built with FastAPI, Vertex AI, Firestore vector search, Cloud Run, Terraform, and a TypeScript web component.
- Designed versioned knowledge sync with GitHub Actions and Workload Identity Federation.
- Created a 24-case evaluation suite with 100% Hit@5, 100% correct abstention, 100% citation precision, and 0% unsupported-answer rate on the accepted baseline.

### GraphMind - AWS-Deployed Agentic RAG Engine

Agentic RAG engine for retrieving evidence across documents using vector search, BM25, metadata filtering, source inspection, and Neo4j graph traversal.

- Built a plan-verify-retry retrieval agent with evidence counts, sufficiency checks, confidence scores, attempts, and cited answers.
- Deployed to Amazon ECS Fargate behind an Application Load Balancer using Docker, ECR, Secrets Manager, CloudWatch Logs, and Neo4j Aura.

GitHub: https://github.com/navneet-singh2907/GraphMind

### TicketRouter - Fine-Tuned Ticket Routing API

Fine-tuned Qwen3-1.7B with LoRA for 7-class IT support ticket routing.

- Improved validation accuracy from a 24.8% baseline to 77.8% and macro F1 to 0.753.
- Ran controlled A/B model comparisons across data changes, epoch count, class-level F1, and weak-class behavior.
- Deployed as a Dockerized FastAPI service on Google Cloud Run with Artifact Registry and a Streamlit operations console.

GitHub: https://github.com/navneet-singh2907/TicketRouter

### AI-Powered Decision Intelligence Platform

Slack-based AI product that extracts business decisions from team conversations in near real time.

- Used LangChain structured outputs to identify decisions, owners, people, topics, and context.
- Modeled decision relationships in PostgreSQL with graph-style traversal.
- Built fail-closed owner detection, Slack correction flows, Docker deployment, and 250+ automated tests.
- Supported 10 active users across 4 monitored Slack channels.

GitHub: https://github.com/navneet-singh2907/convo-graph

### pixelrag-langchain

Unofficial LangChain and LangGraph integration for PixelRAG.

- Built `PixelRAGClient`, `PixelRAGRetriever`, and `PixelRAGSearchTool`.
- Added screenshot-native visual retrieval, coordinate-based tile lookup, and optional inline base64 image support.
- Published to PyPI with 30 automated tests, Python 3.10-3.12 CI, and Trusted Publishing.

## Earlier projects

### RAG-Based AI Teaching Assistant

Built a local RAG assistant that converts video lectures into an interactive Q&A system using Whisper, embeddings, transcript chunking, and Streamlit.

### Credit Card Fraud Detection Web App

Built and deployed a Django + scikit-learn fraud detection app with REST APIs, Isolation Forest anomaly detection, version-controlled ML artifacts, and Render deployment.

GitHub: https://github.com/navneet-singh2907/Fraud_Capstone

## Professional experience

### Full Stack Engineer (Remote) | Cryonex

Mar 2026 - Present

- Build and support customer-facing React and Next.js applications.
- Work across frontend, backend, production releases, bug fixes, and ongoing maintenance.
- Apply LLM-assisted development workflows to speed up implementation, debugging, testing, and delivery.

### Software Developer | DITS

Jan 2019 - Dec 2020

- Built web applications using React, TypeScript, and Firebase.
- Implemented role-based authentication and Firestore-backed real-time data workflows.
- Worked with product teams to ship tested full-stack features.

## Open source

I am building and contributing to open-source AI tooling, especially around RAG, agent workflows, and developer-facing LLM infrastructure.

### pixelrag-langchain

Unofficial LangChain and LangGraph integration for PixelRAG.

- Built `PixelRAGClient`, `PixelRAGRetriever`, and `PixelRAGSearchTool` for screenshot-native visual retrieval.
- Added coordinate-based tile lookup, optional inline base64 image support, and self-hosted / hosted endpoint support.
- Published to PyPI with 30 automated tests, Python 3.10-3.12 CI, Trusted Publishing, and digital attestations.

### OpenHuman

Contributed Korean internationalization support to OpenHuman, a privacy-focused agentic AI desktop application.

- Added locale translations and documentation fixes.
- Improved accessibility for Korean-speaking users.

## Achievements

- Taught Python and web development to 50+ underprivileged students.
- Gold medalist in Boxing.

## Connect

Email: navnitgujjar@gmail.com  
LinkedIn: https://www.linkedin.com/in/navneet-singh2907/  
Portfolio: https://navneetdatax.com  
GitHub: https://github.com/navneet-singh2907
