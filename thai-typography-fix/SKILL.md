---
name: thai-typography-fix
description: Audit and propose fixes for mechanical Thai CSS typography bugs, including tracking or letter-spacing, tight line-height, justify, word-spacing, break-all, missing hyphens, missing lang="th", and missing underline offset. Always require explicit user approval after presenting the proposed changes and before editing any file. Flag font choice and bold-weight decisions for manual review. Use when the user asks to fix, correct, or clean up Thai typography or CSS.
---

# Thai Typography Fix

Fix Thai-text CSS bugs directly in the codebase.

## 0. Detect affected code

Treat `$ARGUMENTS` as an optional file path or glob. If it is empty, scan the current project. Exclude dependencies, generated output, build artifacts, minified files, and vendor directories.

- Find Thai Unicode text, `lang="th"`, Thai font names, and CSS/Tailwind typography rules that can reach Thai text.
- Inspect every text-bearing element, including headings, paragraphs, spans, links, buttons, labels, `dt`, `dd`, `figcaption`, `caption`, `blockquote`, table cells, form controls, and framework components. Treat any selector list as a baseline, not an exhaustive allowlist.
- Trace shared classes and inherited styles to the Thai-containing element or its closest relevant ancestor. Check the effective `letter-spacing` even when the element is absent from a Thai override selector.
- Compare every requested font weight with the Thai-capable weights actually loaded through `@font-face`, CSS imports, `next/font`, local assets, or equivalent configuration. A font name in a stack does not prove that its files or required weights are loaded.
- Inspect CSS, HTML, JSX/TSX, Vue, Svelte, templates, and Tailwind configuration when present.
- If `/thai-typography-audit` is installed and has already produced findings for the same target, reuse those findings instead of repeating the scan.

## 1. Classify every finding

**Propose as mechanical fixes** (no design judgment involved):
- `tracking-*` / `letter-spacing: <value>` on Thai text → remove the class, or set `letter-spacing: normal`.
- A Thai-scoped reset that misses a text-bearing element such as `dt`, `dd`, `figcaption`, or `caption` → extend the scoped selector minimally so the effective tracking is neutralized.
- `line-height` under 1.4 (headings) / 1.6 (body) on Thai text → raise to 1.4 / 1.7 respectively, matching whatever unit style (Tailwind class vs raw CSS) the file already uses.
- `text-align: justify` on Thai text → `text-align: left;` and add `text-wrap: pretty;` if the codebase already uses `text-wrap` elsewhere (don't introduce a new CSS feature dependency the project doesn't otherwise use — check first).
- `word-spacing: <value>` on Thai text → remove it.
- `word-break: break-all` on Thai text → replace with `overflow-wrap: break-word; word-break: normal;`.
- Missing `hyphens: none` on Thai text blocks → add it.
- Thai text with no `lang="th"` on itself or an ancestor → add `lang="th"` to the closest sensible element (the one wrapping just the Thai string if EN/TH are mixed, otherwise the containing block).
- `text-decoration: underline` on Thai text with no offset → add `text-underline-offset: 0.15em; text-decoration-skip-ink: auto;`.

**Never auto-change — flag only**, insert a one-line comment immediately above the declaration instead of editing the value:
- Font stack missing a Thai-capable font, or naming one that is not actually loaded → `/* TODO(thai-typography): load and add a Thai-capable font, e.g. "IBM Plex Sans Thai" or "Noto Sans Thai", to this stack */`
- A requested Thai font weight missing from the loaded files, including `font-semibold`, `font-bold`, or `600+` → `/* TODO(thai-typography): load this weight for the Thai font or choose an available weight — synthetic weight can distort stacked vowels/tone marks */`
- `text-transform: uppercase` shared across a mixed EN/TH class → `/* TODO(thai-typography): verify this uppercase rule isn't unintentionally targeting the Thai portion of mixed text */`

Rationale for the split: picking a brand font or confirming which font weights are actually loaded is a design/asset decision this command can't verify from source alone — silently rewriting it could ship something that looks "fixed" but is wrong.

## 2. Propose and request approval

- Present a numbered change plan grouped by file. Include locations, current behavior, proposed replacements, and TODO comments that would be inserted.
- Ask the user to approve all changes or specific numbered items.
- Treat the initial request to "fix" as authorization to audit only, not authorization to edit.
- Do not use Edit, Write, apply_patch, formatters, generators, or any command that changes files before explicit approval.
- If approval is partial or ambiguous, apply nothing beyond the clearly approved items and ask about the rest.

## 3. Apply approved edits

- Use the Edit tool per file, preserving existing indentation/quote style/formatting conventions of that file.
- Keep each edit minimal and scoped to the flagged line(s) — don't reformat surrounding code.
- If the same fix (e.g. `letter-spacing: normal`) needs to go in many files, apply it file by file rather than in one giant diff, so the summary stays traceable.
- Before editing, confirm the target content has not changed since the proposal. If it has, stop and request approval for a refreshed plan.

## 4. Report

End with a summary like:

```
Fixed 7 issues across 4 files:
- src/components/Hero.tsx: removed tracking-tight (L42), added lang="th" (L44)
- styles/global.css: line-height 1.2 → 1.7 (L12), added hyphens: none (L13)
- styles/global.css: added dt/dd to the Thai reset so tracking-widest no longer reaches Thai labels (L28)

Flagged for manual review (not changed):
- src/components/Hero.tsx L45: font-bold on Thai text — confirm bold weight is loaded
- tailwind.config.js: no Thai font in default sans stack — pick one and add it
```

Never touch files or rules outside the Thai-typography scope — this command is not a general CSS linter/formatter.
