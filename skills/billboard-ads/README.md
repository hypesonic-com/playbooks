# Billboard ads

One idea in seven words or fewer, as a print-ready 14 x 48 ft bulletin, a copy for digital boards and a picture of it beside a road.

<img src="cover.jpg" alt="Billboard ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/billboard-ads?ref=github).</sub>

## What you get

- **Three versions of one idea.** The same picture with three different lines, each seven words or fewer: one states the claim, one the result, one talks to the driver.
- **Print-ready files.** For each version, a CMYK PDF and a vector PDF for the standard 14 x 48 ft bulletin, built at a half inch to the foot, 300 ppi, with bleed. Other standard board sizes on request.
- **A digital board copy.** Each version at 1400 x 400 for digital billboards, checked at actual size: if it can't be read there, it can't be read from the street.
- **A roadside mockup.** Your design on a board beside a road, placed by code so the type is your real type. The road is a generated scene, not a photo of a real site.
- **An overview sheet.** Every version, the mockup and how your brand colours shift in print, on one page you can forward for sign-off.
- **Notes for the printer.** A table of every file with its measured size, colour mode and weight, the real height of the letters, and what to tell the media owner.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- If you have already booked a board, its spec sheet. It overrules the defaults.
- Printed, digital or both. If you don't say, it makes both.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "billboard-ads" to make a billboard for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill billboard-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
