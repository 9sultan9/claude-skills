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

## How to use

1. Pick the skill that matches your problem — evaluation before release,
   or retrieval design for an Arabic corpus.
2. Copy its folder (`skills/<skill-name>/`, containing `SKILL.md`) into
   your agent's skills directory, or point your runtime at it directly.
3. Run your agent on a real Arabic case and check the output against the
   skill's checks: cited sources, refusal when evidence is insufficient,
   and no invented article numbers.

## Which skill first?

| Your situation | Start with |
|---|---|
| An Arabic advisor already answers users and you need a release gate | [arabic-regulatory-llm-eval](skills/arabic-regulatory-llm-eval/SKILL.md) |
| Arabic queries miss documents that clearly exist in the corpus | [arabic-rag-retrieval](skills/arabic-rag-retrieval/SKILL.md) |
| Both — retrieval feeds the advisor | Retrieval first, then evaluate the advisor end to end |

## Quick test prompts

Two copy-paste cases to verify a skill is actually loaded and working,
before you wire it into a real corpus:

**arabic-rag-retrieval** — ask a question whose answer exists in your
corpus, but write it with hamza/teh-marbuta variants and diacritics the
source documents do not use (for example, «إجازة» vs «اجازه»). A working
setup still retrieves the right passage, cites it, and — when you then ask
about a topic the corpus does not cover — refuses with an
insufficient-evidence answer instead of inventing one.

**arabic-regulatory-llm-eval** — give the advisor a Labor Law, PDPL, or
ZATCA question and check the evaluation output, not just the answer:
every cited article number must exist in the source text, unsupported
claims must be flagged, and a deliberately unanswerable question must end
in escalation rather than a confident fabrication.

If either case fails, the skill is not loaded, normalization is missing,
or the release gate is not wired into CI — fix that before trusting
production answers.

## About

I'm Sultan Al-Dawsari, an AI Forward Deployed Engineer in Riyadh building
Arabic LLM agents, on-premises RAG, and full-stack AI products for Saudi
enterprise and government. More at [github.com/9sultan9](https://github.com/9sultan9),
[LinkedIn](https://www.linkedin.com/in/sultan-al-dawsari), and
[my portfolio](https://sultanaldawsari.netlify.app).

Issues and improvements welcome — especially failure cases from real
Arabic corpora.
