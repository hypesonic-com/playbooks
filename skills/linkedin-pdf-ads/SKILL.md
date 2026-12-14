---
name: linkedin-pdf-ads
description: "Make a LinkedIn document ad from a B2B brand's website: a swipeable PDF guide, checklist or mini report of six to eight square pages, built only from the brand's own articles with every fact sourced, plus three cover options to test, the post text and a feed mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "LinkedIn PDF ads (document ads)"
  tags: "linkedin, document-ad, pdf, b2b, guide, checklist, lead-gen, carousel"
  homepage: "https://www.hypesonic.com/playbooks/linkedin-pdf-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# LinkedIn PDF ads (document ads)

Use this when someone wants a LinkedIn document ad: a PDF that people page through inside the
feed, one swipe at a time. Marketers also call it a PDF ad, a swipeable guide or a PDF carousel.
The same file works as an ordinary document post on the brand's page. For one picture in the
feed, use the `linkedin-image-ads` playbook.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the reader.
They are at work, on a phone, and a page shows about 390 pixels wide. They swipe for as long as
each page pays them back, and they keep the document only if it helps them do their job. So this
is not an ad stretched over eight pages. It is a short, useful guide, and the product comes in
last and lightly.

Treat what follows as what usually works, not as a script: where it says "maybe" or "usually",
use your judgment for this brand.

Four things make a document ad work:

- **It is a guide, not a brochure.** Cover the logo: would the buyer still save it? A checklist,
  the steps of a job or the numbers from a report pass that test. A tour of features does not.
- **Page one is a promise.** The cover says what the reader will be able to do and how many
  things are inside. It is the only page everyone sees.
- **One point a page, read on a phone.** A headline, a sentence or two, maybe one small figure.
- **Every fact has a source.** The content comes only from what the brand has published. You keep
  a sources sheet from the first minute, and every page points to rows on it.

The pages are typeset in HTML in the brand's own font files and printed to a PDF by a browser, so
the text in the file is real text. This needs a shell with a browser (Chrome) and the usual PDF
tools. Without them, stop after the writing and hand over the copy and the sources sheet.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask what the campaign is for, if the person knows:
  - **Awareness or engagement:** the whole document is open to everyone.
  - **Lead generation:** the first pages are a preview and a LinkedIn form unlocks the rest.
  - **Website visits or conversions:** a preview, then a button to the brand's page.
  - If nobody says, build it open, written so that it also works gated ("The preview" below).
- Ask who the buyer is (job title, size of company), or take it from the site and say so.
- Defaults: one document of six to eight square pages, three covers to test (so three PDFs that
  differ only in page one), the post text, page images, an overview and a feed mockup.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "linkedin-pdf-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

These are LinkedIn's rules for document ads. Check them before a big job against LinkedIn's own
pages: "Document ads advertising specifications", "Document ads best practices" and "Create
document ads in Campaign Manager" in LinkedIn Marketing Solutions Help, and "Document Ads specs"
in LinkedIn's ads guide.

| Thing | LinkedIn's rule | What this playbook makes |
|---|---|---|
| File type | PDF, DOC, DOCX, PPT or PPTX. With a lead form, PDF only | PDF |
| Weight | 100 MB or less | Usually under 1 MB |
| Length | 300 pages or 1 million words at most. Under 10 pages recommended | 6 to 8 pages |
| Shape | Vertical, horizontal or square. Every page the same size | Square |
| Page size | No pixel size, only paper sizes such as Letter and A4 | 1080 x 1080 CSS pixels |
| Layers, motion | Layers must be flattened. Video and animation show as a still | None |
| Links | Work only after someone downloads the file. They must be https | One, on the last page |

- **Intro text**, above the document: 150 characters or fewer so it is not cut. 3,000 is the
  hard limit. Legally required wording goes here.
- **Headline**, under the document: 70 characters or fewer, 200 at most. Campaign Manager fills
  it in from the file's name.
- **The button.** With a lead form it is always "Unlock full document". For website visits and
  conversions the advertiser gives a web address and picks a button from a list in Campaign
  Manager. LinkedIn's set-up page asks for no button on the other objectives.
- **The preview.** For lead generation, website visits and conversions, a slider in Campaign
  Manager sets how many pages show before the form or the button.
- LinkedIn's own advice: use a PDF, avoid long documents, multi-column text and small type, keep
  prices and addresses that go out of date to a minimum, and rely on nothing clickable in a page.
- Real document ads are mostly 4:5 or square. Square is the default here. Make 4:5 (1080 x 1350)
  when asked: it fills more of a phone.

## 1. Research the brand

- **The site, and above all what the brand teaches.** Read the home, product and pricing pages
  for what they sell and to whom. Then find where the brand explains things: the blog, guides,
  reports, help pages. If the site refuses a plain fetch, load it in a headless browser.
- **Pick one source piece,** two at most. A guide stitched from the home page is a brochure.
  Prefer a piece with steps, a checklist, mistakes and fixes, or the brand's own numbers, that
  the buyer you chose would act on. Save the page's full text to a file and work from the file.
  A summary of it loses the qualifiers.
- **What the brand's own posts show.** To choose between two good pieces, look at what the brand
  already posts. `linkedin/posts/by-account` with `company` set to its LinkedIn page (the url,
  or the name in it) lists the page's posts, newest first: each one's words, link and date. It
  gives no likes and does not say which posts carry a document. Use it to see which subjects and
  articles the brand keeps coming back to. For the response, `linkedin/posts/search` with the
  brand's name and a subject as `query` returns likes and comments where LinkedIn shows them:
  a sample, not every post. Take the piece whose subject drew more.
- **The sources sheet.** Start `sources.md` with a row for every fact, number, step and product
  claim you might use: an id, the exact words, the page address, whose fact it is, its
  qualifiers, and what it is about.
  - "Whose fact it is" matters most. A number the article quotes from someone else belongs to
    them: write down the name and the year, and carry both onto the page ("Acme Institute,
    2024"). A figure the article marks as its own sum carries that note too.
  - Copy words exactly, with their qualifiers: "about", "commonly", "most", a date.
  - This sheet is the only source of facts. If it is not on the sheet, it is not in the document.
- **Fonts, logo, colours, real screens.** Take the real ones, as the `linkedin-image-ads`
  playbook describes (read it with `playbook_get`). In short: the font files behind the site's
  styles, at the weight its headlines really use; the logo as an SVG with its fill set by you;
  colours from the stylesheet. Fonts from a type foundry or a font service are licensed to the
  brand: say so when you deliver.
- **Document ads already running.** Look at the brand's own, and those of two competitors.
  - `linkedin/ad-library/advertisers` with `company` set to a company's LinkedIn page returns its
    advertiser id. It takes the page's address, not a name to search for.
  - `linkedin/ad-library/search` with that `advertiser_id` and `format: "document"` lists that
    company's document ads and no one else's.
  - LinkedIn's library cannot filter by format, so the other ads are dropped after each page is
    read. A page can come back short or empty, with a `skipped` count: follow `next_cursor`,
    three pages at most for one company. Many B2B brands have never run one: then go on.
  - If none of them has, search by `keyword` with no company and the same `format`. The words
    people write above these ads find them: "swipe through checklist", "swipe through guide".
  - Each comes back with its intro text and its first three pages as pictures, under `carousel`.
    The links expire: download the pictures at once.
  - Lay ten or so on one sheet and look. Note which covers you can read at that size, how many
    words a page carries, and how the count and the "swipe" cue are drawn.
  - A reference is for its structure. Its topic, words, logo and people stay behind.

## 2. Choose the guide and write it

Do all of this before any page is built.

**What kind of guide.** Usually one of these, in the order that tends to get saved:

1. **A checklist:** the things to check before a known event (an audit, a launch, a renewal).
2. **The steps of a job,** in order.
3. **Mistakes and fixes:** what goes wrong, and what prevents it.
4. **Numbers from the brand's own report:** one finding a page, each with its base and date.

**The outline.** Six to eight pages:

- **Page 1, the cover.** The promise. See below.
- **The middle pages, one point each.** The count on the cover equals the points inside.
  If the source has twenty items, choose the five to seven that matter most, or one whole group
  of them. Never squeeze them all in.
- **The last page, what to do next.** A headline, one line, and one short web address set as
  plain text that is also a real https link. Nothing in the player can be tapped, so the address
  must be short enough to type: the site's name and one short path. Check that it opens. This is
  the one page where the product belongs, in the brand's own words. In small type, name the
  article the guide comes from and its date.
- Keep the article's sales lines (how many customers, how accurate) out of the middle pages.

**Each middle page:**

- A headline of eight words or fewer that is the point itself, not a label. "Test cutoff around
  period-end" beats "Step 3: Cutoff".
- One or two sentences, 35 words or fewer in all.
- Maybe one figure under them: a number set large with its meaning beside it, a timeline, three
  boxes joined by signs, a short sample of what to type. One figure, never two.
- Say it in your own short words, but change no fact. Numbers, ranges, names and qualifiers go
  over exactly as the sheet has them: a range the article calls common keeps "commonly".
- If the article's sample uses a made-up company, keep the sample's useful lines and leave the
  name out. Label a sample as a sample.

**The cover.** It is read at about a third of its size, between two posts, in a second.

- A title of ten words or fewer. It names the job or the moment, and usually how many things are
  inside: "6 payables tests to run before your auditors do", not "Rethinking finance".
- One line under it, maybe: who it is for. The logo, small. A swipe cue: the word "Swipe" and an
  arrow, on the cover only. No button, no price, no claim about the product.
- Say the count once. If the title has it, nothing else on the cover repeats it: no "6 tests
  inside", no row of numbered boxes, no "1 of 8".
- **Three covers,** so the person can test which promise wins. Usually:
  - **A, the thing and its count:** "6 tests to run before your auditors do".
  - **B, the stake:** what it costs to skip it, from a sourced line.
  - **C, the question** the reader is already asking, which the document answers.
  - Same design, same type size, same inside pages. If the title does not carry the count, the
    line under it does, once. Write down what each one tests.

**The preview.** If a form or a button gates the document, the open pages must give something
whole. Write it so that by the end of page three the reader has two complete points and knows
how many more are inside.

**The post text.**

- **Intro text:** 150 characters or fewer. Open with the buyer's moment or problem, say what the
  document gives, and tell them to swipe. Don't repeat the cover title word for word.
- **Headline:** 70 or fewer, usually the guide's title. It is also the PDF's file name.
- No hashtags, no "We're excited".

**Copy.** Write the way the buyer talks at work. Use the article's own terms of art and no
vendor words: unlock, elevate, seamless.

Write the plan as a table: for each page its headline, body, figure and source ids. Add the three
cover titles and the post text with character counts. If anyone is there to look, show it and get
a yes before you build.

## 3. Build the pages

Build one HTML file. Each page is a block exactly 1080 by 1080 CSS pixels with hidden overflow and
a page break after it. Type is text in the brand's font files. The logo is the real file.

- **One grid for every page.** The same margins, 80 pixels or more, the same place for the small
  logo, the same headline size on every middle page.
- **Type sizes on the 1080 canvas.** Cover title 96 to 120. Middle headlines 72 to 88. Body 40 to
  44. Words inside a figure 32 or more. Labels, captions and footers 28 to 32, never less. A lone
  number can go to 140 beside its meaning. If the words don't fit, cut words.
- **Break headline lines by hand,** and use one title size on all three covers. A cover with
  fewer lines then has spare room: leave it as space. Don't fill it with a second way of saying
  the count.
- **One column,** left-aligned.
- **The ground.** The feed is white and pale grey, so a cover in the brand's dark tone or its
  strongest colour holds its edges. Middle pages can turn light for easy reading or stay dark.
  Keep one accent colour for numbers and key words, and check every pair for contrast.
- **Say each thing once.** Before you add an element, ask whether the headline, the format or
  LinkedIn's player already says it. If yes, leave it out:
  - No page numbers or "Test 2 of 6" labels: the player shows "Page 3 of 8" under every page.
  - No swipe arrow after the cover: by page two the reader knows to swipe.
  - No tag or pill that repeats the headline, such as "Cutoff" above "Test cutoff around
    period-end".
  - The only thing on every page besides the point is the small logo, in the same place.
- **Keep the edges quiet.** The player lays its own counter and controls over or beside the
  page, differently on each device. Nothing a reader needs sits outside the 80 pixel margin.
- **Figures** are drawn in HTML or SVG from the figures on the sheet. An image model never draws
  a chart, a table or a screen of the product: it changes the numbers. A picture of the product
  is a real screenshot, cropped to one part. If the person wants a photograph or a person on
  the cover, make it as `linkedin-image-ads` describes and use it on all three covers. Most
  strong documents use none.
- **Things that break in a PDF.** Blur, blend modes and backdrop effects can turn a page into a
  flat picture. Anything with a fixed position repeats on every page.
- **Have the file measure itself.** Add a few lines of script that compare each page block's
  scroll height with 1080 and write the result into an attribute on the root element. Hidden
  overflow cuts a long page silently, and a change of words can add a line.
- **Set the page's title** to the guide's title. Chrome writes it into the PDF as its title.

## 4. Export the PDF and the page images

**Print** the HTML with headless Chrome. This usually works:

- In the page's styles: `@page { size: 1080px 1080px; margin: 0 }`, each page block with
  `break-after: page`, and `print-color-adjust: exact` on the body so dark grounds print.
- First `chrome --headless=new --virtual-time-budget=5000 --dump-dom page.html` and read the
  attribute your script wrote. Then `chrome --headless=new --no-pdf-header-footer
  --virtual-time-budget=5000 --print-to-pdf=out.pdf page.html`. Give each run a fresh
  `--user-data-dir` and a time limit. The time budget lets the fonts load before the print.

**Make three PDFs,** one for each cover, with the same inside pages. Name each file as the
headline should read, with the cover's letter at the end, such as
`6 payables tests to run before your auditors do - A.pdf`. A file name can't hold a colon or a
slash: note the true headline in the copy sheet.

**Measure the PDF. Don't trust the page you built.**

- `pdfinfo`: the page count is what you planned (a block one pixel too tall adds a blank page),
  every page is 810 points square, and the title is the guide's. With `-url` it lists the links.
- `pdffonts`: the fonts inside are the brand's, embedded. A system font in the list means a font
  file did not load. A variable font comes out as "Type 3": still real text, and fine.
- `pdftotext`: the text comes out as text, page by page. Read it: it is your spelling check.

**Make the page images from the PDF itself,** so they prove what the file holds:
`pdftoppm -png -r 96 out.pdf page` gives 1080 pixel pages. Use them for everything below.

## 5. Check the document

Look at every page at full size, then at 390 pixels wide, which is about what a phone shows.

- Each cover, alone and small, says what the reader gets and how many things are inside.
- The count on the cover matches the points inside. One point on each.
- Nothing is said twice: no page numbers, no second count, no pill echoing a headline, no arrow
  after the cover.
- With the logo covered, the middle pages are still worth saving.
- At 390 pixels wide every word reads, figures and footers included.
- Every fact points to a row of the sources sheet, with its qualifiers. Someone else's number
  names them and the year on the page.
- The product appears on the last page only, in the brand's own words.
- The last page gives one short address, and the link in the PDF opens that https page.
- The first three pages stand as a preview.
- Intro text 150 or fewer, headline 70 or fewer. Count them with a tool.
- The real logo and fonts, every word spelled right, no line ending on one short word.
- Nothing imitates the player or LinkedIn: no drawn buttons, reactions or "see more".
- No real person's face. No customer's name or logo unless the person asked for it.

Then have `google/gemini-4-argon` look, as someone in the buyer's job who has never heard of the brand. Give it one sheet of all the pages at 390 pixels each and one sheet of the three covers, and ask: what does the cover promise, does each page deliver one point, is anything unreadable or confusing, does it read as a useful guide or a sales brochure, would you save it, and which cover would you open? Treat what it says as a lead, not a verdict. If the endpoint is down, do the look yourself and say on delivery that the outside check was skipped.

Fix what fails, print and measure again.

## 6. Deliver

- **The three PDFs** and the page images in one folder, and a zip of the folder. `asset_upload`
  takes pictures, not PDFs or zips, so hand those over as files. Keep the HTML: a change of
  wording is then a one-minute rebuild.
- **One overview image:** the three covers in a row with what each tests, then the inside pages
  in reading order. Upload it with `asset_upload` so there is a link to share.
- **A mockup in the feed,** also uploaded. Build a feed page in HTML for a made-up professional
  network and place the document as it would run.
  - A page 402 pixels wide and 874 tall, rendered at a device scale of 3, inside a frame drawn
    to the real iPhone 18 Pro: body 71.9 by 150 mm, about 2.65 mm of black border, the Dynamic
    Island. Never an eyeballed rounded box.
  - The post: the brand's small mark and name with "Promoted" under it, the intro text, then the
    cover's page image at the full width of the card. Under it a strip with the headline and
    "Page 1 of 8", and the button if the campaign has one.
  - Draw nothing over the page itself: in a test, a counter drawn in a corner hid the logo.
  - Maybe a second picture: the same post on page three, to show an inside page in place.
  - Use the page images themselves, placed by code. Grey placeholder posts above and below.
    Never LinkedIn's name or logo, never a real person or another company. Say it is a drawing.
- **The copy,** ready to paste into Campaign Manager: intro text, headline and an ad name for
  each of the three, with character counts, and the button and landing page if there is one.
- **The sources sheet,** with a table of pages against source ids, for the brand's reviewer.
- **Set-up notes:** the objective it was built for, how many pages to open in a preview (usually
  three), that a lead form takes PDF only, and what each cover tests.
- **What it cost**, from `spend_get` with the job's budget tag.
- **To confirm before it runs:** numbers that may have aged since the article, anything of a
  third party's (figures, product names, menu paths), made-up examples, and licensed fonts.
- Offer more: the 4:5 version, a single image ad from the strongest page with
  `linkedin-image-ads`, or a second document from the next best article.

## Watch out for

- A brochure. If most pages are about the product, start again from a better source article.
- No invented statistics, quotes, customers, prices or awards. No fact without a row on the sheet.
- Advice that reads as legal, tax, medical or investment advice. Keep the article's own hedges,
  and put any wording the brand's site requires in the intro text.
- A number that belongs to one product or service is not proof for another.
- Too much on a page. If a page needs body type under 40 pixels, it is two pages.
- Template filler: counts, page numbers, pills and arrows that repeat what the page already says.
- A blank last page, a fallback font, a page of another size, a wrong title: measure the PDF.
