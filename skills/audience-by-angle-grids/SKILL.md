---
name: audience-by-angle-grids
description: "Plan and make a creative test grid for Facebook and Instagram ads from a brand's website. 3 audiences x 3 selling points (angles) as 9 static ads, each in 4:5 feed and 9:16 Stories sizes, built from shared parts, named for Ads Manager, with a plan for reading which audience and which angle won. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Audience by angle grids"
  tags: "meta, creative-testing, test-grid, audiences, angles, static, naming, strategy"
  homepage: "https://www.hypesonic.com/playbooks/audience-by-angle-grids"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Audience by angle grids

Use this when a brand wants to learn who to talk to and what to say: "which audience should we go
after?", "which selling point works?", "set up a creative test". You plan a small experiment,
three audiences by three selling points, and make its nine ads in two shapes. The ads share one
design, so when results come in, the differences can be read.

This is a strategy playbook. It decides what to make. The making follows `meta-static-ads` for the
craft of pictures and `stories-ads` for the tall shape: read them with `playbook_get`.

Work on your own as far as you can: ask only for what you can't find, then go.

Three things make a grid worth running:

- **Rows and columns that truly differ.** If two rows could swap pictures and nobody would notice,
  the grid has two rows.
- **Ads made from parts.** Each row owns a picture and a short tag. Each column owns a headline and
  a support line. A cell is its row's parts plus its column's parts, and nothing of its own. That
  is what lets you say "the guarantee beat comfort" and not just "ad 7 beat ad 4".
- **A plan for reading it, made before it runs:** names that say what each ad is, the number that
  decides, and an honest count of the results the test needs.

This playbook needs a shell with a browser (Chrome) to render the ads. Without one, stop after
step 4 and hand over the grid on paper with its names and reading plan.

## Before you start

- You need the brand's website. Ask once for what helps: which product and country, an ad name
  from their account, which result they optimise for and what one costs. Go on with what you get.
  If nobody answers, decide and write each decision down.
- Defaults: one product, three audiences by three selling points, each of the nine cells as two
  files: 4:5 for feeds and 9:16 for Stories and Reels. 18 files.
- **Format here means the shape for a placement, not a third thing under test.** One cell is one
  ad that needs both shapes to run everywhere. A second format that is a different kind of ad (a
  type poster beside a photo ad) is a third factor: 18 ads that compete, and twice the spend to
  read it. Say so first.
- Agree a spending cap, and quote first with `estimate: true`. Pass
  `playbook: "audience-by-angle-grids"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the job, so `spend_get` reports it alone. Keep a progress note.

## The specs

From Meta's own pages. Re-check before a big job: the Meta Ads Guide (image, Facebook Feed and
Instagram Stories) and the Business Help Center pages on the safe zone, dynamic URL parameters
and best practices for A/B tests.

- **Feed file:** 4:5 at 1440 x 1800, JPG or PNG, up to 30 MB. On Instagram's feed, keep type and
  logos off the bottom and side edges.
- **Stories and Reels file:** 9:16 at 1440 x 2560. Keep type and logos out of the top 14%, the
  bottom 35% and 6% at each side.
- **Text around the ad:** primary text of 50 to 150 characters, a headline of about 27.
- **Names in links:** `utm_content={{ad.name}}` writes the ad's name into the landing page link.
  Meta keeps the name the ad had when first published, so names must be right before launch.
- **Meta's own test advice:** run 7 to 30 days and change one variable, since a test that changes
  two can't say which did it. The grid changes two, but crossed, so each can be read alone.

## 1. Research the brand

- **The site.** Read the home page, the product page and any pages built for a kind of customer.
  Write down every claim and number with its qualifiers exactly as written, the offers showing
  today, the guarantee. This list is the only source of facts. If the site refuses a plain fetch,
  load it in a headless browser.
- **Who the brand says it is for.** Look for its own groupings: menu items, collection pages,
  "shoes for travel", "for teams". These are your first candidates for rows.
- **Its own ads.** Find the brand with `meta/ad-library/advertisers` (several pages share a name:
  check the Instagram handle against the site), then list its ads with `meta/ad-library/search`,
  passing the `advertiser_id`, the `country` and `media_type: "image"`. One page is usually
  enough. Read each `body` and `headline`: which audiences it already speaks to, which selling
  points it repeats, which ads have run longest. Download a few `preview` pictures at once (the
  links expire) to see where its type sits and how the product is shown: your design starts there.
- **Fonts, logo, colours, product photos.** Take the real ones, as `meta-static-ads` step 1
  describes. Upload the product photos with `asset_upload`, after checking each is the product
  and colour on offer.

## 2. Choose the rows and the columns

**Three audiences (the rows).** An audience here is a kind of customer the ad pictures and speaks
to. It is not a targeting setting.

- Each one is named on the brand's site or in its ads. Write down where.
- They differ in the moment the product is used, so each gets a picture of its own. "Commuters,
  travellers, dog owners" works. "Women 25 to 34 and women 35 to 44" does not: that is targeting,
  and both rows would get the same picture.
- None sits inside another, and all three can buy the same product from the same page.
- Name the moment, not the person. "For the commute" is safe. A line that tells viewers what they
  are (their health, money, age, beliefs) breaks Meta's rules on personal attributes.

**Three selling points (the columns).**

- Each one is on the brand's site in words you can point to. Keep its qualifiers.
- They differ in kind. Usually one each from three of these: what it does, how it feels, why it
  is safe to buy (a guarantee, a rating with its count), what it saves (an offer that runs for
  the whole test).
- Each one matters to all three audiences. A point only travellers care about is a row.
- Each one fits two short lines with its qualifier. If it can't, choose another claim.

**Write the grid.** Audiences down the side, points across the top. For each row: its picture in
a line and its tag (two to four words). For each column: its headline and support line. Then read
all nine cells aloud: tag, headline, picture. Each must make sense as one ad. If a pairing is
absurd, change the part, not the cell.

Write one line for each row and column on why it might win, taken from the site or the brand's
ads, not from taste. If anyone is there to look, show the grid and get a yes.

## 3. The parts, and who owns them

| Part | Owned by | How many |
|---|---|---|
| The picture: who is in it, where, doing what | Row | 3 |
| The tag: a short line naming the moment | Row | 3 |
| The headline and its support line | Column | 3 |
| Primary text: one sentence for the row, then one for the column | Both | 3 + 3 |
| Product, logo, layout, type sizes, colours, button, landing page | The grid | 1 |

- **No cell gets a touch of its own.** You will want to give "travellers by comfort" a picture of
  tired feet at a gate. Don't: a better ad in one cell makes the grid unreadable. That is the
  price of a test. The winning cell gets its own picture afterwards.
- **A row's picture must not argue for a column.** It shows the audience's moment with the product
  in it, and stops there. A splash argues for "waterproof", feet up on a bench for "comfort".
- **The three pictures are equal in craft:** the same framing, camera height and light, the
  product the same size. Otherwise a row wins because its picture was better.
- **The three headlines are equal in weight:** two lines each, about the same length. A fixed line
  beside the logo says what the product is ("waterproof sneakers"), so no column spends its
  headline on that, and any cell seen alone still tells a stranger what the brand sells.

## 4. Name them

One pattern for all 18 files. Six fields joined by underscores:

    brand_test_audience_angle_format_version

- **brand:** short and lower case: `acme`.
- **test:** a handle for this grid, the same in every name: `g01`.
- **audience:** `aud1`, `aud2`, `aud3` in the grid's row order, a hyphen, then one word:
  `aud2-traveller`. The number makes a sorted list fall into grid order.
- **angle:** `ang1`, `ang2`, `ang3` in column order, a hyphen, one word: `ang3-guarantee`.
- **format:** `4x5` or `9x16`. An ad that holds both files of a cell is `multi`.
- **version:** `v1`. A later re-make of the same cell is `v2`.

For example: `acme_g01_aud2-traveller_ang3-guarantee_9x16_v1`.

- Letters, digits and hyphens inside a field, underscores only between fields. Splitting a name
  on the underscore then gives six spreadsheet columns, and a pivot rebuilds the grid.
- Under 60 characters, so the whole name shows in the Ads Manager column. The file has the ad's
  name plus `.jpg`: bulk upload tools take the name from the file.
- If the account has its own convention, keep it and put these six in as the creative part.

## 5. Make the three pictures

Read each endpoint's schema with `endpoint_get` before its first run. Send the three in one `run`
call.

**One tall master for each row, and both shapes come from it.** Ask for 9:16 at 2K. The 4:5 file
is the same picture seen through a shorter window: the band from 10% to 80% of the master's
height. So compose in bands, and say them in the prompt as shares of the frame's height:

- **0 to 40%: calm and dark.** The app's bar takes the first 14% of the tall file and your type
  sits from 14% to about 36%. Ask for out-of-focus background in deep shade across the whole
  band: no bright sky, no lights, no lettering.
- **40 to 65%: the subject.** The product, and whatever tells you who this is: the dog, the
  suitcase, the platform edge. Away from the left and right edges.
- **65 to 100%: ground running out of the frame.** The app's button covers it in the tall file
  and the feed file cuts most of it.

What testing showed about getting those bands:

- **Models set the subject lower than you ask.** Asked for 45 to 63%, the product came back at 58
  to 70%. Give its top and bottom a few points high ("the soles are exactly 57% of the way down,
  no lower") and add "everything below 60% is only empty ground". That landed it at 53 to 65%.
- **Anything tall rises through your type:** legs, a suitcase, a bag. Make those plain and dark.
- **No printed props.** A luggage tag came back with garbled print right under the support line.
  Ask for no tags, labels or lettering.
- **Pose a pet or a child low.** A sitting dog's head reached 31% and sat under the headline.
  Lying down, with "the top of its head is 46% of the way down", it cleared.
- **The same framing sentence in all three prompts, word for word:** camera height, angle, lens,
  how wide the product is in the frame, the light. Only the scene paragraph changes.

**Which model makes what** (`meta-static-ads` step 3 has the full method):

- **A scene with the product and no face** (legs, hands, a pet, a desk): `google/nano-banana-3`
  with two to four of the brand's product photos as references, and the product's telling details
  in words too.
- **A person whose face shows:** `higgsfield/soul-v2` (four takes, pick one, a specific styled
  outfit), then posed and placed with `google/nano-banana-3`.
- **A label with fine print:** a pass with `openai/gpt-image-2.6/sunburst` that redraws only the
  label from the pack shot.

**Look at the three side by side** with the band lines drawn over them. Is the product the real
one, part by part, and the same size and height in all three? Is one picture plainly better?
Would a stranger name each audience from the picture alone?

**To change a picture, generate it again from its prompt.** An edit that asked only to remove a
tag redrew the frame and made the product a third smaller, so the rows no longer matched. Allow
two retakes for a row. If it still fails, change that row's moment.

## 6. Build one page and render it 18 times

Build a single HTML page that takes three settings: the row, the column and the format. A cell
made by hand drifts, and then differs in ways no name records.

- **The canvas** is the master, 1440 x 2560, with the picture filling it. A 2K picture comes back
  1530 x 2720: scale it to cover and trim evenly.
- **One stack of type,** left-aligned, 100 pixels in, starting about 380 pixels down, just under
  the app's bar: the logo with the fixed product line beside it, the row's tag, the column's
  headline, the column's support line. It should end by about 36% of the height.
- **Sizes that worked:** logo 52 pixels tall, tag 40, headline 100 to 120, support line 44.
  Nothing under 40.
- **The headline size is set once,** by the longest headline, and used in all 18. Break every
  headline by hand into its two lines.
- **Behind the type,** one soft dark gradient from the top to about 45% of the height, the same in
  every cell, so white type reads on any picture.
- **The 9:16 file** is the whole canvas. **The 4:5 file** is the same page with the window moved:
  shift everything up by 256 pixels and render 1440 x 1800.
- No button in the picture: the app adds its own. The copy and logo are typeset in the brand's
  font files, never drawn by an image model.
- Have the page report the pixel box of each text block, for the check below.

**Render** with headless Chrome: `chrome --headless=new --force-device-scale-factor=1
--hide-scrollbars --window-size=1440,H --screenshot=out.png page.html`, with the row, column and
format passed in the page's address. Make the window 200 pixels taller than the ad and crop: an
exact height sometimes returns a black band. A fresh `--user-data-dir` for each render and a time
limit. Save as JPG at quality 92 with colour subsampling off.

**Prove the grid by measuring it,** on the PNGs before they become JPGs. Compare two cells of one
row: every pixel that differs must fall inside the box of the headline and support line. Render
the cells again with the pictures switched off and compare two cells of one column: every pixel
that differs must fall inside the tag's line. Anything else is a fault in the page.

## 7. Check the grid

Look at every file at full size, then at phone size, about 400 pixels wide.

- Each file is exactly 1440 x 1800 or 1440 x 2560, and its name has six fields.
- In the tall files every word and the logo sit between 14% and 65% of the height and inside the
  side margins. In the feed files the crop cuts neither the product nor the thing that names the
  audience.
- Cover the type: the three rows still differ. Cover the pictures: the three columns still do.
- No picture argues for one column. No cell has a touch of its own.
- Every claim is on the brand's site today, with its qualifiers. Every word is spelled right.
- The product is the real one. No signs of generation: extra toes or fingers, garbled text, a
  blank label, an invented phone or car. The real logo and fonts. No real person's face.

Then give one sheet of the nine feed files, in grid order with no labels, to `google/gemini-4-argon`. Ask it, as an ordinary person scrolling a feed: what each ad sells; who each row is for and what point each column makes; whether any picture argues for one of the points; and what looks wrong, pasted or generated. It should name your audiences and points without help. Treat what it says as a lead to check. If the endpoint is down, ask yourself the same questions and say on delivery that no second viewer looked.

Fix what fails. A new picture or new words mean rendering that whole row or column again, never
one cell.

## 8. Deliver

- **The 18 files,** named as in step 4, in one folder and one zip.
- **The overview, laid out as the grid:** audiences down the side, selling points across the top,
  the nine feed files in their cells, the nine tall files beside them in the same order, each
  with its name. Upload it and the mockups with `asset_upload` for links to share.
- **Two mockups in place,** drawn in HTML from the finished files so the type stays true: one
  feed cell in a made-up feed on an iPhone 17 Pro (the brand's logo and name, "Sponsored", the
  ad, a button) and one tall cell full screen. No real app's name or logo. `stories-ads` has the
  measurements.
- **The table of names,** also as a CSV: for each file its name, audience, angle, format, tag,
  headline and support line. Then the text around the ads: for each cell the primary text (row
  sentence, then column sentence), a headline of about 27 characters from the column, and one
  call to action for the grid.
- **The reading plan,** on one page (below), as a PDF.
- **What it cost,** from `spend_get`. Any claim the brand should confirm, any offer with an end
  date, and any font licensed only to the brand's own site (fonts from a font service are).
- Offer more: the winning cell made with its own picture, a second grid that keeps the winning
  row and tries three new columns, or the winner taken further with `iterate-your-winner`.

### The reading plan

One page for the media buyer, with the grid on it and blanks for the brand's own numbers.

**How to load it.**

- Nine ads. Each cell's 4:5 file serves feeds and its 9:16 file Stories and Reels, on one ad
  where the account allows, named with `multi`.
- The same targeting, placements, dates, budget and optimisation for every cell. Keep targeting
  broad: the audience is in the picture, and the system does the finding.
- Fairest is one ad set for each cell with equal budgets. If the budget can't feed nine, put all
  nine ads in one ad set, expect uneven spend, and read only rows and columns.
- Set `utm_content={{ad.name}}` on the link. Run whole weeks, and edit nothing while it runs.

**What it needs.** Decide before launch which result picks the winner: usually purchases, read as
cost per purchase. The budget is results for each cell, times nine, times what one result costs.
Say this number plainly. It is often larger than people expect.

| Results in each total you compare | A gap smaller than this is probably noise |
|---|---|
| 50 | 40% |
| 100 | 28% |
| 200 | 20% |
| 400 | 14% |
| 800 | 10% |

(The gap is about 2.8 divided by the square root of the count. It holds when the totals had about
equal spend.)

- A row's total adds up its three cells, and so does a column's. That is the gain of a grid: at
  35 purchases a cell, each row and column has about 100, enough to see a gap near 30%. Two
  cells of 35 can't be told apart unless one is half as good again as the other.
- If purchases cost too much for that, pick a cheaper result (add to cart, landing page view) and
  say it is weaker evidence, or cut the grid to two by two.

**How to read it.**

1. Split the ad names on the underscore and pivot: audiences down, angles across, spend and
   results in each cell.
2. **Which column won.** Compare the three column totals. If the best beats the next by more than
   the table allows, that selling point leads the next ads for every audience.
3. **Which row won.** The same with the row totals. A winning row means this creative found buyers
   more cheaply. It does not measure how large that audience is.
4. **The cells, last.** With nine cells, the top one is always flattered by luck. Trust a cell
   that stands out from its row and column only when it has the results the table asks for.
   Otherwise it is a hunch for the next test.
5. **No clear winner is a result.** Say "the angles are within 20% of each other" and test a
   bigger difference next. Don't crown the top number.

Click rate arrives early and tempts. It shows which ad stops people, not which one sells.

## Watch out for

- No invented statistics, reviews, prices, awards, customers or offers.
- No real people's faces. A reference ad gives structure only: never its person, product, logo or
  words.
- Regulated products (health, finance) need the brand's own wording and required small print.
