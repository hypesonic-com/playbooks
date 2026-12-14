# Stories ads

Three full-screen still ads for Instagram and Facebook Stories at 1440 x 2560, with every word kept clear of the bands the app covers, plus a safe-zone check and a phone mockup.

<img src="cover.jpg" alt="Stories ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/stories-ads?ref=github).</sub>

## What you get

- **Three Story ads.** Three still images at 9:16, 1440 x 2560 pixels, for both Instagram Stories and Facebook Stories. Usually three different ideas in one design, named A, B and C, so you can test them.
- **Type inside the safe zone.** The picture fills the whole frame. Every word and the logo stay out of the top 14%, the bottom 35% and 6% on each side, which the app covers or crops.
- **A safe-zone check.** One image with the three ads side by side, and under each the same ad with Meta's three bands laid over it and the safe box, the part that stays clear, outlined.
- **A phone mockup.** One ad full screen on a drawn phone, with the bar the app puts across the top and the button it puts at the bottom, so you see where they fall on your ad.
- **The text around the ad.** For each ad, a primary text of 125 characters or fewer and a headline of 40 or fewer, plus one call to action picked from Meta's list, the same for all three.
- **A table and notes.** Each file with its first line and what it is testing, any claims you should confirm before the ads run, and any font that is licensed only to your own site.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- Which page the ad opens, and which call to action fits it.
- Whether to test three ideas or three wordings of one picture. If you don't say, it tests ideas.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "stories-ads" to make Stories ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill stories-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
