# Letter of Recommendation (LOR) LaTeX & Claude Code Workflow

> **Scope: this entire workspace exists to produce Letters of Recommendation for admission to Canadian universities** (graduate/master's programs, primarily for a Bangladeshi applicant). Every skill, agent, template, and checklist here should be read with that target in mind unless a file explicitly says otherwise (e.g., a one-off US/EU/visa letter requested by the user).

This workspace is a self-contained environment for intake analysis, drafting, reviewing, refining, and compiling professional Letters of Recommendation (LORs) in LaTeX, targeted at **Canadian university admissions**. Keep all project assets, drafts, outputs, and build artifacts inside this workspace.

## 0. Is there a single "Canadian LOR format"? (researched answer)

**No. There is no single mandated national template.** Canada has no centralized application system (unlike the US Common App); each university — and often each department/program within it — sets its own rules. However, researching McGill, UBC, Waterloo, Alberta, Manitoba, and Ontario Tech graduate admissions pages turns up consistent patterns you should always assume by default and verify per program with `lor-program-research`:

- **Submission channel**: Most schools require the **referee** to submit directly through the university's online application portal (or Interfolio) — not the applicant. Several schools (UBC, Waterloo, Manitoba) explicitly **reject** letters emailed or mailed in by the applicant.
- **Two formats exist side by side**: (a) a **free-form letter** on letterhead, or (b) a **mandatory structured form/questionnaire** (e.g., Alberta's rating-scale form with "top 5% / top 15% / top 25%..." boxes) — sometimes both are required together. Always check the specific program page.
- **Count & type**: Typically **2–3 letters** (occasionally up to 4), usually preferring **academic referees** (professors/supervisors) over professional ones, especially for thesis-based/PhD programs.
- **Required content on the letter itself**: addressed to the admissions committee, the **exact program name** stated clearly, **dated** (most schools require it dated within the **last 12 months**), referee's **title/position and institutional contact info**, and a **signature**.
- **Referee email must be institutional**: free webmail (Gmail/Yahoo/Hotmail) addresses are often rejected outright.
- **Length**: **Every letter MUST be exactly 1 page** (roughly 400–500 words). It must not exceed 1 page. This is a hard, universal constraint — even if the user or any other rule says 2 pages, keep it to 1 page. No exceptions.
- **No applicant- or relative-authored letters**: explicitly disallowed by several schools; the letter must be the referee's own words.
- **Paper size**: `letterpaper`, not `a4paper` (US/Canada standard) — already the default in `letter.tex`.

Bottom line: **treat "program-requirements.md" (built by `lor-program-researcher`/`lor-program-research`) as the actual source of truth per program**, and use the common pattern above only as a sane default while that research is pending.

## Workspace Layout

- `letter.tex` — Base LaTeX starter template (`letterpaper` default; switchable to `a4paper`). Do not overwrite with one-off drafts unless explicitly requested; copy or save tailored letters to `letters/` when keeping multiple versions.
- `letter.pdf` — Compiled PDF output from `letter.tex`.
- `referee-profiles.md` — Official BAIUST profile links and verified background (teaching years, titles, degrees) for Mamun Ahmed and Dr. Mahmudur Rahman, the two referees. Consult it, and re-check the linked pages, whenever referee information is needed.
- `build/` — Destination for LaTeX auxiliary files (`.aux`, `.log`, `.out`) so the root folder stays clean.
- `letters/` — Tailored or finalized letters organized by candidate/target/recommender (e.g., `letters/jane-doe-mit-phd-prof-smith.tex`).
- `.claude/skills/` — Modular skill definitions (`SKILL.md`).
- `.claude/agents/` — Specialized subagent definitions (`.md`).

---

## 1. Strict 1-Page Length Rule (No Blank Spaces)

**Every recommendation letter MUST fit on exactly 1 page AND fill the entire page with no visible blank spaces.** This is the single most important formatting constraint and overrides all other length instructions:

- **Maximum**: 1 page. If the draft exceeds 1 page, cut and tighten until it fits.
- **Minimum**: The content must fill the full page. If there is noticeable blank space between the body text and the signature block, **add more content** (expand details, add relevant sentences) until the page is properly filled.
- After every compilation, **verify the PDF is exactly 1 page with no blank gaps**. If it is not, adjust content and recompile until it is.
- Use `\flushbottom` (not `\raggedbottom`) and `\vfill` before the signature block to push it to the page bottom.
- **This rule is absolute.** Even if the user says "make it 2 pages" or any other rule says 2 pages, keep it to 1 page. The user has explicitly overridden all prior length rules with this one.

---

## 2. Compile Command Rule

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

## 3. Interactive LOR Workflow Rule

Before drafting any recommendation letter, **gather or confirm all missing essentials**. Ask concise, targeted questions if any of the following are missing:

- **Recommender**: Full name, credentials/title, department/organization, institutional email/phone, relationship capacity, duration known, and cohort comparison context (e.g., number of students/engineers supervised).
- **Candidate**: Full name, pronouns, current role/degree, resume/CV highlights, verified metrics/grades/rankings.
- **Target**: Target role, university, department/program, scholarship/fellowship, or visa category, plus recipient name/title/address and target country/norm (US, Canada, EU/UK, industry, etc.).
- **Specific Anecdotes**: At least 1–2 concrete STAR-style examples (Situation, Task, Action, Result) directly observed by the recommender.
- **Format & Register**: Length is **strictly 1 page** (hard rule — never more), paper size (`letterpaper` vs. `a4paper`), and desired tone/voice.

### Anti-Fabrication & Integrity Guardrails
- **Never fabricate** metrics, percentages, dates, grades, class rankings, publications, awards, or stories.
- If a detail is missing or uncertain, **ask the user** or mark it explicitly as `[VERIFY: <what needs confirmation>]` or `[PLACEHOLDER: <description>]`.
- Keep the letter grounded in the recommender's genuine perspective and verifiable evidence.

---

## 4. Recommended End-to-End Pipeline

1. **Intake & Mapping** (`lor-intake-analyzer`): Parse target requirements and map candidate highlights + recommender observations into structured talking points.
2. **Drafting** (`lor-writer` using `lor-drafter`, `lor-evidence-strengthener`, `lor-tone-calibrator`): Write the full draft with a strong opening hook, grounded STAR anecdotes, comparative ranking, and authentic recommender voice.
3. **Critical Review** (`lor-reviewer`): Audit the draft as a strict admissions committee member or hiring manager for clichés, unsupported claims, fluff, tone mismatch, and persuasiveness; revise until strong.
4. **LaTeX Formatting & Build** (`latex-builder` using `lor-latex-formatter`): Escape special LaTeX characters (`&`, `%`, `$`, `#`, `_`), tune spacing/page fit, compile via `pdflatex`, move auxiliary files to `build/`, and confirm clean PDF output.

---

## 5. Version Control Rule — Auto-Commit After Every Change

**Every single change must be committed and pushed immediately after it is made.** This is a hard rule:

- After **every** file edit, file creation, or file deletion — no matter how small — run `git add`, `git commit` with a clear, descriptive commit message, and then `git push` **before** moving on to the next task or responding to the user.
- Do **not** batch multiple changes into one commit. Each logical change gets its own commit and push right away.
- Do **not** wait for the user to ask for a commit or push. Both are automatic and mandatory after every single task.
- **Never force-push** unless the user explicitly requests it.

---

## 6. Format vs. Content Rule — Shared Format, Independent Content

This workspace has **6 letter files**: 2 referees × 3 universities. The relationship between them is:

### Content (independent per referee)
- Each referee (Mahmudur Rahman, Mamun Ahmed) has **their own unique letter content** — different anecdotes, different perspectives, different observations about the candidate.
- A single referee's letter is **the same content** across all 3 universities (UNB, MUN, UCalgary), with only the university name, program name, and address changed.
- **Never copy content from one referee's letter into another referee's letter.**

### Format (shared across ALL 9 files)
- Any **formatting change** made to one letter must be applied to **all 9 files**. Formatting includes:
  - Letterhead (logo, university name, department, address, contact info layout)
  - Font sizes, font families, text styling
  - Margins, spacing, paragraph indentation
  - Color definitions and color usage
  - Separator lines / rules
  - Signature block layout (signature line, seal/stamp box)
  - Page geometry, paper size
  - LaTeX preamble packages and settings
- When the user asks to change any formatting element, apply it to **every `.tex` file in `letters/`** — not just one.
- After applying a format change, recompile all 6 PDFs.

---

## 7. Auto-Compile Rule — Recompile PDF After Every Single Change

**Every change to any `.tex` file must be immediately followed by recompiling that file to PDF.** This is a hard rule:

- After **every** edit to a `.tex` file — no matter how small (a single word, a spacing tweak, a font change) — run `pdflatex` on that file immediately so the PDF reflects the change.
- The user needs to **see** every change in the PDF. Never leave a `.tex` file edited without its corresponding PDF updated.
- If a formatting change affects multiple files (per Rule 6), recompile **all** affected PDFs.
- The compile-then-commit sequence for any `.tex` edit is: **edit → compile → verify PDF → commit & push**.
- Move auxiliary files (`.aux`, `.log`, `.out`) to `build/` after each compilation (per Rule 2).

---

## 8. Distinct Wording Rule — Same Facts, Different Language

The two referees' letters must **never read as the same letter**. Where both referees truthfully speak to the same thing (e.g., the candidate's punctuality, lab performance, capstone work, ranking, work ethic), they may state the same **fact**, but each must express it in **different language**.

- **No shared sentences**: No sentence (or near-identical sentence differing by a word or two) may appear in both referees' letters. This applies within one referee's three university versions only in the sense that they stay identical to each other (Rule 6) — it applies **strictly between Mahmudur Rahman and Mamun Ahmed**.
- **Different phrasing, structure, and opening**: Vary vocabulary, sentence structure, sentence order, paragraph order, and how each paragraph opens and closes. Do not just swap synonyms in the same skeleton.
- **Different angle**: When a fact overlaps, each referee should describe it from their own vantage point (their course/lab/setting, what they personally saw, their own anecdote or example) and in their own voice and register (e.g., one more formal and measured, the other warmer and more conversational).
- **Facts stay identical, never invented**: The underlying facts (grades, ranks, dates, project names) must still agree and remain verified (see Anti-Fabrication guardrails). Rewording must not change meaning or add unverified details.
- **Scope**: This rule concerns **content/wording only**. Format (Rule 6) stays identical across all files — do not vary letterhead, fonts, spacing, or layout to make letters "look different".
- **Check before finishing**: After any content edit, compare the two referees' letters side by side. If any sentence or distinctive phrase is shared, rewrite one until it is distinct, then recompile (Rule 7) and verify the letter is still exactly 1 page with no blank space (Rule 1).
- Use the `lor-ai-tell-auditor` / `lor-humanizer` agents to detect repeated phrasing across letters when in doubt.

---

## 9. Plain Writing Rule — No AI-Style Filler, Ever

Letters must read like a real professor explaining things to Canadian university teachers, in simple everyday words. This rule applies to every letter and every edit, and it overrides Rule 1's "fill the page" whenever the two seem to conflict.

- **Never fill blank space with filler.** Do not pad with generic praise, restated points, vague claims, or inflated sentences just to fill the page. Blank space is better than AI-sounding padding.
- **Fill space only with real facts.** Use verified details from the user, the referee's own observations, `referee-profiles.md`, or the capstone repo (https://github.com/baiust999/robort-code-from-pi). If there is not enough real material, stop and ask the user for more. Do not invent anything.
- **Write simply and briefly.** Short, plain sentences. No technical jargon (firmware, servers, supervisors, protocols and similar) unless the committee needs it. Explain a thing once, in a few words. Do not over-explain or add detail the user did not give.
- **Follow the user's content.** When the user says what to write, use their facts and keep to their scope. Do not add extra detail, extra clients, or extra explanation of your own.
- **No AI-tell wording**: avoid phrases such as "testament to", "demonstrates a remarkable", "invaluable asset", "it is worth noting", "goes above and beyond", "a rare combination", "stands out", and stacked superlatives.
- **Check before finishing**: reread each edited paragraph and ask whether a real professor would write it. Cut anything that sounds like padding or an AI wrote it. Then recompile (Rule 7). If blank space remains, tell the user and ask for real material.
