# Instagram carousel ads

A five-card swipeable ad for the Instagram and Facebook feeds, designed as one wide piece and cut into 4:5 cards that flow into each other, with three opening cards to test.

<img src="cover.jpg" alt="Instagram carousel ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/instagram-carousel-ads?ref=github).</sub>

## What you get

- **One carousel of five cards.** Five cards at 4:5, 1080 x 1350 pixels each, cut from one wide canvas so a picture, a line or an object runs from one card into the next. Fewer cards if two would make the same point.
- **Three opening cards.** Versions A, B and C differ in card one only. Usually one leads with the benefit, one opens a question or a count, and one leads with the offer or a proof. Cards two to five are the same files in all three.
- **Square crops for Facebook.** The middle 1080 x 1080 of every card, because Facebook feed shows carousels square. All the type is kept inside that square, so the crop loses nothing.
- **A mockup in the feed.** For each version, card one in a feed on a drawn phone, with the edge of card two showing. It carries your brand's name and logo and no real app's logo.
- **Overviews.** Each version's cards in a row, and one image of all three versions together, so you can judge how the cards flow.
- **Copy and upload notes.** A primary text of 125 characters at most, a headline of 20 or fewer for each card, the button and each card's link. Plus notes for whoever uploads it and what each version is testing.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- Where it will run, if you know: Instagram feed only, or Facebook feed too.
- Which page the cards click through to. Every card can have its own link.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "instagram-carousel-ads" to make a carousel ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill instagram-carousel-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
