# Testimonial ads

Five 4:5 image ads for Facebook and Instagram built on real reviews from your own site, each quote copied word for word and listed with its source for you to confirm.

<img src="cover.jpg" alt="Testimonial ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/testimonial-ads?ref=github).</sub>

## What you get

- **Five review ads.** Five still images at 4:5, 1440 x 1800 pixels, from five reviews of one product, each about a different benefit. They are drafts until you have confirmed the quotes.
- **Four ways to show a review.** Two quote headlines, a review card with one review as written, a wall of five or six short quotes, and a rating ad: the average as your site shows it, stars filled to match, the exact count and the date.
- **The quotes table.** One row for every quote used: the exact words, the name as your site shows it, the stars, the date, the product, the link, the claim on your site it matches, and what you need to confirm.
- **An overview.** All five ads in one image, each labelled with its format and what it tests. The two quote headlines test which benefit pulls. The other three test the kind of proof.
- **A feed mockup.** The ads in a plain feed post on a drawn phone, with your logo and name, the button and the primary text. No app's name or logo, and nobody else's posts.
- **Ad text and what was left out.** For each ad, two or three primary texts, a headline of about 27 characters and a button from Meta's list. Plus the reviews it could not use, and why.

## What you need

- Your website. Your agent reads the reviews shown publicly on your product pages.
- A review export, or customers who already agreed to be quoted, if you have either.
- Anything your brand may not say or show. Regulated products always have some rules.
- About twenty reviews or more. With fewer, it says so and offers three ads or another playbook.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "testimonial-ads" to make testimonial ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill testimonial-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
