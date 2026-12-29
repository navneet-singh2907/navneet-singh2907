# Hi, I'm Navneet Singh

**Software Engineer – Applied AI.** I build LLM applications, RAG systems, agent workflows, evaluation pipelines, and cloud-deployed AI products.

My work is mostly about taking AI ideas past the demo stage: retrieval, structured outputs, citation checks, evals, human review, rate limits, observability, Docker, and AWS/GCP deployment.

[Portfolio](https://navneetdatax.com) | [LinkedIn](https://www.linkedin.com/in/navneet-singh2907/) | [Email](mailto:navnitgujjar@gmail.com)

## Featured projects

### CLARA - Credit Loan Analysis and Review Agent

Multi-agent loan review system built with FastAPI, Next.js, LangGraph, AWS Bedrock, Claude Haiku, Docker, and AWS Elastic Beanstalk.

- Built agents for term extraction, compliance checks, credit risk scoring, contradiction detection, and human-review packets, with audit logs and conservative fallbacks.
- Improved final-outcome, compliance, and risk-band accuracy from 98% to 100% with zero regressions, using 30-case and 50-case evaluation suites.

[GitHub](https://github.com/navneet-singh2907/CLARA) | [Live demo](https://clara-web-beta.vercel.app/)

### FolioAware - Evidence-Grounded RAG Portfolio Assistant

RAG assistant that answers only from owner-approved content, returns verified citations, and abstains when evidence is weak.

- Built with FastAPI, Vertex AI, Firestore vector search, Cloud Run, Terraform, and a TypeScript web component, with knowledge sync through GitHub Actions and Workload Identity Federation.
- Created a 24-case evaluation suite with 100% Hit@5, 100% correct abstention, 100% citation precision, and a 0% unsupported-answer rate on the accepted baseline.

[GitHub](https://github.com/navneet-singh2907/FolioAware) | [Live demo](https://navneetdatax.com)

### GraphMind - AWS-Deployed Agentic RAG Engine

Agentic RAG engine that retrieves evidence across documents using vector search, BM25, metadata filtering, source inspection, and Neo4j graph traversal.

- Built a plan-verify-retry retrieval agent with evidence counts, sufficiency checks, confidence scores, and cited answers.
- Deployed to Amazon ECS Fargate behind an Application Load Balancer using Docker, ECR, Secrets Manager, CloudWatch Logs, and Neo4j Aura.

[GitHub](https://github.com/navneet-singh2907/GraphMind)

### TicketRouter - Fine-Tuned Ticket Routing API

Qwen3-1.7B fine-tuned with LoRA for 7-class IT support ticket routing.

- Improved validation accuracy from a 24.8% baseline to 77.8%, with a macro F1 of 0.753, across controlled A/B model comparisons.
- Deployed as a Dockerized FastAPI service on Google Cloud Run with Artifact Registry and a Streamlit operations console.

[GitHub](https://github.com/navneet-singh2907/TicketRouter)

## Open source

### pixelrag-langchain

Unofficial LangChain and LangGraph integration for PixelRAG, published on PyPI.

- Built `PixelRAGClient`, `PixelRAGRetriever`, and `PixelRAGSearchTool` for screenshot-native visual retrieval, with coordinate-based tile lookup and support for self-hosted and hosted endpoints.
- Ships with 30 automated tests, Python 3.10-3.12 CI, Trusted Publishing, and digital attestations.

[PyPI](https://pypi.org/project/pixelrag-langchain/) | [GitHub](https://github.com/navneet-singh2907/pixelrag-langchain)

### OpenHuman

Contributed Korean translations and documentation fixes to OpenHuman, a privacy-focused agentic AI desktop application.

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)

**Also used:** SQL, JavaScript, React, Node.js, Express, Django, OpenAI, AWS Bedrock, Vertex AI, MCP, Hugging Face, LoRA/PEFT, scikit-learn, Pandas, NumPy, ChromaDB, Firestore, Cloud Run, GitHub Actions

## Earlier projects

- **RAG-Based AI Teaching Assistant:** local Q&A system over video lectures using Whisper, embeddings, transcript chunking, and Streamlit.
- **[Credit Card Fraud Detection](https://github.com/navneet-singh2907/Fraud_Capstone):** Django and scikit-learn app with REST APIs, Isolation Forest anomaly detection, and Render deployment.

## Beyond work

- Taught Python and web development to 50+ underprivileged students.
- Gold medalist in boxing.
