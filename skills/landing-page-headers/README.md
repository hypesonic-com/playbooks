# Landing page headers

The first screen of a landing page, matched to the ad people tapped: same promise, same picture, one button and one line of proof, for desktop and phone, as pictures and HTML.

<img src="cover.jpg" alt="Landing page headers" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/landing-page-headers?ref=github).</sub>

## What you get

- **Two headline versions.** A repeats the ad's headline word for word. B says the same promise plainly, naming the kind of product. They differ in the headline and nothing else, so a test reads cleanly.
- **Desktop and phone renders.** Each version at 1440 x 900 and 390 x 844, with the logo, headline, button and proof inside the top 650 pixels on desktop and the top 600 on a phone.
- **An HTML section.** One file for each version that a developer can paste into a page: live text in your fonts, no scripts and no requests to other servers, with the pictures and fonts beside it.
- **The ad's picture, reshaped.** The picture from your ad without its type, remade wide (21:9) for desktop and tall (2:3) for the phone, so the page reads as the same photograph.
- **A side-by-side and a click mockup.** The ad, today's page and both versions in one image. And a drawing of two phones: the ad in a feed, then your page after the tap.
- **A note for the builder.** A table of each headline and what it tests, where on your site each fact comes from, where the button leads, the font licence, and what on today's page should go.

## What you need

- Your website. Your agent takes the facts, fonts, logo, colours and product photos from it.
- The ad, as a file or a link. With only a brand name, it finds your ads and says which one it took.
- Where the button should lead, if it is not obvious.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "landing-page-headers" to make the top of a landing page for [your website], matched to [your ad]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill landing-page-headers
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
