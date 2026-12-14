# Display banner ads

One idea recomposed for the six standard banner sizes in three messages: 18 static files, each at its exact pixel size and 150 KB or less, with a mockup on a web page.

<img src="cover.jpg" alt="Display banner ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/display-banner-ads?ref=github).</sub>

## What you get

- **Six standard sizes.** 300 x 250, 300 x 600, 160 x 600, 728 x 90, 320 x 100 and 320 x 50. Each shape gets its own arrangement of the same few parts. Nothing is stretched, squashed or cropped from another size. Eight more sizes on request.
- **Three messages to test.** The set comes in versions A, B and C that differ in the message only: usually the benefit, the offer and a proof point from your site. The picture, the layout and the button stay the same.
- **Files that pass the spec.** 18 files by default, JPG or PNG, each at the exact pixel size and 150 KB or less, measured with a tool. They come in a folder for each message and one zip of everything.
- **A mockup in place.** Your banners on a plain article page for a made-up site, and the 320 x 50 pinned to the bottom of a phone. Both are built in HTML and screenshotted, so the type stays your real type.
- **One image of the whole set.** Every banner at real size on one sheet, with a link you can share.
- **A table and notes.** Every file with its size, message and weight in KB, what each message is testing, any claims to confirm before the banners run, and any size left out and why.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- Where the banners will run. The default specs are Google Display's, and most networks accept the same sizes.
- The page the banners click through to. The banner and that page should say the same thing.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "display-banner-ads" to make a set of display banner ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill display-banner-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
