---
name: lor-latex-formatter
description: Translates approved letter text into clean, properly escaped LaTeX (&, %, $, #, _), manages page fit (strictly 1 page or 1.5-2 pages depending on academic/industry norms), and ensures clean single-column typography.
---

# LOR LaTeX Formatter

> Workspace default: letters are for **Canadian university admissions**, so default to `letterpaper` (not `a4paper`) and the 1–2 page academic norm described in `.claude/CLAUDE.md` and `lor-letter-craft`.

Use this skill to convert an approved recommendation letter into publication-grade LaTeX built on the workspace template (`letter.tex`).

## Required Escaping & Typography Rules
Before compiling, scan all prose, names, titles, URLs, and addresses for unescaped LaTeX special characters:
- `&` -> `\&` (e.g., `R\&D`, `AT\&T`, `Research \& Development`)
- `%` -> `\%` (e.g., `top 5\%`, `40\% latency reduction`)
- `$` -> `\$` (unless intentionally math mode, e.g., `\$2M budget`)
- `#` -> `\#` (e.g., `C\#`, `Rank \#1`)
- `_` -> `\_` (outside `\href{...}{...}` first argument; inside visible text use `\_`)
- `~`, `^`, `\` -> `\textasciitilde{}`, `\textasciicircum{}`, `\textbackslash{}`
- Never follow `\\` immediately with a line starting with `[` (LaTeX parses `[` as `\\[<length>]`); use `\\[0pt]` or `\par` / `\newline` instead.
- Use proper LaTeX punctuation:
  - Em-dash: `---` (or `--` for en-dash in date/number ranges like `2022--2025`)
  - Opening/closing quotes: `` ``quoted text'' `` (never straight `"quoted text"`)
  - Ellipses: `\ldots`

## Page Fit & Layout Norms
- **Industry / Strict 1-Page Academic**: Must fit cleanly on **1 page** with balanced whitespace (never spilling 2 lines onto page 2!).
- **Extended Academic / Fellowship / Visa**: **1.5 to 2 pages** cleanly balanced (avoid an orphaned signature block alone on page 2).
- **Paper Size**:
  - `letterpaper` for US / Canada (default in `letter.tex`).
  - `a4paper` for UK / Europe / Asia / Australia.

### Clean Tuning Knobs (in order of preference)
1. **Tighten prose** slightly if overflowing by 1–4 lines (cleanest fix).
2. Adjust margins gently in `geometry` (e.g., `top=0.75in, bottom=0.75in, left=0.9in, right=0.9in` — never cramped below `0.7in`).
3. Adjust `\parskip` (`0.5\baselineskip` to `0.7\baselineskip`) or font size (`10.5pt` / `10pt` only if needed; prefer `11pt` for 1-page letters).
4. Adjust signature spacer (`\vspace{20pt}` to `\vspace{28pt}`).
5. If multi-page, keep `\pagestyle{empty}` on page 1 or use clean header/page-number only on page 2+ (`\thispagestyle{empty}` on page 1 if desired), and wrap the signature block in `\begin{samepage}...\end{samepage}` or `\needspace` so `"Sincerely,"` never separates from the recommender's name.

## Build & Clean Workspace Verification
1. Save tailored variants under `letters/<descriptive-name>.tex` (or update `letter.tex` if requested).
2. Compile via `pdflatex -interaction=nonstopmode <file>.tex`.
3. Move `.aux`, `.log`, `.out` into `build/` so the root and `letters/` stay clean.
4. Check `.log` for:
   - `Output written on ... (N page(s)...)`
   - Zero undefined control sequences or fatal errors
   - No severe `Overfull \hbox` warnings (>10pt)

## Formatting Checklist
- [ ] All `&`, `%`, `$`, `#`, `_` characters properly escaped
- [ ] Proper LaTeX quotes (`` ``...'' ``) and dashes (`--`, `---`) used
- [ ] Paper size matches target region (`letterpaper` vs. `a4paper`)
- [ ] Page count matches target norm with zero orphan lines or orphaned signature block
- [ ] Auxiliary files moved cleanly to `build/` after compilation
