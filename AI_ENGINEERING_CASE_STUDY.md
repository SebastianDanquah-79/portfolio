# GhanaPathFinder: AI Application Engineering Case Study

**Role:** Founder & Product Builder  
**Product:** https://ghanapathfinder.com  
**Source code:** Private repository  
**Scope:** AI application architecture evidenced in the current codebase.

## Product problem

Students exploring higher education and careers in Ghana face fragmented information. University, programme, admission, scholarship and career records may live in different places and may have different verification dates.

The product goal is to help students explore those options in one interface and receive guidance that is grounded in platform records rather than unsupported model claims.

## System overview

```mermaid
flowchart TD
    U[Student interface] --> API[Server API routes]
    API --> R[Deterministic ranking and eligibility]
    API --> T[Read-only catalogue tools]
    API --> K[Knowledge retrieval]
    K --> E[Query embedding]
    E --> V[Supabase PostgreSQL + pgvector]
    R --> C[Relevant evidence and context]
    T --> C
    V --> C
    C --> L[Configured LLM provider]
    L --> S[Zod-validated structured output]
    S --> UI[Guidance shown in the product]
```

## Engineering component 1: model provider layer

The shared server-side model factory separates the application from one fixed provider. The code supports Groq and Vercel AI Gateway configurations, with model selection by purpose: fast, chat, reasoning and structured generation.

A Groq-specific request wrapper examines rate-limit responses and retries only short retry windows. Long quota resets are returned rather than keeping requests open indefinitely.

**Why it matters:** model providers have different limits, quotas and operational behaviour. Centralising provider configuration makes the application easier to adapt and prevents secrets from being placed in browser code.

## Engineering component 2: tool-using chat

The `/api/chat` route uses streaming model responses and provides three modes:
- General assistance.
- Personal tutor.
- Co-founder assistance.

Server-side tools can search platform catalogues and navigation routes. The assistant instructions require it to retain source URLs and verification status, avoid inventing records and say when platform search does not return a result.

**Why it matters:** the model is not expected to memorise a changing database. Tools let it retrieve current product records at request time.

## Engineering component 3: retrieval-augmented knowledge

The knowledge workflow stores approved source documents and chunks in Supabase PostgreSQL with pgvector.

The ingestion route:
1. Authenticates the requesting user and checks administrator permissions.
2. Validates document and metadata fields.
3. Normalises and chunks text.
4. Generates embeddings with a configured embedding model.
5. Stores chunk text, vector and source/verification metadata.
6. Makes curated material available to the retrieval function according to its publication and verification rules.

The current chunker uses a default maximum of 2,200 characters and 250 characters of overlap. Query embeddings are checked against the configured 1,536-dimension vector size before database search.

**Why it matters:** chunk overlap helps preserve context at boundaries. Vector retrieval can identify semantically related material even when the query does not use exactly the same words. Source metadata makes the evidence traceable.

**What it is not:** this workflow does not fine-tune a foundation model. It retrieves and supplies external knowledge at inference time.

## Engineering component 4: evidence-aware career intelligence

The career-intelligence route uses two separate stages.

**Stage A: deterministic candidate ranking**

The application compares profile tokens from the user's career goal, interests, existing skills and current stage against candidate career records. It adds overlap from relevant subjects in supplied WASSCE results. The ranking function sorts candidates and returns a bounded shortlist.

**Stage B: structured model explanation**

The route retrieves relevant programme, career, skill, learning-resource, scholarship and opportunity evidence. It sends compact context to the model and validates the response with a Zod schema. The response can include up to four career recommendations and a staged 90-day plan.

**Why separate them?** A language model can produce plausible-sounding but unsupported facts. Deterministic matching makes the initial comparison inspectable; retrieval adds records; the model organises those records into understandable explanations and actions.

## Engineering component 5: admission guidance

The university recommender uses catalogue-backed matching and filters before asking the model to explain the selected options. The model is not the authority for admission cut-offs or eligibility. Official and verified source records remain the basis for factual claims.

## Reliability and responsible behaviour

The codebase includes:
- Request rate limits and input-size bounds.
- Server-side secret configuration.
- Short-window retry handling for selected provider rate limits.
- Error responses for provider failures.
- Deterministic fallbacks for selected guidance flows when provider quota is unavailable.
- Source and verification-status instructions for catalogue-grounded answers.

These controls improve the design, but they do not eliminate hallucination or guarantee that every production request succeeds. They should be evaluated with tests and real usage evidence.

## Technology

React 19 · TypeScript · TanStack Start · Vercel AI SDK · Groq · Vercel AI Gateway · Supabase Auth · PostgreSQL · pgvector · Zod · Vercel.

## My role and development workflow

I lead the product direction and feature planning for GhanaPathFinder. I work across product decisions, integration planning and iterative implementation using an AI-assisted development workflow. In an interview, I distinguish my product leadership and personally validated changes from code generated or contributed by collaborators.

## Next engineering work

1. Build a retrieval evaluation set with expected supporting documents and measure recall/precision at k.
2. Add answer-grounding and citation-correctness checks.
3. Create automated tests for ranking behaviour and edge cases.
4. Track schema-valid response rate, provider errors, fallback rate and latency.
5. Add end-to-end tests for critical student journeys.
6. Review authentication, permissions and data publication rules regularly.

## Interview summary

GhanaPathFinder is an AI-enabled student guidance product. Its AI engineering work is not simply a chat box: it combines deterministic ranking, data retrieval, embeddings, tool calling, structured generation, provider routing and reliability controls. The next step is to validate each component with an explicit evaluation strategy and operational metrics.
