# Snapchat ads

One finished 6 to 9 second full-screen vertical video built for sound on, with your brand in the first second, plus the headline text, two more versions as scripts and a phone mockup.

<img src="cover.jpg" alt="Snapchat ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/snapchat-ads?ref=github).</sub>

## What you get

- **One finished Snap ad.** A 6 to 9 second video at 9:16, 1080 x 1920, that fills the phone screen. It opens mid-action, with your logo on screen from the first frame.
- **Three lines and the offer.** Three short lines on screen, one per shot, that read as one sentence, so the ad still makes sense muted. The offer arrives between seconds 2 and 3 and stays.
- **An end card with the small print.** Your logo, the offer and the offer's qualifiers, word for word from your site, held for 1.5 seconds. The bottom 35 percent stays plain colour, because the app writes there.
- **The text for the ad set-up.** Your brand name within 32 characters, three headline options within 34 each, and a button picked from Snapchat's list.
- **Two more versions as scripts.** Versions B and C change one thing, usually the first two seconds, so you can test it. They come as timed scripts marked "script only, not made", with what each one tests.
- **A contact sheet and a mockup.** Key frames with their times, the first frame with the bands the app covers laid over it, and the first frame full screen on a drawn phone with the brand name, headline and button the app would write.

## What you need

- Your website, and the page the ad should open.
- A yes on the plan, if you are there to look. It shows you the plan before it generates anything.
- Whether you want the footage at 1080p, said up front. The default is a 480p take scaled up.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "snapchat-ads" to make a Snapchat ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill snapchat-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
