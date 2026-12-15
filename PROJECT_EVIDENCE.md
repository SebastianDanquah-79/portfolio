# Project Evidence & Interview Notes

This document separates verifiable repository capabilities from personal contribution and unmeasured product outcomes.

## 1. GhanaPathFinder — flagship AI-enabled product

**Product:** https://ghanapathfinder.com  
**Development repository:** Private  
**Role:** Founder & Product Builder. Describe personal code contributions separately from product direction, AI-assisted implementation and collaborators' work.

### Product scope
- University and tertiary-institution discovery.
- Programme exploration and WASSCE-aware admission matching.
- Scholarship and opportunity catalogues.
- Career profiles, skills, programme-to-career links and career pathways.
- Student guidance chat and personal tutor/co-founder modes.

### AI architecture evidenced in the codebase

| Area | Implementation evidence |
|---|---|
| Conversational AI | Server route using Vercel AI SDK streaming; general, personal-tutor and co-founder modes |
| Tool use | Server-side tools search public platform catalogues and internal navigation; global knowledge search is a separate tool |
| RAG | Curated documents are chunked, embedded and searched with Supabase PostgreSQL/pgvector |
| Embeddings | 1,536-dimensional embedding vectors |
| Chunking | Default 2,200-character chunks with 250-character overlap |
| Career intelligence | Deterministic keyword/overlap ranking using career goal, interests, existing skills, current stage and WASSCE subjects |
| Evidence retrieval | Programmes, career relationships, skills, learning resources, scholarships and opportunities |
| Structured output | Zod schemas constrain career recommendations, skills to develop, starter projects, next actions and a staged 90-day plan |
| Admission guidance | Catalogue-backed ranking/filtering precedes model-generated explanations |
| Provider routing | Groq and Vercel AI Gateway configuration; model-purpose selection for fast, chat, reasoning and structured tasks |
| Reliability | Rate limits, bounded request sizes, short-window 429 retry handling and documented deterministic fallbacks |

### Important technical distinctions
- Candidate ranking is deterministic; it is not a trained ML model.
- RAG is retrieval over curated source material; it is not model fine-tuning.
- The embedding model produces vectors; the platform does not train its own embedding model.
- LLM-generated guidance is not an official admissions decision.
- A recommendation score is not a probability of admission or employment.
- AI availability depends on deployed provider credentials, quota and retrieval data readiness.
- Do not claim accuracy, precision, latency, adoption, revenue or user impact without measured evidence.

### Interview explanation

**How does the career-intelligence flow work?**  
A student's profile is tokenised and compared against candidate career descriptions, recommended programmes, skills, entry-level roles and industries. The code computes an evidence-based relevance score using the stated goal, interests, skills and supplied WASSCE subjects. It retrieves supporting catalogue records, then calls the language model to produce constrained explanations and next steps. This keeps the initial ranking logic separate from generated narrative.

**How does the knowledge retrieval work?**  
An administrator submits a curated source document. The ingestion route authenticates the administrator, splits the text into overlapping chunks and creates embeddings. The chunks and metadata are stored for retrieval in PostgreSQL/pgvector. A query is embedded and sent to the database search function, which returns relevant chunks and source metadata to the assistant workflow.

**Why use structured output?**  
A model can return malformed or inconsistent free-form content. A schema defines required fields and limits, allowing the server to validate the expected response shape before the UI uses it.

**What would you measure next?**  
Retrieval precision at k, citation/source correctness, answer-groundedness, schema-valid response rate, p50/p95 latency, token usage per task, rate-limit frequency, fallback frequency and task completion in usability tests.

## 2. CS Nexus — personal CS learning and research workspace

**Repository:** https://github.com/SebastianDanquah-79/cs-nexus  
**Stack:** React 19, TypeScript, Vite, Supabase Auth/PostgreSQL and Drizzle.

### Verifiable codebase milestones
- 13 curated course structures and 57 lesson definitions.
- 10 original problem records across five practice modes: interleaved, blind implementation, red-team, proof and teach-back.
- Six mastery states: unseen, learned, implemented, explained, mastered and applied.
- Spaced-review schedule with intervals of 1, 3, 7, 16 and 35 days by progression level.
- Research notebook for recording model, dataset, configuration, metric, result and conclusion.
- Benchmark comparison and reproducibility checklist.
- Paper progress, mistake diagnosis, GPA and report modules.

### Accuracy boundaries
The curriculum is a personal self-study structure, not an accredited university curriculum. The AI Intelligence panel uses labelled seeded demonstration data, not a live news feed. The research lab records experiments; it does not prove experiments have been run.

## 3. Nexus-AI — Python chatbot prototype

**Repository:** https://github.com/SebastianDanquah-79/Nexus-AI  
**Stack:** Python, DeepSeek API, OpenAI-compatible Python SDK and python-dotenv.

### Verifiable codebase milestones
- Configures an OpenAI-compatible client with the DeepSeek base URL.
- Loads the API key from a local environment file.
- Maintains multi-turn context in an in-memory messages list.
- Handles blank input, exit command and provider exceptions.

### Current limitations
No web UI, persistent conversation storage, streaming, retrieval, automated evaluation or production monitoring.

## 4. Projects not presented as completed

The public Verilog traffic-light repository still contains Tiny Tapeout starter-template RTL and a sample arithmetic test. It is not described as a finished traffic controller until the actual state machine and tests are implemented.

## 5. Portfolio interview checklist

Before an interview, be able to:
1. Draw the GhanaPathFinder request path from browser to API route, retrieval/database and model provider.
2. Explain why deterministic ranking and model generation are separate.
3. Explain embeddings, chunking and vector similarity without jargon.
4. Explain one rate-limit or provider-quota failure and how the system responds.
5. Show one feature you personally implemented or validated and identify any AI-assisted contribution.
6. Describe one limitation and one measurable improvement you would make next.

A project is evidence only to the extent that you can explain, reproduce and defend it.
