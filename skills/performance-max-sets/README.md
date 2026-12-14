# Performance Max asset sets

One asset group for a Google Performance Max campaign: text-free pictures in landscape, square and portrait, both logo shapes, and every headline and description counted against Google's limits.

<img src="cover.jpg" alt="Performance Max asset sets" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/performance-max-sets?ref=github).</sub>

## What you get

- **Pictures in three shapes.** Four or five scenes, each cut to landscape (1200 x 628), square (1200 x 1200) and portrait (960 x 1200). No words, logo or button on any picture, because Google sets a headline beside or under each one in its own type.
- **Both logo shapes.** A square logo at 1200 x 1200 and a landscape logo at 1200 x 300, built from your real logo file on a solid background. The square one is checked at 28 pixels in a circle, the way Google shows it.
- **Every text asset, counted.** 15 headlines of 30 characters or fewer, 5 long headlines and 5 descriptions of 90 or fewer, a business name, two display paths (the short words shown after your web address) and a call to action from Google's list. A script counts every one.
- **A table of limits met.** Every text asset with its character count, limit and pass or fail, every image with its pixel size and weight, and totals against Google's minimum and maximum. The text comes as a CSV too.
- **An overview image.** Scenes as rows and the three shapes as columns, with the middle 80% outlined on each, both logos, and the text with its counts.
- **A mockup of two ads.** A search result and a feed card as Google might assemble them, each drawn on a phone and labelled a drawing. A script picks the headlines, the description and the pictures at random, because you can't choose what Google shows together.

## What you need

- Your website. Your agent finds the logo, product photos and every claim there.
- The page the ads open, which Google calls the final URL.
- Whether the campaign is for the whole brand or one product line. If you don't say, it takes the best-selling line.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "performance-max-sets" to make a Performance Max asset set for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill performance-max-sets
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
