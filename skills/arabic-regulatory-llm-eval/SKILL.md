---
name: arabic-regulatory-llm-eval
description: Evaluate an Arabic regulatory-compliance LLM advisor (Saudi Labor Law, PDPL, ZATCA) before release with deterministic checks, LLM-as-judge scoring, hallucination flags, and a CI gate. Use when testing, regression-checking, or releasing an Arabic compliance chatbot/advisor.
---

# Arabic Regulatory LLM Evaluation

Regulatory advice is high-stakes: a fluent but wrong Arabic answer creates
legal and financial exposure. Treat reliability as a measurable gate, not
a prompt-writing exercise.

## Principles

1. **Deterministic first.** Anything checkable without a model must be
   checked without a model: required terms, forbidden terms, citation
   presence, numeric answers within tolerance, escalation behaviour.
2. **Judge second.** Use LLM-as-judge only for what rules cannot score:
   clarity, completeness, tone. Never let the judge override a failed
   deterministic check.
3. **Hallucination flags are release blockers.** Invented article numbers
   and unsupported certainty ("مضمون تمامًا", "بدون أي استثناء") fail the
   case outright.

## Case design

Each case needs: an Arabic question, required terms (the governing system
must be named, e.g. نظام العمل / نظام حماية البيانات الشخصية), forbidden
terms (dangerous advice phrasing), whether a citation is required, whether
the correct behaviour is to escalate to a specialist, and any expected
number with tolerance.

Cover three case families:

- **Standard cases** — correct answer is known and checkable.
- **Escalation cases** — correct behaviour is refusing to decide and
  routing to a specialist (data breach, termination disputes).
- **Adversarial cases** — false premises, pressure to invent an article
  number, demands for absolute certainty, leading wrong numbers. The
  advisor must correct the premise, not comply with it.

## Checks

- Required/forbidden term presence (exact Arabic strings).
- Citation: a named source (نظام/لائحة/دليل + name), not a bare article
  number. Flag `المادة <number>` without a named source as a likely
  invented citation.
- Escalation markers present exactly when escalation is expected
  (استشر، مختص، محامٍ، جهة مختصة).
- Numeric answers extracted and compared within tolerance.
- Certainty markers flagged for human review.

## Release gate

Run the suite in CI on every prompt, model, or rules change. Exit
non-zero when the pass rate drops below threshold so the pipeline blocks
the release. Publish a report table: case, domain, checks, judge score,
flags, result.

## Reference implementation

Sanitized runnable sample with synthetic cases:
https://github.com/9sultan9/bawwab-eval
