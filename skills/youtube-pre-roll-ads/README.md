# YouTube pre-roll ads

One 15-second 16:9 ad built around the 5-second skip button, a 6-second bumper (a short ad that can't be skipped) cut from it, two more versions as scripts and a player mockup.

<img src="cover.jpg" alt="YouTube pre-roll ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/youtube-pre-roll-ads?ref=github).</sub>

## What you get

- **A 15-second ad.** One 16:9 ad that runs as skippable or non-skippable. By the 5-second mark, when Skip appears, the viewer has seen your logo and product and heard your brand name. It comes first as a 480p draft, then at 1920 x 1080 once you approve it.
- **A 6-second bumper.** A second ad of 6 seconds or less that can't be skipped, cut from shots the 15 already has. One idea, one line of six to nine spoken words, and the same end card.
- **Two more versions as scripts.** Two more 15-second scripts that change one thing, the first five seconds: for example one that opens on the product and one that opens on a question. They are marked as scripts.
- **A contact sheet.** A frame at every second of the 15, the frame at 5.0 seconds shown large with Google's safe zone drawn over it (the parts of the picture the player can cover), and the bumper's frames under it.
- **A player mockup.** The 5-second frame in a video player on a phone held sideways, with a Skip button, your call to action and a progress bar. It is a drawing, with no real video site's name or logo.
- **The text beside the ad.** A call to action of up to 10 characters, a short headline of up to 15, three headlines of up to 40 and three descriptions of up to 90, and which formats each file can run as.

## What you need

- Your website. Your agent finds the fonts, logo, colours and product photos there.
- The page the ad opens and the goal: awareness or sales. If you don't say, it assumes sales and the product page.
- Your approval of the draft. Drafts can be finished at 1080p for 7 days.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "youtube-pre-roll-ads" to make a YouTube pre-roll ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill youtube-pre-roll-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
