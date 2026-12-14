# Pinterest ads

Three image pins at 1000 x 1500, built to be saved: a look, a how-to and a set-up, each with a title and description written around a real Pinterest search phrase.

<img src="cover.jpg" alt="Pinterest ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/pinterest-ads?ref=github).</sub>

## What you get

- **Three pins, three kinds of idea.** A look (the result, worn or lived in), a how-to (three or four numbered steps from your own directions) and a set-up (the pieces laid out, seen from above). They share one design, so you can test which kind of idea your audience saves.
- **Files at Pinterest's size.** Each pin as a JPG at 1000 x 1500, the 2:3 shape Pinterest recommends. The type is sized for the two-column grid on a phone, where a pin shows at about a fifth of its real size.
- **A title and description for each.** A title of up to 100 characters that opens with the search phrase and makes sense in its first 40, the part most likely to show. A description of two or three plain sentences, which Pinterest reads to decide which searches the pin fits.
- **The searches behind them.** For each pin, the search phrase it answers and eight to twelve starter keywords, chosen by checking what real Pinterest searches return.
- **A mockup in the search grid.** Your strongest pin as a tile in a search grid on a phone, with its title cut the way the grid cuts it and Promoted by under it. The grid is a drawing with generated neighbours, and your agent says so.
- **An overview sheet.** The three pins side by side, and under each its kind, search phrase, title, description and the page it opens, as one image with a link you can share.

## What you need

- Your website. Your agent finds your product photos, fonts, logo, claims and directions for use there.
- Which page each pin should open. If you don't say, it uses the page of the product shown.
- A real photo of yours for any pin where the picture is the proof, such as make-up on a face. Without one, it tells you which pin needs a real photo before it runs.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "pinterest-ads" to make Pinterest ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill pinterest-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
