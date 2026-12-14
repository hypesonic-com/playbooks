# LinkedIn video ads

One finished 15 to 25 second video at 4:5 that reads with the sound off, built on your real product screens, with two more openings as scripts, the ad text and a feed mockup.

<img src="cover.jpg" alt="LinkedIn video ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/linkedin-video-ads?ref=github).</sub>

## What you get

- **One finished video ad.** 15 to 25 seconds at 4:5, 1080 x 1350, the shape LinkedIn recommends. Every word that matters is typeset on screen, so it reads with the sound off.
- **A split frame.** The top 60 percent holds the picture: a few seconds of footage, then your real screens. The bottom 40 percent holds your logo, two to four words that say what you sell, and the caption.
- **Your real product screens.** For software, the product pictures your own site uses, shown close with a slow push in. They are never redrawn, so every word and figure in them is the real one.
- **Two more openings as scripts.** Three hooks for the same ad: the buyer's problem in footage, a number set large, or the product screen shown cold. One is made. The other two come as scripts, each with what it tests.
- **The copy for Campaign Manager.** Intro text within 150 characters, a headline within 70, a button from LinkedIn's list and a suggested ad name, with character counts. Plus the thumbnail and the full caption text with times.
- **A contact sheet and a mockup.** The first frame and one frame from each caption on one image, each with its time. Then the ad as it would run in a feed on a phone, drawn for a made-up professional network without LinkedIn's name or logo.

## What you need

- Your website. Your agent finds the fonts, logo, colours and product pictures there.
- Who the buyer is and where the click goes, if you know. If not, it works both out from your site and says what it assumed.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "linkedin-video-ads" to make a LinkedIn video ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill linkedin-video-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
