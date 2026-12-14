# Hook pack

One finished vertical video ad as ten versions with ten different openings, identical after the first seconds, to test which opening gets it watched on Reels, Stories and feed.

<img src="cover.jpg" alt="Hook pack" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/hook-pack?ref=github).</sub>

## What you get

- **Ten versions of your ad.** Each has a different first two or three seconds (the hook) and the same body after it, frame for frame. Ten kinds of opening, such as a question, the result shown first or a problem acted out. The same line said ten ways would be one test.
- **Your ad as the control.** The untouched ad, copied and renamed, to run beside the ten. The opening it already has is the one to beat.
- **A contact sheet.** One image with the first frame of every version, its number, its kind, its first line and its length.
- **A phone mockup.** The first frame of one opening on a phone, as it would sit in a feed of vertical video. No real app's logo, and any counts shown are placeholders.
- **A table of the ten.** For each version: its number, the kind of hook, the line, the way it meets the body of the ad, what was made new and its length. Each file is named by brand, ad, hook number and kind.
- **How to run and read it.** Notes for your media buyer: one ad set, separate ads, the same text and button on all. Read each opening by its hook rate, which is 3-second video plays divided by impressions.

## What you need

- Your website. Every fact in a new opening comes from it, with its qualifiers.
- One finished vertical video ad: the file, or a link to the post.
- Whether the people in the ad are real or generated. It decides which openings your agent may make.
- If you have them: the cut without captions, and the voices, music and background sound as separate files.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "hook-pack" to make ten openings for [your website], starting from [your video ad]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill hook-pack
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
