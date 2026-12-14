# Static Meta ads

One static image ad or a batch of fifty for Facebook and Instagram, made from your website: pictures built in layers, copy typeset in your own fonts, 4:5 at 1440 by 1800.

<img src="cover.jpg" alt="Static Meta ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-11-24. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/meta-static-ads?ref=github).</sub>

## What you get

- **Finished feed ads.** As many as you ask for, from one to a batch of fifty. Each is 4:5 at 1440 by 1800, the size Meta's ads guide recommends. If you give no number, it delivers five.
- **The best of a bigger batch.** It makes one and a half to two times what it delivers and keeps the best: eight to ten for five ads, three for a single ad. A weak ad is left out.
- **Copy set in your fonts.** Every headline, subline and legal line is typeset in your own font files and rendered by a browser, so the type is crisp, aligned and spelled right. An image model never draws the headline or the body copy.
- **Pictures built in layers.** Each scene is one photograph built up pass by pass, with your real product photos and app screenshots as references. Only graphics such as the logo, a sticker or a badge sit on top.
- **The text around each ad.** The words that go with the picture in the feed: three primary texts of 50 to 150 characters, three headlines of about 27 characters and a call to action from Meta's list.
- **A list of the batch.** Each ad's headline, its idea in a line and the real ad or image it borrowed its structure from. Also any claims you should confirm before the ads run, and any known flaws.

## What you need

- Your website. Your agent finds your claims, fonts, logo, colours, product photos and app screens there.
- How many ads. If you don't say, it delivers five and offers more.
- Whether these are demos or ads that will run. Demos get more new ideas. Live ads lean on what already works for you.
- Your font files, if you have them to send. It never swaps in a look-alike font without telling you.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "meta-static-ads" to make five static Meta ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill meta-static-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
