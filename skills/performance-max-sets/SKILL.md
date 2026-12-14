---
name: performance-max-sets
description: "Make the full asset set for a Google Performance Max campaign (PMax) from a brand's website, with text-free images in landscape, square and portrait, both logo shapes, and every headline, long headline and description inside Google's character limits, plus a counted table and a mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Performance Max asset sets"
  tags: "google, performance-max, pmax, google-ads, static, image, headlines, assets"
  homepage: "https://www.hypesonic.com/playbooks/performance-max-sets"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Performance Max asset sets

Use this when someone wants the creative for a Google Performance Max campaign, or for "Google
ads" in general when they mean one campaign that runs across Search, YouTube, Display, Discover,
Gmail and Maps. It makes one asset group's still images, logos and text. It does not make video
(see Deliver) and it does not touch a shop's product feed.

Work on your own as far as you can: ask only for what you can't find, then go. Where this says
"maybe" or "usually", use your judgment for this brand.

Three things make this format different from every other ad you make:

- **Google builds the ad. You supply loose parts.** Google picks one picture, one or two
  headlines, maybe a description and the logo, and assembles them differently for each place and
  viewer. You never see the combination before it runs.
- **Pictures carry no words.** Google sets a headline beside or under every picture in its own
  type. A picture with a line on it says two things at once. So no copy, no logo and no button on
  any picture. The brand's fonts are not needed for this job.
- **Every line stands alone.** Any headline can be shown by itself, joined to any other with a
  dash, or cut short. A set that reads well in every pairing is the craft.

This playbook needs a shell with Python and Chrome. Without one, hand over the master pictures and
the text.

## Before you start

- You need the brand's website. Ask once which page the ads open (the final URL) and whether the
  campaign is for the whole brand or one product line. One asset group is one theme. No answer:
  the best-selling line and its page.
- The default job is one full set: five scenes made and the best four or five kept, each cut to
  landscape, square and portrait; both logo shapes; every text asset at Google's maximum count; a
  table that shows every limit met; an overview image; a mockup of two ads Google might assemble.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "performance-max-sets"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: what is done, the run ids, what was spent.

## The specs

These are Google's own numbers, from the Google Ads Help articles "Performance Max campaigns specs
and format requirements" (support.google.com, google-ads, answer 17091269) and "About image assets
for Performance Max campaigns" (answer 14530211), and the Advertising Policies article "Business
information requirements" for logos and names. Re-check them before a big job.

| Text asset | Limit | Google allows | This set |
|---|---|---|---|
| Headline | 30 characters | 3 to 15, recommends 11 or more | 15 |
| of which short | 15 characters or fewer | at least 1 | 3 |
| Long headline | 90 characters | 1 to 5, recommends 2 or more | 5 |
| Description | 90 characters | 2 to 5, recommends 4 or more | 5 |
| Business name | 25 characters | 1 | 1 |
| Display URL path | 15 characters each | up to 2 | 2 |
| Call to action | from Google's list | 1 | 1 |

| Image asset | Ratio | Recommended | Smallest | Google allows | This set |
|---|---|---|---|---|---|
| Landscape | 1.91:1 | 1200 x 628 | 600 x 314 | needed, recommends 4+, up to 20 | 4 or 5 |
| Square | 1:1 | 1200 x 1200 | 300 x 300 | needed, recommends 4+, up to 20 | 4 or 5 |
| Portrait | 4:5 | 960 x 1200 | 480 x 600 | optional, recommends 2+, up to 20 | 4 or 5 |
| Square logo | 1:1 | 1200 x 1200 | 128 x 128 | needed, up to 5 | 1 |
| Landscape logo | 4:1 | 1200 x 300 | 512 x 128 | optional, up to 5 | 1 |

- **Files:** JPG or PNG, 5120 KB or less each.
- **Safe area:** Google asks for the important content inside the middle 80% of every image,
  because edges get cropped on some screens.
- **Counting:** spaces and punctuation count. A Chinese, Japanese or Korean character counts as
  two.
- **Business name:** must exactly match the brand's domain or its verified legal name. No slogan,
  no symbols, no promotional words.
- **Call to action list:** Automated (Google chooses), Apply now, Book now, Contact us, Download,
  Get quote, Learn more, Shop now, Sign up, Subscribe.
- **Square logo:** Google shows it in a circle, by default about 28 pixels across, on light and
  dark screens. A see-through logo may be put on white, so Google advises against a mostly white
  logo on a clear background. It refuses blurry logos.
- **Images:** Google asks for at least one image without overlaid text in each ratio, and
  refuses images that are blurry, badly cropped, collaged, or mostly blank space.

## 1. Research the brand

- **The site.** Read the home, product and shipping pages. Write down what they sell and to whom,
  every claim and number with its qualifiers exactly as written, and today's offers with their
  conditions. This list is the only source of facts for the text. Read the product's directions
  and warnings too. If a page answers with a "verifying your connection" check, don't try to get
  past it: use the fetch tool you have, or ask for the page, and say what you could not read.
- **Logo.** Take the real files, as vector or as large as the site has them: the wordmark, and the
  small mark if the brand has one. A site icon of 50 pixels can't become a 1200-pixel logo. Check
  that a mark is not a person's face.
- **Product photos.** Clean photos from several angles, uploaded with `asset_upload`. Check each
  is the product on offer, not a similar-named one.
- **Their live Google ads.** Run `google/ad-library/search` with `domain` set to the site and `format: "text"`. Open three or four of the longest-running with `google/ad-library/get`.
  - Each comes back with its versions: headline, description and a saved picture of the ad as
    Google assembled it. It shows how parts get joined ("Line One - Line Two"), where they get
    cut, which logo sits in the circle, the business name Google approved and the display paths
    in use. Copy the last two.
  - Headlines that repeat across versions are the ones Google keeps serving. Check each claim
    against the site before you reuse it.
  - The advertiser's name in the list is the verified legal name. It can be a holding company or
    a person. Match by domain, and never put that name in an ad.
  - With `format: "image"`, a shop's results are mostly product listings built from its feed (a
    product title with a size as the headline). They teach nothing here. Skip them.
- **Maybe one or two competitors,** the same way, for the angles the category leans on. Their
  words, products and logos stay behind.

## 2. Write the text

Write the text first. It is free, and it decides what the pictures need to cover.

**Start with the hardest slot:** the brand's main claim in 15 characters ("100% Waterproof"). A
message that survives there works everywhere.

**Fifteen headlines in five angles, three each.** The angles are the test: Google's asset report
rates every asset, so clear angles show what kind of line works.

1. **What it is.** The category in the words people search, with the main claim: "Waterproof
   Sneakers".
2. **The benefit.** What the customer gets: "Dry Feet in Rain and Slush".
3. **Proof.** A fact from the site: a guarantee, a test, a material, where it is made.
4. **The offer.** Price, shipping, returns, a sale, each with its condition.
5. **Brand and action.** The brand's name with a noun or a verb: "Shop Acme".

Rules for every headline:

- **It is complete alone.** None finishes another's sentence, and none says only what the product
  is not. A fragment needs its noun: "Machine Washable Sneakers", not "Machine Washable Knit".
- **Any two can be joined.** Google shows "Headline A - Headline B". Two that say the same thing
  waste the slot, and two can contradict: "Rain Shoes for All" beside "Nothing Like a Rain Shoe".
- **The main claim's word is in a third of the headlines,** five or six of fifteen, so most random
  pairs carry it. Every other key word appears in three at most.
- **The brand name appears in two or three.** Google shows the business name beside the ad anyway.
- **A claim keeps its qualifier in the same headline.** "Free Shipping on Orders $150+" is true.
  "Free Shipping" is not, if the site sets a minimum. If the true version does not fit, move the
  claim to a description or drop it.
- **Plain punctuation.** No exclamation marks, no emoji, no ALL CAPS words, no decorative symbols,
  no phone numbers. Google's editorial rules refuse them. One case style: Title Case is the norm.
- Write twenty, keep fifteen. Three are 15 characters or fewer.

**Five long headlines** (90 characters). Google often shows one alone under a picture, so each is
a whole pitch: what it is, for whom, the benefit. Aim for 60 to 90 characters, each from a
different angle.

**Five descriptions** (90 characters). Full sentences that add what a headline could not: the how,
the condition, the reassurance. Put the point in the first 60 characters, because Google cuts long
ones. Make one 60 or shorter. Don't repeat a headline's phrase word for word.

**The small parts.** The business name and the display paths come from the brand's live ads. With
no live ads, use the name as the site's own title gives it, two plain words for the paths (letters,
numbers and hyphens), and ask the person to confirm the name. Pick the call to action that fits
the page: "Shop now" for a shop.

**Mark what expires.** Assets stay live for months. Tag every line that names a sale or a season
with when it ends.

**Count with code, not by eye.** Keep the text in one file and have a script print each length
beside its limit, flag over-used words, and print ten random pairs of headlines joined by " - ",
each with a random description. Read the pairs aloud and fix what reads badly.

## 3. Make the pictures

**Five scenes, each a different kind of picture,** so Google has the right one for each line and
place:

1. **The product alone,** large, on a real surface that says where it lives. Not on plain white:
   mostly blank images get refused.
2. **In use.** The product doing its job, the benefit visible without a caption. It may show no
   packaging at all.
3. **The customer.** The person or pet it is for, with the product, in their own place.
4. **The proof, close up.** The detail behind a claim: water beading, the texture, the inside.
5. **The occasion.** The trip, the season, the routine, or the range together.

**A picture must work with any headline.** It can't depend on one line to explain it or contradict
another. Leave out anything dated. Don't show what the product's label warns against: a jar that
says "keep out of reach of pets" sits above the dog, closed.

**One wide master per scene.** Make each scene as a 16:9 picture at 2K. Code cuts the landscape
and the square from it, and the portrait too when the subject is narrow enough. That keeps the
product identical across ratios. Say the plan in the prompt as fractions of the frame:

- "Wide photograph, 16:9. The [subject] is in the exact centre and no wider than one third of the
  frame's width. Its highest part is no higher than 15% of the way down and its lowest part no
  lower than 85%."
- "The left third and the right third continue the same real place: [name what is there], softly
  out of focus. No object is cut by where a square crop would end."
- "No text, no logos, no watermark, no border, no split screen."

Expect the subject to come back wider than you asked, about 40 to 50% of the width, and a little
off centre. That is fine for the landscape and the square (the square is the middle 56% of the
width). The portrait is the middle 45%, so about half the scenes need their own upright master.

**The upright master.** For a scene whose portrait cut would slice or crowd the subject, generate
again at 4:5 with the wide master as image 1: "The same scene, the same [product] and the same
light as image 1, reframed upright, the camera closer. The [product] is turned toward the camera
so it is about as tall in the frame as it is wide, about 60% of the frame's width, between 30% and
80% of the way down."

**Which model makes what.** Read each endpoint's schema with `endpoint_get` before its first run.

- **Scenes:** `google/nano-banana-3` with two or three real product photos as references. Also
  describe the product's telling details in words, and its true size in centimetres.
- **Packaging with print:** the scene model can garble small print. Run one pass with
  `openai/gpt-image-2.6/sunburst`, the master as image 1 and the clean pack shot as image 2:
  "Change only the printed label on the jar in image 1: redraw it exactly as in image 2, every
  word spelled exactly as in image 2", then the label's words, then "Keep everything else exactly
  the same." It keeps the picture and fixes the print. Make a pack's upright master with this
  model too, from the fixed wide master and the pack shot.
- **To fix a word on a pack, generate that frame again.** A second "change only this word" edit
  redrew the whole picture and left the fault. If a pack would be too small to read, leave it out
  of that scene or bring it forward.
- **People with a face:** make the person with `higgsfield/soul-v2` (four takes, pick one, a
  specific styled outfit), then pose and place them with `google/nano-banana-3`.
- Products are drawn into the scene from their photos, never pasted on. Everyday objects are real,
  named ones. For the craft of believable people, products and screens, read `meta-static-ads`
  with `playbook_get`. For software, show the real screen on a real device.

**Look at each master with the three cut lines drawn on it.** To move a subject, generate again
with the positions restated and the last take as a reference. Allow two retakes, then change the
scene.

## 4. Cut the ratios and build the logos

**Cut by code.** Crop each shape around a centre you can nudge per scene, left, right, up or down,
then resize with a Lanczos filter to exactly 1200 x 628, 1200 x 1200 and 960 x 1200. Save as JPG at
quality 92 with colour subsampling off. Name each file with the brand, the ratio, the scene and
the size, such as `acme_square_02-in-use_1200x1200.jpg`. If a scene can't hold a ratio, leave it
out of that ratio: the counts needed are 4, 4 and 2.

**Build the logos in HTML** from the real logo file and render them with headless Chrome:
`chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars --window-size=1200,1200
--screenshot=out.png page.html`, a fresh `--user-data-dir` for each render, and a time limit.

- **Square logo, 1200 x 1200.** A solid background, never see-through: usually white with the
  coloured logo. Use the logo the brand's live ads show in the circle: its mark, or a stacked
  version of its name. Centre it and keep all of it inside a circle 80% of the width.
- **Landscape logo, 1200 x 300.** The full wordmark, centred, about half the height, on the same
  background.
- Save both as PNG. Then shrink the square logo to 28 pixels in a circle, on white and on black,
  and look. A one-line wordmark is barely readable there: say so and ask for the brand's mark.

## 5. The table, the overview and the mockup

**The table.** One file written by a script that measures the real files: every text asset with
its type, angle, character count, limit, pass or fail and expiry; every image with its pixel size
and weight; totals per type against Google's minimum and maximum. Save the text as a CSV too.

**The overview.** One image: scenes as rows, the three ratios as columns with the middle 80%
outlined on each, both logos with the square one in its circle, and the text with counts.

**The mockup.** Two ads as Google might assemble them, each on an iPhone 17 Pro drawn in HTML (a
dark rounded frame round a 402 by 874 point screen), rendered at a scale factor of 3.

- **Ad 1, a search result:** "Sponsored", the square logo in a 28-point circle, the business name,
  the address with the two paths, two headlines joined by " - " in blue, one description in grey,
  a square picture with rounded corners at the right.
- **Ad 2, a feed card:** a landscape picture across the card, a long headline under it, then the
  circle logo, the business name and "Sponsored".
- **Let chance pick the parts.** A script chooses the headlines, the description and the pictures
  at random. Google won't pick your favourites either. If the random ad reads badly or misses the
  main claim, the set has a fault: fix the text, not the mockup.
- Use the system's interface font. Draw the pages around the ads as plain grey shapes: no search
  engine's logo, no publisher's name. Label it a drawing. Place the delivered files themselves.

## 6. Check

Text:

- Every count is at or under its limit, by script. Ten random pairs read well.
- Every claim is on the brand's site today, with its qualifier in the same asset.
- No exclamation marks, emoji, ALL CAPS words or phone numbers.

Pictures and logos, measured and then looked at, at full size and at 300 pixels wide:

- Each file is exactly the stated size, JPG or PNG, under 5120 KB.
- No words, logo, button, border or collage on any picture, apart from print on the product.
- The subject sits inside the middle 80% of every cut. No cut slices a product, a face or a paw.
- No picture is mostly empty. Each says what kind of product this is without a headline.
- The scenes look different from each other as thumbnails.
- The product matches the real photos, part by part. Read every word on every label at full size.
- No signs of generation: waxy skin, extra fingers, warped print, an object that is no real model.

Then have `google/gemini-4-argon` look at the overview and the mockup in one question, as an
ordinary person scrolling: what is being sold, does each picture make sense with no words, does
anything look generated or wrong, do the two ads read naturally? Treat what it says as leads to
check. If the run fails, do this look yourself and say so.

Fix what fails. A weak scene is better dropped: four good scenes meet Google's recommended counts.

## 7. Deliver

- **The files** in one folder and one zip: images, logos, the table and the CSV. `asset_upload`
  takes pictures, not zips, so upload the overview and the mockup for links.
- **The table** in the message, and **what it cost** from `spend_get` with the job's budget tag.
- **What to do in Google Ads:**
  - Add everything to one asset group.
  - These pictures are generated. Google asks advertisers to label assets created or edited with
    AI, with the AI label setting in the asset library. Ads aimed at the European Union, India,
    New York, California, South Korea or Vietnam then show a visible label.
  - After two to three weeks, read the asset report and replace what is rated low.
- **What needs a decision:** claims to confirm, what expires and when, a logo that reads poorly
  in the circle, a page you could not read.
- **Offer more:**
  - **Video.** With none, Google makes its own from these parts. Offer one of each shape, 10
    seconds or longer: vertical with `meta-video-ads`, horizontal with `ctv-ads`.
  - A second asset group for another product line.
  - Fixed-size display banners are a different job: look for a playbook for them with
    `playbook_search`.

## Watch out for

- A headline that only works next to one other headline. Google will separate them.
- A subject that touches the edge of a cut. Make the upright master instead of squeezing.
- No invented statistics, reviews, star ratings, prices, awards or customers. No real people.
- Health, finance and other regulated products need the brand's own wording. For supplements,
  "supports" is not "treats", and no headline is built on a symptom.
