# Claude Skills by Sultan Al-Dawsari

Practical [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
for building Arabic-first AI systems in Saudi enterprise and government
contexts. Each skill is a self-contained `SKILL.md` you can drop into
Claude Code or any agent runtime that supports skills.

## Skills

### [arabic-regulatory-llm-eval](skills/arabic-regulatory-llm-eval/SKILL.md)

Evaluate an Arabic regulatory-compliance LLM advisor (Labor Law, PDPL,
ZATCA) before release: deterministic checks, LLM-as-judge scoring,
hallucination flags for invented article citations, escalation behaviour,
and a CI release gate. Based on the approach in
[Bawwab Eval](https://github.com/9sultan9/bawwab-eval).

### [arabic-rag-retrieval](skills/arabic-rag-retrieval/SKILL.md)

Design Arabic RAG retrieval that actually matches: orthographic
normalization (hamza, teh marbuta, diacritics, tatweel), tenant isolation,
citation-grounded answers, and an insufficient-evidence refusal path.
Based on [Qyas](https://github.com/9sultan9/qyas), an on-premises
zero-egress RAG system for DGA compliance.

## About

I'm Sultan Al-Dawsari, an AI Forward Deployed Engineer in Riyadh building
Arabic LLM agents, on-premises RAG, and full-stack AI products for Saudi
enterprise and government. More at [github.com/9sultan9](https://github.com/9sultan9).

Issues and improvements welcome — especially failure cases from real
Arabic corpora.
