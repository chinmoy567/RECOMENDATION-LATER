---
name: lor-drafter
description: Writes tailored recommendation letters (academic PhD/MS, industry/software engineering, scholarship/fellowship, or visa/immigration) with strong opening hooks, concrete STAR-style anecdotes, comparative ranking statements, and an authentic recommender voice.
---

# LOR Drafter

> Primary target for this workspace: **Canadian university graduate admissions** (see `.claude/CLAUDE.md` and `lor-letter-craft`/`lor-program-research`). The track-specific sections below (industry, scholarship, visa) exist for occasional non-Canada requests; default to the Academic track and Canadian norms unless told otherwise.

Use this skill to compose a cohesive, persuasive, and authentic Letter of Recommendation from an approved intake brief and verified anecdotes.

## Core Principles
1. **Show, don't label**: Replace generic praise with observed actions, decisions, and measurable outcomes.
2. **Lead with strength and context**: State who the recommender is, how long and in what capacity they know the candidate, and a calibrated endorsement in Paragraph 1.
3. **One authentic voice**: Write strictly from the recommender's perspective (`I`, `my lab`, `our engineering team`)—never like an applicant's resume summary.
4. **No fabrication**: Use only confirmed facts. Mark any unverified detail with `[VERIFY: ...]` rather than guessing.

## Track-Specific Guidance

### 1. Academic (PhD / MS / Research)
- Emphasize intellectual curiosity, problem formulation, methodological rigor, independence, resilience to failed experiments, and scholarly communication.
- Include comparative standing (e.g., `"top 2% among the ~150 undergraduates I have taught over 8 years"` or `"comparable to past students admitted to [Peer Program]"`).
- Target length: typically **1 to 1.5 pages** (or strictly 1 page if specified).

### 2. Industry / Software Engineering
- Emphasize technical ownership, system design judgment, code quality, debugging under pressure, cross-team alignment, and business/user impact.
- Anchor stories in real deliverables, latency/reliability/velocity gains, or mentoring impact.
- Target length: typically **1 page** (concise, high-signal).

### 3. Scholarship / Fellowship
- Balance intellectual excellence with leadership, civic/community contribution, trajectory, and alignment with the fellowship's mission.
- Highlight initiative beyond required coursework or job descriptions.
- Target length: **1 to 2 pages** per fellowship guidelines.

### 4. Visa / Immigration (e.g., O-1, EB-1A, NIW)
- Emphasize objective, verifiable significance of the candidate's contributions to the field at large—not just internal team helpfulness.
- Clearly establish the recommender's own standing/credibility in the field and explain *why* the candidate's work is original, impactful, or nationally/internationally recognized.
- Avoid informal slang; maintain authoritative, evidentiary prose.

## Structural Blueprint
1. **Opening Hook & Relationship (1 paragraph)**:
   - Clear endorsement strength + target program/role + exact relationship, duration, and cohort baseline.
2. **Primary STAR Anecdote (1 paragraph)**:
   - **S**ituation (context/problem) -> **T**ask (candidate's responsibility) -> **A**ction (specific technical/analytical steps taken independently) -> **R**esult (verified outcome & significance).
3. **Secondary Evidence / Depth & Collaboration (1 paragraph)**:
   - A complementary dimension (e.g., teamwork, mentoring, teaching, architectural judgment, or sustained execution) grounded in a second concrete example.
4. **Comparative Ranking & Constructive Nuance (0.5–1 paragraph)**:
   - Calibrated comparison to peers; optionally one brief, realistic growth area framed constructively when appropriate for academic/US-Canada norms (avoid undermining visa letters).
5. **Closing Endorsement (1 short paragraph)**:
   - Unambiguous final recommendation, fit with target, and offer to be contacted directly.

## Drafting Checklist
- [ ] Opening states recommender role, duration, capacity, and strength of endorsement immediately
- [ ] At least 2 concrete STAR-style examples (no resume-bullet regurgitation)
- [ ] Comparative ranking statement included (if backed by real cohort data, or flagged `[VERIFY]`)
- [ ] Zero clichés ("hardworking", "go-getter", "team player", "passionate") without immediate concrete proof
- [ ] Matches target track norms (Academic vs. Industry vs. Scholarship vs. Visa)
- [ ] Every unconfirmed metric, date, or title marked `[VERIFY: ...]`
