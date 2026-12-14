# Holiday sprints

A calendar worked back from the holiday and six static Facebook and Instagram ads at 4:5, from gift ideas to the offer, the shipping deadline and after, each with the days it runs.

<img src="cover.jpg" alt="Holiday sprints" width="100%">

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/holiday-sprints?ref=github).</sub>

## What you get

- **Six static ads.** Six images at 4:5, 1440 x 1800 pixels, in one design. By default two for gift ideas and one each for the offer, the deadline, the last days and after.
- **A calendar.** A table with one row for each ad: its phase, start day, stop day, message, and the fact it rests on with the page that fact is on. Also one image: a strip of days with each ad over the days it runs and each shipping cut-off, the last moment to order for delivery in time, marked.
- **The text around each ad.** A primary text of 50 to 150 characters with the point first, a headline of about 27 characters and a button from Meta's list.
- **An overview in running order.** One image of the six ads in the order they run, with each one's phase and dates under it.
- **A phone mockup.** Three ads from different phases, side by side, each in a feed post on a drawn phone.
- **A swap list and findings.** What changes if you publish a new offer, cut-off or end date, which ads still need a date from you, and which phases your own live ads already cover.

## What you need

- Your website and the holiday or sale. If you name none, your agent takes the next one your site already talks about and says which.
- The country the ads run in, because shipping cut-offs differ by country.
- Anything planned that your site doesn't show yet: an offer, a cut-off, an end date.
- Anything your brand may not say or show.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "holiday-sprints" to make a holiday sprint for [your website] and [the holiday or sale]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill holiday-sprints
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
