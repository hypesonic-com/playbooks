# Webinar promo sets

One design for your event in every shape: three LinkedIn images, an event cover, an email header, a landing page header, speaker cards and a "starts tomorrow" reminder, with the copy for each.

<img src="cover.jpg" alt="Webinar promo sets" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/webinar-promo-sets?ref=github).</sub>

## What you get

- **Three LinkedIn images.** Square, 1200 x 1200 pixels. The same event with a different lead in each, so you can test which fills seats: A the title and date, B what a person leaves with, C the speakers.
- **An event cover and two headers.** A LinkedIn event cover at 1920 x 1080, an email header at 1200 x 600 and a landing page header at 2400 x 1000. The landing header also comes with no words on it, so your page builder can set the title over it as live text.
- **Speaker cards.** One 1200 x 1200 card for each speaker, with the name, title and company exactly as on your page. A photo is used only if your page shows it or you send it. If any speaker lacks a good one, every speaker is set in type.
- **A "starts tomorrow" reminder.** Image A with the label changed to "Tomorrow". The date line keeps its date, because "tomorrow" alone is wrong for half the world. The file name carries the day to post it.
- **The copy for each channel.** For LinkedIn, intro text whose point lands inside 150 characters and a headline of 70 or fewer. For email, a subject of 50 characters or fewer, a preview line and two or three sentences. Lines for the landing page, and a draft post for each speaker to change.
- **A mockup and a fact sheet.** The event on three drawn screens: a phone with the feed post, a phone with the email and a browser with the landing page header. Also one image of the whole set, and the fact sheet with what to confirm before you post.

## What you need

- Your event's registration page, or your website. If several events are coming up and you name none, your agent takes the next one and says so.
- Who the event is for and where they are, if you know. That decides the time zones in the date line.
- Speaker photos, if you want faces on the cards and your page doesn't show them.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "webinar-promo-sets" to make a promo set for [your event's registration page]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill webinar-promo-sets
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
