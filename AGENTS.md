# Thai Text Rendering in CSS

Coding agents learn most of their CSS conventions from English-language sites, then reuse those conventions for Thai text without realizing several of them actively break Thai rendering. Follow the rules below for any element containing Thai text before shipping CSS/Tailwind.

## Why Thai text breaks under "normal" CSS habits

Thai script is not a sequence of independent characters like Latin script. A single visual unit is a **grapheme cluster**: one base consonant + an optional vowel above/below (which has no width of its own) + an optional tone mark stacked on top of that. For example ก + ั (upper vowel) + ่ (tone mark) must render as one tight unit, not three evenly-spaced glyphs.

Thai also **does not put spaces between words** — spaces only appear between sentences/phrases. This breaks several CSS techniques that are safe defaults in Latin typography (`letter-spacing`/tracking, `justify`, `word-spacing`) because Thai script has no per-word space for the browser to stretch or compress.

## The rules (apply these to any element containing Thai text)

### Approval gate for fixes

When asked to fix or clean up Thai typography, first inspect the relevant files using read-only tools and present a numbered change plan. Do not edit files, run formatters, or insert TODO comments until the user explicitly approves the proposed changes. The initial request to fix is authorization to audit, not approval to edit. Apply only the approved items; if approval is partial or ambiguous, ask before making any additional change.

1. **Never apply `letter-spacing` or Tailwind `tracking-*` to Thai text** — not `tracking-tight`, not `tracking-wide`, not a manual negative/positive value. Both directions detach vowels/tone marks from their consonant.
2. **Use taller `line-height` than you would for Latin text**: 1.4+ for Thai headings, 1.6–1.8 for Thai body text. Thai vowels/tone marks need vertical room above and below the consonant that Latin line-height defaults don't provide.
3. **Always declare an explicit Thai-capable font in the stack.** Never let Thai glyphs fall through to whatever Thai font happens to be installed on the user's OS (Leelawadee UI on Windows, Thonburi on Mac, Noto Sans Thai on Android/Linux) — each has different metrics, so the same page looks inconsistently "loose" or "tight" across devices.
4. **Never use `text-align: justify` or `word-spacing` on Thai text.** Since Thai doesn't space-delimit words, justify stretches the few sentence-level spaces that do exist into ugly, uneven gaps.
5. **Never use `word-break: break-all` on Thai text — use `overflow-wrap: break-word` instead.** `break-all` ignores grapheme clusters and can split a tone mark onto a different line than its own consonant.
6. **Pick a font actually designed for Thai** (list below), not a Latin-only font relying on auto-fallback for Thai glyphs.
7. **Inspect every element that renders Thai text, not only `p`, `span`, and headings.** Definition terms (`dt`/`dd`), captions, blockquotes, table content, labels, and custom components can retain tracking when a Thai reset uses an incomplete selector list.
8. **Verify that the Thai font files and requested weights are actually loaded.** A family name in `font-family` is insufficient if the import, `@font-face`, `next/font`, or local assets omit that family or the `600`/`700` weights used by the UI.

## The 6 most common failure patterns

### 1. `letter-spacing` / Tailwind `tracking-tight`

Agent-generated hero headings often ship with `text-6xl font-bold tracking-tight` to make Latin text look premium and condensed. Applied to Thai, this detaches or crushes vowels/tone marks because Thai OpenType shaping isn't built to absorb artificial spacing changes.

```css
/* ❌ Don't */
.hero-heading { letter-spacing: -0.02em; } /* fine for Latin, breaks Thai */

/* ✅ Do */
.hero-heading:lang(th) {
  letter-spacing: normal; /* or 0 */
}
```

### 2. `line-height` too tight

Thai vowels/tone marks add vertical space above and below the base consonant. A tight line-height copied from a Latin heading (1.0–1.2) causes marks from adjacent lines to collide or get clipped.

```css
.heading-en { line-height: 1.1; }   /* fine for Latin */
.heading-th { line-height: 1.4; }   /* Thai headings */
.body-th    { line-height: 1.7; }   /* Thai body text */
```

### 3. Font stack with no Thai glyphs

`font-family: 'Inter', sans-serif;` has no Thai character set, so the browser silently falls back to whatever Thai font is installed system-side — inconsistent metrics across devices, and often visually "loose" or misaligned next to Latin text.

```css
/* ❌ */
body { font-family: 'Inter', sans-serif; }

/* ✅ */
body { font-family: 'Inter', 'IBM Plex Sans Thai', 'Noto Sans Thai', sans-serif; }
```

### 4. `text-align: justify` / `word-spacing`

Thai has no per-word spacing to stretch, so justify inflates the sparse sentence/phrase-level spaces into large, uneven gaps.

```css
/* ❌ */
p:lang(th) { text-align: justify; }

/* ✅ */
p:lang(th) { text-align: left; text-wrap: pretty; }
```

### 5. `word-break: break-all` to prevent overflow

Commonly added to buttons/cards to stop long text from overflowing its container — but it ignores grapheme clusters and can split a tone mark from its consonant onto the next line.

```css
/* ❌ */
.card-title:lang(th) { word-break: break-all; }

/* ✅ */
.card-title:lang(th) { overflow-wrap: break-word; word-break: normal; }
```

### 6. Tracking survives on an overlooked semantic element

A reset scoped only to common elements can miss definition terms, captions, or custom text components. The class remains active even though the page is correctly marked as Thai.

```html
<!-- ❌ tracking survives if the Thai reset does not include dt -->
<dt class="tracking-widest">สรุปผลลัพธ์</dt>
```

```css
/* ✅ Baseline additions; still inspect every text-bearing element in the app */
html:lang(th) :where(dt, dd, figcaption, caption, blockquote) {
  letter-spacing: normal;
  word-spacing: normal;
}
```

Do not treat this selector list as exhaustive. Trace the effective styles for each element or component that renders Thai text.

## Do / Don't checklist

| Concern | ❌ Don't | ✅ Do instead |
|---|---|---|
| Letter spacing | `letter-spacing`, `tracking-tight`/`tracking-wide` | `letter-spacing: normal` on all Thai text |
| Line height | Reuse Latin heading line-height (1.0–1.2) | 1.4+ for headings, 1.6–1.8 for body |
| Font stack | Latin font only, relying on OS fallback | Explicit Thai-capable font in the stack |
| Font loading | Name a Thai font but omit its files or active weights | Load the Thai family and every weight the UI requests |
| Text alignment | `text-align: justify` | `text-align: left` |
| Word breaking | `word-break: break-all` | `overflow-wrap: break-word` |
| Uppercase transform | Global `text-transform: uppercase` applied blindly | No effect on Thai, but check it isn't wrapping a mixed-language element unintentionally |
| Mixed EN/TH in one line | One shared font/tracking for the whole line | Wrap in `<span lang="th">` / `<span lang="en">` and scope CSS with `:lang()` |

## Baseline CSS (copy-paste starting point)

```css
:root {
  --font-latin: 'Inter', system-ui, sans-serif;
  --font-thai: 'IBM Plex Sans Thai', 'Noto Sans Thai', sans-serif;
}

html {
  font-family: var(--font-latin);
}

:lang(th) {
  font-family: var(--font-thai);
  letter-spacing: normal;
  word-spacing: normal;
  word-break: normal;
  overflow-wrap: break-word;
  line-height: 1.7;
}

h1:lang(th), h2:lang(th), h3:lang(th) {
  line-height: 1.4; /* headings still need room for stacked vowels/tone marks */
}
```

Always set `lang="th"` on `<html>` or on the element wrapping Thai text — the `:lang(th)` selector won't match without it:

```html
<html lang="th">
  <p lang="th">ข้อความภาษาไทยตรงนี้จะถูกจับด้วย :lang(th)</p>
  <p lang="en">English text follows Latin rules</p>
</html>
```

## Recommended Thai fonts

Pick a font that lists Thai as a first-class supported script (check Google Fonts explicitly says "Thai," not just Latin with auto-fallback), load the weights the UI actually uses, and test it against a string with stacked vowels/tone marks before shipping. Font choice is a design decision: propose a pairing that matches the existing Latin body/headline roles and wait for approval before changing it.

| Font | Character | Best for |
|---|---|---|
| **IBM Plex Sans Thai** (+ Looped) | Metrics matched to Plex Latin, so mixed EN/TH text reads as one coherent typeface | Product/SaaS UI |
| **Noto Sans Thai** | Broad coverage, actively maintained by Google, variable-font support | General web, when cross-platform consistency matters most |
| **Sarabun** | Formal register, standard for Thai government/official documents | Government sites, formal documents |
| **Prompt / Kanit / Mitr / Bai Jamjuree / Athiti** | Designed by Cadson Demak, multiple weights, modern character | Landing pages, brand sites wanting a distinct look |

## Tailwind config

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', '"IBM Plex Sans Thai"', '"Noto Sans Thai"', 'sans-serif'],
        thai: ['"IBM Plex Sans Thai"', '"Noto Sans Thai"', 'sans-serif'],
      },
    },
  },
};
```

Team/agent rule: **never apply `tracking-tight`, `tracking-wide`, or `tracking-widest` to any element containing Thai text**, regardless of heading size.

## Quick visual sanity check

To verify whether a page's CSS is breaking Thai rendering, render this string and inspect it visually:

```
ทุกครั้งที่คุณตั้งใจทำงาน ก็ต้องรู้สึกดีขึ้นเรื่อยๆ
```

If any vowel (ั/ึ/ื) or tone mark (่/้) appears detached from its consonant, lines collide, or spacing looks randomly uneven — inspect the element for a stray `tracking-*` class or `letter-spacing` value first (inherited from a shared component or theme). Check semantic elements such as `dt`/`dd` that may be absent from reset selectors. Then verify `line-height`, the effective rendered font, and whether every requested Thai font weight was loaded.
