# Retargeting sets

Six static Facebook and Instagram ads for one product: two each for site visitors, people who left a cart and past buyers, with ad and audience names and a run sheet.

<img src="cover.jpg" alt="Retargeting sets" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/retargeting-sets?ref=github).</sub>

## What you get

- **Six ads in three stages.** Two ads each for people who looked and left, people who left a cart, and people who bought. All six are 4:5 at 1440 x 1800 pixels and share one layout, so they read as one brand.
- **An A and a B in each stage.** The two ads in a stage differ in one thing, the claim, so you can test it. For visitors: the reason and the proof. For carts: the returns promise or guarantee, and one other doubt. For buyers: more of the same, such as a refill, and something new.
- **The text around each ad.** A primary text of 50 to 150 characters, a headline of about 27 characters, a button from Meta's list and the link.
- **Names for ads and audiences.** Each file is named by brand, stage, product, claim, version and ratio. Each audience name shows who is in and who is kept out. Without those exclusions, a customer gets all three conversations at once.
- **An overview and a mockup.** An overview in three rows, one for each stage, with who is in the audience, the stage's job and ads A and B. And three drawn phones side by side, labelled "Looked, left", "Left a cart" and "Bought".
- **A run sheet.** For your media buyer: the three audiences, windows to start from (the last 14 days for carts, the last 30 for visitors, up to 180 for buyers), the frequency to watch in each, meaning how often the same people see an ad, and when to switch from A to B.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- Which product the set is for, usually your bestseller. Meta's catalogue ads show each person the product they looked at, and this set runs beside them.
- Any code you keep off your site for winning back carts, with its terms. If you give none, the ads use only what your site shows today.
- Anything your brand may not say or show.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "retargeting-sets" to make a retargeting set for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill retargeting-sets
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
