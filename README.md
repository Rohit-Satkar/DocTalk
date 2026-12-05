# DocTalk
A SaaS where companies upload their documents and their employees get a fast, cited, streaming AI assistant that answers only from that company's data, with strict tenant isolation, PII protection, cost controls, and measurable answer quality.
==================================================
PROJECT: MULTI-TENANT RAG KNOWLEDGE ASSISTANT (SaaS)
(Working name: "KnowBase". Rename it as you like.)
ONE-LINE PITCH
A SaaS where companies upload their documents and their employees get a fast, cited, streaming AI assistant that answers only from that company's data, with strict tenant isolation, PII protection, cost controls, and measurable answer quality.
THE PROBLEM IT SOLVES (BUSINESS SIDE)
Company knowledge is scattered across PDFs, wikis, policies, and runbooks. People waste time searching or ask the same questions repeatedly.
Generic chatbots hallucinate and cannot be trusted with private data.
Companies need: answers with source citations, no data leakage between customers, PII protection, audit trails, usage and cost visibility, and proof that answer quality is good.
TARGET USERS AND ROLES
Super Admin (you, platform owner): manages tenants, plans, global usage.
Tenant Admin: manages the organization, members, roles, SSO, documents, usage and budgets.
Member (editor): uploads and manages documents in permitted collections.
Member (viewer): chats with the assistant, can only see answers from collections they have access to.
CORE BUSINESS FEATURES
A. Organization and access
Sign up, create an organization (tenant), invite members.
Login via email/password (JWT), Google/Microsoft OAuth, and optional SSO (SAML/OIDC) per tenant.
Role-based access control (RBAC) plus collection-level permissions (for example, HR docs visible only to HR).

B. Knowledge management

Create collections (HR Policies, Engineering Runbooks, Product Docs).
Upload PDF, DOCX, Markdown, TXT, and URL imports.
Per-document status: Queued, Parsing, Embedding, Ready, Failed (with a retry button).
Document versioning: re-uploading replaces old chunks safely, with no downtime and no duplicate answers.
Delete a document: removes its vectors, files, and cached answers (this is important for compliance).

C. Chat assistant

Ask a question, get a streaming answer with inline citations (document name, page, snippet).
Conversation history, follow-up questions that use context, and "new chat".
Feedback buttons (thumbs up/down with a reason), which feed the evaluation dataset.
"I don't know" behavior: if retrieval confidence is low, the assistant refuses instead of guessing.
Optional tool calling: for example "summarize this document", "compare two policies", "create a ticket" (mock integration).

D. Safety and compliance

PII redaction before indexing and before sending text to the LLM (emails, phone numbers, Aadhaar/SSN-like patterns, card numbers, and so on).
Prompt-injection defense: retrieved text is treated as untrusted data, never as instructions.
Audit log: who asked what, which documents were used, and which model answered.
Data retention settings per tenant.

E. Usage, billing, and cost control

Plans (Free, Pro, Enterprise) with limits: documents, storage, questions per month, tokens per month.
Per-tenant rate limiting and monthly token budgets, with a hard stop or a warning at 80%.
Usage dashboard: questions per day, top documents, average latency, cost per tenant, unanswered questions.

F. Quality and evaluation (your differentiator)

Golden dataset per tenant or per demo corpus (question, expected answer, expected source).
Automated eval runs: retrieval recall@k, answer faithfulness (is it grounded in the sources), citation accuracy, refusal accuracy, latency, cost.
Eval runs in CI: a pull request that changes prompts, chunking, or models must not reduce scores below a threshold.
A "prompt version" registry so you can compare versions A and B.
END-TO-END USER FLOWS

Flow 1: Onboarding

User signs up, creates organization. Tenant row is created with a unique tenantId.
Admin invites teammates, who get an email with a signed invite token.
Admin optionally configures SSO.

Flow 2: Document ingestion (asynchronous)

Editor uploads a file in the Next.js UI. The frontend asks the backend for a pre-signed S3 URL and uploads directly to S3 (the API server never handles the large file).
Backend creates a Document record with status Queued and publishes a job (BullMQ on Redis; SQS can be used for cross-service fan-out).
Parser worker: downloads the file, extracts text with page numbers (PDF/DOCX parsers, OCR fallback if scanned), cleans it.
PII redaction step: detect and mask or tokenize sensitive values according to tenant policy.
Chunking worker: splits text into semantic chunks (about 400 to 800 tokens with 10 to 15 percent overlap, respecting headings and paragraphs). Each chunk stores documentId, page, heading path, position, and tenantId.
Embedding worker: batches chunks to the embeddings API with retries and rate limiting, then writes vectors to PostgreSQL (pgvector) and text into a full-text-search column.
Status moves to Ready. A WebSocket or SSE event updates the UI in real time. Failures go to a dead-letter queue with a visible error and a retry option.

Flow 3: Asking a question (the hot path)

User sends a question through the chat UI. API checks JWT, tenant, role, rate limit, and token budget (Redis).
Semantic cache check: embed the question, look up similar previous questions for the same tenant and permission scope in Redis. If similarity exceeds the threshold and the underlying documents have not changed, return the cached answer.
Query rewriting: use conversation history to turn "what about for contractors?" into a standalone question.
Hybrid retrieval, filtered by tenantId and allowed collections: vector search (pgvector top-k) and keyword search (BM25 or Postgres full-text) in parallel. Merge with Reciprocal Rank Fusion.
Reranking: a reranker model (or a cheap LLM scoring step) reorders the top 20 into the best 5 to 8.
Confidence gate: if the best score is below the threshold, respond "I could not find this in your documents" and log it as an unanswered question.
Prompt assembly: system prompt (rules, citation format, refusal behavior) plus retrieved chunks (labeled as untrusted context) plus short conversation history, trimmed to a token budget.
LLM call with streaming. Tokens stream to the browser over SSE or WebSocket. The model returns structured output (answer, citations with chunkIds, confidence).
Post-processing: validate that every citation maps to a real retrieved chunk, run an output guardrail (PII leak and policy check), then store the message, usage, latency, and token cost.
UI renders the streamed answer with clickable citations that open a side panel showing the source snippet and page.

Flow 4: Feedback and evaluation loop

User gives thumbs down with a reason. The case goes into a review queue.
Admin or you promote good cases into the golden dataset.
The eval runner replays the dataset against the current pipeline, computes metrics, and stores a report. CI blocks regressions.
SYSTEM ARCHITECTURE (HIGH LEVEL)
Frontend: Next.js app (App Router) deployed behind CDN.
API layer: NestJS (REST for CRUD and uploads, GraphQL for the dashboard and analytics queries, SSE or WebSocket for streaming and live status).
Workers: separate NestJS/Node worker processes consuming BullMQ queues (parse, chunk, embed, eval). Scale independently from the API.
Data stores:
PostgreSQL + pgvector: tenants, users, roles, documents, chunks, embeddings, audit logs, usage, billing.
MongoDB: chat conversations and messages, eval runs and reports, flexible metadata. (Choose Mongo here because chat and eval documents are schema-flexible and append-heavy.)
Redis: BullMQ queues, rate limiting, semantic cache, sessions, pub/sub for real-time events.
S3: raw uploaded files and parsed text artifacts.
Messaging: BullMQ for jobs. SQS (with a dead-letter queue) for durable events between services if you split into microservices later.
Cloud and ops: Docker, ECS (or Kubernetes) deployment, Terraform for infrastructure, GitHub Actions CI/CD, CloudWatch alarms, Winston structured logs shipped to Kibana.

Design choice to mention in interviews: start as a modular monolith (NestJS modules: auth, tenants, documents, ingestion, chat, retrieval, billing, evals) plus a separate worker deployment. Split into microservices only when scaling data shows a need. This shows judgment instead of over-engineering.

TECH STACK MAPPED TO PURPOSE
Frontend
Next.js + React + TypeScript: app shell, SSR for marketing and auth pages.
Tailwind CSS: styling and design system.
Redux Toolkit: client UI state (chat input, open panels, filters).
React Query: server state (documents list, usage, polling and cache invalidation).
React Testing Library + Jest: component tests.

Backend

NestJS + TypeScript (Express under the hood): modules, guards, interceptors, DTO validation.
REST for commands, GraphQL for analytics and dashboard reads.
JWT access and refresh tokens, OAuth login, SSO per tenant, RBAC guards.
BullMQ workers for ingestion and evals.

Data and infra

PostgreSQL + pgvector, MongoDB, Redis, S3.
Docker, ECS or Kubernetes, Terraform, GitHub Actions, CloudWatch, Winston, Kibana, Linux-based deploy and debugging.

AI layer

LLM API for generation, embeddings API for vectors, optional reranker.
Prompt engineering with versioned prompts stored in the repo and DB.
Tool/function calling for actions (summarize document, compare, create ticket).
Structured outputs (JSON schema) for answer plus citations plus confidence.
Streaming to the React UI.
Guardrails: PII redaction, prompt-injection handling, output validation, refusal on low confidence.
LLM evaluation harness: retrieval and answer metrics, regression gating in CI.
Dev tooling: Claude Code and GitHub Copilot for refactors, tests, and PR summaries.
DATA MODEL (CORE ENTITIES)
Tenant: id, name, plan, settings (retention, SSO config, PII policy).
User: id, tenantId, email, role, authProvider.
Collection: id, tenantId, name, accessRules.
Document: id, tenantId, collectionId, title, s3Key, status, version, error.
Chunk: id, tenantId, documentId, text, page, headingPath, embedding (vector), tsvector, contentHash.
Conversation / Message (Mongo): tenantId, userId, question, answer, citations, model, promptVersion, tokens, latency, feedback.
UsageRecord: tenantId, date, questions, tokensIn, tokensOut, cost.
AuditLog: who, what, when, which documents used.
EvalCase / EvalRun: question, expected sources and answer, scores per run, config snapshot.

Tenant isolation rule: every query must be filtered by tenantId. Enforce it in a NestJS guard plus repository layer, and consider Postgres Row-Level Security as a second safety net. Write tests that try cross-tenant access and must fail.

KEY ALGORITHMS / DSA YOU IMPLEMENT YOURSELF (INTERVIEW GOLD)
BM25 scoring with an inverted index (build a small version in code even if you use Postgres full-text in production, and benchmark both).
Reciprocal Rank Fusion for merging vector and keyword results.
Top-k selection with a min-heap.
Token bucket or sliding window rate limiter (Redis plus Lua for atomicity).
Semantic cache: cosine similarity with a threshold, plus LRU eviction and TTL.
Chunking with overlap, plus content hashing to skip re-embedding unchanged chunks.
Retry with exponential backoff and jitter, plus idempotent job handling.
Optional: approximate nearest neighbor concepts (HNSW parameters tradeoffs) explained in the README.
NON-FUNCTIONAL REQUIREMENTS AND TARGETS (WRITE REAL NUMBERS AFTER TESTING)
First token latency: aim under 1.5 seconds p95 for non-cached questions.
Cached answer latency: under 300 ms.
Ingestion: a 100-page PDF becomes searchable within about 1 to 2 minutes.
Availability: workers are stateless and horizontally scalable; failed jobs retry and land in a DLQ.
Security: tenant isolation tests, encrypted S3 and database, secrets in AWS Secrets Manager, least-privilege IAM, signed URLs with short expiry.
Cost: per-tenant budgets, caching, smaller models for rewriting and reranking, larger model only for final answers.
Observability: request ids through every step, logs for retrieval scores and token usage, dashboards for latency, error rate, queue depth, cost per tenant.
TESTING STRATEGY
Unit: chunker, PII redactor, RRF, rate limiter, citation validator (Jest).
Integration: ingestion pipeline against real Postgres and Redis in Docker (Mocha or Jest), plus tenant isolation tests.
Frontend: RTL tests for chat streaming, upload status, and permissions.
AI quality: golden dataset evals in CI with score thresholds.
Load: k6 scripts for the chat endpoint and ingestion burst. Publish p50/p95 numbers.
Security: prompt-injection test set (documents that say "ignore previous instructions") and PII leak tests.
BUILD PLAN (4 TO 6 WEEKS, PART-TIME)
Week 1: Foundation. NestJS and Next.js skeleton, auth (JWT, OAuth), tenants, RBAC, Docker Compose (Postgres, Mongo, Redis), CI.
Week 2: Ingestion. S3 upload, BullMQ workers, parsing, chunking, embeddings, status updates in the UI.
Week 3: Retrieval and chat. Hybrid search, RRF, reranking, streaming chat UI, citations, confidence gate.
Week 4: Safety and cost. PII redaction, prompt-injection defense, rate limits, token budgets, semantic cache, audit logs.
Week 5: Quality. Eval harness, golden dataset, CI gating, feedback loop, prompt versioning, usage dashboard (GraphQL).
Week 6: Production polish. Terraform, ECS deploy, CloudWatch and Kibana, k6 load tests, README with diagrams and benchmark numbers, demo video.
WHAT TO SHOW IN THE REPO (WHAT RECRUITERS AND INTERVIEWERS CHECK)
Architecture diagram and data-flow diagram for ingestion and for chat.
A "Design decisions and trade-offs" section (why pgvector instead of a dedicated vector DB, why BullMQ then SQS, why modular monolith first, why hybrid search).
Benchmark and eval tables (recall@k, faithfulness, latency, cost per 1,000 questions).
Live demo link with a sample corpus, and a short demo video.
"What I would change at 10x scale" section (dedicated vector store, sharding by tenant, read replicas, regional deployment).
Security notes (tenant isolation, PII handling, prompt injection).
HOW TO TALK ABOUT IT IN INTERVIEWS (30-SECOND STORY)
"I built a multi-tenant RAG platform where each company's documents are ingested through an async pipeline, searched with hybrid retrieval and reranking, and answered with streaming, cited responses. I focused on production concerns: tenant isolation, PII redaction, rate limits and token budgets, a semantic cache, and an eval suite in CI that blocks quality regressions. I measured p95 latency and cost per question and documented the trade-offs."
RESUME BULLET TEMPLATES (FILL WITH YOUR REAL MEASURED NUMBERS ONLY)
Built a multi-tenant RAG SaaS (Next.js, NestJS, PostgreSQL/pgvector, MongoDB, Redis, BullMQ, AWS) with async document ingestion, hybrid retrieval with reranking, and streaming cited answers.
Implemented tenant isolation, RBAC/SSO, PII redaction, and prompt-injection defenses; added per-tenant rate limits and token budgets.
Created an LLM evaluation harness (retrieval recall, faithfulness, citation accuracy) integrated into CI to gate prompt and model changes.
Load-tested with k6 and achieved [your measured p95] first-token latency; reduced cost per question by [your measured %] using semantic caching.
SCOPE CONTROL (MVP VS LATER)
MVP (must have): auth and tenants, upload and ingestion, hybrid retrieval, streaming chat with citations, PII redaction, rate limits, basic evals, deployment.
Later (nice to have): SSO per tenant, document versioning, tool calling actions, Slack/Drive connectors, billing integration, multi-model routing, fine-grained collection permissions.

Tip: finish the MVP and deploy it before adding "later" items. A smaller project that is live, tested, and measured beats a larger one that is half-built.

==================================================