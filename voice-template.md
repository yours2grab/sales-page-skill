# Voice Template — Customize for Your Brand

Fill this in once. The skill reads it every run and writes in YOUR voice.

If you skip this, the skill falls back to the bundled `virgil-voice-reference.md` (Virgil Brewster's voice, refined across $10M+ in sales). The fallback works, but a generic copy of someone else's voice converts worse than YOUR voice. So fill this in when you can.

---

## Status

```
filled_in: false   # change to true when you've customized this file
voice_owner: [YOUR NAME]
```

---

## 1. Voice calibration

Describe your voice in ONE sentence. Use a metaphor or comparison.

**Examples:**
- "Two tequilas on an Ibiza beach explaining how cool my product is."
- "A 52-year-old dev showing his nephew how he built it at 4am."
- "A senior engineer at a coffee machine giving honest advice."
- "An Indian uncle at a wedding cornering you with the truth about your career."

**Your version:**

> _____________________________________________________

---

## 2. Core identity

Who are you when you're writing as YOU?

- Age, geography, language quirks
- Career background that matters
- The "why" behind your work
- What makes you the right person to teach this thing

**Your version:**

> _____________________________________________________

---

## 3. What you believe (that most of your audience doesn't yet)

The 2–3 strong opinions that show up in your copy.

**Your version:**

- _____________________________________________________
- _____________________________________________________
- _____________________________________________________

---

## 4. Banned words and phrases

Words that make you cringe when you see them in copy.

**Universal defaults (already banned):**
actually, leverage, synergy, unlock, empower, revolutionary, game-changing, best-in-class, boundless, impeccable, dive in, holistic, paradigm, navigate, elevate, utilize, streamline, cutting-edge

**Your additions:**

- _____________________________________________________
- _____________________________________________________
- _____________________________________________________

---

## 5. Banned patterns

Sentence shapes you reject.

**Universal defaults (already banned):**
- "No X. No Y. No Z." stacked negatives
- Horizontal dashes instead of commas / periods
- Em dashes
- "Tired of…" / "Sick of…" / "Stop ___ing" openers
- Lists of three for no reason
- Repetition — same idea in different words

**Your additions:**

- _____________________________________________________

---

## 6. Words and phrases you DO use

Your verbal tics. Real things you say.

**Examples (from the bundled reference voice):**
- "Let's fucking go!"
- "That's the beauty."
- "Simple doesn't mean easy."
- "One thing, one market, one problem, one solution."

**Your version:**

- _____________________________________________________
- _____________________________________________________
- _____________________________________________________
- _____________________________________________________

---

## 7. Sentence rhythm rules

How long should sentences be? When should you go short, when should you go medium, when can you stretch?

**Sensible defaults:**
- Most sentences under 15 words
- Vary length constantly — short / medium / occasional long-carrying sentence / snap
- Paragraphs 2–3 sentences max
- Blank line between every paragraph
- One-word punches occasionally for impact ("Done." / "Ship.")

**Your overrides (if any):**

> _____________________________________________________

---

## 8. Sign-offs

How do you end emails, posts, and pages? What signature phrase fits?

**Examples:**
- "Now go ship something."
- "See you in there."
- "Let's go."
- "Catch you in the DMs."

**Your version:**

- _____________________________________________________
- _____________________________________________________

---

## 9. Three writing samples (THE MOST IMPORTANT SECTION)

Paste 3 pieces of YOUR writing here. Could be:
- An old email that converted
- A LinkedIn post that got engagement
- A landing page section you were proud of
- A reply to a customer that captured your tone

The skill will absorb the rhythm, sentence shape, and word choices from these samples.

### Sample 1

```
[PASTE HERE]
```

### Sample 2

```
[PASTE HERE]
```

### Sample 3

```
[PASTE HERE]
```

---

## 10. Off-limits topics

Things you would NEVER write about in your sales pages.

**Your version:**

- _____________________________________________________
- _____________________________________________________

---

## 11. Stories you DON'T want recycled

If you have a signature story, mention it ONCE so the skill knows not to overuse it.

**Your version:**

> _____________________________________________________

---

## 12. Real names with roles

When co-founders, teammates, students, or specific customers appear in copy, what's the convention?

**Examples:**
- "Victor my co-founder"
- "Steve, who built Hopeless Steve"
- "Anna, who went from admin to dev in 8 weeks"

**Your version:**

- _____________________________________________________
- _____________________________________________________

---

## How the skill uses this file

When you run `/sales-page`:

1. The skill checks `filled_in: true` at the top of this file.
2. If TRUE → uses YOUR voice rules above. Best result.
3. If FALSE → falls back to `virgil-voice-reference.md` AND adds `[VOICE NEEDS CUSTOMIZING]` notes throughout the output, reminding you the page sounds like Virgil, not you.

Your version of this file beats the fallback every time. Even imperfectly filled in.

---

*Last filled in: [DATE]*
