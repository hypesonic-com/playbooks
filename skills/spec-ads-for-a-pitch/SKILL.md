---
name: spec-ads-for-a-pitch
description: "Make unasked-for sample ads to win a new client. Study what a prospect brand runs now in the Meta Ad Library, name one gap, then make three spec ads (static, 4:5) with a short why for each, a one-page pitch sheet and a phone mockup. Use for spec work, a new business pitch or a cold pitch. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Spec ads for a pitch"
  tags: "spec-ads, pitch, new-business, agency, prospecting, meta, ad-library, static"
  homepage: "https://www.hypesonic.com/playbooks/spec-ads-for-a-pitch"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Spec ads for a pitch

Use this when an agency or a freelancer wants to win a brand that has not asked for anything:
"make spec ads for X", "we are pitching X", "show them what we would do". It studies the ads the
brand runs today, names one gap, and makes three ads that fill it, each with a short written why,
on a one-page sheet the person can send.

This is a strategy playbook: it decides what to make. The making follows the `meta-static-ads`
playbook, so read that one too with `playbook_get` before step 5.

Work on your own as far as you can: ask only for what you can't find, then go.

Three things make spec work win a meeting:

- **It is right about the brand.** Their real fonts, colours, logo, product and claims. The reader
  guards those every day. One wrong typeface or one claim they never made, and they stop reading.
- **It starts from something they can check.** "Your ads are boring" is taste. "Of the 56 ads we
  read, none mentions what the food is cooked in" is a fact they can verify in a minute.
- **It is honest about what it is.** Marked as unsolicited, with no real person in it and
  nothing the brand has not said itself.

This needs a shell with Chrome and ffmpeg. Without them, stop after step 4 and hand over the gap
and the three idea cards.

## Before you start

- You need the prospect's website. Ask once for the rest, and carry on if nobody answers: the
  agency's name and contact line for the sheet (otherwise leave a marked placeholder), which
  product or audience to pitch, and the country.
- Defaults: one prospect, three static ads at 4:5 that are three different ideas, a why for each,
  one pitch sheet and one phone mockup.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "spec-ads-for-a-pitch"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: the ads you read, each claim with its page and date, run ids, spend.

## What spec work must carry

Each of these protects the person who sends the work.

- **A clear mark on everything that leaves the folder:** "Spec concept", that it was not made,
  approved or run by the brand, who made it, and the month. A finished ad in a brand's real logo
  and fonts, with no mark, can be passed around as the brand's own. Spec work must never be that.
- **The mark sits outside the ad,** in a strip under it, so the ad is seen as it would run.
  Keep the unmarked masters in their own folder and send them only if the brand asks.
- **Nothing the brand has not claimed.** Every fact, number and offer comes from the brand's own
  pages, with its qualifiers. You don't know their legal sign-off, so you never round, combine or
  strengthen a claim. No invented reviews, prices, ratings, awards or customers.
- **No real person.** Not the founder, staff, a customer from their posts, or anyone from their
  ads, and no look-alike. People in your ads are generated.
- **Their name and logo only as needed to show the ad.** Never "acme x agency".
- **Their fonts stay on your machine.** Font files are licensed to the brand. Deliver pictures and
  a PDF, never the font files.
- **It is sent, not published and not run.** If the person posts it, the mark stays on.

## 1. Learn the brand

- **The site.** Read the home page and the pages for what you will advertise. Write down every
  claim and number with its qualifiers exactly as written, every offer live today, and how the
  brand talks. This list, with a page and a date for each line, is your only source of facts.
- **If the site refuses a plain fetch,** load it in headless Chrome and read the rendered page.
  If it answers with a bot check, do not try to get around it. Use the brand's other public
  pages: its app store listing, its help centre, and the words of its own live ads from step 2.
  Say on the sheet which pages the claims came from. If you can't reach the font files either,
  ask the person for them. Don't send spec work in a stand-in typeface without saying so.
- **Fonts, logo, colours.** Take the real ones: the font files behind the site's font rules, the
  logo as a vector file, the colours from the stylesheet. A site declares more fonts than it
  uses. Step 2 shows which ones its ads use, and how.
- **A typeface in their ads that the site doesn't serve.** Don't fake it with a look-alike. Use a
  face from the site that their ads also use, and say so on delivery.
- **Product photos and screens.** Save the brand's own photos of what you will show, and upload
  them with `asset_upload`. They are references so the product comes out right, never the
  finished picture: the pitch shows what you can make.

## 2. Study what it runs now

Read each endpoint's schema with `endpoint_get` before its first run.

**Find the advertiser.** `meta/ad-library/advertisers` takes a name and returns matching pages,
each with a category, an Instagram handle, followers and an `advertiser_id`. Many pages share a
name: take the one in the right category with the most followers, and check its handle against
the brand's site.

**List its ads.** `meta/ad-library/search` with that `advertiser_id` and `country`. Run it twice:
once as it is, which puts the most-seen ads first (no numbers are given), and once with
`sort: "newest"`. Together they show what the brand pushes hardest and what it launched last.

- For each ad you get `id`, `started`, `days_running`, `format`, `versions`, `headline`, `body`,
  `cta`, `link` and `preview`. `total` is how many ads match. The library shows no spend and no
  results.
- The first page holds up to 30 ads and later pages 10, each page a lookup. In testing the two
  first pages (about 60 ads) showed every message of brands running 150 to 250 ads, because most
  ads are one message copied into many ad sets. Read further pages only while they add new
  messages.
- A full page is about 45,000 characters, a third of it preview links. Keep the previews on the
  most-seen read: those are the ads you will look at. Pass `previews: false` on the `newest` read
  and on further pages, which you read for their messages. If a message turns up only there, run
  that page again with previews, with a `limit` if the ad is near the top. Copy what you need
  into your note.
- `preview` is one picture, or one frame of a video. It expires: download every preview at once.
- `format` is `image`, `video`, `carousel`, `dco` or `dpa`. A `dco` ad holds several versions that
  Meta mixes, and they can be videos even when the preview looks like a still. A `dpa` ad is
  filled from a product feed: nobody designed it.

**Split the brand if it talks to two audiences,** such as customers and sellers. Tell them
apart by `link`. Pitch one side: the one the person named, or the one with the fewest ideas in
it, and say which. To read one side alone, add `contains` with a word only its ads use: the
search keeps the ads whose copy or headline has it and returns a `skipped` count for the rest. A
page can come back short or empty while `next_cursor` leads to more.

**Group by message, then make a contact sheet.** Ads with the same headline and body are one
message. Put one preview for each message into one image, oldest first, labelled with its start
date, format and number of copies. Look at it: this sheet is the evidence for the gap.

**Look inside the videos before you say what is missing.** A preview is one frame. In testing,
a 15-second video ran through five kinds of class, and another listed every ingredient by name:
both would have been called gaps from their previews. For each video message,
`meta/ad-library/get` saves the file as an asset. Download it and have ffmpeg cut ten evenly
spaced frames, scaled small, into one row (its `fps`, `scale` and `tile` filters). Read the
strips, end cards included: an offer's terms are often only there. If the brand also posts its
videos on YouTube, `youtube/transcripts/by-post` takes a video's url as `post` and returns its
captions with their times, a quick read of what is said. Captions are often machine-typed and
hold nothing that is only shown on screen, so the frames stay the main check.

**Count what you see,** as numbers: how many distinct messages and what each leads with; still or
video; how many share one look; which offers run; which message has run longest; and what the
site says that no ad says. For the longest, read `days_running`. The oldest ads can sit on a page
you did not read: one more search with `min_days_running: 90` and `previews: false` returns only
the ads live now that started 90 days ago or more.

**Go further only where it pays.** `instagram/posts/by-account` lists the brand's posts with
plays and likes: one far above the account's usual, on a subject no ad covers, is a strong lead.
For proof from the category, look up one competitor and list its ads with
`min_days_running: 90`: only those running 90 days or more come back.

## 3. Name one gap

One gap, in two or three sentences and 60 words or fewer, with its count. Three ads that answer
one observation read as a point of view. Three ads on three observations read as complaints.

Gaps come in familiar kinds:

- **A claim left on the site.** The brand's strongest fact is on its about page and in no ad.
- **A reason missing.** Every ad shows the product or the offer. None says why to believe it.
- **A question nobody answers:** "what is the catch?", "what is in it?", "what if I don't use it?"
- **An audience, an occasion or a format left out.** All video and no stills, say.
- **One look.** Every ad is the same picture and type treatment.

Rules for the gap:

- It is true of what you read, and you say how much that was: "of the 60 ads we read on 3
  December, the 30 shown most and the 30 newest". Write "we saw none", never "you never": you did
  not read everything and can't see stopped ads.
- Three different ads can answer it, with facts the brand already states on its own pages.
- It starts with what the ads do well, in a sentence with a number in it. Someone on their team
  made those ads, maybe the reader. Write "we noticed", not "you are missing".
- It builds on their longest-running ad instead of attacking it. That ad is probably earning
  its keep: "here are three more of that kind" pitches well.

## 4. Decide the three ideas

**Three ideas, three kinds of answer.** Each ad fills the same gap a different way, so a reader
who dislikes one still has two. Vary what the ad leads with and its format together: a proof, a
moment in the buyer's day, the product's own screen, a native format such as a list or a note.
Two ads that make the same argument are one idea.

**Write an idea card for each:**

1. **Name:** two or three words, for the sheet. A, B and C.
2. **The claim:** one line from your list in step 1, word for word, with its page.
3. **The headline:** benefit first, in the brand's voice, eight words or fewer. It may shorten the
   claim. It may not strengthen it: "all our vegetables" must not become "everything".
4. **The picture,** in a line, with where the type goes as fractions of the frame.
5. **The three why lines** from step 6. If you can't write the third one honestly, drop the idea.

**Offers.** Use an offer only if it is live in the brand's own ads or on its site today, in its
words and with its terms. Check the terms against the picture: a trial "limited to select gyms"
can't sit on an ad that shows a massage. If you can't see the terms, leave the offer off and say
so.

**Two tests before you generate.** Picture each ad dropped into the contact sheet from step 2.
Does it belong: the same fonts used the same way, the same colours, the same kind of photography?
And does it stand out? If it could be mistaken for an ad already there, the idea is not new.

If anyone is there to look, show the gap and the three cards and get a yes before you generate.

## 5. Make the ads

Make each one the way `meta-static-ads` steps 3 and 4 describe. Read it with `playbook_get`. The
short version:

- People come from `higgsfield/soul-v2` (four takes, pick one, a specific styled outfit), then
  are posed and placed with `google/nano-banana-3`.
- The product is drawn into the scene from the brand's real photos, passed as references.
  `google/nano-banana-3` does food and objects well. Use `openai/gpt-image-2.6/sunburst` for a
  label, a pack or an app screen.
- Real objects, not invented ones: name the exact thing ("an iPhone 17 Pro"). Nothing is blank.
- All copy is typeset in HTML in the brand's own font files and rendered by headless Chrome.

What is different here:

- **Size.** Meta's Ads Guide (image ad, Facebook Feed) recommends 4:5 at 1440 by 1800 pixels, JPG
  or PNG, with a headline of about 27 characters and primary text of 50 to 150 around the ad.
  Re-check that page before a big job. Ask the image models for 4:5 at 2K. If `meta-static-ads`
  gives a smaller size, use this one.
- **The look comes from the brand.** Describe its own photography in the prompt (the surface,
  the light, the angle) and pass its photos as references. A layout the brand has never used
  comes from outside the category, under the rule in `meta-static-ads`: structure, never
  identity. Never copy a competitor's layout into a pitch.
- **An app screen comes from the brand's real screenshots,** passed as references, with the
  content changed in the prompt. Real screenshots carry other businesses' names, ratings and
  prices. Replace them with an invented business, and leave ratings and prices off.
- **Set the type the way their ads set it.** Same case, same weight, same place for the logo. At
  1440 wide a headline usually sits between 100 and 120 pixels and a support line or a footnote
  at 36 or more. Break lines by hand and use one headline size across the three.
- **Leave room for the type.** Say where the empty area is as a fraction of the frame. After the
  first render, look for anything that pokes into the type (a spout, a lamp) and move the type.
- **Qualifiers travel with the claim.** A footnote or a condition goes right under the
  headline. If it does not fit, choose another claim.
- **One picture for each idea,** with up to two retakes. To move a subject, generate again with
  positions stated: an edit often returns the same picture.
- Render each page with headless Chrome at a window of 1440 by 1800 and
  `--force-device-scale-factor=1`, with a fresh `--user-data-dir` each time.

**Then make the marked copies.** Under each ad, add a strip 100 pixels high in plain grey and a
system font, not the brand's: "SPEC CONCEPT. Not made, approved or run by acme. Made by (agency),
(month and year)." The marked file is 1440 by 1900 with "SPEC" in its name. These get sent.

Also write the text around each ad: one primary text with the point in the first 125 characters,
a headline of about 27 characters, and the button the brand's own ads use.

## 6. Write the why

Three lines for each ad, 25 words or fewer each. The reader will quote these to a boss.

- **Runs now:** what the brand runs today that is nearest to this, with a date or a count. If a
  video of theirs already touches the idea, say so here.
- **Does differently:** the one thing this ad changes.
- **Why it should work:** a reason from evidence you can point to:
  - the brand's own longest-running ad leans this way, so this extends what earns its keep
  - the claim is one the brand leads with on its own pages, so it believes in it already
  - a kind of ad has run 90 days or more for others in the category (give the days only)
  - a plain reading of the buyer: the doubt a newcomer has, the moment the product is used

Write "should", not "will". Never a predicted lift, a benchmark you did not measure, or a figure
from memory.

## 7. Build the pitch sheet

One page, landscape: US Letter (11 by 8.5 inches) for a US prospect, A4 elsewhere. Build it in
HTML at 1056 by 816 pixels in a neutral system font, with the brand's fonts only inside the ads.

- **A header:** "Three ideas for acme", the agency and month, and a visible tag: "SPEC CONCEPTS.
  Unsolicited. Not made, approved or run by acme."
- **A left column, a quarter of the page:** "What we noticed" (what the ads do well, then the gap
  in bold), "Running now" (six small previews with their start dates), and a line saying how
  many ads you read, when, and what you can't see.
- **Three columns,** one for each ad: the clean ad, its name, the three why lines, and the text
  around the ad in small type.
- **A footer:** the pages the claims came from and the date, "prepared without access to acme's
  brief, results or brand guidelines", that the name, logo and typefaces are the brand's, and
  the contact line.

For "Running now", choose previews with no person's face in them. Where an ad you need shows a
person, show a plain tile with the ad's own words, its format and its date instead.

Keep body text at 9 points or more. Shrink each picture to twice its shown size first, so the
PDF stays under 1 MB. Render it twice: a PDF with `--print-to-pdf=sheet.pdf
--no-pdf-header-footer` and the page rule `@page { size: 11in 8.5in; margin: 0 }`, and a PNG at
`--force-device-scale-factor=3`. Check the PDF is one page.

## 8. Make the mockup

Show the three ads in a phone feed, on an iPhone 17 Pro. Build a plain feed post in HTML (the
brand's own icon and name, "Sponsored", the ad, the button, the primary text) inside a drawn
phone frame, and screenshot it, so the type stays true. No app's name or logo, and nobody else's
posts. Put a spec line under the phones: without it, this looks like a screenshot of a live ad.

## 9. Check everything

Look at each ad at full size, then at phone size in the mockup. Then the sheet.

- Every claim is on the brand's pages today, word for word or shortened without getting stronger,
  with its qualifiers. Every offer is live and its terms fit the picture. Tick each one.
- The gap and every "runs now" line are true of what you read, videos included. Nothing blames
  anyone. No why line promises a result.
- The real logo and fonts, used the brand's way. Every word spelled right, and the brand's name
  written the way the brand writes it, capitals included.
- The three ads are three ideas, and each belongs on the brand's contact sheet and stands out.
- No real person, no look-alike, no other brand's name or logo anywhere: props, screens and the
  previews on the sheet included.
- The product is the brand's real one: the right dish, the right pack, the right screen.
- No signs of generation: waxy skin, extra fingers, warped text, food that is not quite food.
- The mark is on every marked ad, the mockup and the sheet. Clean ads are 1440 by 1800, marked
  ads 1440 by 1900, and the PDF is one page.

Then put a strip of the brand's current ads and your three clean ads in one image, and give it to
`google/gemini-4-argon`. Ask as an ordinary viewer: what is each new ad selling, do the three look
like the same company as the strip, are they three ideas or one, and does anything look wrong,
fake or hard to read? Treat the answer as a lead to check, not a verdict. If it fails, try
`google/gemini-4-neon`. If both fail, say on delivery that no second viewer looked.

Fix what fails, with up to two retakes of a picture. Two strong ads and an honest note beat
three with a weak one.

## 10. Deliver

- **The pitch sheet** as a PDF and a PNG, **the three marked ads** and **the mockup.** Upload the
  pictures with `asset_upload` for links to share. It takes pictures, not PDFs or zips, so hand
  over the folder as well.
- **The clean masters,** in their own folder, held back until the brand asks.
- **A covering note,** five lines or fewer, to paste into an email: what you noticed, that three
  ideas are attached, that they are spec and free to ignore.
- **The claims list:** each claim used, its page, the date read. Flag any that came from a page
  other than the site, any offer you left off, and anything the brand should confirm.
- **How much you read** (ads, date, videos watched) and **what it cost,** from `spend_get`.
- Say plainly: the fonts and logo are the brand's and were used only to show the idea, and
  nothing here should be published or run without the brand's say-so.
- Offer more: the three as 9:16, one idea as a video (see `meta-video-ads`), a second prospect.

## Watch out for

- A spec ad without its mark is a fake ad. Check the mark last, on every file.
- A preview frame is not the ad. Watch the videos before you write "none".
- Regulated products (supplements, health, finance, alcohol): only the exact words on the
  brand's site, with its small print.
- Don't criticise the brand's current agency or team.
- Don't name or show a competitor in an ad or on the sheet.
- No advertiser found is usually the wrong form of the name. A brand that truly runs no ads is
  its own gap: say so, and study its organic posts instead.
- For plain clothes and props, say "plain, no logo, no lettering", or the model adds its own.
