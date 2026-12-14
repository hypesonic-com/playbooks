# Audience by angle grids

A creative test for Facebook and Instagram: 3 audiences by 3 selling points as 9 static ads, each in feed and Stories sizes, named for Ads Manager, with a plan for reading the results.

<img src="cover.jpg" alt="Audience by angle grids" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/audience-by-angle-grids?ref=github).</sub>

## What you get

- **Nine ads in a grid.** Three audiences down the side, three selling points (angles) across the top. Each ad is its row's picture and tag plus its column's headline and support line, and nothing of its own.
- **Two shapes of each ad.** Every ad as a 4:5 feed file at 1440 x 1800 and a 9:16 Stories and Reels file at 1440 x 2560. 18 files, in one folder and one zip.
- **Names for Ads Manager.** Each file is named by brand, test, audience, angle, format and version, joined by underscores and under 60 characters. Split the names in a spreadsheet and a pivot rebuilds the grid. The table also comes as a CSV.
- **The text around the ads.** For each ad, primary text of one sentence for the audience and one for the selling point, a headline of about 27 characters, and one call to action for the whole grid.
- **A reading plan.** One page, as a PDF, for whoever buys your media: how to load the test, how many results it needs before a gap means anything, and the order to read columns, rows and single ads in.
- **An overview and two mockups.** The grid on one sheet with every file's name, plus one feed ad and one tall ad on a phone. The phone screens are drawn from your finished files and show no real app's name or logo.

## What you need

- Your website. Your agent finds your claims, offers, guarantee, fonts, logo and product photos there.
- Which product and country, if you have a preference. If you don't say, it decides and writes the decision down.
- The result you optimise for, such as purchases. It picks the winner.
- An ad name from your account, so the new names fit your naming convention.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "audience-by-angle-grids" to make a creative test grid for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill audience-by-angle-grids
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
