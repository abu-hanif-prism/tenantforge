# TenantForge: Multi-Tenant AI Knowledge-Base SaaS

**Status:** planned. No application code yet.

**Tech:** Next.js, Express, Drizzle, pgvector, LangGraph

## Planned features

- [ ] Multi-tenant workspaces, invitations, RBAC and refresh-token rotation
- [ ] Tenant scoping for every query through a shared Drizzle repository layer
- [ ] RAG assistant over uploaded PDFs: pgvector hybrid search, re-ranking and citations
- [ ] LangGraph agent with tool calling, streamed to a Next.js chat UI
- [ ] Redis-backed workers for long AI jobs, with per-workspace quotas, rate limits and token-cost tracking
- [ ] Deployment on AWS EKS with Helm and Argo CD
- [ ] RAG evaluation suite as a CI gate, so a quality drop blocks the deploy
- [ ] Per-request latency, token and cost tracing in Langfuse
