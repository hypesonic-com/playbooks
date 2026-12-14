# Digital screen ads

One idea in three lines as stills in a wide and an upright shape, a silent 8-second video with one slow move for screens that allow it, and roadside and mall mockups.

<img src="cover.jpg" alt="Digital screen ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/digital-screen-ads?ref=github).</sub>

## What you get

- **Three versions of one idea.** The same picture, layout and logo with three different lines, each seven words or fewer: A states the plain benefit, B the moment, C the place or the weather. C needs screens bought by city, hour or weather.
- **Six stills.** Each version at 1920 x 1080 and at 1080 x 1920, as a JPG under 1 MB. The picture is composed once for each shape, so the calm area for the type is in the right place on both.
- **A held video of every still.** Some platforms want a video file even for a still. So each still also comes as an 8-second MP4 with no sound, because the screens are silent.
- **One video that moves.** The strongest version as an 8-second upright video with one slow thing moving in the picture, and a wide one when airports or wide indoor screens are booked. The line and the logo stay still from the first frame to the last. It comes back as a 480p draft for judging the move.
- **Two mockups.** The wide still on a roadside screen and the upright one on a mall screen, placed by code so the type is your real type. The scenes are generated illustrations.
- **An overview and a file table.** One overview image with the three versions in both shapes, three frames of the video and the two mockups. A table lists each file's version, line and word count, pixel size, weight and where it may run.

## What you need

- Your website. Your agent finds the logo, fonts, colours and product photos there.
- Which screens you have booked and in which country, if you know. If you don't, it makes the default set.
- The screen owner's spec sheet, if you have one. It overrules the defaults.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "digital-screen-ads" to make digital screen ads for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill digital-screen-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
