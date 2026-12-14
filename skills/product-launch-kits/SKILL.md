---
name: product-launch-kits
description: "Plan and make the ads for a product launch from a brand's website: a teaser (coming soon), a launch day ad, a proof ad and a last chance ad in one look, each as a 4:5 feed image and a 9:16 Stories image, with a launch calendar. Use for a new product, a drop or a launch campaign. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Product launch kits"
  tags: "launch, product-launch, teaser, coming-soon, last-chance, campaign, meta, static"
  homepage: "https://www.hypesonic.com/playbooks/product-launch-kits"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Product launch kits

Use this when a brand is launching something: a new product, a new version, a new colour, a drop.
A launch is a short run of ads over a few weeks, each with one job. This playbook plans that run
and makes its still images: a teaser, a launch day ad, a proof ad and a last chance ad, in one
look, with a calendar.

This is a strategy playbook. It decides what to make and in what order. The making is done the way
the `meta-static-ads` playbook describes, so read that one with `playbook_get` before step 3.

Work on your own as far as you can: ask only for what you can't find, then go. Where it says
"maybe" or "usually", use your judgment.

Three things make a launch kit work:

- **Each phase has one job.** The teaser makes people curious. Launch day says it is here. Proof
  gives the doubter a reason. Last chance moves the undecided. An ad with two jobs does neither.
- **One look, four times.** By the third ad a viewer should know it is the same launch before
  reading a word. The set, the type and the layout stay fixed. Only two things change: what the
  picture shows of the product, and the line.
- **Every fact is true on the day it runs.** A date, a waitlist count, "limited", "last chance":
  each comes from the brand's site or from the person, or it is not in the ad. A launch tempts
  you to invent urgency more than any other job.

This playbook needs a shell with a browser (Chrome) to render the ads. Without one, stop after
step 2 and hand over the plan, the lines and the calendar.

## Before you start

- You need the brand's website. If the person named no product, use the newest one on the site
  (step 1 says how to find it) and say which you chose.
- Ask once, in one message: the launch date, whether anything about the launch ends, where a
  teaser should send people, and anything the brand may not say or show. If nobody answers,
  carry on: the calendar counts days from launch day, and nothing ends unless the site says so.
- If the product is already on sale, the teaser's moment has passed. Say so, and make it only
  if the kit is wanted as a template or for a market where the product is not out yet.
- Defaults when nobody says otherwise: one product, four phases, one ad for each phase in two
  sizes (4:5 for feeds, 9:16 for Stories and Reels), so eight files, plus a calendar, an overview
  in order and a mockup.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "product-launch-kits"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own. Keep a
  progress note: the plan, the run ids, the spend.

## The four phases

| Phase | Runs | The picture shows | Button |
|---|---|---|---|
| 1. Teaser | Day -7 to day -1 | Part of the product, never all of it | Sign up |
| 2. Launch day | Day 0 to day 3 | The whole product, large | Shop now |
| 3. Proof | Day 4 to about day 14 | The product at work, or the evidence | Shop now |
| 4. Last chance | The last 3 to 5 days before the end | The launch picture again | Shop now |

**The teaser** holds something back, but not everything. A stranger should still know what kind
of product is coming: "a new blue sneaker", not "something big". It needs somewhere to send
people: a waitlist, a "notify me" page, the brand's email sign-up. If there is nowhere, say so
and offer to skip it. Never the whole product, a date nobody gave you, or a count of people
waiting.

**Launch day** is the plainest of the four, and should be: the product, its name, what it does
for the buyer, and the word "New". Be exact about what is new. A new colour of a known shoe is
"a new colour", not "a new shoe". A relaunch is "new and improved" only if the site says what
improved, and then the ad says it too.

**Proof** answers "why should I believe it?". A product this new usually has no reviews yet, so
don't write any. Use what the site has: a test result with its footnote, a guarantee, how it is
made, or the product family's rating, named as that (a model's rating is not its new colour's).

**Last chance** is used only when something truly ends, and the ad says exactly what: a launch
price with its end date, a limited edition, a pre-order window, a gift while supplies last. Use
the site's words. "Limited edition" on the site lets you say "limited edition" and "while it
lasts". It does not let you say "selling fast", "almost gone" or "only a few left".

- **If nothing ends, phase 4 becomes a reminder.** Same slot, no urgency words: the launch's
  second-best reason to buy (the range, a use, the price), for people who saw the launch and
  did not act. Call it "Reminder" everywhere so nobody mistakes it.
- A sitewide sale or a holiday delivery cut-off is not this launch's ending. Leave those to a
  seasonal campaign (look for a holiday playbook with `playbook_search`; carry on without one).

**Other formats that suit each phase**, when the person wants more than stills. Teaser: short
9:16 loops. Launch day: everything, such as a video (`meta-video-ads`), a slideshow
(`tiktok-slideshow-ads`) or TV (`ctv-ads`). Proof: formats with room, such as a carousel with one
reason a card (`instagram-carousel-ads`) or video openers (`hook-pack`). Last chance: stills.

## The specs

Meta's own numbers, from the Meta Ads Guide (facebook.com/business/ads-guide), format "Image",
placements "Facebook Feed", "Instagram Feed" and "Instagram Stories". Check them before a big
job: they change.

- **Feed:** 4:5 at 1440 x 1800 pixels. JPG or PNG, 30 MB or less, at least 600 pixels wide.
- **Stories and Reels:** 9:16 at 1440 x 2560 pixels. Same file rules.
- **The 9:16 safe zone:** keep text and logos out of the top 14%, the bottom 35% and 6% at each
  side, because the app covers or crops them. At 1440 x 2560 that leaves a safe box of 1268 x
  1306 pixels, starting 86 from the left and 358 from the top.
- **Text around the ad:** a headline of 27 characters on Facebook Feed (40 on Instagram), and
  primary text of 125 characters or fewer. The button is picked from Meta's list, not drawn.

## 1. Research the brand and the launch

- **Find the product.** The newest is usually on the home page with a "New" label, or in a "new
  arrivals" collection. Many shops also publish a product list with dates, at the shop's address
  followed by /products.json?limit=250: sort it by `published_at`. If the site refuses a plain
  fetch, load it in a headless browser. That works for the product list too.
- **The product page.** Write down the name, what kind of thing it is in a shopper's words, the
  price, what is new, and every claim and number with its qualifiers and footnotes, exactly as
  written. This list is the only source of facts for the ads.
- **What ends.** Look for a "Limited edition" label, a launch price with a date, a pre-order
  note, a gift while supplies last. Copy the exact words. If you find none, write "nothing ends".
- **The proof.** List the test results, guarantees and ratings (and whose they are). Pick the
  one a doubter would care about most.
- **How the brand launched last time.** Find the brand with `meta/ad-library/advertisers` (several
  pages share a name: check the category and the Instagram handle), then list its ads with
  `meta/ad-library/search`, passing the `advertiser_id`, the country and `sort: "newest"`.
  - A group of ads that all started on one day is a launch. Its headlines show how the brand
    announces things and how it words scarcity. If this product is already out, the day its
    ads began is its launch day.
  - Download a few previews at once: the links expire. They show the look your kit must sit
    beside, and what is already said, so your launch day ad is not a copy of theirs.
  - Old teasers won't be there: the library mostly drops ads once they stop. One page is enough.
- **Fonts, logo, colours, product photos.** Take the real ones, as `meta-static-ads` step 1
  describes. Get product photos from several angles and check each is this product in this
  colour. A model takes a photo's public https address as a reference, or upload it with
  `asset_upload`. Fonts from a font service are licensed to the brand's site: say so on delivery.

## 2. Plan the launch

Do this in writing first.

**The launch in one sentence.** What is it, what is new, and why would someone want it? Every
phase says one side of this sentence. If the four ads could belong to four products, start again.

**The four lines.** Write them for the 9:16 first. Its safe box is the smallest space any of the
eight files has, and a line that fits there fits the feed.

- Each ad has a **tag** (two or three words that name the phase's news: "Coming soon", "New
  color", "Limited edition"), a **headline** of about seven words on two rows, and a **support
  line** of ten words or fewer. A footnote only when a claim needs one.
- Teaser: name the kind of product and hint at the one thing. "A new blue is coming."
- Launch day: the name and the benefit. The support line says what kind of product it is, because
  a product's name tells a stranger nothing.
- Proof: one fact in the site's own numbers, its qualifier in a footnote.
- Last chance: what ends. A date, if there is one, goes in the headline. With no date, "while it
  lasts" is the honest phrase. Don't repeat the tag in the headline.
- Benefit first, plain words, the brand's own voice. Break the rows by hand.
- Write a second headline for each phase too. Type costs nothing to render again, so the person
  can test line against line without paying for a new picture.

**The look, decided once.** Write down three things:

1. **The set:** one backdrop colour from the brand (a hex from its site), one surface, one
   direction of light. Write it as a paragraph and paste the same paragraph into every prompt.
2. **The type:** the logo, tag, headline and support line in the same place, size and colour in
   all four ads.
3. **What changes:** only what the picture shows of the product, phase by phase.

**The calendar.** One row for each phase. Step 6 lists what goes in a row.

- Count days from launch day (day 0) unless the person gave a date. Never put a date you worked
  out yourself into the calendar or an ad. A reminder runs from about day 15 to day 21.
- Two ads go stale and become false: a teaser still running after launch, and a last chance ad
  still running after the end. Tell the person to set an end date on both when scheduling.

If anyone is there to look, show the plan and get a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. Make one picture for each
phase, at 9:16 and 2K, and cut the 4:5 from it in step 4. That keeps the two sizes identical
and halves the cost.

**Compose every picture the same way, in fractions of the frame:**

- "The top 36 percent is only the plain backdrop." The type goes there.
- "The product sits between 40 and 64 percent of the way down, centred, no wider than 80 percent
  of the frame." That is inside the safe box and inside the 4:5 cut.
- "The bottom 35 percent is only the plain floor, empty." The app's button covers it in a Story.
- Ask for "a seamless plain backdrop in" the hex colour, so the type sits on flat colour.
- **The product's space is wide and short**, about 1150 by 620 pixels of the final file. Models
  draw the product bigger than you asked, down into the button's band. So ask for less than you
  need (60 percent wide gets you 75) and compose wide: a pair side by side, a row, a tall pack
  lying down. Or name both ends: "the tip of the wand is no higher than 39 percent, the base
  of the tube no lower than 64 percent of the way down".
- Anything that rises into the top third, such as a pour of water or steam, goes on the right:
  "the stream falls 78 percent of the way across". The type is on the left.

**Which model makes what:**

- **A product and no people:** `google/nano-banana-3` with one to four of the brand's product
  photos as references, and the product's telling details in words too: the colour, the sole,
  the cap. Say "use the images only for the product, not their backgrounds".
- **A pack with small print:** then one pass with `openai/gpt-image-2.6/sunburst`, the picture as
  image 1 and the clean pack shot as image 2: "change only the printed label, redraw it exactly
  as in image 2, keep everything else exactly the same." One large word survives without it.
- **People:** `higgsfield/soul-v2` (four takes, pick one, a specific styled outfit), then pose
  and place with `google/nano-banana-3`. A launch kit rarely needs a face.
- The product is drawn into the scene from the references, never pasted on. `meta-static-ads`
  has the long version.

**The teaser picture** is the hard one: it holds back without confusing. Two ways worked:

- **A part, close.** "Only the front third of the shoe is in the frame. It enters from the right
  edge and the rest is cut off by the edge."
- **The colour or the texture alone.** A swatch of the lip oil, the knit, a fold of the fabric.
  Best when the news is a colour or a formula.

**The other three:**

- **Launch day:** the whole product at its best angle, in the set. Nothing else.
- **Proof:** the product doing what the claim says (water beading on the knit). If the proof
  is a number, it is the headline and the picture stays simple.
- **Last chance:** the launch day picture again. A new scene here throws away the recognition
  the first three built. A **reminder** shows its own reason instead (the whole range in a row),
  in the same set.

**Look at every picture before you use it.** Draw the safe-zone bands and the 4:5 cut over each
one: it shows at once what sits too low. Then compare the product with the real photos: the
shape, the colour, the print. Metal drifts: a yellow gold cap came back rose gold until the
prompt said "yellow gold, not rose gold". To move or shrink a subject, generate again with the
positions stated: an edit often returns the same picture. Allow two retakes.

## 4. Lay out and render

Build one HTML page and use it for all eight files.

- The page is 1080 by 1920 CSS pixels: the picture filling it, the type as text in the brand's
  font files, the real logo file. Fit the picture to 1440 x 2560 first with a Lanczos filter,
  cutting the overflow evenly. A 2K picture comes back a little taller than 9:16.
- **The type stack** sits at the top of the safe box, left-aligned, 65 from the left and 269
  from the top: a brand row (the logo, then the tag), the headline, the support line. It
  should end by about 670 from the top, before the product begins.
- **Sizes on this page:** headline 80 to 90, support line 36 to 40, tag 25 to 30, footnote 26.
  The same sizes in all four ads. Nothing smaller than 26.
- **The 4:5 is the same page seen through a shorter window.** Put the whole page in a holder,
  and for the 4:5 shift it up by 225 pixels and show 1080 by 1350. The type lands 44 pixels
  from the top and the product sits in the middle.
- In the 4:5 you may enlarge the picture alone by up to about 1.12, around the product's
  centre, to fill the feed frame better. Check nothing touches an edge or the type.
- **Match the backdrops.** The same hex comes back a little lighter or darker in each picture,
  and in a row of four it shows. Measure the type area of each and bring them to one tone with
  a gentle gain that fades out above the product.
- Have the page measure itself: a script that compares each text block with the safe box (65,
  269, 950 wide, 979 tall) and reports any that cross it.
- **Render** with headless Chrome at a scale of 1.3333333333:
  `chrome --headless=new --force-device-scale-factor=1.3333333333 --hide-scrollbars
  --window-size=1080,1920 --screenshot=out.png page.html` gives 1440 x 2560, and
  `--window-size=1080,1350` gives 1440 x 1800. A fresh `--user-data-dir` for each render, and
  a time limit.
- Save as JPG at quality 92 with colour subsampling off. Name each file with the brand, the
  phase and the size: `acme_2-launch_1440x1800.jpg`.

**The overview.** One image with the four phases left to right in order: a calendar bar on top,
then for each phase its name, days and job, its 4:5 and its 9:16.

**The mockup.** Two iPhone 17 Pro phones drawn in HTML, side by side: the launch day 4:5 in a
plain feed post (the brand's logo and name, "Sponsored", the ad, the button), and one 9:16 full
screen as a Story with the bar on top and the button below. Place the finished files by code, so
the type stays true. No app's name or logo, no account but the brand's own. `stories-ads`
describes the Story phone and Meta's safe zones in detail.

## 5. Check the kit

Look at each file at full size, then the four in order at phone size.

- **In order, they read as one launch:** the same set, the same type, the same place for
  everything, even with the logos covered.
- **Each ad does its one job.** Teaser: the whole product is not shown, and a stranger can still
  say what kind of thing is coming. Launch day: the product is whole and named. Proof: one fact.
  Last chance: what ends.
- **Nothing is invented.** No date, count, review or scarcity that the site or the person did
  not give. "New" is true in the sense the ad uses it. A rating belongs to the product named.
  The ending is real and in the site's words, or phase 4 is a reminder with no urgency in it.
- Every claim is on the site today, with its qualifiers. A footnote can be read on a phone.
- In each 9:16, every word and the logo are inside the safe box, and no part of the product
  that matters is under the bottom 35%. In each 4:5, nothing touches an edge.
- The product matches the real photos in all four, the colour above all.
- The files measure exactly 1440 x 1800 and 1440 x 2560. The real logo and fonts, every word
  spelled right, no signs of generation.

Then give `google/gemini-4-argon` one image of the four 9:16 ads in a row, shuffled, nothing else on it. Ask as an ordinary viewer: are these one campaign, what is being sold, what does each one want you to do, what order would you put them in, and does anything look wrong or hard to read? If it can't put them in order, the phases are not distinct enough. Treat what it says as a lead, not a verdict. If the endpoint fails, do this check yourself and say so when you deliver.

Fix what fails before you deliver.

## 6. Deliver

- **The eight files**, the overview and the mockup, as a folder, and uploaded with
  `asset_upload` for links to share.
- **The calendar** as a table: each phase with its days, its job, its two files, its headline
  and second headline, a primary text of 125 characters or fewer, a headline of 27 or fewer for
  the text around the ad, the button, and the page it opens.
- **A reminder** to set an end date on the teaser and on the last chance ad.
- **What to confirm:** the launch date, what ends and when, every claim, price and footnote,
  any rating borrowed from the product family, and any font licensed only to the brand's site.
- **What it cost**, from `spend_get`.
- Offer more: a launch video, a proof carousel, real reviews swapped into the proof ad once
  they arrive, and after two weeks of results, new versions of the best ad with
  `iterate-your-winner`.

## Watch out for

- Invented urgency. No "selling fast", "almost gone", "last chance" or countdown without a real
  end behind it. It is the easiest lie to tell in a launch.
- No invented dates, waitlist numbers, early reviews, press quotes, prices or awards.
- A teaser that tells nothing, or one that shows everything. Four ads in four looks.
- No real people's faces. A reference ad gives its structure, never its product, logo or words.
- Health, beauty, finance and other regulated products need the brand's own wording and the
  footnote that goes with each claim.
