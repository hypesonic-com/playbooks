# Shop window posters

A 24 x 36 in window poster in very few, very large words: three versions of the line, print-ready files, a test of how it reads across the street and a shop window mockup.

<img src="cover.jpg" alt="Shop window posters" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/shop-window-posters?ref=github).</sub>

## What you get

- **Three versions of the line.** The same picture, layout and small print with three headlines of two to five words. Usually one leads with the number, one with the benefit and one with the event or the product. Each comes with the distance it reads from, in feet.
- **Print-ready files.** For each version, a PDF in CMYK (the four-ink colour mode printers use) at 300 dpi with bleed, the 0.125 in of extra background a printer trims off, plus a vector PDF and a preview. The default is 24 x 36 in. 18 x 24 in and A1 are options.
- **A street test.** Each poster shrunk to what a sharp eye sees at your distance and at twice that distance, with a veil of light grey over it for the glass. A viewer model then reads the sheet without being told the words.
- **A shop window mockup.** The poster in a shop window seen from the street, with a closer crop. It is placed by code at its true size, so the type is your real type. The shop is a generated scene, never a real shop.
- **One overview image.** The three versions side by side, the street-test sheet under them, and your brand colours as they look on screen and as they print.
- **A file table and printer notes.** Every file with its measured page size, pixel size, colour mode and weight, the height of each version's capital letters, and what to tell the printer: the finished size, full bleed, no crop marks, matte paper.

## What you need

- Your website. Your agent finds the offer, logo, fonts, colours and product photos there.
- What the poster is about: one offer or one piece of news that is true inside the shop, and whose window it is, yours or a stockist's.
- How far away the reader stands. If you don't say, 40 feet, across an ordinary two-lane street.
- Paper or cling, the size, and anything the shop has to say, such as an end date or exclusions. The default is paper at 24 x 36 in.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "shop-window-posters" to make a shop window poster for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill shop-window-posters
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
