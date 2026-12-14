# Campus posters

An 11 x 17 in notice board poster in three headlines, with an offer that is true for students, a QR code, tear-off tabs, print-ready files and a mockup on a campus board.

<img src="cover.jpg" alt="Campus posters" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/campus-posters?ref=github).</sub>

## What you get

- **Three headlines.** One poster in three versions that differ in the headline: A states the offer, B the benefit, C speaks to a moment in student life. Each headline is three lines of 12 characters or fewer, with capital letters about an inch tall.
- **A QR code and tear-off tabs.** A QR code with squares 2 inches across, and on one version a row of six or eight tabs along the bottom. Each tab carries your name, the offer, its key condition, the link and a small code. The tabs are cut by hand after printing.
- **Files for a printer and a copier.** For each version, a PDF in CMYK (the four-ink colour mode printers use) and a vector PDF, both with bleed, the 0.125 in of extra background a printer trims off. A copier can't print to the edge, so there is also a copier PDF with a white margin, and a preview.
- **A notice board mockup.** The version with tabs, pinned to a crowded cork board in a college corridor. Your real preview is placed by code, and the board is a generated scene.
- **One overview image.** The three versions together, with swatches of your brand colours converted to print colour and back.
- **Notes on the offer and posting.** The offer and where on your site it came from, what your agent found about students, which link the codes open, a table of every file as measured, and how to print and post.

## What you need

- Your website. Your agent finds the offer, logo, fonts, colours and photos there.
- Which campuses, in which cities. If you don't say, no campus is named.
- Who will pin it up: a student group, a campus rep or your staff. Most campuses want that name on the sheet.
- Where the QR code should lead. If you don't say, your own page for the offer.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "campus-posters" to make a campus poster for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill campus-posters
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
