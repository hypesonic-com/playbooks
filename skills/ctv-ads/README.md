# CTV ads

A finished streaming TV commercial made from your website: 16:9, exactly 15, 30 or 60 seconds, with a cast, designed voices, an end card and a mix at the level TV expects.

<img src="cover.jpg" alt="CTV ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-11-24. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/ctv-ads?ref=github).</sub>

## What you get

- **A draft to approve first.** The whole spot, cut and mixed, at 854 by 480. You watch it and ask for changes before anything is finished. A draft can be finished for about a week.
- **The finished spot at 1080p.** Your approved draft remade at 1920 by 1080 with the same frames, cuts and sound. 16:9, exactly 15, 30 or 60 seconds at 24 frames a second, as a standard H.264 video file with stereo sound.
- **A cast and their voices.** Every person in the spot is generated for the part, and each speaker and the narrator gets a voice designed for the character. The people on screen perform the lines in those voices.
- **An end card in your brand.** The closing frame: your logo, one line and one call to action in your real fonts and colours, laid over the last shot. If you already have an end card or a tagline, it uses yours.
- **A mix made for television.** The take's own voices and sound over a quiet, continuous bed of room tone, with music only if the spot needs it. Mastered to -24 LUFS (the measure of loudness) with peaks at or below -2 dB, the level streaming TV expects.
- **The script and the notes.** The timed script, the famous TV ad it borrowed its shape from, and any flaw it could not fix, named plainly.

## What you need

- Your website or product page. Your agent finds the product, the offer, your colours, fonts and logo there.
- How many spots and how long. If you don't say, it makes one 30 second spot and offers more.
- Your yes on the draft. It finishes at 1080p only after you approve it.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "ctv-ads" to make a 30 second TV commercial for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill ctv-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
