# TikTok slideshow ads

Five to seven vertical slides to swipe through, made to look like a creator's photo post, in three versions that differ only in the first slide, plus the caption and a music note.

<img src="cover.jpg" alt="TikTok slideshow ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/tiktok-slideshow-ads?ref=github).</sub>

## What you get

- **One slideshow, three first slides.** Six slides unless you say otherwise (five to seven is the range), in three versions that differ only in slide 1. Usually A names a moment the viewer knows, B promises a short list, and C shows proof or says it straight.
- **Slides ready to upload.** Every slide as a 1080 x 1920 JPG, in a folder for each version, numbered from 01 so a folder uploads as it is. Beside them, a light set at 720 x 1280, as close to TikTok's suggested 100 KB a picture as it gets while still looking clean.
- **A mockup in the feed.** Slide 1 of each version on a phone, in a feed your agent draws itself, with your name, a Sponsored tag, the caption and a button where the app puts them. No like or comment counts, because those would be invented numbers.
- **One image of the whole set.** A row for each version with every slide in order, as one picture with a link you can share.
- **The caption and a music note.** One caption of 100 characters or fewer for all three versions, a longer one with three to five hashtags for an organic post or a Spark Ad (an ad posted from a creator's or your own account), the suggested button text, and the mood, pace and search words for picking a track in TikTok's Commercial Music Library.
- **Setup notes.** A table of every slide with its line and its weight in KB, what each first slide is testing, how to set up the three ads in TikTok Ads Manager, and any claims you should confirm before the ad runs.

## What you need

- Your website. Your agent finds your product photos, logo, colours and claims there.
- Which product or offer the ad is for, if you sell many things, and the page it should click through to.
- Whether a creator or your own account will post it (a Spark Ad) or it runs as a plain ad. It changes the caption rules.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "tiktok-slideshow-ads" to make a TikTok slideshow ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill tiktok-slideshow-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
