# Meme ads

Five funny 4:5 image ads for Instagram and Facebook, each in a different meme format, made with new pictures only and never a famous meme image, plus an overview and a feed mockup.

<img src="cover.jpg" alt="Meme ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/meme-ads?ref=github).</sub>

## What you get

- **Five meme ads.** Five still images at 4:5, 1440 x 1800 pixels, for the Instagram and Facebook feeds. All five sell the same product on the same benefit, so the format is the one thing you are testing.
- **Five different formats.** Picked from seven that do not date: caption over a picture, top and bottom text, two panels, labelled picture, starter pack, group chat and chart. The set always includes a chart or a group chat.
- **A strip that says what is sold.** Under every joke, the same slim band in a brand colour: your real logo and three to six words naming the product, set in your own font.
- **An overview.** The five ads side by side on one image, and under each its format and a line on what was borrowed and what is new.
- **A feed mockup.** The strongest ad in a feed on a drawn phone, with your brand's name, the call to action and the primary text. No real app's name or logo.
- **A table and a source note.** Each file with its format and its words, a primary text of 125 characters or fewer and a headline of 27 or fewer. Plus a note that every picture was generated for this job.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- Which page the ad opens, and which call to action fits. Both are set in Ads Manager.
- A product that suits a joke. For medicines, lending, insurance, investing, legal help, alcohol or gambling, it says so and offers straight ads instead.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "meme-ads" to make meme ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill meme-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
