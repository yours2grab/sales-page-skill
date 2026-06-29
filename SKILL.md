---
name: sales-page
description: "Draft a full sales page using the framework Virgil Brewster used to drive $10M+ in personal sales and $1M+ for clients. Bundled blueprint (18 sections), sentence craft rules, and a voice template you customize. Saves HTML and opens in your browser. Every output includes a mandatory disclaimer reminding you to read every line and edit before publishing. AI is not perfect. MANDATORY triggers on: sales page, landing page, draft a sales page, write a sales page, sales-page, /sales-page, build a landing page, make me a sales page."
---

# Sales Page Skill

Draft a full sales page using a battle-tested 18-section framework. Output is saved as HTML with a prominent disclaimer baked in.

**This skill always reminds you: the framework is sound, the words still need YOU. Read every line before shipping.**

---

## HARD RULES — NEVER BREAK

1. **Never invent testimonials, case study numbers, dates, or geography.** Missing → `[TESTIMONIAL NEEDED: {context}]`, `[RESULT NEEDED: {metric}]`, `[STORY BEAT NEEDED]`.
2. **Always write a strong guarantee. Never ask the user.** Research competitor guarantees for the offer type (workshop, course, coaching, SaaS, service). Write something bolder than the standard. Name it. Restate it 3–5 times across the page.
3. **Never round up claims.** "5 clients" stays "5 clients." "$2,847" stays "$2,847."
4. **Never silently skip a section.** Every one of the 18 sections must appear. Missing source data → placeholder + reason noted at the gate-check.
5. **Apply the full 18-section framework. Never trim to 5 blocks.** Read `framework.md` — do not improvise the structure.
6. **One file write per run.** On "ship it," auto-save to the active project folder, auto-open in browser. Don't paste HTML inline.
7. **Always include the mandatory disclaimer** baked into `html-template.html`. Never strip it from the output.
8. **Never use the em dash (`—`) anywhere in the output.** Not in headlines, body, buttons, or the disclaimer. Use a period, comma, colon, parentheses, or rephrase. This is absolute. (A regular hyphen `-` is fine.)

---

## STEP 0 — LOAD (every run)

The skill is self-contained. All files load from the skill folder. No external dependencies.

### Always-load (no exceptions)

- `framework.md` — the 18 sections + headline gate + CTA placement rules
- `craft-rules.md` — sentence craft rules (rhythm, specificity, imagery, proof, CTAs)
- `intake-questions.md` — the 6 intake questions
- `voice-template.md` — the user's customized voice
- `voice-reference.md` — fallback voice bundled with this skill (used when `voice-template.md` is not customized)
- `html-template.html` — output shell with mandatory disclaimer

### Voice selection logic

1. Read `voice-template.md` and check the `filled_in:` field at the top.
2. **If `filled_in: true`** → use the user's voice. Best results.
3. **If `filled_in: false` or missing** → fall back to `voice-reference.md`. Inject `[VOICE NEEDS CUSTOMIZING]` notes throughout the output reminding the user that the draft is in the bundled fallback voice, not theirs. Tell them to customize `voice-template.md` and re-run for a personalized version.

### Integrity check

Verify each always-load file exists and is non-empty. If any file is missing or under 200 bytes → STOP and report which file is missing. Recipient should restore the file from the original giveaway zip.

---

## STEP 1 — OFFER IN ONE SENTENCE

Ask:
> "What are you selling? Name + one sentence."

Garbled or unclear input → ask to re-type. Do not anchor on noise.

---

## STEP 2 — REFERENCE MATERIAL (optional)

Ask:
> "Any source material to pull from? Meeting transcripts, ICP doc, testimonials, founder story, product page. Or 'none'."

If the user provides files:
- Files over 100KB → ask before reading the full file vs. top 500 lines.
- After extraction, echo exactly what was pulled:

```
From {source}:
- Audience phrases: "X", "Y"
- Pain points: Z
- Proof quotes: "{exact quote}"
- Objections heard: A, B
```

If 'none' → proceed with intake questions only. Output will lean heavier on placeholders.

---

## STEP 3 — 6 INTAKE QUESTIONS

Ask one at a time. Wait for each answer before the next. Skip any already answered by Step 2 reference material.

See `intake-questions.md` for the full text. Summary:

1. What are you selling?
2. Who is it for? (specific person, role, situation, pain)
3. What's the promise? (from → to, by when — no timeframe → push back)
4. Why will they believe it? (proof — none → placeholders, flagged)
5. Price + CTA (benefit button, not action button)
6. Top objection

---

## STEP 4 — SOURCE OF TRUTH SUMMARY

Print this back and ask the user to confirm before drafting:

```
OFFER:     {one sentence}                       [source: Q1]
AUDIENCE:  {who}                                [source: Q2 / reference]
PROMISE:   {from → to, by when}                 [source: Q3]
PROOF:     {artifacts or "none — placeholders"} [source: Q4]
PRICE:     {amount}                             [source: Q5]
CTA:       {benefit button text}                [source: Q5]
OBJECTION: {top one}                            [source: Q6]
GUARANTEE: {named, the skill decides}           [source: research]
VOICE:     {user's voice / fallback (Virgil)}   [source: voice-template.md]
```

User confirms → draft. User edits → re-print and confirm again.

---

## STEP 5 — DRAFT THE 18 SECTIONS

Read `framework.md` for the section blueprint. Draft each section in order, populating the HTML template.

### Gate-check (mandatory, top of every output)

Print at the top of the generated page:

```
GATE CHECK — 18 SECTIONS
✓ 1. Prehead
✓ 2. Main Headline
✓ 3. Deck Copy
✓ 4. Proof Bar         [3 testimonials populated, 2 placeholders]
✓ 5. Lead
[MISSING — no agitation data] 7. Agitation
✓ 8. Transition
✓ 9. Story             [Story beat 4 (Trigger Point) is placeholder — no source data]
...
```

Every section gets a row. Never silently drop. If data is missing, the placeholder appears in the page AND the reason appears at the gate-check.

### Apply the voice file

- Run every sentence through the voice rules in `voice-template.md` (or `voice-reference.md` if fallback).
- If using fallback → inject `[VOICE NEEDS CUSTOMIZING]` markers in places where the voice difference would matter most (headline, story, value prop, sign-offs).

### Apply the craft rules

Every sentence is scanned against `craft-rules.md`:
- Sentence 1 of each section pulls sentence 2?
- Odd numbers instead of round?
- Specific verbs over adjectives?
- Active voice?
- Showed a scene rather than stating a claim?
- Sentence length varies?

Fix in place. Don't tell the user about the craft check — they should just feel the result.

---

## STEP 5.5 — HEADLINE GATE (mandatory before review)

Headlines are NEVER mad-libbed. Generate **5 candidate headlines**, each using a DIFFERENT formula (see `framework.md` → headline gate):

1. News/promise pattern — "Announcing a [new way] to [outcome] without [pain]"
2. Big-promise pattern — "How to [outcome] in [timeframe] even if [objection]"
3. Curiosity-gap pattern — a specific contradiction or count
4. From→to pattern — "From [A] to [B] in [time]"
5. Direct question pattern — ONLY if it's literally what the prospect asks themselves at 11pm, AND it traces to research

**Tag each candidate with its formula source** so the user sees the lineage.

Show all 5 candidates to the user with formula tags. Never silently pick one.

**Banned in headline generation:**
- "Tired of…" / "Sick of…" / "Stop ___ing" openers
- Inventing audience phrases
- Sentence shapes copied verbatim from `voice-reference.md` (the bundled voice may include real sentences from the original author — see any "Banned signature patterns" section in the voice file)

**If headline source-research is not loaded** (no ICP doc, no transcripts, no Step 2 source material) → DO NOT write a final headline. Insert `[HEADLINE PLACEHOLDER — see headline brief]` and write a "Headline brief" block at the top of the file:

```
Headline brief — fill these in, then ask the skill to regenerate
- Audience (specific): ___
- Pain at 11pm: ___
- Promise: ___
- Mechanism: ___
- Price anchor: ___
- Time anchor: ___
```

---

## STEP 6 — REVIEW PASS

Ask:
> "Read it. Tell me what to change, or say 'ship it'. Max 5 revision rounds."

User requests a change → state which section(s) you're rewriting before rewriting.

---

## STEP 7 — SAVE + OPEN

On "ship it":

1. **Save location:** `./outputs/` in the **current working directory** (the folder the user has open). Create `outputs/` if it does not exist. Do NOT save inside the skill's own folder: when the skill is installed or uploaded, that resolves to a hidden system path (`~/Library/Application Support/Claude/...`) the user cannot find. If the working directory is not writable or is itself a hidden system path, fall back to `~/Downloads/`. No asking.
2. **Build filename:** `sales-page-{slug}-{YYYY-MM-DD}.html`
3. **Slug rules:** lowercase, spaces to dashes, a-z + 0-9 + dash only, max 40 chars, no slashes.
4. **Versioning:** if a file with the same name already exists, append `-v2`, `-v3`, etc. Never overwrite.
5. **HTML-escape every placeholder value** (`&`, `<`, `>`, `"`) before writing.
6. **Write the file** to `outputs/{filename}.html`.
7. **Open in browser:** `open {path}` (macOS) or `xdg-open {path}` (Linux) or `start {path}` (Windows).
8. **Report:** full path + byte count + gate-check summary (sections hit / sections missing with reason) + voice status (filled / fallback used).

The file lands in the folder the user is working in, so it is easy to find. Report the absolute path. The user can move it later if they want to host it elsewhere.

---

## OUTPUT STANDARD

Every sales page this skill produces must hit this bar:

### Hero is the reader + the offer — never the operator

- The "Who is running this" section is **2–3 lines max** for the operator. No age, no geography, no founder monologue. The page is about THEM, not about you.
- If there's an instructor/expert (workshop, coaching), they get a proper "About [Instructor]" section.
- Old rule, repeated: *"They don't care who you are, it's got to be all about them."*

### Rhythm (visible, not just claimed)

- Short one-line paragraphs. Many.
- Ellipses at section transitions when the next line is a reveal.
- Questions in the copy — real questions the reader would ask themselves.
- One-word punches occasionally: "Done." / "Ship." / "Now."
- First sentence of every section pulls the second.
- Active voice always. No passive.
- You / your / we — never I / me / my.
- Bullets promise something concrete. Each bullet is a glimpse into the future.

### Voice (from voice-template or fallback)

- Simple words. 7-year-old test. No jargon.
- Short sentences, varied length. Occasional longer carrying sentence, then snap back.
- Compression — say it in one line when possible.
- Banned words (default list): *actually, leverage, synergy, unlock, empower, revolutionary, game-changing, best-in-class, boundless, impeccable, dive in, holistic, paradigm, navigate, elevate, utilize, streamline, cutting-edge*.
- Never the "No X. No Y. No Z." pattern.
- Never horizontal dashes as punctuation. Use commas, periods, or ellipses.
- Real names with role: "Victor, my co-founder" not just "Victor."
- Share failures, not just wins.

### Structural non-negotiables

- All 18 sections present. Gate-check at the top with ✓ / `[MISSING — reason]`.
- Headline: from→to structure, no period at the end.
- Proof bar directly under headline, BEFORE lead expansion.
- Problem copy written as SYMPTOMS, not problem lists.
- Story flows as prose. **No visible framework labels inside the copy** — no `(Intro)`, `(Trigger point)`, `(Turned into product)` showing up in the page.
- CTA buttons are **benefit buttons**, not action buttons. "Ship my first prototype" beats "Book a call."
- **4+ CTA placements:** above the fold, after the offer, mid-FAQ, end.
- Guarantee is **named** and restated 3–5 times.
- **Disclaimer block at the top of every output**, never removed by the skill.

### Save behavior

- Auto-save on "ship it." No confirmation dance.
- Auto-open in browser.
- Report: path + byte count + gate-check.
- Do NOT paste HTML inline in chat.

---

## PRESENTATION RULES

- Every response starts with `[Step X/7]`
- Keep messages short. Updates, not narration.
- Don't announce file loads.
- Do announce:
  - Step 2 extractions ("From {source}: …")
  - Step 5 gate-check (full list, ✓ and missing)
  - Step 5.5 headline candidates (5 with formula tags)
  - Step 7 save report
- No inline HTML dumps — save and open in browser on ship.

---

## What this skill does NOT do

- Does not invent testimonials, numbers, or stories. Placeholders only.
- Does not auto-publish or deploy. Saves HTML locally. Publishing is on you.
- Does not optimize for SEO. Optimizes for conversion.
- Does not run A/B tests. Generates one draft per run.
- Does not promise the page will convert. The framework gives you the best shot. The words, the proof, and the offer are still up to you.

---

## File map

| File | Purpose |
|---|---|
| `SKILL.md` | This file — workflow logic |
| `framework.md` | The 18-section blueprint + headline gate + CTA rules |
| `craft-rules.md` | Sentence-level writing rules |
| `intake-questions.md` | The 6 intake questions |
| `voice-template.md` | Your customized voice (fill this in) |
| `voice-reference.md` | Fallback voice when voice-template is empty |
| `html-template.html` | Output shell with mandatory disclaimer |
| `README.md` | Getting-started guide |
| `templates/` | Optional — your saved examples |

Everything self-contained. Zero external dependencies.
