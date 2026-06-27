# Sales Page Skill

Draft a full sales page using the framework Virgil Brewster used to drive **$10M+ in personal sales and $1M+ for clients**.

The skill walks you through 6 intake questions, then writes the full HTML page using a proven 18-section blueprint. Saves locally, opens in your browser. Every output includes a built-in disclaimer reminding you to read every line and edit before publishing — **AI is not perfect. The framework is.**

---

## Who this is for

Marketers and founders who want to launch or sell a digital product or service:
- Course creators
- Coaches and consultants
- SaaS founders
- Workshop and cohort organizers
- Service providers
- Anyone with a paid offer that needs a sales page

---

## What you get

1. **The 18-section framework** ([framework.md](framework.md)) — the same structure used across $10M+ in sales. Every section, in order, with sub-elements and rules.
2. **Sentence-craft rules** ([craft-rules.md](craft-rules.md)) — the 20 rules that separate copy that converts from copy that gets skimmed.
3. **Voice template** ([voice-template.md](voice-template.md)) — customize once, and the skill writes in your voice forever after.
4. **Bundled voice reference** ([voice-reference.md](voice-reference.md)) — Virgil Brewster's complete voice file as a working fallback AND an example of what a great voice file looks like.
5. **HTML template** ([html-template.html](html-template.html)) — output shell with mandatory disclaimer baked in.
6. **The skill itself** ([SKILL.md](SKILL.md)) — the workflow logic that ties it all together.

---

## Quick start

### 1. Install the skill

Drop this entire folder into your Claude Code skills directory:

- **macOS:** `~/.claude/skills/sales-page/`
- **Or per-project:** `<your-project>/.claude/skills/sales-page/`

Verify the structure looks like this:

```
sales-page/
  SKILL.md
  README.md
  framework.md
  craft-rules.md
  voice-template.md
  voice-reference.md
  intake-questions.md
  html-template.html
  outputs/      (generated pages land here)
  templates/    (empty - for your own examples)
```

### 2. Customize your voice (highly recommended)

Open [voice-template.md](voice-template.md) and fill it in. Spend 30 minutes on this once. Every sales page you generate after that will sound like YOU.

If you skip this step, the skill falls back to Virgil Brewster's voice. It works, but a generic copy of someone else's voice converts worse than your real voice.

When you've filled it in, change the top of voice-template.md from:

```
filled_in: false
```

to:

```
filled_in: true
```

That tells the skill to use your voice instead of the fallback.

### 3. Run the skill

In Claude Code, type:

```
/sales-page
```

or just describe what you want:

```
"I need a sales page for my new course"
"Draft a landing page for my consulting offer"
"sales page"
```

### 4. Answer the intake

The skill will walk you through 6 short questions:

1. What are you selling?
2. Who is it for?
3. What's the promise?
4. Why will they believe it?
5. What's the price and CTA?
6. What's their #1 objection?

Optionally, you can dump source material first (meeting transcripts, ICP docs, testimonials, founder story) and the skill will pull from there.

### 5. Review the draft

The skill drafts the full 18-section page and prints a gate-check showing which sections were filled with real data vs. placeholders.

You get **5 candidate headlines**, each tagged with a formula source — pick one, edit, or ask for more.

Tell the skill what to change, or say "ship it." Up to 5 revision rounds.

### 6. Ship it

On "ship it," the skill:
- Saves HTML to **`sales-page/outputs/`** inside the skill folder. Always. No "what folder?" dance.
- Opens it in your browser
- Reports the full path, byte count, and gate-check summary

Filename pattern: `sales-page-{your-offer-slug}-{YYYY-MM-DD}.html`. Re-runs append `-v2`, `-v3`, never overwrite.

You can move the finished page out of `outputs/` to wherever you actually host it. The `outputs/` folder is just the drop point so new pages are easy to find.

The output HTML has a **mandatory disclaimer at the top** reminding you to:
- Read every line out loud
- Replace `[TESTIMONIAL NEEDED]` / `[RESULT NEEDED]` with real proof
- Cut anything that sounds generic
- Add the specific details only you know
- Run the headline past 3 people who fit your ICP

Edit the page, replace placeholders, then remove the disclaimer block before publishing.

---

## The hard rules

The skill enforces these. They are not optional.

1. **Never invents testimonials, numbers, or dates.** Missing proof → `[TESTIMONIAL NEEDED]` placeholders, flagged at the gate-check.
2. **Always writes a named guarantee.** Researched from competitor norms, named, restated 3–5 times on the page.
3. **Never rounds up claims.** "5 clients" stays "5 clients."
4. **Never trims the 18 sections to 5 blocks.** Every section appears, every time.
5. **Disclaimer always in the output.** AI is not perfect — you must read and edit before shipping.

---

## What this skill is NOT

- It's not magic. The framework gives you the best structural shot at conversion. The words, proof, offer, and pricing are still on you.
- It's not a "publish and forget" tool. The output is a draft. You ship the page.
- It's not optimized for SEO. It's optimized for conversion. Different jobs.
- It doesn't run A/B tests. One draft per run.

---

## Tips for the best results

- **Fill in `voice-template.md`** before your first run. Even imperfectly.
- **Bring source material** in Step 2. Meeting transcripts and real customer language beat the skill's defaults every time.
- **Don't skip the 6 questions.** The clearer your answers, the better the draft.
- **Read out loud** before shipping. Every line. If you stumble, rewrite.
- **Get 3 ICP-fit people to review the headline.** No exception.

---

## Credits

Built on the sales framework Virgil Brewster (@VirgilBrewster) used to drive $10M+ in personal sales and $1M+ for clients across courses, coaching, workshops, and SaaS offers.

Distilled into a Claude Code skill for free distribution.

If you use it and it helps you ship a page that converts, share what you learned. Tag Virgil. Pass it on.

---

## License

Use it. Share it. Modify it. Don't sell it as your own.

If the skill helps you ship something, give credit where useful. If it doesn't help — tell us why and we'll improve it.
