---
name: lor-evidence-strengthener
description: Replaces vague praise ("hardworking", "smart", "good team player") with specific, grounded examples, scope, impact, and credible qualifiers without exaggeration or fabrication.
---

# LOR Evidence Strengthener

> Used throughout this Canadian-university-admissions LOR workspace (see `.claude/CLAUDE.md`). Canadian admissions committees weigh concrete, comparative evidence heavily (see `lor-letter-craft`); this skill is how every draft gets there.

Use this skill during drafting or revision to eliminate hollow adjectives and elevate every claim with concrete scope, mechanism, and verified impact.

## Core Rule
Every evaluative adjective (`strong`, `creative`, `reliable`, `leader`, `brilliant`) must either be **deleted** or **immediately anchored** to:
1. **What the candidate actually did** (observable action or artifact),
2. **The scope or difficulty** (constraints, scale, ambiguity, timeline), and
3. **The verified result or comparative benchmark** (what changed because of their work).

## Common Weak-to-Strong Upgrades

| Weak / Vague Claim | Strengthened Evidence Pattern |
|---|---|
| "She is very hardworking and dedicated." | "When our baseline model failed to converge before the submission deadline, she systematically isolated three data-leakage bugs over a weekend and re-ran the full ablation suite in time for review." |
| "He is an exceptionally smart student." | "In my graduate algorithms seminar, he was the only student out of 42 to derive a tighter bound on the approximation problem and later formalized it into a workshop paper." |
| "They are a great team player and communicator." | "During a cross-team API migration, they wrote the compatibility RFC, ran weekly syncs across four backend engineers, and unblocked the frontend release two weeks ahead of schedule." |
| "She is a natural leader." | "Without being asked, she reorganized onboarding documentation for six incoming interns and ran weekly code-review clinics that cut review turnaround in half [VERIFY metric]." |

## Anti-Exaggeration Guardrails
- **Never inflate numbers** or turn qualitative observations into invented percentages (if the exact speedup or rank isn't known, write qualitative truth or insert `[VERIFY: exact metric]`).
- **Replace empty superlatives** ("best ever", "unmatched genius") with **calibrated qualifiers** ("among the top 5% of interns I have mentored over six years", "one of the most self-directed undergraduate researchers in my lab").
- **Audit for "resume echo"**: If a sentence simply lists skills or job duties ("She knows Python, PyTorch, and Docker"), rewrite it to show *how* the recommender watched her apply those tools to solve a hard problem.

## Evidence Audit Checklist
- [ ] Zero unsupported superlatives or generic buzzwords ("passionate", "driven", "fast learner", "dynamic") left standing alone
- [ ] Every core claim answers *how do you know?* from the recommender's firsthand view
- [ ] Scope, constraints, or difficulty are clear so readers can judge rigor
- [ ] Comparative qualifiers are realistic and grounded (or marked `[VERIFY]`)
- [ ] Zero invented metrics, rankings, or outcomes introduced during strengthening
