---
name: lor-intake-analyzer
description: Extracts key requirements from a target program, job, scholarship, or visa description and maps the candidate's resume/achievements and the recommender's direct observations into structured, non-fabricated talking points.
---

# LOR Intake Analyzer

> This workspace's default target is **admission to a Canadian university** (see `.claude/CLAUDE.md`). Run `lor-program-research` first for the specific program's rules; this skill then maps evidence to those criteria.

Use this skill at the start of every recommendation letter request to turn raw inputs (job/program description, CV/resume, recommender notes) into a verified, high-signal talking-points brief.

## Objectives
1. Identify what the target decision-makers actually evaluate (e.g., independent research ability, production engineering ownership, leadership potential, extraordinary ability criteria).
2. Filter the candidate's background down to the strongest 2–3 themes that **the recommender personally observed** or can credibly vouch for.
3. Surface missing facts early so the user can supply them before drafting begins.

## Extraction Workflow

### Step 1: Parse the Target Requirements
Extract from the program, role, scholarship, or visa description:
- **Target type & norm**: Academic (PhD / MS / Postdoc), Industry (SWE / ML / PM / Executive), Scholarship / Fellowship, or Visa / Immigration (e.g., EB-1A, O-1, NIW).
- **Top 3–5 evaluation criteria**: e.g., research independence, mathematical rigor, system design at scale, cross-functional leadership, sustained acclaim.
- **Explicit constraints**: Word/page limits, paper size (`letterpaper` vs `a4paper`), required salutation/recipient, specific prompts or portal questions.

### Step 2: Map Candidate Evidence to Recommender Vantage Point
For each evaluation criterion, assign only evidence the recommender can authentically address:
- **Direct observation** (strongest): Classes taught, thesis/project supervised, code/architecture reviewed, joint deliverables, mentoring observed.
- **Contextual knowledge** (supporting): Class rank, cohort size, departmental awards, published papers, peer comparison.
- **Out-of-scope items** (exclude or reassign): Achievements the recommender had no visibility into—unless explicitly framed as context known to the recommender (e.g., "As director of the undergraduate program, I am aware...").

### Step 3: Gap & Verification Audit
List every missing essential before drafting:
- Recommender details: full name, title, institution/company, email, phone, capacity & duration known, cohort size for ranking.
- Candidate details: full name, pronouns, target program/role, exact dates/titles.
- Missing metrics or story outcomes: flag as questions for the user or `[VERIFY: ...]`. Never invent numbers or anecdotes.

## Output Brief Format
Produce a concise structured brief with:
1. **Target Profile** (category, key criteria, length/paper norm)
2. **Recommender Authority & Relationship** (who, how long, cohort baseline)
3. **Mapped Talking Points (2–3 Pillars)** (criterion -> verified candidate evidence -> STAR seed)
4. **Open Questions / `[VERIFY]` Items** (must be answered or preserved as placeholders)

## Intake Checklist
- [ ] Target evaluation criteria extracted directly from provided description (not assumed)
- [ ] Every talking point tied to the recommender's direct observation window
- [ ] No metrics, dates, rankings, or project outcomes fabricated
- [ ] Target length (1 page vs. 1.5–2 pages) and paper size (`letterpaper` vs. `a4paper`) confirmed or noted
- [ ] All missing essentials listed clearly for user confirmation
