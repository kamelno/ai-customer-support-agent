# AI Customer Support Agent

A planned AI customer-support platform for SaaS companies, using FastAPI, retrieval-augmented generation (RAG), PostgreSQL and Docker.

> **Status: planning and system design.** This repository does not contain application code yet. No feature described below is implemented, and nothing has been deployed or measured.

## Goal

Explore how an AI assistant could answer routine support questions from a company's own documentation, and hand off to a human agent when it is unsure.

## Planned scope

- Answer questions grounded in a company's help-center content (RAG)
- Cite the source document for each answer
- Escalate to a human agent on low confidence or on request
- Log conversations for review and quality evaluation

## Planned stack

FastAPI · PostgreSQL (with a vector extension) · an LLM API · Docker

## Next steps

1. Write the system design document (data flow, retrieval approach, escalation rules).
2. Build a minimal runnable version with a small sample knowledge base.
3. Add tests and an evaluation set before adding features.

## Related working projects

- [Restaurant AI Customer Service Chatbot](https://github.com/kamelno/Restaurant-AI-Customer-Service-Chatbot): a runnable support assistant with tests
- [DormMate AI](https://github.com/kamelno/DormMate-AI): a knowledge-grounded FAQ assistant MVP
