---
name: instagram-carousel-ads
description: "Make a swipeable carousel ad for Instagram and Facebook feed from a brand's website: a multi-card image ad where card one stops the scroll and the cards flow into each other, built as one wide canvas cut into 4:5 cards, with three opening cards to test. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Instagram carousel ads"
  tags: "meta, instagram, facebook, carousel, static, image, swipe"
  homepage: "https://www.hypesonic.com/playbooks/instagram-carousel-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Instagram carousel ads

Use this when someone wants a carousel ad: one ad made of several cards that people swipe through,
in the Instagram or Facebook feed. It makes carousels of still images. For a carousel with video
cards, make the clips with the `meta-video-ads` playbook (read it with `playbook_get`) and note that
Meta's rules for the ratio change: see the specs below.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the ad in a
feed on a phone: card one, and at its right edge a slice of card two. Most people never swipe, so
card one has to work as an ad by itself. Those who do swipe should get something on every card.

Everything below is how strong carousels were made. Treat it as what usually works, not as a
script: where it says "maybe" or "usually", use your judgment for this brand.

Three things make a carousel look like an agency made it:

- **Card one earns the swipe.** It stops the thumb, says who it is from and what you get, and
  leaves something open: a count, a question, or a picture that carries on past its right edge.
- **It is one piece, cut into cards.** The cards are designed side by side on one wide canvas, so
  a picture, a line or an object runs across the gap from one card into the next. Then the canvas
  is cut. Cards designed one at a time look like five separate ads.
- **Type is typeset, not generated.** Every headline and legal line is set in HTML in the brand's
  own font files and rendered by a browser.

This playbook needs a shell with a browser (Chrome) to render the canvas and a tool to cut it
(Python with Pillow works). Without one, stop after the pictures are made and hand over the pictures
and the copy.

The still-image craft is the same as in `meta-static-ads`. This playbook gives the short version
and everything specific to carousels. Read that one with `playbook_get` for more on making people,
products and screens look real.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask where it will run, if the person knows: Instagram feed only, or Facebook feed too. Facebook
  feed shows carousels square, which changes where type can sit.
- Ask which page the cards click through to. Every card can have its own link. A carousel for one
  product usually sends every card to that product's page.
- Defaults when nobody says otherwise: one carousel of five cards at 4:5 (1080 x 1350 each), in
  three versions that differ only in card one, plus the text that goes around it.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`.
- Pass `playbook: "instagram-carousel-ads"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

These are Meta's own numbers, read on 3 December 2026 from the Meta Ads Guide (search for "Meta Ads
Guide", choose Carousel, then the placement: Instagram Feed or Facebook Feed). Check them there
before a big job: they change.

| | Instagram feed | Facebook feed |
|---|---|---|
| Cards | 2 to 10 | 2 to 10 |
| Image file | JPG or PNG, 30 MB or less | JPG or PNG, 30 MB or less |
| Ratio | 4:5 when every card is an image | 1:1 |
| Size | At least 1080 x 1080 | At least 1080 x 1080 |
| Ratio tolerance | 1% | 3% |
| Primary text | 125 characters | 80 characters |
| Headline, per card | not listed | 20 characters |
| Description, per card | not listed | 18 characters |
| Link | Required | Required |

What these mean in practice:

- **Every card is the same size.** The ratio is set for the whole carousel, not for each card, and
  the tolerance is tiny. Make each card exactly 1080 x 1350 for 4:5, or 1080 x 1080 for 1:1.
- **A carousel with any video card is 1:1 on Instagram feed.** 4:5 is for carousels of images only.
- **Facebook feed is 1:1.** A 4:5 card may be cropped to its middle square there. So keep everything
  that matters inside the middle 1080 x 1080 of each card, and deliver the square crops as well.
  One of Meta's help pages ("Best practices for carousel ads") still says 4:5 is only for catalogue
  carousels. If Ads Manager won't take the 4:5 cards, the square set is the fallback.
- **The text lengths are what shows in full, not hard limits.** Longer text is cut short. The
  primary text appears once for the whole ad. Each card has its own headline under its picture,
  and maybe a description.
- **The button** comes from Meta's list and depends on the campaign objective. The common ones:
  Shop now, Learn more, Sign up, Subscribe, Order now, Book now, Get quote, Download, Contact us.

Things Meta may do to a carousel on its own, from its help pages. Design for them:

- **Instagram may start on a different card**, the one it expects a person to like most. The order
  stays the same. So every card must make sense if it is the first one seen.
- **Ads Manager can reorder the cards**: "Automatically show the best performing cards first". This
  breaks a carousel whose cards flow into each other. Tell the person to switch it off at upload.
- Ads Manager can also add a last card with the Page's profile picture, show the cards as a video,
  or add music. All optional; a flowing carousel is usually better without them.

## 1. Research the brand

- **The site.** Read the home, product, pricing and about pages. Write down what they sell and to
  whom, every claim and number with its qualifiers exactly as written, their offers, and how they
  talk. This list of claims is the only source of facts for your copy. If the site refuses a plain
  fetch, load it in a headless browser and read the page it renders.
- **Fonts, logo, colours, product photos.** Take the real ones: the font files behind the site's
  font rules (check which the headlines actually use), the real logo file, the real colours, and
  clean product photos, uploaded with `asset_upload`. Fonts from a font service are licensed to the
  brand's own site: say so when you deliver. Check a small logo mark is not a real person's face.
- **Their own carousels.** Find the brand with `meta/ad-library/advertisers` (several pages can
  share a name: check the category and the follower counts), then list its ads with
  `meta/ad-library/search`, passing the id as `advertiser_id` and `media_type: "image"`. Note which
  messages and offers repeat and which ads have run longest.
- **Carousels to learn from.** The search has no filter for carousels, so find them this way:
  - Each ad in the results has a `format` and a `versions` count. `carousel` is a carousel someone
    built by hand, and `versions` is its number of cards. These are the ones to study. `dco` is an
    ad Meta mixes from loose parts; now and then it is a carousel too. `dpa` is a row of products
    pulled from a catalogue, which teaches little.
  - Search by words, since carousel copy often tells people to swipe: `query: "swipe"` plus a word
    for the category, such as "swipe skincare" or "swipe dog", with `media_type: "image"` and the
    country. Also look through three to five competitors and admired brands by `advertiser_id`.
  - Open the good ones with `meta/ad-library/get`. It returns every card's picture, headline and
    link, and saves up to ten card images as assets.
  - Paste each carousel's cards side by side into one image and look at it: that is the only way
    to see how it flows. Note how card one opens, what carries across the joins, and what the last
    card asks for.
- Keep three to five references and write down the one thing worth taking from each. A reference
  is for its structure. Its product, logo, people and words stay behind.
- If a few lookups turn up nothing good, go on without. Don't stall here.

## 2. Plan the carousel

Do this before any picture is generated. Changing the plan here costs nothing.

**Pick the kind.** There are four that work, and the first is the default.

- **One flowing piece.** One product or one story, told across the cards, with a thread that runs
  through all of them. Best for a single product with several things to say, and the strongest at
  stopping the scroll. This is what the rest of this playbook describes.
- **One product per card.** For a range: each card is one product with its name and one benefit,
  and links to its own page. Keep one backdrop, one camera height and one type layout, so the cards
  read as a shelf. The first card still needs a hook: the range's promise, not just product one.
- **Steps.** For anything with a process: card one is the promise, each later card is one numbered
  step, the last is the result and the button. A line or a path that links the steps is the thread.
- **Before and after.** Two states on neighbouring cards, with the join as the dividing line. Good
  for cleaning, repairs and makeovers of rooms and things. For health, weight or skin, read Meta's
  Advertising Standards first: they have rules on before and after pictures. Never invent a result.

**Give each card a job.**

- **Card one, the hook.** It has two jobs. It works alone as an ad: the brand, what you get, in a
  second. And it opens something the next cards close: a number ("3 reasons"), a question, a
  sentence that isn't finished, or an object the right edge cuts through. A thing that carries on
  past the edge invites the swipe better than an arrow does. A small "Swipe" cue is fine as well.
  A question or a tease still has to name the product: put a short line under it that does. "Where
  does this trail lead?" by itself left a viewer unable to say what was for sale.
- **The middle cards, one point each.** One claim from the site, in six words or fewer, with maybe
  one line under it. If two cards make the same point, drop one. Three strong cards beat five thin
  ones: you may use fewer than five.
- **The last card, the ask.** The product shown clearly, the offer if there is one, and what to do.
  The thread ends here, and ends on purpose: the line arrives at the product, the trail reaches the
  jar. Let a good piece of it show on this card, a fifth of the width or more. A small leftover
  tip at the left edge reads as a stray mark.
- **Any card may be seen first.** Instagram may open on a later card. So each card, with its
  neighbours covered, should still say what the product is. Put the logo on card one and on the
  last card, and name the product in words on every card where the picture doesn't show it.

**Choose the thread.** This is what "the cards flow into each other" means: something visible that
continues across the gap, so the edge of each card points to the next. Pick one or two:

- **A panorama.** One wide picture behind several cards or all of them: a landscape, a table top, a
  long smear of the product, a trail of things. Each card shows its own part.
- **An object on the join.** A product, a hand or a prop placed so the join passes through it.
- **A graphic thread.** A line, a band, a path or an arrow in a brand colour that runs through
  every card. The plain way, and good for software and services.
- **A sentence that carries on.** A line that ends in "..." on one card and picks up on the next.

Rules for the joins:

- What crosses a join crosses on purpose. At least a quarter of the object on each side. A sliver a
  few pixels wide looks like a mistake. Small things, such as the pieces of a trail, either sit
  clear of a join by 50 pixels or more, or are cut about in half by it.
- Never put a face, a logo, the product's label or a word on a join. A cut face is unpleasant, and
  a cut word can't be read when a card is seen alone.
- Keep all type and logos at least 80 pixels from each join, which is each card's left and right
  edge, and at least 160 pixels from the top and bottom. The first keeps type whole. The second
  keeps it inside the middle square, so a 1:1 crop loses nothing, and clear of the small counter
  the app draws over a top corner.

**Three versions.** The carousel comes in three versions that differ in card one only, because the
opening card decides whether anyone sees the rest.

- Usually: one that leads with the benefit, one that opens a question or a count, one that leads
  with the offer or a proof (a number or a fact from the site). If one says "3 reasons", the
  middle cards must be exactly three, and still read well behind the other two openings.
- You may change card one's line, its picture, or both. But whatever crosses from card one into
  card two stays exactly where it is, so cards two to five are the same files in every version.
- Name them A, B and C, and write down what each one is testing.

**The text around the ad.** Write it now, to Meta's lengths:

- **Primary text**, one for all three versions. The point in the first 80 characters, 125 at most.
  It must make sense whichever card is showing.
- **A headline for each card**, 20 characters or fewer if the ad may run on Facebook feed. It names
  the card's point: "Looks like skin", "Vegan and oil-free". Meta cuts longer ones short.
- **A description**, optional, 18 characters or fewer. Usually the offer or nothing.
- **The button**, from Meta's list.

**Copy.** Clear beats clever. Could a stranger say what the brand offers after one second with
card one? If the line only works once you know the product, add the missing noun. Use the
customer's words, not unlock, elevate, seamless or effortless. No em dashes.

Write the plan as a table with a row for each card: its job, the line on the card, the picture, what
crosses its right edge, and its headline field. Add the three versions of card one. If anyone is
there to look, show it and get a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run.

**The canvas.** Five 4:5 cards side by side are 5400 x 1350 pixels, four times as wide as tall.
Each card is a 1080 pixel column, and the joins are at 1080, 2160, 3240 and 4320. No image model
makes a picture that wide: the widest ratio is 21:9. So you cut a band out of a 21:9 picture.

- **All five cards from one picture.** Ask for 21:9 at 4K. A band four times as wide as tall is
  only the middle 59% of that picture's height, so everything has to sit inside a band that shallow.
  - `google/nano-banana-3` returns 6122 x 2624 at 21:9 and 4K: enough for five cards with no
    enlarging. Use it when the product is simple.
  - `openai/gpt-image-2.6/sunburst` returns 3840 x 1632: enough for three cards as it is, and for
    five when enlarged about 1.4 times, which still looks sharp at phone size. Use it when a label
    has small print and the other model gets it wrong.
- **Fewer cards from one picture.** Three cards (3240 x 1350) fit a 21:9 picture with a small
  trim. Two cards (2160 x 1350) fit a 16:9 with the sides trimmed.
- Or leave some cards as flat colour with a graphic thread. A carousel doesn't need a photograph
  behind every card.

**Describe the picture column by column.** This is what made the panoramas work. Tell the model
the picture will be cut into five equal columns, then say what is in each one:

> The picture will be cut into five equal columns, so compose it column by column, from left to
> right. Column 1 (the left fifth): the head of a scruffy tan dog comes in from the left edge, nose
> to the floor. The tip of the nose is two thirds of the way across this column. Just in front of
> it, still inside this column, the first chew of a trail. Columns 2, 3 and 4: only the trail of
> chews along the floor, four in each column. Nothing else. Column 5 (the right fifth): the trail
> ends at the jar from image 1, standing in the middle of this column, about half as wide as the
> column. Everything sits in the lower half of the picture. The upper half is empty backdrop.

- **Ask for a seamless plain backdrop in one named brand colour**, with its hex code, and "no
  visible horizon line". Type then sits on something calm, on every card.
- **Say where the empty space is.** Type needs the top 40% of each card, or a clear side.
- **Models draw things bigger than you ask.** Say sizes against the picture ("the standing bottle
  is no taller than one third of the picture's height") and expect to retake once. Nothing may be
  taller than the band, and for the square crop the tallest thing must fit in 1080 of the 1350
  pixels. One tall object, such as a bottle standing up, sets the scale of everything else.

**Which model makes what:**

- **People:** make the person with `higgsfield/soul-v2` (ask for four takes and pick one), then pose
  and place them with `google/nano-banana-3`. Dress them in a specific, styled outfit.
- **Products:** give the real product photos as references and have the product drawn into the
  scene at its real size and in the scene's light. Never paste a flat packshot onto a scene.
- **Fixing one fault:** give the picture back to the model that made it as image 1 and ask for
  that one change: "Fix only that. Keep everything else exactly the same: the objects, their
  positions and sizes, the backdrop, the framing." This mended a hard edge halfway along a smear
  of foundation and moved nothing else.
- **Real objects, not invented ones.** Name the exact thing ("an iPhone 17 Pro"). Nothing is blank:
  jars, boxes and bags carry print, so pass a photo of the real thing or write its wording.

**Cut the band, then draw the joins on it.** This costs nothing and decides whether the joins work.

- The band does not have to be the whole width or the exact middle. Trim a few percent off the
  left or the right, and move it up or down, until every join falls somewhere good. If you keep
  the picture from a (left) to b (right), as fractions of its width, join k falls at
  a + k x (b - a) / 5, and the band is (b - a) / 4 of the width tall.
- Scale the band to 5400 x 1350 with a Lanczos filter, draw a thin line at each join and a box for
  each card's safe area, and look. Check each join against the rules above: no face, label or
  word; no sliver; small things halved or clear.
- Check the square: draw the middle 1080 of the height and see that nothing important is outside.
- If no trim makes the joins work, retake the picture with the columns described more exactly.

**Look at every picture.** Hands, eyes and teeth. Garbled text. Logos the model invented. A product
that is not quite the real one. A sudden change of texture or colour partway along. Allow two
retakes; if it still fails, simplify the picture.

## 4. Lay out, render and cut

Build **one HTML page for the whole canvas**, 5400 x 1350 CSS pixels for five cards. Never build
the cards as separate pages when anything crosses a join: they will not line up.

- Put the pictures and any graphic thread on the canvas first, across the joins.
- Then add one box for each card, 1080 wide, at 0, 1080, 2160 and so on. Each card's copy and logo
  go inside its box, inside the safe area: 80 pixels in from the left and right, 160 from the top
  and bottom.
- Set the type large. A card is about 375 points wide on a phone, so 34 pixels is only 12 points:
  headlines of 90 pixels or more, supporting lines 44 or more, labels 34 or more, small print 30.
- One type layout for the middle cards: the same position, the same sizes. The sameness is part of
  what makes it one piece. Card one and the last card may differ, to make room for the picture:
  set the type against the clear side, right-aligned if the subject is on the left.
- Set card one's type to fit the longest of the three versions, then use that size for all three.
- Balance short supporting lines so no single word is left alone on a line (`text-wrap: balance`).
- If a claim needs small print, it goes on the same card as the claim.

**Render** the page once for each version with headless Chrome at a device scale of 1:
`chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars --window-size=5400,1350
--screenshot=canvas.png page.html`. A window that wide works. Give each render a fresh
`--user-data-dir` and a time limit, and check the file is exactly 5400 x 1350. The band you cut in
step 3 is already at its shown size; resize any other picture to its shown size before the page
uses it.

**The versions.** Keep one page and switch only card one's box between A, B and C, with a class or
a setting in the address. Everything else on the canvas stays untouched.

**Cut** each canvas into cards with a tool, not by eye: card n is the box from (n - 1) x 1080 to
n x 1080, full height. Because every card comes from one render, the joins match to the pixel.

- Save photographs as JPG at a quality of about 92 with colour subsampling off (4:4:4). Save flat
  colour and type as PNG.
- Name the files so they sort in order, 01 to 05, in a folder for each version.
- Also save the middle square of each card (the box from 135 to 1215 down) in a folder named
  square, for Facebook feed.
- Make an **overview** for each version: its cards in a row with a narrow gap between them. This is
  how you and the person judge the flow.

## 5. Check the carousel

Measure first, with a tool:

- Every card is exactly 1080 x 1350, a JPG or PNG, far under 30 MB.
- Cards two to five are identical, pixel for pixel, in all three versions.
- The column of pixels at card one's right edge is the same in all three versions. If it is, the
  join into card two holds whichever opening is used.
- The primary text is 125 characters or fewer, each headline 20 or fewer, a description 18 or fewer.

Then look, at phone size and at full size:

- **Card one alone.** Cover the rest. Does it stop you? Can a stranger say who it is from and what
  they get? Is there a reason to swipe?
- **The joins.** Put the cards edge to edge. Nothing jumps. Nothing is cut that shouldn't be: no
  face, logo, label or word. Then put a gap between them: each edge still looks meant.
- **Each card alone.** With its neighbours covered, it still makes its one point and says what the
  product is.
- **One point per card**, and no point twice.
- **The last card** shows the product, the offer and what to do.
- All type is at least 80 pixels from the joins and inside the middle square.
- The real logo, the real fonts, every word spelled right.
- Every claim is on the brand's site, with its qualifiers and any small print it needs.
- No signs of generation: waxy skin, extra fingers, warped text, melted logos, invented objects.
- Nothing came across from a reference: a face, a product, a logo, a line of copy.

Then have `google/gemini-4-argon` look twice, as an ordinary viewer. First at each card one, alone: who is this from, what is it offering, would you swipe, and why? Then at one overview: does it read as one piece, does any join look like a mistake, which card is weakest, is any text too small? It catches real faults: an opening card that didn't say what was for sale, a stray tip of the thread on the last card, labels too small for a phone. Treat what it says as a lead to check, not as a verdict. The gaps in the overview make a cleanly halved object look odd to it, so check any complaint about a join against the uncut canvas.

Fix what fails. A weak card is better cut than kept: a four-card carousel is fine.

## 6. Deliver

- **The cards**, as numbered files in a folder for each version, with the square crops, and one zip
  of everything, wherever the person asks for them. `asset_upload` takes pictures, not zips, so
  hand over the zip itself.
- **The overview** of each version, and one image of all three versions together, uploaded with
  `asset_upload` so there is a link to share.
- **A mockup in place**, also uploaded: card one in a feed on a phone, with the edge of card two
  showing. Build it in HTML and screenshot it.
  - The screen is 402 x 874 points, the size of an iPhone 17 Pro. Render the page at a device scale
    of 3. Draw the phone around the screen in CSS: a dark titanium body about 12 points wider all
    round, a black bezel, screen corners of about 58 points, and the pill-shaped camera cut-out
    (about 126 x 37 points) near the top.
  - On the screen, a plain feed: the clock and battery, a top bar with a made-up app name, the
    brand's own name and logo as the account with "Sponsored" under it, then card one about 352
    points wide and 440 tall, a gap of 6 points, and the left edge of card two running off the
    screen. Under the cards: the button bar with the button's words, a row of plain line icons,
    the dots that count the cards, and the primary text.
  - Never the Instagram or Facebook logo, and never a real account's name other than the brand's.
    If the brand's small mark is a person's face, use the wordmark in the circle instead.
  - Make one mockup for each version: it is the same page with a different card one.
- **The copy**, in a text file: the primary text, each card's headline and description, the button,
  and the link for each card.
- **Notes for whoever uploads it:** the cards go in number order; switch off "Automatically show the
  best performing cards first"; use the 4:5 set for Instagram feed and the square set for Facebook
  feed or wherever Ads Manager refuses 4:5.
- **What each version is testing**, in a line each, and **what it cost**, from `spend_get` with the
  job's budget tag.
- Any claims the brand should confirm before the ad runs, any font licensed only to the brand's
  site, and anything you left out and why.
- Offer more: more opening cards, another kind of carousel, a square set recomposed for Facebook
  instead of cropped, or single-image ads cut from the strongest cards.

## Watch out for

- Never design the cards one at a time when something crosses a join. One canvas, one render, cut.
- Never a face, a logo, a label or a word on a join.
- A carousel has to survive Instagram opening on card three. Each card says what the product is.
- One point per card. A card with three claims is a brochure page.
- No invented statistics, reviews, press quotes, prices, awards, customers or partnerships.
- No real people's faces, in the pictures or in the logo mark.
- No fake interface inside a card: no play buttons, cursors or notifications that pretend to be the
  app's own.
- Health, finance and other regulated products need the brand's own wording and any required small
  print, readable at phone size.
- For plain clothes, say "plain, no print, no numbers, no lettering", or the model adds its own.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read the
  wrong way.
