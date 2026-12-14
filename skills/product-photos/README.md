# Product photos

A six-photo shoot of your real product, with the label kept exact, each photo at 4:5, 1:1 and 16:9, plus a contact sheet and a mockup of the photos in use.

<img src="cover.jpg" alt="Product photos" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/product-photos?ref=github).</sub>

## What you get

- **Six set-ups of one product.** A hero on a surface, the product in its setting, in a hand, in use, a flat lay (shot from straight above) and a detail close-up. One palette, one light and one family of surfaces, so the six look like one shoot.
- **Each photo in three shapes.** 4:5 at 1440 x 1800 for feed ads and posts, 1:1 at 2048 x 2048 for product pages and shop listings, and 16:9 at 2560 x 1440 for site banners and email headers. That is 18 JPG files.
- **Photographs with nothing on them.** No headline, no logo, no button. They are made for a product page, a site banner, email or social posts, and as the starting picture for a finished ad.
- **A side-by-side with the real pack.** Your own pack shot (the clean front view from your site) next to the product cut out of each photo, at the same height, so you can read every line of print yourself. If a small flaw is left, your agent names it.
- **A contact sheet.** All six set-ups on one page, the three shapes side by side in each row, with the file name under each.
- **A mockup of the photos in use.** A product page on a phone, with your wordmark, the square hero as the main picture and the other five under it. Sometimes also the wide hero as a home page banner in a browser window. Both are drawings, not screenshots.

## What you need

- Your website. Your agent finds the product page and your own product photos there.
- Which product, if you sell several. With no answer it takes the one your home page leads with and says which.
- Whether people may appear. Any hand or face in a photo is a generated person.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "product-photos" to make a product photo shoot for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill product-photos
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
