# Competitor ad remakes

The ideas behind a competitor's longest-running Facebook and Instagram ads, remade as three to five static ads in your own look, with your own facts, at 1440 x 1800.

<img src="cover.jpg" alt="Competitor ad remakes" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/competitor-ad-remakes?ref=github).</sub>

## What you get

- **Three to five remakes.** One static ad for each idea it picked, 4:5 at 1440 x 1800, in your fonts and colours with your real product. Named A, B, C, with a line on what each one tests.
- **The competitor's long-runners.** A table of each ad it picked, with its link, start date and days running, the idea in one line, and the remake that came from it.
- **A side-by-side for your team.** Their ad on the left, yours on the right, and three lines under each pair: why theirs probably works, what was borrowed, what was changed. It contains their ad, so it stays with your team.
- **A phone feed mockup.** Each remake as a plain feed post in a phone frame, on an iPhone 17 Pro, with your logo, the word Sponsored and the button. No app's name or logo.
- **The text around each ad.** Two or three primary texts with the point in the first 125 characters, a headline of about 27 characters and a button from Meta's list, written from your own claims.
- **Findings and what to confirm.** Which of their ideas you already run, which did not transfer and why, which winners were videos, how long each pick had run, and any claim to check before the ads run.

## What you need

- Your website. Your agent takes the facts, fonts, logo, colours and product photos from it.
- A competitor's name. If you give none, it proposes three direct competitors and asks for a yes.
- Which product the remakes are for. Usually your bestseller, or the one closest to what their winners sell.
- Anything your brand may not say or show.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "competitor-ad-remakes" to make remakes of [a competitor]'s longest-running ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill competitor-ad-remakes
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
