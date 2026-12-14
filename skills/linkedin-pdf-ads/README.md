# LinkedIn PDF ads (document ads)

A swipeable PDF guide of six to eight square pages, built only from your own articles with every fact sourced, plus three covers to test, the post text and a feed mockup.

<img src="samples/ramp-feed-phone-cover.jpg" alt="Ramp, cover A in the feed on a phone" width="100%">

<table>
<tr>
<td width="33%" valign="top"><img src="samples/ramp-cover-a.jpg" alt="Ramp, cover A: the thing and its count" width="100%"><br><sub>Ramp, cover A: the thing and its count</sub></td>
<td width="33%" valign="top"><img src="samples/ramp-cover-b.jpg" alt="Ramp, cover B: the stake" width="100%"><br><sub>Ramp, cover B: the stake</sub></td>
<td width="33%" valign="top"><img src="samples/ramp-cover-c.jpg" alt="Ramp, cover C: the question" width="100%"><br><sub>Ramp, cover C: the question</sub></td>
</tr>
</table>

<details>
<summary><b>See all the pages</b> (8 more)</summary>


<table>
<tr>
<td width="50%" valign="top"><img src="samples/ramp-feed-phone-page-3.jpg" alt="Ramp, page 3 in the feed" width="100%"><br><sub>Ramp, page 3 in the feed</sub></td>
<td width="50%" valign="top"><img src="samples/ramp-page-2.jpg" alt="Ramp, page 2 of 8" width="100%"><br><sub>Ramp, page 2 of 8</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="samples/ramp-page-3.jpg" alt="Ramp, page 3 of 8" width="100%"><br><sub>Ramp, page 3 of 8</sub></td>
<td width="50%" valign="top"><img src="samples/ramp-page-4.jpg" alt="Ramp, page 4 of 8" width="100%"><br><sub>Ramp, page 4 of 8</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="samples/ramp-page-5.jpg" alt="Ramp, page 5 of 8" width="100%"><br><sub>Ramp, page 5 of 8</sub></td>
<td width="50%" valign="top"><img src="samples/ramp-page-6.jpg" alt="Ramp, page 6 of 8" width="100%"><br><sub>Ramp, page 6 of 8</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="samples/ramp-page-7.jpg" alt="Ramp, page 7 of 8" width="100%"><br><sub>Ramp, page 7 of 8</sub></td>
<td width="50%" valign="top"><img src="samples/ramp-page-8.jpg" alt="Ramp, page 8 of 8: what to do next" width="100%"><br><sub>Ramp, page 8 of 8: what to do next</sub></td>
</tr>
</table>

</details>

[Open the full PDF](https://www.hypesonic.com/playbooks/samples/linkedin-pdf-ads/ramp-guide.pdf), as the playbook delivered it.

<sub>Samples are spec work made from each brand's public website. Made on 2026-12-03. [See every sample on hypesonic.com](https://www.hypesonic.com/playbooks/linkedin-pdf-ads?ref=github).</sub>

## What you get

- **A short guide as a PDF.** Six to eight square pages that people swipe through in the feed: a cover, one numbered point a page, and a last page that says what to do next. Usually a checklist, the steps of a job, mistakes and fixes, or numbers from your own report.
- **Three covers to test.** Three PDFs that differ only in page one. Usually cover A names the thing and how many are inside, B names the stake, and C asks the question the reader already has. Same design, same inside pages.
- **Page images and an overview.** Every page as a 1080 pixel picture made from the PDF itself, and one overview image: the three covers in a row with what each tests, then the inside pages in reading order.
- **A mockup in the feed.** The cover as it would run on a phone, in a feed drawn for a made-up professional network: your name with Promoted under it, the intro text, the page and the headline. Maybe a second picture with page three in place.
- **The post text and set-up notes.** Intro text of 150 characters or fewer, a headline of 70 or fewer and an ad name for each cover, ready to paste into Campaign Manager. The notes say which objective it was built for and how many pages to open in a preview.
- **A sources sheet.** Every fact, number and step in your article's exact words, with the page address, whose fact it is and its qualifiers, and a table of pages against sources for your reviewer.

## What you need

- Your website. Your agent picks one of your own articles, guides or reports to build the document from.
- What the campaign is for: awareness, lead generation or website visits. If you don't say, it builds an open document that also works behind a lead form.
- Who the buyer is (job title, size of company). If you don't say, it takes that from your site and tells you.
- A spending cap. Your agent quotes every paid step before it runs.

## Use it

**1. Connect Hypesonic to your agent** (about a minute, once): [Claude](https://www.hypesonic.com/agents/claude?ref=github) · [ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) · [Codex](../../CONNECT.md#codex) · [Cursor](../../CONNECT.md#cursor) · [Gemini](https://www.hypesonic.com/agents/gemini?ref=github)

**2. Paste this**, with your website in the brackets:

```text
Follow the Hypesonic playbook "linkedin-pdf-ads" to make a LinkedIn document ad for [your website]. Read it with playbook_get on the Hypesonic MCP first.
```

In Claude and ChatGPT that is all: the playbook comes through the connection. In Claude Code, Codex,
Cursor and other agents that read skills, you can also install it so the agent picks it by itself:

```bash
npx skills add hypesonic-com/playbooks --skill linkedin-pdf-ads
```

Your agent quotes every paid step before it runs it and stays under the cap you give it.

## How it goes

1. **Reads what you teach.** It reads your site, then your blog, guides, reports and help pages, and picks one source piece, two at most, that your buyer would act on: steps, a checklist, mistakes and fixes, or your own numbers. It takes your real fonts, logo and colours.
2. **Starts the sources sheet.** Every fact it might use goes on a sheet in the article's exact words, with its qualifiers. A number your article quotes from someone else keeps their name and the year, and both go onto the page.
3. **Writes the guide.** A cover title of ten words or fewer, then one point a page: a headline of eight words or fewer, 35 words of body at most, maybe one figure. Your product appears on the last page only. If you are there, it shows you the plan before it builds a page.
4. **Builds the pages.** Each page is typeset in your own font files on one grid, with body type of 40 pixels or more so it reads on a phone. Figures are drawn by code from the numbers on the sheet. An image model never draws a chart or a table.
5. **Prints and measures.** A browser prints the pages to a PDF, so the text in the file is real text. Then it measures the file itself: the page count, the page size, the fonts inside, the link on the last page, and the text page by page as a spelling check.
6. **Checks and delivers.** It looks at every page at 390 pixels wide, about what a phone shows, and checks each fact against the sheet. Then it hands over the PDFs, the page images, the overview, the mockup, the copy and a list of things to confirm before the ad runs.

## Questions

**Can I upload the PDF to LinkedIn as it is?**

It is built to LinkedIn's rules for document ads: a PDF, usually under 1 MB against a limit of 100 MB, with six to eight pages where LinkedIn recommends under 10, and every page the same square size. With a lead form LinkedIn takes PDF only. Check LinkedIn's own spec pages before a big job.

**Where does the content come from?**

Only from what you have published. Your agent builds the guide from one of your own articles and keeps a sources sheet, and every page points to rows on it. It may shorten your words but changes no fact, and it invents no statistics, quotes, customers or awards.

**Why isn't my product on every page?**

People swipe for as long as each page pays them back, and they keep a document when it helps them do their job. So the middle pages are a guide your buyer would save even with the logo covered. The product comes in on the last page, in your own words, with one web address short enough to type, because nothing in LinkedIn's document player can be tapped.

**How is this different from a LinkedIn image ad?**

An image ad is one picture in the feed. A document ad is a PDF people page through inside the feed, one swipe at a time, and the same file works as an ordinary document post on your page. For one picture, use the LinkedIn image ads playbook.

**Which agents can run it?**

Agents with a shell, like Claude Code, because it prints the PDF with a browser and measures it with PDF tools on its own machine. Connect Hypesonic once, paste the prompt and add your website.

---

The agent's instructions are in [SKILL.md](SKILL.md). Every playbook: [back to the list](../../README.md#the-playbooks).
