# Letter of Recommendation (LOR) LaTeX & Claude Code Workflow

This workspace is a self-contained environment for intake analysis, drafting, reviewing, refining, and compiling professional Letters of Recommendation (LORs) in LaTeX. Keep all project assets, drafts, outputs, and build artifacts inside this workspace.

## Workspace Layout

- `letter.tex` — Base LaTeX starter template (`letterpaper` default; switchable to `a4paper`). Do not overwrite with one-off drafts unless explicitly requested; copy or save tailored letters to `letters/` when keeping multiple versions.
- `letter.pdf` — Compiled PDF output from `letter.tex`.
- `build/` — Destination for LaTeX auxiliary files (`.aux`, `.log`, `.out`) so the root folder stays clean.
- `letters/` — Tailored or finalized letters organized by candidate/target/recommender (e.g., `letters/jane-doe-mit-phd-prof-smith.tex`).
- `.claude/skills/` — Modular skill definitions (`SKILL.md`).
- `.claude/agents/` — Specialized subagent definitions (`.md`).

---

## 1. Compile Command Rule

When the user types `"compile"` (or asks to compile a `.tex` file):

1. Default to `letter.tex` if no filename is specified (or target the specified path, e.g., `letters/<name>.tex`).
2. Run:
   ```powershell
   pdflatex -interaction=nonstopmode <file>.tex
   ```
   (If compiling a file inside `letters/`, either run with `-output-directory=.` from the root or specify the target file and move its auxiliary files cleanly.)
3. Move generated auxiliary files (`.aux`, `.log`, `.out`) into `build/` immediately after compilation so the root directory and `letters/` stay clean:
   ```powershell
   Move-Item -Force -ErrorAction SilentlyContinue *.aux, *.log, *.out build/
   ```
4. Inspect the `.log` in `build/` if errors or warnings occur, verify the resulting `.pdf` exists and has the expected page count, and report any LaTeX errors, missing packages, or page-overflow warnings concisely.

---

## 2. Interactive LOR Workflow Rule

Before drafting any recommendation letter, **gather or confirm all missing essentials**. Ask concise, targeted questions if any of the following are missing:

- **Recommender**: Full name, credentials/title, department/organization, institutional email/phone, relationship capacity, duration known, and cohort comparison context (e.g., number of students/engineers supervised).
- **Candidate**: Full name, pronouns, current role/degree, resume/CV highlights, verified metrics/grades/rankings.
- **Target**: Target role, university, department/program, scholarship/fellowship, or visa category, plus recipient name/title/address and target country/norm (US, Canada, EU/UK, industry, etc.).
- **Specific Anecdotes**: At least 1–2 concrete STAR-style examples (Situation, Task, Action, Result) directly observed by the recommender.
- **Format & Register**: Desired length (strictly 1 page vs. 1.5–2 pages), paper size (`letterpaper` vs. `a4paper`), and desired tone/voice.

### Anti-Fabrication & Integrity Guardrails
- **Never fabricate** metrics, percentages, dates, grades, class rankings, publications, awards, or stories.
- If a detail is missing or uncertain, **ask the user** or mark it explicitly as `[VERIFY: <what needs confirmation>]` or `[PLACEHOLDER: <description>]`.
- Keep the letter grounded in the recommender's genuine perspective and verifiable evidence.

---

## 3. Recommended End-to-End Pipeline

1. **Intake & Mapping** (`lor-intake-analyzer`): Parse target requirements and map candidate highlights + recommender observations into structured talking points.
2. **Drafting** (`lor-writer` using `lor-drafter`, `lor-evidence-strengthener`, `lor-tone-calibrator`): Write the full draft with a strong opening hook, grounded STAR anecdotes, comparative ranking, and authentic recommender voice.
3. **Critical Review** (`lor-reviewer`): Audit the draft as a strict admissions committee member or hiring manager for clichés, unsupported claims, fluff, tone mismatch, and persuasiveness; revise until strong.
4. **LaTeX Formatting & Build** (`latex-builder` using `lor-latex-formatter`): Escape special LaTeX characters (`&`, `%`, `$`, `#`, `_`), tune spacing/page fit, compile via `pdflatex`, move auxiliary files to `build/`, and confirm clean PDF output.

---

## 4. Version Control Rule (Ask First)

- Before automating any `git` operations (or before initializing `git` in a fresh copy), **ask the user** whether they want:
  1. Local commits only after changes,
  2. Auto-commit and auto-push after changes, or
  3. Manual git management only (no automatic commits or pushes).
- **Never force-enable auto-push** unless the user explicitly confirms a remote repository exists and explicitly opts into auto-push.
