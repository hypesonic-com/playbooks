# Email headers

One email header in three versions that differ in the line, at 1200 x 600 and 1200 x 800, with the words that go with it, a dark mode check and a phone mockup.

<img src="cover.jpg" alt="Email headers" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/email-headers?ref=github).</sub>

## What you get

- **Three versions of one header.** The same picture with three different lines: A the benefit, B the offer with its conditions, C the proof. Send each to a part of your list and learn which message works.
- **Two sizes, light files.** Each version at 1200 x 600 and 1200 x 800, double size so it shows sharp in a 600 pixel email. JPG or PNG, each 200 KB or less.
- **Alt text for each version.** The words a reader gets when their mail app holds pictures back: the line and its support line, then a few words on what the picture shows, in about 125 characters or fewer.
- **Live text to go under it.** Real text to paste under the header: a headline of eight words or fewer, two or three sentences that hold all three claims and every condition of the offer, and a button label.
- **A light and dark overview.** All six headers on a white page and on a near-black page, each labelled with its version, size and weight. Beside them, a pictures-off column shows the alt text and the live text.
- **A phone mockup.** Two phones side by side: one in light mode with the tall header, one in dark mode with the short one. The finished header file is placed by code, so the type is the true type. The mail app is a drawing.

## What you need

- Your website. Your agent finds the logo, fonts, colours, product photos and sign-up offer there.
- What the email is for and the page it opens. If you don't say, it makes a welcome email built on your sign-up offer.
- How wide your email is. The default is 600 pixels.
- Whether your template has its own logo bar on top. If it does, the logo is left out of the picture.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "email-headers" to make an email header for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill email-headers
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
