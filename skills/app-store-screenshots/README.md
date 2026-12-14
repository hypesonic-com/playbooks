# App Store screenshots

Six framed iPhone screenshots built on your app's real screens, with short benefit captions in your font, three versions of the first one to test and a mockup of them in store search.

<img src="cover.jpg" alt="App Store screenshots" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/app-store-screenshots?ref=github).</sub>

## What you get

- **Six screenshots in store order.** Upright at 1320 x 2868 pixels, the size for the largest iPhones, which Apple scales down for smaller phones. Plus a copy of each at 1206 x 2622. Files are JPG or PNG with no transparency.
- **Your app's real screens.** Every screen is your app's own, recovered from your store listing or sent by you. Your agent never draws, generates or retouches an interface, and never shows a feature the app does not have.
- **One benefit per screenshot.** A caption of two to five words in your brand's font says what the customer gets, and the screen under it shows exactly that. Lines stay at 14 to 18 characters at most, so the type still reads at the size screenshots show in search.
- **Three openers to test.** Versions A, B and C differ only in the first screenshot. A states the main benefit. B puts another claim over the same screen. C keeps A's words with a stronger picture.
- **A store search mockup.** One search result on a phone, with your icon, your name and your first three screenshots at the width they get in search, versions A, B and C side by side. It is a drawing of a store page, not a capture of one.
- **An overview and the plan.** One image with a row per version, each row the six in store order. With it, a table of each slot's benefit, caption and screen, the listing picture each screen came from and what each opener tests.

## What you need

- Your website. Your agent finds your app's store listing from it, and takes the screens from there.
- Raw captures of your screens from the largest iPhone, if you can send them. They are sharper than screens recovered from a listing.
- A word if you also want a Google Play set. The default is one English set for iPhone.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "app-store-screenshots" to make App Store screenshots for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill app-store-screenshots
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
