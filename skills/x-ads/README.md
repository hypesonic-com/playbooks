# X ads

Three promoted posts for X that differ in the angle, each with post text that reads like a person wrote it, a nearly wordless image in two shapes and one card headline.

<img src="cover.jpg" alt="X ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/x-ads?ref=github).</sub>

## What you get

- **Three ads, three angles.** Three promoted posts, named A, B and C, that say different things about the same product. Usually three of these: the problem, the proof, the product, the offer. The design, the logo's place, the link and the card headline stay the same, so you can test which angle your audience answers.
- **Post text for each.** The words above the image, which on X are read first. Each post aims for 50 to 100 characters (X allows 280), counted with a tool, with one thought and no hashtags, links or @mentions.
- **Six image files.** Each ad's image in two shapes: 16:9 at 1920 x 1080 and 1:1 at 1200 x 1200, as PNG or JPEG. The image shows one thing and carries almost no words: none is normal and about four is the usual ceiling. Your logo sits in the top left.
- **One card headline.** Each ad is an image ad with a website card, which means the whole image is a link with a headline on it. One headline serves all three ads and says what the click gets. X allows 70 characters, and 40 or fewer usually stays on one line on a phone.
- **A mockup in the feed.** One ad, usually the strongest, as a post in a feed on a phone: your name, the word Ad, the post text, and the image with the card headline on it. It is a drawing of a feed, with no X logo, no verified badge and no like or reply counts.
- **An overview and a copy sheet.** One image with a row for each ad: the 16:9 shape in a dark preview and the 1:1 shape in a light one, with the character counts beside them. The copy sheet lists each post, its files and the claims it leans on, ready to paste into X Ads Manager.

## What you need

- Your website. Your agent finds your claims, fonts, logo, colours, product pictures and X handle there.
- Which page the ad opens. If you don't say, it uses the page your site's main button leads to and tells you what it assumed.
- Three posts of yours that did well, only if it can't find your posts on X. Without them it uses your site's plainest lines.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "x-ads" to make X ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill x-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
