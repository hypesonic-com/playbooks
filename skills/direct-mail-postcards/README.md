# Direct-mail postcards

A print-ready 6 x 9 inch postcard, front and back, with three fronts to test, a QR code that scans and the address side laid out the way the US Postal Service asks.

<img src="cover.jpg" alt="Direct-mail postcards" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/direct-mail-postcards?ref=github).</sub>

## What you get

- **Three fronts to test.** One picture, a headline of eight words or fewer and your offer in a strip along the bottom. The three differ in one thing only: usually the headline, or one headline over three pictures.
- **A back that repeats the offer.** Your logo, the offer again, three or four details that make it safe to take, the QR code with your web address in words, and the small print as your site words it. Under about 70 words.
- **An address side left clear.** The right 4.75 inches of the back stay plain white for whoever mails it: postage top right, the address block, and a strip along the bottom 0.625 inch where the sorting barcode goes.
- **Print-ready files.** For each version, a two-page PDF in CMYK (the ink colours a press uses) and a two-page vector PDF, both with bleed: 0.125 inch of extra artwork on every side that the printer trims off. 300 dpi, plus previews of both sides.
- **A way to count each version.** Each version uses the tracked link or offer code you gave for it. With neither, your agent adds a tag to that version's QR link and checks it still opens the offer. It never invents an offer code.
- **A mockup, an overview and notes.** The card on a doormat or in a hand at a mailbox. One image with the three fronts, the back and the back with its reserved areas marked. A table of every file as measured, and what to tell the printer.

## What you need

- Your website. Your agent finds the offer, fonts, logo, colours and product photos there.
- How it will be mailed: to a list of addresses, or to every door on a route with Every Door Direct Mail, which needs another size.
- Your printer's or mail house's postcard template, if you have one. Where it disagrees with the playbook, the template wins.
- A return address, and a tracked link or offer code for each version, if you have them.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "direct-mail-postcards" to make a direct-mail postcard for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill direct-mail-postcards
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
