# Bus shelter ads

One idea in three headlines, as a print-ready 47.5 x 68.5 in shelter panel with a QR code, a copy for digital shelters and a picture of it at a bus stop.

<img src="cover.jpg" alt="Bus shelter ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/bus-shelter-ads?ref=github).</sub>

## What you get

- **Three versions of one idea.** The same picture and the same action with three different headlines, each seven words or fewer: one states the claim, one the result, one talks to the person waiting.
- **Print-ready files.** For each version, a PDF in CMYK (the four-ink colour mode printers use) and a vector PDF for a 47.5 x 68.5 in panel, built at half size, 300 ppi. The background runs to all four edges, with no extra margin for trimming: the frame covers the sheet's edges.
- **A digital shelter copy.** Each version at 1080 x 1920 for digital shelter screens. That shape is taller than the printed sheet, so it gets its own layout, with the extra height given to the picture.
- **One action, with a QR code.** A QR code, a short line saying what scanning gets you, and your web address in words for people who won't scan. If there is an offer, its terms sit on the panel exactly as your site words them.
- **A bus stop mockup.** One version in a shelter's frame, placed by code so the type is your real type. The street is a generated scene, not a photo of a real site.
- **An overview and printer notes.** One overview image with a link to share, and a table of every file with its measured page size, pixels, colour mode and weight, the real height of the headline, action and terms, and what to tell the media owner.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- If you have already booked a panel, its spec sheet. Shelter sizes differ from city to city, and the sheet overrules the defaults.
- Printed, digital or both. If you don't say, it makes both.
- Where the QR code should lead. If you don't say, your home page, or the offer's own page when there is an offer.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "bus-shelter-ads" to make a bus shelter ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill bus-shelter-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
