# Menu boards

A menu screen for above the counter and a printed menu ready for a print shop, with every item, price and calorie count copied exactly from your restaurant's own website.

<img src="cover.jpg" alt="Menu boards" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/menu-boards?ref=github).</sub>

## What you get

- **A menu screen.** One 1920 x 1080 picture for a TV above the counter, with type sized to read from the queue. That usually leaves room for about twelve items beside one featured dish.
- **A printed menu.** Your whole menu on one Letter or Tabloid page: a CMYK file with bleed (extra artwork the printer trims off) for a print shop, a vector PDF, a plain file for an office printer and a preview.
- **Two versions.** The screen and the page each come in two versions that differ only in the featured dish: one your site marks as new or for a limited time, one a long-standing dish.
- **A queue view and a mockup.** The screen shrunk to what a customer sees from the queue, so you can check that every name and price still reads, and a picture of the screen above a counter.
- **Your menu as a data file.** Every section, name, description, price and calorie number in one file that all pages are built from. A changed price means a changed file and a new render, never an edited picture.
- **An overview and notes.** Both versions, the printed pages, the queue views and the mockup on one image. Plus where and when the menu was read, what the screen leaves off, and what you should confirm.

## What you need

- Your restaurant's website. If your agent can't read a price there, it asks you for the price list.
- Which location. Prices often differ from one to the next.
- How big the screen is and how far away the queue stands. If you don't say, a 55 inch screen read from 10 to 15 feet.
- Which dishes to feature, if you have a preference. Your agent can't see what sells.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "menu-boards" to make a menu board for [your restaurant's website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill menu-boards
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
