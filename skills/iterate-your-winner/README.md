# Iterate your winner

Your best Facebook or Instagram ad, plus five test variants that each change one thing and keep the rest identical, named so a media buyer can read back what beat the winner.

<img src="cover.jpg" alt="Iterate your winner" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/iterate-your-winner?ref=github).</sub>

## What you get

- **Five variants, one change each.** Each one changes a single element of your winner: the hook, the picture, the offer, the proof, the format, the call to action or the colour. Everything else stays identical, in the winner's own ratio and pixel size.
- **The control and a rebuild.** Your untouched winner as the control, and a rebuild of it made from the measured parts. If a stranger couldn't say which is the original, the parts are good enough to build variants on.
- **Names you can read back.** Six fields joined by underscores: brand, source ad, element, version, what changed and ratio. Weeks later, the name alone says what was tested. Under 60 characters where possible, so the whole name shows in Ads Manager.
- **A reason for each variant.** A table with each ad's name, the element, what changed in a few words, and a one-line hypothesis: what changes, what it expects, and why.
- **One image and a phone mockup.** The winner and the variants on one image with each name under it, plus one variant in a made-up feed on a phone. The ad on the screen is the real file.
- **Notes for your media buyer.** How to run the test: the control and the variants together with the same audience, budget and dates, and the winner's own text and button to paste unchanged into every variant.

## What you need

- Your website. Your agent takes your claims, offers, rating and guarantee from it, exactly as written.
- Your winning ad: the file, a link or a description. If nobody can name one, it proposes your longest-running ad and says how it chose.
- The results, if you have them: which number made it the winner, and whether it is still strong or fading. This changes what gets tested first.
- One ad name from your account, so the new names fit your convention.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "iterate-your-winner" to make five test variants for [your website], starting from [your best ad]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill iterate-your-winner
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
