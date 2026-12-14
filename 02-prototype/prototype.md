# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://htmlpreview.github.io/?https://github.com/hbriks/juno-pm/blob/main/02-prototype/index.html

Source file in this repo: [`02-prototype/index.html`](index.html). All customers and figures are synthetic, and the platform name is illustrative only.

## What it demonstrates

**The one flow:** a detector flags a drop in mention collection from a social platform, and Juno hands the PM one incident brief to act on in the first minutes.

- **User:** the PM, right after a detector flag lands.
- **Screen:** one page showing the bottom line (5 customers and $2,115k ARR potentially impacted), the evidence (1,200 to 450 mentions/hour, a 62.5% drop), customers grouped by tier with ARR subtotals, three drafts (a status page update, an internal Slack update, and a support team update), then open questions and actions.
- **Use case:** augmentation first (the PM still decides and sends, but starts from a draft), with an insight layer (customers ranked by tier and ARR, totals calculated in code).
- **Testable assumption:** a PM shown tiered impact, ARR, and ready drafts will send the first update faster, without opening the detector dashboard. A stranger could test it by asking what they would send first and what they would avoid saying.

**How it follows the skill file** ([`01-prompting/skill-file.md`](../01-prompting/skill-file.md), Mode 2):

- Juno drafts and the PM sends. Each draft is editable, and the send button needs a confirm click. Sending is simulated, and nothing leaves the page.
- The public status page draft cannot be sent if it contains a customer name or an ARR figure. The page blocks it.
- Drafts state only what was observed, with no cause and no fix time. Unconfirmed details are placeholders such as `[ETA placeholder]`.
- ARR is labeled "potentially impacted, not confirmed loss," and every total is calculated from the table rows, not typed in.

## Debrief

> **Author's note:** there was no time for Show and Swap, so no partner has used this yet. This debrief was written by Claude from building and testing the page, not from a partner's cold read. Treat it as a first-pass self-review, and replace it with a partner's read when there is one.

- **What worked:**
  - The numbers hold together. I checked the page in a browser: the tier subtotals ($1,590k, $310k, $215k) sum to the $2,115k total, and the 62.5% drop is calculated from the baseline and current readings.
  - The guardrail is visible instead of just stated. Adding a customer name or ARR figure to the status page draft disables its send button, and a Slack edit goes through the confirm step.
  - Checking the build against the skill file surfaced real conflicts, which the lab is designed to expose. The first idea had Juno auto-posting to a channel, which broke the skill's "never send" rule, so the skill and the design were both changed on purpose.
- **What broke / felt like a toy:**
  - Everything is hard-coded and sending is simulated. It shows a workflow, not a working integration.
  - The first build skipped the skill's Mode 2 Format sections Open questions and Actions. Checking against the skill file caught it, and both are now on the page. Actions show "no owner" and "no date" because the source names neither, per the skill.
  - Root-cause hypotheses were cut to keep it low-fi, so the page says nothing about why mentions dropped. A PM might want that quickly.
  - The assumption is only written here, on purpose, so a partner isn't told what is being tested. It has not been tested against a person yet.
  - Using a real platform name makes it look more like a real incident than a synthetic one, so the page says so in its subtitle.
- **What I'd change next pass:**
  1. Run Show and Swap and test the assumption with a person: time how long they take to decide what to send and what not to say.
  2. Add ranked root-cause hypotheses with a support tag and "what would confirm it," so the brief covers cause as well as impact.
  3. Replace the hard-coded data with a real detector flag and a CRM extract from approved sources, and have a human review any real send integration before use.
