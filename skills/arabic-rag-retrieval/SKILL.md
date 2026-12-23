---
name: arabic-rag-retrieval
description: Design Arabic RAG retrieval for Saudi institutional corpora — orthographic normalization, tenant isolation, citation-grounded answers, and insufficient-evidence refusal. Use when building or debugging Arabic document retrieval, compliance RAG, or on-premises zero-egress search.
---

# Arabic RAG Retrieval

Arabic retrieval fails silently: the right document exists, but the query
was typed with different orthographic conventions than the document.
Fix matching before tuning embeddings.

## Normalize before indexing and querying

Fold variants that carry no retrieval meaning, on both sides:

- Alef forms: إ أ آ ٱ → ا
- Teh marbuta: ة → ه
- Alef maksura: ى → ي
- Hamza carriers: ؤ → و, ئ → ي
- Strip diacritics (tashkeel) and tatweel (kashida)

Test it: a query typed «اتاحه الخدمات الرقميه» must retrieve a document
written «إتاحة الخدمات الرقمية». Saudi institutional corpora mix these
conventions constantly; inconsistent hamza usage is the norm, not noise.

## Tenant isolation is a query-time invariant

Every chunk carries a tenant id; retrieval filters by tenant before
ranking, never after. Mirror per-tenant schema isolation in the index.
Add a leakage test: tenant A's search must never return tenant B's
evidence, even when B's chunk scores higher.

## Grounding with a refusal path

- Preserve source metadata on every chunk so answers cite traceable
  sources, not vibes.
- When retrieval finds nothing above threshold, refuse with an escalation
  path ("insufficient evidence — route to the document owner") instead
  of letting the model improvise compliance text.
- Deterministic state (scores, deadlines, violations) is computed by
  rules; the LLM explains. Never let the model invent the numbers it
  then cites.

## Zero-egress deployment

For government data: local models (e.g. Qwen via Ollama), local vector
store, no external calls. Privacy as architecture, not policy text.
Evaluate with Recall@k/MRR on synthetic-but-realistic queries, grounding
checks, refusal correctness, and isolation tests in CI.

## Reference implementation

Sanitized runnable sample (chunking, tenant-scoped retrieval, Arabic
normalization, grounded drafts, tests, CI):
https://github.com/9sultan9/qyas
