# product-tour

An Agent Skill that turns screenshots into an interactive, click-through product tour, like the demos made with Navattic, Arcade or Storylane, and ships it as a SCORM package any LMS can track.

Works with Claude Code, Claude.ai, Codex, Cursor, Gemini CLI, and any agent that supports the [`SKILL.md` format](https://agentskills.io). Uses only the Python 3 standard library.

![Guided step: the card points at the Invoices menu item](docs/02-guided.png)

## What it does

- **Guided mode.** The learner sees the real screen. A card says what to do, a ring and a pulsing beacon mark where, and they click the actual spot to move on. Read steps spotlight an area and explain it.
- **Test mode.** The same tour without highlights. A wrong click shakes the card; after two misses, or on "Show me", the answer appears and that step counts as missed. The learner gets a score for the steps they found on the first try.
- **SCORM 1.2 and 2004.** Completion at the end of either mode. In test mode: a score, passed or failed against an optional mastery score, and one `performance` interaction per click step with the step text, the result and the time spent. Practice runs in guided mode never lower anyone's result.
- **Feels like a modern demo.** The screen swaps in place once the next image is decoded, with no fade, flash or zoom. Only the card animates, sliding in toward its target. Full screen button, with a new-tab fallback inside LMS iframes that block it. Scales down cleanly in narrow embeds.
- **Your look and language.** Colors, corner radius, logo and a bundled font file. Every piece of interface text can be replaced.
- **Tools for getting the boxes right.** `grid` draws a coordinate grid on a screen so the agent measures targets instead of guessing; `sheet` makes a proof sheet with every step's box drawn, for a quick review by a subject-matter expert.
- **Self-contained output.** No CDN, no external fonts or scripts. A plain web version (`--web`) is available for help centers and websites.

| Intro | Read step | Test mode |
| --- | --- | --- |
| ![Intro card](docs/01-intro.png) | ![Read step spotlighting the line items](docs/03-read-step.png) | ![Test mode card without highlights](docs/04-test-mode.png) |

## Install

```bash
npx skills add minicoursegenerator/product-tour
```

Or copy [`skills/product-tour`](skills/product-tour) into your agent's skills folder (for Claude Code: `~/.claude/skills/`). For Claude.ai, zip that folder and upload it under Settings > Capabilities > Skills.

## Use

Ask your agent:

> Here are 8 screenshots of our admin panel. Make a SCORM 1.2 product tour that teaches new staff how to issue a refund, passing score 80%.

> Our app runs on localhost:3000. Capture the screens and build a click-through tour of creating a project, in German.

> Recreate this Navattic demo as a SCORM package for our LMS, keeping the step texts.

Or run the script yourself:

```bash
python3 skills/product-tour/scripts/tour.py build   examples/acme-invoice/tour.json
python3 skills/product-tour/scripts/tour.py preview examples/acme-invoice/dist/send-your-first-invoice-scorm12.zip
python3 skills/product-tour/scripts/tour.py sheet   examples/acme-invoice/tour.json --grid 50
python3 skills/product-tour/scripts/tour.py grid    examples/acme-invoice/screens/02-invoices.svg --step 50
```

`build` validates the tour first (missing images, mixed screen sizes, boxes outside the screen, click steps without a target, very long texts) and refuses to build while there are errors. `preview` opens the package in a local test LMS that logs every SCORM call.

A tour is one JSON file next to a folder of screenshots:

```json
{
  "title": "Send your first invoice",
  "theme": { "ink": "#1f2a44", "accent": "#2f6fed" },
  "intro": { "title": "Welcome! 👋", "html": "<p>In about two minutes you'll send an invoice.</p>" },
  "steps": [
    { "image": "screens/01-dashboard.png", "target": [12, 144, 208, 184],
      "html": "<p><b>Click Invoices</b> in the left menu.</p>" },
    { "image": "screens/03-new-invoice.png", "info": true, "focus": [272, 270, 990, 648],
      "html": "<p>Add <b>one line per product</b>. The total adds up on its own.</p>" }
  ],
  "outro": { "title": "🎉 Done!", "cta": { "text": "Open the app", "url": "https://app.example.com" } },
  "scorm": { "version": "1.2", "mastery": 80 }
}
```

The full format is in [`references/tour-format.md`](skills/product-tour/references/tour-format.md).

## Contents

| Path | Purpose |
| --- | --- |
| [`skills/product-tour/SKILL.md`](skills/product-tour/SKILL.md) | Agent instructions: decisions, capturing screens, writing steps, measuring targets, verification, hand-off. |
| [`scripts/tour.py`](skills/product-tour/scripts/tour.py) | `build`, `sheet`, `grid` and `preview` commands. |
| [`assets/player.html`](skills/product-tour/assets/player.html) | The tour player: guided and test modes, transitions, theming, SCORM reporting. |
| [`assets/scorm-runtime.js`](skills/product-tour/assets/scorm-runtime.js) | The `ScormRT` runtime for SCORM 1.2 and 2004, from [scorm-packager](https://github.com/minicoursegenerator/scorm-packager). |
| [`assets/test-player.html`](skills/product-tour/assets/test-player.html) | The local test LMS used by `preview`, also from scorm-packager. |
| [`references/tour-format.md`](skills/product-tour/references/tour-format.md) | `tour.json` fields, theme, labels, and what the LMS receives. |
| [`examples/acme-invoice`](examples/acme-invoice) | A five-step tour of a sample invoicing app to try the workflow on. |

## Tested

Both SCORM versions were checked end to end in the bundled test LMS: launch, completion, score, passed or failed against a mastery score, and one interaction per click step with no data model errors (in SCORM 1.2 the optional interaction description is rejected by design). The packages also pass `scorm.py check` from scorm-packager. The player design is in use for customer onboarding tours in [Mini Course Generator](https://minicoursegenerator.com). For a strict or unknown LMS, a test upload to [SCORM Cloud](https://cloud.scorm.com) (free) is the quickest confirmation.

## Related

- [Skills for Course Creators](https://github.com/minicoursegenerator/skills-for-course-creators): a curated catalog of agent skills for educators, L&D teams, and course creators.
- [scorm-packager](https://github.com/minicoursegenerator/scorm-packager): package, check, and preview any HTML learning content as SCORM.
- [edu-role-play](https://github.com/minicoursegenerator/edu-role-play): interactive AI role-play training activities as self-contained HTML.
- [Mini Course Generator](https://minicoursegenerator.com): build, share, and track interactive mini-courses, including SCORM content.

## License

MIT
