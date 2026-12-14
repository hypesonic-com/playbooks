---
name: display-banner-ads
description: "Make a set of static display banner ads for Google Display and other ad networks from a brand's website, one idea recomposed for every standard banner size, each file at its exact pixel size and under 150 KB. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Display banner ads"
  tags: "display, banner, google, gdn, static, image, programmatic"
  homepage: "https://www.hypesonic.com/playbooks/display-banner-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Display banner ads

Use this when someone wants banner ads: the image ads that sit on websites and in apps, bought
through Google Display or another ad network. It makes static banners only. For banners that move
(animated GIF or HTML5), there is a separate playbook: look for it with `playbook_search`, query
"animated banner". If it isn't there yet, say so and deliver static.

Work on your own as far as you can: ask only for what you can't find, then go. Picture each banner
where it will run: a small box beside an article, between two paragraphs, pinned to the bottom of a
phone. It gets a glance, so it has one job: say who it is from, what you get, and where to click.

Everything below is how strong sets were made. Treat it as what usually works, not as a script:
where it says "maybe" or "usually", use your judgment for this brand.

Three things make a banner set look like an agency made it:

- **One idea, recomposed for each shape.** A 320 by 50 strip and a 300 by 600 tower are not one
  layout at two scales. Each shape gets its own arrangement of the same few parts. Never stretch,
  squash or simply crop one banner into another size.
- **Type is typeset, not generated.** The headline, the button and the small print are set in HTML
  in the brand's own font files and rendered by a browser. Image models never draw them.
- **Every file passes the spec.** The exact pixel size, the right file type, under the weight limit,
  readable at real size. A banner that fails any of these is not delivered.

This playbook needs a shell with a browser (Chrome) to render the banners and a tool to compress
them. Without one, stop after the pictures are made and hand over the pictures and the copy.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask where the banners will run. The specs below are Google Display's, and most networks accept
  the same sizes. If they name another network or a publisher, follow its own spec page instead.
- Ask which page the banners click through to. The banner and that page should say the same thing.
- Defaults when nobody says otherwise: one idea, the core six sizes, three messages. 18 files.
- Agree a spending cap for the whole job, then quote before you spend: `run` takes `estimate: true`.
- Pass `playbook: "display-banner-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, what was spent.

## The specs

These are Google's rules for uploaded image ads. Check them against Google's own page, "Uploaded
display ads specifications", before a big job: they change.

- **File types:** JPG, PNG or GIF.
- **Weight:** 150 KB or less for each file.
- **Size:** the exact pixel size. Not double size, not close to it.

**The core six.** Make these unless asked otherwise.

| Size | Name | Shape |
|---|---|---|
| 300 x 250 | Inline rectangle | Rectangle |
| 300 x 600 | Half page | Tall |
| 160 x 600 | Wide skyscraper | Narrow tall |
| 728 x 90 | Leaderboard | Wide strip |
| 320 x 100 | Large mobile banner | Mobile strip |
| 320 x 50 | Mobile banner | Mobile strip |

**On request:** 336 x 280, 250 x 250, 200 x 200, 970 x 250, 970 x 90, 468 x 60, 120 x 600 and
300 x 50.

**What gets a banner rejected:** a blurry picture, or text too small or too soft to read.
Anything that looks like a system warning, an error message or part of the website. A button that
promises something the banner can't do, such as "play", "download" or "close". A banner that looks
like more than one ad.

## 1. Research the brand

- **The site.** Read the home, product, pricing and about pages. Write down what they sell and to
  whom, every claim and number with its qualifiers exactly as written, their offers, and how they
  talk. This list of claims is the only source of facts for your copy. If the site refuses a plain
  fetch, load it in a headless browser and read the page it renders.
- **Fonts.** Find the brand's real font files: the ones the client sent, or the files behind the
  site's font rules. A site declares more fonts than it uses, so check which the headlines and the
  body text use. Never use a look-alike without saying so. Fonts from a font service are licensed
  to the brand's own site: say so when you deliver.
- **Logo.** Take the real logo file. Use the full wordmark wherever it can be read, which is nearly
  everywhere, the 320 x 50 included, without any tagline too small to read. Fall back to the small
  mark only where the wordmark can't be read, and check first that it is not a real person's face.
- **Colours and product photos.** Take the real ones and upload the photos with `asset_upload`. A
  clean product photo on a plain background is the most useful thing you can find.
- **Their own banners.** `google/ad-library/search` lists a brand's public Google ads: pass the
  website as `domain` and set `format` to `image`. Each result carries a link to its picture and
  the dates it ran, so download the pictures and look at them on one sheet before paying for more.
  `google/ad-library/get` adds an ad's copy as text, where you need it. Note which messages and
  offers repeat, which ads have run longest, and any small print they carry and what brings it on
  (a pictured bank card, a rate, a study).
- **References.** Do the same for three to five other brands: competitors, and a few brands from
  any category known for good advertising. The library has no search by words, so when you have a
  name and no website, find the advertiser with `google/ad-library/advertisers`.
  - Keep the banners made by hand. Their pictures come at a banner size or exactly double it (600
    x 500 is a 300 x 250). Odd sizes are previews of text and shopping ads. A 300 x 600 with a
    logo tile, grey system type and a full-width "Learn more" or "Open" bar was assembled by
    Google from loose parts: those teach less.
  - Keep three to five that have run for months, and note the one thing worth taking from each:
    how the parts sit in a narrow strip, where the button goes, how little copy it uses.
  - A reference is for its structure. Its product, logo, people and words stay behind.

## 2. Write the idea as a kit of parts

Do this before any picture is generated. A banner is built from about five parts, and every size
uses the same ones:

1. **The logo.** In every size. Small and at an edge: there to be recognised, not to lead.
2. **The headline.** What the customer gets.
3. **The picture.** One clear subject. No busy scenes: at 300 pixels wide, detail turns to noise.
4. **The button.** Two or three words that say what the click does: "Get a quote", "Start free".
5. **A subline.** Optional, and only in the bigger sizes: one supporting fact or the offer's terms.

The headline and the button should be the two loudest things.

**The picture.** It has to say what kind of thing this brand sells, at a glance.

- A physical product: the product, or a person or animal with the product.
- Software or a service: the real screen, made from real screenshots, or the result the customer
  ends up with. Show one large card or one object, not a whole screen: its two or three words must
  still read when the card is 120 pixels wide. If you show an example of what the product makes,
  check it can't be mistaken for an ad for the example. A sample coffee ad reads as a coffee ad.
- If no picture says it clearly, type on the brand colour is better than a confusing picture.
- If the picture contains a screen or another ad, keep buttons and headlines out of it, so the
  banner never looks like two ads.

**Three messages.** The set comes in three versions that differ in one thing only: the message. The
picture, the layout and the button stay the same, so the person can test which message wins.

- Usually: one that states the benefit, one that leads with the offer, one that leads with proof (a
  number or a fact from the site).
- Name them A, B and C, and write down what each one is testing.
- **One message is one claim, in every size.** Don't say one thing in the large sizes and another
  in the strips.

**Write the 320 x 50 first.** It is the hardest size, and a message that works there works
everywhere.

- Aim for one headline of six words or fewer that fits the 320 x 50 on two lines at 14 pixels:
  about 22 characters a line beside the logo and the button. Then the same words run in every size.
- Only when it can't fit, write a short form for the 320 x 50 that keeps the noun that says what
  the product is and every qualifier.
- A claim's exact wording and its qualifiers come before the word count. If a claim can't be said
  truthfully in the 320 x 50, choose a different claim for that message, one that fits every size.
- Small print a claim needs must fit and be readable in every size. A study result with a footnote
  never fits a 320 x 50: use a fact that needs none.
- Break every headline into lines by hand, for each shape: a browser left to wrap strands words
  ("Start / for free."). Give all three messages the same number of lines in a size where you can,
  so the layout keeps its shape from one message to the next.

**Copy.** Clear beats clever.

- Could a stranger say what the brand offers after one second? If the line only works once you know
  the product, add the missing noun. "Save up to 30%" names no product; "Dog vitamins, save up to
  30%" does.
- Concrete over abstract. Use the customer's words. Avoid unlock, elevate, seamless, effortless.
- No em dashes.

Write out the kit: the three messages with their line breaks, the button, the picture in a line,
the colours. If anyone is there to look, show it and get a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. Ask for 1K resolution: a
banner is at most 728 pixels wide.

**Ask for a seamless plain backdrop in one named brand colour**, with its hex code, and say where
the empty part is as a fraction of the frame ("the left 50 percent is plain backdrop and nothing
else"). The type sits on that empty part, or on flat colour that has to meet it without a seam.

**Make the main picture once, then make a version for each shape.** The subject, the light and the
colour stay the same. The pose and the arrangement may change:

- **Rectangle** (300 x 250). Make this first and get it right. Ask for 5:4 or 1:1, the subject to
  one side, empty backdrop for the type.
- **Tall** (300 x 600). Ask for 9:16 with the subject in the lower 55 percent and the top empty.
- **Narrow tall** (160 x 600). With the logo, the type and the button in, the picture's slot is
  about 160 by 350, and a subject only twice as tall as it is wide leaves an empty band. Either
  the subject runs off the bottom edge, as a person from the chest up does (hold the product
  against the face so both fit in half the frame's width, then crop in closer), or it is an object
  about two and a half times as tall as it is wide, which usually means its own picture.
- **Wide strip** (728 x 90). The subject is only 90 pixels tall. Use a close crop of the main
  picture that is clearly meant, such as eyes to chin with the hand and the product, never a crop
  that just skims the top of a head. Or ask for a 21:9 made for the strip: the subject lying low,
  or rising from the bottom edge.
- **320 x 100.** A tight crop of the main picture beside the type. **320 x 50.** Usually type only.

Make each version as an edit of the main picture: give it as image 1, ask for "the same subject,
the same light, the same backdrop colour", describe the new framing, and end with "keep everything
else exactly the same."

**Which model makes what:**

- **People:** make the person with `higgsfield/soul-v2` (four takes, pick one, a specific styled
  outfit; a waist-up portrait is enough for a banner), then pose and place them with
  `google/nano-banana-3`.
- **Products:** give the real product photos as references and have the product drawn into the
  scene at its real size. `google/nano-banana-3` often keeps a simple product faithful while it
  poses the person. Use `openai/gpt-image-2.6/sunburst` when the label has fine detail.
- **Screens and printed objects:** `openai/gpt-image-2.6/sunburst`, with the real screenshots as
  references. Make every version for a shape with the model that made the main picture.
- For more on making people, products and screens look real, read `meta-static-ads` with
  `playbook_get`.

**Real objects, not invented ones.** Name the exact thing ("an iPhone 17 Pro") and pass a real
photo of anything that has to be right. Nothing is blank: receipts, bottles and boxes carry print,
so write the wording in the prompt and make the sums add up. Never a competitor's product. Where a
real name on a label would be a problem (food, drink, medicine, shops), invent the name.

**Joining the picture to the flat colour.** Backdrops drift between edits, and a picture of a
person often comes back darker than the hex you gave, shaded towards the corners.

- Where the shape allows, as in the rectangle and the tall size, let the picture fill the whole
  banner and set the type on its empty part. Then there is no join.
- Elsewhere, take the background colour from the picture, beside the edge that meets the flat
  colour, and fade that edge into it over a generous distance, so no line shows.
- Reuse crops of the main picture in the small sizes. A cut-out made on its own rarely matches.

**Look at every picture before you use it.** Hands, eyes and teeth. Garbled text. Invented logos.
A product that is not quite the real one. Then shrink it to banner size and look again. Allow two
retakes, then simplify the picture.

## 4. Lay out and render

Build one HTML page for each size, at exactly that size in CSS pixels, with the pictures as images,
the copy as text in the brand's font files, and the real logo file.

- **Rectangle.** Usually the type on one side and the picture on the other, the button under the
  type, the logo in a corner.
- **Tall and narrow tall.** From the top: logo, headline, subline, then the picture, with the button
  at the bottom, over the foot of the picture. When the picture is an object with detail all the
  way down (a receipt, a screen), put the button under the subline instead and let the object run
  off the bottom edge.
  - Fill the height. More than about 40 pixels of plain colour between two parts reads as a hole.
    Check the message with the least copy: that is where the band opens. Scale the picture and
    the type to close it, and split what is left evenly above and below the type.
- **Wide strip.** Left to right: logo, the headline on one or two lines, the picture, the button at
  the right end.
- **320 x 100.** Logo, headline and button on one side, the crop of the picture on the other.
- **320 x 50.** Logo, the headline on one or two lines, the button. Nothing else.

Rules for every size:

- Set the type size once for each banner size, to fit the longest of the three messages, and use
  it for all three.
- The button looks like a button: a filled shape in a colour that stands out from everything else.
  It doesn't touch the subject.
- Keep type at 11 pixels or larger, and the headline at 14 or larger. If the copy doesn't fit,
  cut words, not type size.
- Keep the logo and the type at least 6 pixels from the edges, more in the larger sizes.
- Add a 1 pixel border in a brand colour or a tint of it, unless the background is dark or strong
  enough to stand out on a white page.

**Render** each page with headless Chrome at a device scale of 1, so the file comes out at the exact
pixel size.

- Resize each picture to the pixel size it is shown at, with a Lanczos filter, before the page
  uses it. A browser's own shrinking is softer.
- This works, the 320 x 50 included: `chrome --headless=new --force-device-scale-factor=1
  --hide-scrollbars --window-size=W,H --screenshot=out.png page.html`. If a file comes out the wrong
  size, render in a larger window and crop to the top-left.
- Give each render its own fresh `--user-data-dir` and a time limit. A shared profile can hang.

**Compress** each file to 150 KB or less.

- A banner with a photograph: JPG at a quality of about 92, with colour subsampling off (4:4:4),
  which keeps type sharp on strong colours. Step the quality down only if a file is over.
- A banner that is only flat colour and type: PNG.

Name each file with the brand, the message and the size, such as `acme_a-benefit_300x250.jpg`.

## 5. Check every banner

Check every file, at its real size, on a screen. Not zoomed in.

- The pixel size is exact and the weight is 150 KB or less. Measure both with a tool.
- The logo, the headline and the button are in every size, every word readable and spelled right.
- A stranger can say who it is from and what they get, in one second.
- No empty band, and no subject skimmed by an edge. The 160 x 600 and the 728 x 90 are where
  this goes wrong.
- No signs of generation: waxy skin, extra fingers, warped text, melted logos.
- The real logo and the real fonts.
- Every claim is on the brand's site, with its qualifiers and any small print it needs.
- Each message makes the same claim in every size.
- Nothing from the rejection list above.
- The set looks like one family: the same colours, type, button and subject.

Then have `google/gemini-4-argon` look at the three hardest sizes of each message, the 320 x 50, the 160 x 600 and the 728 x 90, as an ordinary viewer: who is this from, what is it offering, and does anything look wrong? Put all nine on one numbered sheet at real size: one upload, one look. Treat what it says as a lead to check, not as a verdict. If the endpoint is down, do this look yourself on the same sheet and say so when you deliver.

Fix what fails. A size that can't be made to work is better left out and named than delivered weak.

## 6. Deliver

- **The files**, in a folder for each message, and one zip of everything. `asset_upload` takes
  pictures, not zips, so hand over the zip itself.
- **One image of the whole set** at real size, uploaded with `asset_upload` for a link to share.
- **A mockup in place**, also uploaded. Build a plain article page in HTML for a made-up site: the
  728 x 90 across the top, the 300 x 250 between two paragraphs, the 300 x 600 beside the text. Add
  the same site on a phone drawn in HTML (an iPhone 17 Pro, a 402 by 874 screen) with the 320 x 50
  pinned to the bottom. Screenshot both. Never a real publisher's name or logo, and never a
  model's redrawing of the page: it changes the type.
- **A table:** every file with its size, its message and its weight in KB. Then what each message
  is testing, in a line each, and what it cost, from `spend_get` with the job's budget tag.
- Any claims the brand should confirm before the banners run, any font that is licensed only to the
  brand's site, and any size you left out and why.
- Offer more: the other sizes, a second idea, the animated version if that playbook is there, or
  the loose parts for a responsive display ad (pictures with no text, the logo, short headlines).

## Watch out for

- No invented statistics, reviews, press quotes, prices, awards, customers or partnerships.
- No real people's faces, in the pictures or in the logo mark.
- Health, finance and other regulated products need the brand's own wording and any required small
  print, readable at real size.
