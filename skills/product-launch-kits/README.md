# Product launch kits

A launch planned in four phases and made as still ads in one look: teaser, launch day, proof and last chance, each at 4:5 and 9:16, with a calendar.

<img src="cover.jpg" alt="Product launch kits" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/product-launch-kits?ref=github).</sub>

## What you get

- **Four ads, one for each phase.** A teaser, a launch day ad, a proof ad and a last chance ad. The backdrop, the type and the layout stay the same in all four. Only the line changes, and what the picture shows of the product.
- **Two sizes of each.** Each ad at 4:5, 1440 x 1800 pixels, for feeds, and at 9:16, 1440 x 2560, for Stories and Reels. Eight files. In the 9:16, every word and the logo stay out of the top 14%, the bottom 35% and 6% at each side, which the app covers or crops.
- **A launch calendar.** A table with one row for each phase and its days, counted from launch day. The teaser runs the seven days before launch, launch day from day 0 to day 3, proof from day 4 to about day 14, and last chance for the last 3 to 5 days before the end.
- **The text around each ad.** For each phase: a primary text of 125 characters or fewer, a headline of 27 or fewer, the button and the page it opens. Also a second headline for the image, so you can test one line against another.
- **An overview in order.** One image with the four phases left to right: a calendar bar on top, then each phase with its name, its days, its job, its 4:5 and its 9:16.
- **A phone mockup.** Two drawn phones side by side: the launch day ad in a feed post, and one 9:16 ad full screen as a Story, with the app's bar on top and its button below.

## What you need

- Your website. If you name no product, your agent takes the newest one on the site and says which it chose.
- The launch date. Without one, the calendar counts days from launch day.
- Whether anything about the launch ends, such as a launch price or a limited edition, and where a teaser should send people.
- Anything your brand may not say or show.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "product-launch-kits" to make a launch kit for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill product-launch-kits
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
