---
name: lor-tone-calibrator
description: Adapts voice, register, and evaluative framing based on who is writing (professor, research advisor, engineering manager, executive, peer/mentor) and target culture (US/EU/UK academic vs. corporate).
---

# LOR Tone Calibrator

> Default target geography for this workspace is **Canada** (see `.claude/CLAUDE.md`): use the "US / Canadian Academic & Industry" register below unless the user names a different country.

Use this skill to ensure the letter sounds unmistakably like the actual recommender and matches the expectations of the target geography and institution.

## Dimension 1: Recommender Persona

### Professor / Course Instructor
- **Focus**: Intellectual depth, conceptual mastery, independent inquiry, classroom/lab contributions, performance relative to peers.
- **Voice**: Measured, scholarly, precise, collegial. Avoid corporate jargon (`synergy`, `velocity`, `KPIs`, `stakeholders`).

### Research Advisor / PI
- **Focus**: Problem formulation, technical autonomy, experimental rigor, handling ambiguity/failure, co-authorship and research maturity.
- **Voice**: Authoritative, specific about methodology and scholarly potential (`ready for independent doctoral research`).

### Engineering Manager / Tech Lead
- **Focus**: Ownership, architectural judgment, production reliability, execution under constraints, mentoring, cross-functional influence.
- **Voice**: Direct, concrete, pragmatic, impact-oriented. Avoid overly stiff academic prose.

### Executive / VP / Director
- **Focus**: Strategic scope, organizational impact, judgment in ambiguous high-stakes situations, elevation of broader teams.
- **Voice**: Crisp, high-altitude yet grounded in 1–2 decisive moments; avoids micromanagement details they wouldn't personally witness.

### Peer / Senior Colleague / Mentor
- **Focus**: Day-to-day collaboration, technical craft, problem-solving partnership, reliability, communication.
- **Voice**: Warm, observant, candid—never pretending to hold supervisory authority they don't have.

## Dimension 2: Regional & Institutional Culture

### US / Canadian Academic & Industry
- Enthusiastic, clear, decisive endorsement (`"my highest recommendation without reservation"`).
- Note: Mildly understated praise in US admissions can be misread as faint praise; calibrate enthusiasm truthfully without crossing into hyperbole.

### European / UK Academic
- More restrained, analytical, and matter-of-fact; excessive superlatives (`"once-in-a-generation"`, `"extraordinary prodigy"`) reduce credibility.
- Focus tightly on verifiable academic output, thesis quality, independence, and exact class standing.
- Use target-appropriate spelling (UK/Commonwealth vs. US) and paper size (`a4paper` vs. `letterpaper`).

### Corporate / Startup Hiring
- Tight, scannable paragraphs, zero fluff, rapid time-to-point, clear signal on *would I rehire / work with them again?*.

## Calibration Checklist
- [ ] Vocabulary and sentence rhythm match the recommender's real role (no manager writing like a PhD committee chair, or vice versa)
- [ ] Perspective stays strictly within what that role would realistically observe
- [ ] Regional enthusiasm level matches target norm (US/Canada vs. UK/EU vs. corporate)
- [ ] Consistent spelling convention throughout (US English vs. UK/Canadian English)
- [ ] Salutation, sign-off, and title formatting match target formality
