# Flyers and posters

A print-ready flyer or poster for an offer or an event, in three versions, with a QR code that scans and files for both a print shop and an office printer.

<img src="cover.jpg" alt="Flyers and posters" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/flyers-and-posters?ref=github).</sub>

## What you get

- **Three versions of one design.** They differ in one thing only, so you can pick or test. Usually the headline: one states the offer, one the benefit, one speaks to the reader's situation. Or one headline over three pictures.
- **Files for a print shop.** For each version, a PDF in CMYK (the ink colours a press uses) and a vector PDF with sharp type, both with bleed: 0.125 inch of extra artwork on every side that the printer cuts off. 300 dpi.
- **A file for an office printer.** The same artwork as a Letter or A4 PDF with a white margin, because most office printers can't print to the edge of the sheet. Plus a screen preview of each version.
- **A QR code that scans.** Made by a QR code tool, never drawn by an image model. At least 1 inch across on a flyer, with a line beside it that says what scanning gets you and the web address in words.
- **A mockup in place.** Your flyer on a notice board, in a shop window or on a wall. The scene is generated. Your real preview is placed onto it by code, so the type and the QR code are the real ones.
- **An overview and notes.** The three versions side by side with your brand colours on screen and as they print, a table of every file as measured, which link the code opens and what to tell the printer.

## What you need

- Your website. Your agent finds the offer, fonts, logo, colours and product photos there.
- What it is for: an offer or an event. An event needs a real date, time and place, from your site or from you.
- Who prints it and what size: Letter, A4, 11 x 17, 18 x 24 or 24 x 36. If you don't say, it makes Letter files for a print shop and an office printer.
- Where the QR code should lead. If you don't say, the page on your site that the flyer is about.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "flyers-and-posters" to make a flyer or poster for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill flyers-and-posters
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
