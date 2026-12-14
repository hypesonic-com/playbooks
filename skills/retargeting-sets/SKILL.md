---
name: retargeting-sets
description: "Make a set of static retargeting ads for Facebook and Instagram from a brand's website: different ads for site visitors, cart abandoners and past buyers, one message per stage, with ad and audience names and a note on how often to show them. Use for retargeting, remarketing and abandoned cart ads. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Retargeting sets"
  tags: "meta, retargeting, remarketing, abandoned-cart, past-buyers, static, facebook-ads, strategy"
  homepage: "https://www.hypesonic.com/playbooks/retargeting-sets"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Retargeting sets

Use this when a brand wants ads for people who already know it: "retargeting ads", "remarketing",
"abandoned cart ads", "ads for past customers". Someone who looked and left, someone who filled a
cart, and someone who bought are three different conversations. This playbook writes one message
for each and makes a small set of image ads to carry them.

This is a strategy playbook. It decides what to say to whom. The making follows `meta-static-ads`:
read that one too with `playbook_get` before step 5.

Work on your own as far as you can. Everything below is what worked when this was tested. Where
it says "maybe" or "usually", use your judgment.

Three things make a retargeting set worth running:

- **One message per stage.** Each stage has one thing in the way, and each ad answers it with one
  claim. An ad that stacks a rating, a discount and free shipping answers nothing in particular.
- **The targeting knows. The ad never says so.** These ads work because of who sees them, so the
  copy has no need to mention it. "You left something in your cart" tells a person they were
  watched. "Free returns for 30 days" tells them what they wanted to know.
- **Only what the site offers today.** The easy way to win back a cart is to invent a discount.
  Don't. Every offer, guarantee and delivery promise is on the brand's site today, with its terms.

This playbook needs a shell with a browser (Chrome) to render the ads. Without one, stop after
step 4 and hand over the plan: the stage table, the copy and the names.

## Before you start

- You need the brand's website. Ask once for anything below you can't find, then go on.
- **Which product.** A designed ad can't know which product each person looked at. So the set is
  made for one product: usually the bestseller, or the one the person names. Say which. Meta's
  catalogue ads fill in each person's own product from the shop's feed. This set is the designed
  layer that runs beside them.
- **Offers kept off the site.** Some brands keep a code for winning back carts. Ask. If they give
  you one, use it with its terms. If nobody answers, there is none.
- **Rules.** Anything the brand may not say or show.
- Defaults when nobody says otherwise: three stages, two ads each, 4:5 at 1440 by 1800, the text
  that goes around each ad, an overview laid out by stage, and a phone mockup.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "retargeting-sets"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.

**If the brand is not a shop**, the stages still hold. For software or a service they become
visited, started (a trial, a sign-up, a quote form) and customer. Read "cart" below as "started".

## What Meta lets you do

Checked against Meta's own pages. Re-check before a big job: the Meta Ads Guide page for an image ad
in Facebook Feed, the "Website Custom Audiences" page in Meta's developer documentation, and the
"Privacy violations and personal attributes" page in Meta's advertising standards.

- **The file:** JPG or PNG, 4:5, 1440 by 1800 recommended, at least 600 by 750, up to 30 MB.
- **Around the ad:** primary text of 50 to 150 characters, a headline of about 27.
- **The audiences** are built by the media buyer from the site's pixel: people who viewed a page,
  added to cart or bought, each within a number of days, at most 180. You don't build them. You
  name them and say who goes in each (step 4).
- **What an ad may not say.** Meta does not allow an ad to state or imply that it knows something
  personal about the reader: their health, money troubles, age, religion, name and more. Its own
  examples allow "Depression counseling" and refuse "Depression getting you down?".

## 1. Research the brand

Read `meta-static-ads` step 1 for the general method: the site, the real font files, the logo, the
colours, the product photos. If the site refuses a plain fetch, load it in headless Chrome and read
the page it renders. What this playbook adds is a fact sheet in three parts, one for each stage.
Copy every fact exactly as written, with its terms and the page it came from.

- **Reasons and proof (for visitors).** From the product page: what the product does in the
  site's own words, the rating with its review count, a study result with its footnote, a review.
- **Answers to doubts (for carts).** From the shipping and returns pages, the product page and
  the bar at the top of the site: the returns window and who pays, the guarantee, free shipping
  and its threshold, delivery times, a fit or shade promise, how to cancel, what is in it.
- **What comes next (for buyers).** From the subscription page, the product page, the rewards
  page and the footer: a subscription and its saving, a refill or larger size, how long one pack
  lasts (count the servings), the product the site itself pairs with this one, a loyalty or
  referral scheme.

Things to watch while you read:

- **Thresholds.** "Free shipping on orders over $45" is no answer for a $38 product. Compare
  every threshold with the product's price. In both tests the shipping offer failed this.
- **Pages that disagree.** If the banner says 90 days and one policy heading says 30, use the
  wording that appears most, and list it for the brand to confirm.
- **Gaps.** No subscription, no referral scheme, no guarantee: write "none". A stage with a gap
  gets a different true message, never an invented one.
- **Reference photos.** Open each product photo at full size before you use it. A file named
  like a packshot can be a lifestyle picture with an unreadable label. Upload the clean ones with
  `asset_upload`: it takes the photo's own web address.

Then look at the brand's own ads, for its look and for what it already says. Find the brand with
`meta/ad-library/advertisers` (check the Instagram handle against the site, and if the full name
finds only salons and fan pages, try the shortest form of it). List its ads with
`meta/ad-library/search`, passing the `advertiser_id`, the `country` and `media_type: "image"`. A
full page is about 30 ads and 45,000 characters: save it to a file, or pass `limit: 12` if a
dozen ads is all you will look at, and download a dozen previews at once, because the links
expire. To see whether it already says one thing, such as a guarantee, run it again with
`contains` and that word and `previews: false`: only the ads whose copy or headline has it come
back, with a `skipped` count for the rest. Read each endpoint's schema with `endpoint_get` first.

## 2. Plan the three stages

| Stage | Who is in it | What is in the way | The ad's job |
|---|---|---|---|
| `VISIT` | Looked at the product, added nothing | Not convinced yet | The reason to come back, and proof |
| `CART` | Added to cart or began checkout, didn't buy | One doubt about buying | Answer the doubt, with the product in view |
| `BUYER` | Bought it | Nothing. They are done | The next thing: more of it, or what goes with it |

Each stage gets two ads, A and B. Within a stage they share the layout, the type and the kind of
picture, and differ in one thing: the claim. That is the test the marketer runs in each audience.

- **`VISIT`: A is the reason, B is the proof.** A says the product's main benefit plainly and
  shows it at work. B gives the strongest proof on the fact sheet: a study result with its
  footnote, the rating with its count, or one sentence of a real review. Don't introduce the
  brand again, and don't talk about returns yet.
- **`CART`: A answers the money doubt, B answers one other doubt.** A is the returns promise or
  the guarantee: what happens if they don't like it. B is the next most likely worry for this
  product: the wrong shade or size, what is in it, when it arrives, whether a subscription can be
  cancelled. This is the stage where people expect a discount. Unless the site shows one today,
  the answer to the doubt is the offer.
- **`BUYER`: A is more of the same, B is something new.** A is the refill: a subscription, a
  bigger size, the next pack. Use the arithmetic when the site gives it: "120 chews at 3 a day is
  40 days" is a reason to reorder that nobody can argue with. If the brand has no subscription
  and the product doesn't run out on a schedule, A is a second one for a use the site itself
  describes. B is the product the site pairs with this one, or the rewards or referral scheme.
  Never sell them the thing they just bought as if they had not.

For each ad write one line: the stage, the claim in the site's words, the page it came from, the
headline, the picture, and the link. `VISIT` and `CART` link to the product page (a cart link
only works if the shop keeps carts between visits). `BUYER` links to the subscription, the next
product or the rewards page. If anyone is there to look, show the six lines and get a yes.

## 3. Write the copy

Read the copy rules in `meta-static-ads` step 2: benefit first, concrete, a stranger gets it in a
second or two. What is particular here is how you speak to someone you have been following.

**Three tests for every line:**

- **The stranger test.** Audiences leak: a shared laptop, a gift bought for someone else, a pixel
  set up wrong. Shown to someone who never visited, the ad must still be true and make sense.
- **The shoulder test.** Someone reading over their shoulder learns nothing about what this
  person did: not what they looked at, not what they bought.
- **The salesperson test.** Would a good shop assistant say this to a customer they recognised?
  "It comes with free returns", yes. "I watched you put that back", no.

| Don't write | Write instead |
|---|---|
| "You left something behind" | "Free returns for 30 days" |
| "Your cart is waiting" | "Not quite your size? We'll swap it" |
| "Still thinking it over?" | The answer to what they are thinking over |
| "You forgot to reorder" | "120 chews at 3 a day is 40 days" |
| "Come back for 10% off" (not on the site) | An offer the site shows today, or none |
| "Only 2 left", "Ends tonight" (not true) | Nothing. False urgency is still false |

- "Still thinking it over?" opens most cart ads in the Ad Library, which is why it reads as an
  automatic nudge. Spend the line on the answer.
- A question about the product is fine: "Not quite your shade?" A question about the person is
  not: "Still struggling with your skin?" For health and money products, talk about the product.
- For buyers, speak so that anyone could read it: "Next in the bowl: a probiotic chew" is fine.
  "Since you bought the chews" is not.
- A guarantee or an offer is quoted with its terms, at a readable size.
- If the brand's own ads break these rules, don't copy them. Say what you found when you deliver.

**The text around each ad.** For each of the six: one primary text of 50 to 150 characters that
passes the same tests, a headline of about 27 characters, a button from Meta's list ("Shop now",
"Learn more", "Subscribe", "Get offer", "Order now"), and the link.

## 4. Name the ads and the audiences

**Ads and files**, six fields joined by underscores:

    brand_STAGE_product_claim_version_ratio

For example `acme_CART_daypack_returns-30d_A_4x5`. The stage is `VISIT`, `CART` or `BUYER`, in
capitals so it stands out in a column. The claim is one to three words joined by hyphens. Letters,
digits and hyphens inside a field, underscores only between fields, under 60 characters. The file
has the same name. If the account has its own convention, fit these fields inside it.

**Audiences**, so each ad set shows who is in and who is kept out:

    brand_STAGE_product_window_x-EXCLUDED

For example `acme_VISIT_daypack_30d_x-CART-BUYER`, `acme_CART_daypack_14d_x-BUYER` and
`acme_BUYER_daypack_20-180d`. The exclusions matter more than anything else in the set-up: every
buyer was once a visitor with a cart, so without them a customer gets all three conversations at
once. Two smaller ones: keep active subscribers out of a subscription ad, and people who own the
companion product out of the ad for it.

## 5. Make the ads

Make each ad the way `meta-static-ads` steps 3 and 4 describe. The short version: pictures are
generated, with the product drawn in from the brand's real photos passed as references. People
come from `higgsfield/soul-v2` (four takes, pick one, a specific styled outfit) and are then posed
and placed with `google/nano-banana-3`. Every word of copy and the logo are typeset in HTML in
the brand's own font files and rendered by headless Chrome. Image models never draw the copy.

What is different here:

- **One layout for all six.** Build one HTML page that takes the picture, the headline, the
  support line and the small print as settings, and render it six times. The logo, the type
  sizes and the place of the headline stay fixed. Someone who meets the `VISIT` ad on Monday and
  the `CART` ad on Thursday should know at once it is one brand.
- **Three or four pictures, not six.** A and B in a stage usually share one picture: the claim is
  the test. Make a second picture only when B's claim needs it, such as a second product.
- **The `CART` picture is the product, exactly.** Large and plain on the brand's own backdrop,
  as on the product page. If it comes in shades, sizes or colours, the ad can't know theirs:
  show the range in a row, or the pack closed.
- **The `BUYER` picture shows life with the product**: the jar open on the kitchen counter. For
  "something new", the new product stands beside the one they have, from real photos of both.
- **Make the pictures with `google/nano-banana-3`**, 4:5 at 2K. Say where the type goes, in fractions: "the top 42 percent of the frame is plain backdrop, the subject sits in the lower half", and name the backdrop's hex colour.
- **Then fix every label.** The model before this one drew each pack well and garbled its small print in every test, even on a jar a tenth of the frame wide, and this one has been checked on only a few packs. For any pack with more than a logo on it, add one pass with `openai/gpt-image-2.6/sunburst`: the picture as image 1, the clean packshot as image 2, "change only the printing on the label so it matches image 2 exactly", then write out every word on the label in the prompt, and "keep everything else exactly the same". It kept the scene and returned labels correct to the net weight.
- **Models leave less empty space than you ask for**, most of all above a face. Ask for more than
  you need. If a head still sits too high, add backdrop in code: stretch the top few percent of
  the picture upward and crop the same amount off the bottom. On a plain backdrop it can't be
  seen. To move anything else, generate again with the positions stated.
- **Type at 1440 wide:** a headline between 100 and 140 pixels, a support line at 44 or more,
  small print at 30 or more. One headline size for all six. Break every line by hand, support
  lines too, and keep them clear of the subject. Small print goes under the support line on
  plain backdrop, never across the picture, where it gets lost.
- **Render:** `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars
  --window-size=1440,2000 --screenshot=out.png page.html`, with a fresh `--user-data-dir` for each
  render and a time limit, then crop to 1440 by 1800. Save as JPG at quality 92 with colour
  subsampling off.

## 6. Check every ad

Look at each one at full size, then at phone size.

- **One claim.** Is there a second message anywhere on the ad? Take it off.
- **The three tests** from step 3, on the ad and on the text around it.
- **True today.** Every claim, offer and guarantee is on the site now, in its words, with its
  terms. Every threshold has been checked against the product's price.
- **The right stage.** No returns talk in `VISIT`. No introduction of the brand in `CART`. Nothing
  in `BUYER` that sells the first purchase again.
- **Every label, at full size.** Read each word on each pack against the real one.
- **One family.** Side by side, the six share the logo's place, the type and its sizes.
- No type touches the subject. The real logo and fonts. The brand's rules are met.
- Each file is exactly 1440 by 1800 and named as in step 4.

Then put the six ads on one sheet, numbered, with nothing else on it. Upload it with `asset_upload` and give the asset to `google/gemini-4-argon`. Ask it, as an ordinary person scrolling a feed: what does each ad offer; does any ad seem to know something about you, and which words give that feeling; which would you trust least, and why; what looks wrong, pasted on or hard to read. Treat what it says as a lead, not a verdict. If it can't be reached, ask yourself the same questions at phone size and say the outside look was skipped.

Fix what fails, with up to two retakes of a picture.

## 7. Deliver

- **The six files**, named as in step 4, in one folder and one zip. Upload the overview and the
  mockup with `asset_upload` for links to share. It takes pictures, not zips.
- **The overview, laid out by stage:** three rows, `VISIT`, `CART` and `BUYER`. In each row: who is
  in the audience, the job of the stage, the audience's name, then ad A and ad B with their names
  and claims under them.
- **The mockup in place:** three phones side by side, one for each stage, labelled "Looked, left",
  "Left a cart" and "Bought", so the set reads as one person's month. Draw each phone in HTML as
  an iPhone 17 Pro (a dark rounded frame round a screen of 402 by 874 points, the time and the
  battery at the top) showing a made-up feed: the brand's logo and name, "Sponsored", the primary
  text, the ad file itself, and a bar with the headline and the button. No app's name or logo,
  nobody else's posts, and never a person's face as the account picture: check the brand's small
  mark before you use it.
- **A table:** each ad's name, claim and source page, primary text, headline, button and link.
- **The run sheet for the media buyer**, short:
  - The three audiences by name, who goes in each, and who is left out.
  - Windows to start from. These are common starting points, not Meta's rules, and the account's
    own numbers beat them. `CART`: the last 14 days. `VISIT`: the last 30 days. `BUYER` ad A: from
    a few days before the earliest a pack can run out, which you worked out from the servings,
    to 180 days. `BUYER` ad B: from about two weeks after the order.
  - How often. These audiences are small, so the same people see the same ad again and again.
    Meta's sales campaigns have no setting that caps this (a cap exists only for campaigns bought
    for reach: re-check in Ads Manager). The buyer controls it with the window, the budget and
    the number of ads. Watch the frequency column for the last 7 days in each ad set: as a
    starting point about 2 to 4 for `VISIT`, more for `CART` in its first days, 1 to 2 for
    `BUYER`. When frequency climbs and clicks fall, switch from A to B.
  - Set `utm_content={{ad.name}}` on each link so the names reach the brand's analytics.
- **What it cost,** from `spend_get` with the job's budget tag.
- **What to confirm:** every guarantee and offer quoted, with its page; pages that disagreed;
  ratings, which drift; any generated person; fonts licensed only to the brand's site.
- Offer more: the set for a second product, a 9:16 version with `stories-ads`, a carousel of
  companion products with `instagram-carousel-ads`, or variants of the winner with
  `iterate-your-winner`.

## Watch out for

- Never state or hint at what the reader did. Not the visit, not the cart, not the order.
- Never invent a discount, a deadline, a stock count or a code.
- No invented statistics, reviews, press quotes, prices, awards or customers. A review is one
  sentence, word for word from the site, without the reviewer's name, and the brand confirms it
  may be used.
- No real people's faces. A generated person shown with a beauty or health product is not proof
  of what it does: say so when you deliver.
- Health, finance and other regulated products need the brand's own wording and any required small
  print.
- Don't thank or welcome anyone in an ad. That belongs in an email, which only the customer reads.
