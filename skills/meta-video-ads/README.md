# Meta video ads

One finished vertical video ad or a batch for Reels, Stories and feed, made from your website: 9:16, about 20 to 28 seconds each, with a cast, voices, captions and an end card.

<img src="cover.jpg" alt="Meta video ads" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-11-24. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/meta-video-ads?ref=github).</sub>

## What you get

- **Finished vertical ads.** One ad or a batch, each 9:16 and usually 15 to 45 seconds. Unless you say otherwise, each runs about 20 to 28 seconds at 720 by 1280.
- **A speaker and a voice you choose.** The speaker is generated for the part, in a specific styled outfit. Three voices are designed for them and you pick one by ear. In a batch each ad gets its own speaker, so the ads don't look like one ad.
- **Captions on the picture.** Most people watch without sound, so the words are part of the video: usually word by word in time with the speech, with an outline or a soft dark backing so they read over any shot.
- **An end card in your brand.** The closing frame: your logo, one line and one call to action in your real fonts and colours. It is built once and reused across a batch, along with the caption style, so the ads look like one brand.
- **Text clear of the app's buttons.** Captions, text and logos sit between 15% and 65% of the height and 6% in from each side. Meta's ads guide says the top 14% and the bottom 35% of a Reels or Stories ad get covered by the app's buttons and caption.
- **Scripts and notes.** For each ad: its idea in a line, the script, the caption text, the proven ad it borrowed its shape from and what it took, and any flaw it could not fix.

## What you need

- Your website or product page. Your agent finds the product, the offer, your colours and fonts there.
- How many ads. If you don't say, it makes one and offers more.
- Your Meta results, if you have them. It learns from the message, offer and audience that already win for you.
- Any other size, such as 4:5, or a higher resolution. It makes those only when asked.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "meta-video-ads" to make a vertical video ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill meta-video-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
