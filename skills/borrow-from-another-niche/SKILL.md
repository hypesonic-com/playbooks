---
name: borrow-from-another-niche
description: "Adapt a winning ad style from a different industry. Finds long-running Facebook and Instagram ads from famous advertisers in unrelated categories, names each ad's structure, and remakes it as static image ads for your brand. Use for fresh ad ideas, creative fatigue and cross-industry inspiration. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Borrow from another niche"
  tags: "meta, ad-library, creative-strategy, cross-industry, ad-inspiration, facebook-ads, instagram-ads, static"
  homepage: "https://www.hypesonic.com/playbooks/borrow-from-another-niche"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Borrow from another niche

Use this when a brand's ads have started to look like everyone else's in its category, or when
someone asks for fresh ideas, new formats, or "ads like that mattress brand makes". Every category
wears out its own habits: pet brands all show a happy dog, software all shows a dashboard. An ad
built the way a bank, a diaper brand or a cooler maker builds theirs is new in your feed, and it
is already proven somewhere else. The rule is: keep the structure, change the content.

This is a strategy playbook. It decides what to make. The making is done the way the
`meta-static-ads` playbook describes, so read that one with `playbook_get` before step 6. Its
sister, `competitor-ad-remakes`, borrows from a rival and so takes only the idea. This one borrows
from a stranger, where the arrangement can cross too.

Work on your own as far as you can: ask only for what you can't find, then go. Everything below is
what worked when this was tested. Where it says "maybe" or "usually", use your judgment.

Three things make a borrowed ad worth running:

- **Raid far from home.** The source is a brand no shopper would ever weigh against yours. That
  is what makes the borrowing safe (nobody sees a copy) and fresh (your category hasn't used it).
- **Carry a sentence, not a picture.** You take the structure only as one plain sentence that
  names no product, colour or brand. If it can't be said that way, there is nothing to take.
- **It has to look native.** The finished ad looks as if your brand thought of it, and nobody who
  sees it could name where it came from.

This playbook needs a shell with a browser (Chrome) to render the ads. Without one, stop after
step 5 and hand over the picks and the transfer cards.

## Before you start

- You need the brand's website. Everything else is found or asked once.
- Defaults when nobody says otherwise: five static ads at 4:5, each borrowing one structure from
  a different unrelated category, all for one product (usually the bestseller). That is the test:
  one product, five structures.
- Ask once for anything the brand may not say or show. Regulated products always have rules.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "borrow-from-another-niche"` on every `run` call, an `idempotency_key` on paid
  ones, and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: the picks, the run ids, what was spent.

## What you are working with

Check these before a big job, because they change: the Meta Ads Guide (image ad, Facebook Feed)
for sizes, and Meta's "Ad Library tools" page for what the library holds.

- **The size to make.** Meta's guide recommends 4:5 at 1440 by 1800 pixels for a feed image, JPG
  or PNG, at most 30 MB, no smaller than 600 by 750. Around the ad: a headline of about 27
  characters and primary text of 50 to 150. If `meta-static-ads` gives a smaller size, use this.
- **The Ad Library lists ads that are running now**, for any brand, and mostly forgets stopped
  ones. It shows no spend or results. Your signals are the day an ad started, how many versions
  it has, and its place in the list: the default order puts the most-seen ads first.

## 1. Learn your brand, then describe it without its category

- **The site.** Read the home page and the product's page. Write down every claim and number with
  its qualifiers exactly as written, and every offer live today. This list is the only source of
  facts for the ads. If the site refuses a plain fetch, load it in headless Chrome.
- **Fonts, logo, colours, product photos, screens.** Take the real ones, as `meta-static-ads`
  step 1 describes, and upload the photos with `asset_upload`. Check each photo is the product on
  offer. Fonts from a font service are licensed to the brand's own site: say so on delivery.
- **Its own ads.** Look the brand up as in step 3, without `min_days_running`, and make the same
  contact sheet. It shows the look your ads must match, and which structures the brand already
  uses. In testing, a pet brand's own ads were full of labelled callouts, which ruled out the
  best callout ad found.

Then write three to five sentences that are true of the product and never name its category.
These are what you match on. Answer these:

- How is it bought: once, on a subscription, on impulse, after weeks of comparing?
- How is it used: every day, once a year, in an emergency?
- Can the buyer see it work, or do they have to trust it?
- Who is it for, and is that the person who pays?
- What does it replace: several things, a chore, an old habit?

For a made-up dog-chew brand, `acme`: "Given every day, and you can't see it working." "Bought
for someone who can't say how they feel." "One thing in place of several."

## 2. Choose the niches to raid

For each sentence, name categories it is also true of. Those niches have already had to solve
your advertising problem.

| True of your product | Niches where it is also true |
|---|---|
| Used daily, the effect builds slowly | skincare, grooming, fitness trackers, language apps |
| Bought for someone who can't judge it | baby care, children's learning, gifts |
| Can't be judged by eye, needs trust | mattresses, insurance, banking apps |
| One thing in place of several | cookware, multi-tools, phone plans |
| Pay for what you use, or cheaper than the habit | phone plans, money transfer, razors |
| Takes a chore off your hands | meal delivery, robot vacuums, tax software |
| A tool for people who make things | outdoor gear, power tools, cameras |

Then choose, by these rules:

- **Unrelated means never on the same shortlist or the same shelf.** Neighbours don't count: a
  dog supplement should not raid pet food or human vitamins. Their ads already look like yours.
- **Famous advertising.** Pick niches full of brands that grew up on paid social. They test
  hundreds of ads a year, so the ones still running mean something.
- **Five different niches**, so the five structures come out different.
- **Skip a niche whose habits rest on a claim you can't make.** Before and after grids come from
  skincare and fitness. A supplement or a finance brand can't use them.
- In each niche pick the advertiser you would name first. Start with eight to twelve advertisers
  to end with five picks: in testing, three of twelve had nothing usable.

## 3. Find their ads

Read each endpoint's schema with `endpoint_get` before its first run. `run` takes up to twelve requests, so send the lookups together.

- **Find each advertiser.** `meta/ad-library/advertisers` takes a name and returns matching
  pages with a category, followers, an Instagram handle and an `advertiser_id`. Take the page in
  the right category with the most followers. Don't rely on the verified mark. A brand whose
  name is a common word may not come up at all: move to the next brand in that niche.
- **List its ads.** `meta/ad-library/search` with the `advertiser_id`, your `country`,
  `media_type: "image"` and `min_days_running: 30`, so only ads live now that started 30 days ago
  or more come back. Read page one only: up to 30 ads, most-seen first. That is the right sample
  here, because you are shopping for structures, not auditing a rival. Each ad has an `id`,
  `url`, `started`, `days_running`, `format`, `versions`, `headline`, `body` and a `preview`
  link. Keep the previews on: every ad that comes back is one you will look at.
- **Download every preview at once.** The links expire. A plain download works. A dozen searches
  return more text than fits in a reply, so work from the saved result with a script.
- **Make a contact sheet for each advertiser**, oldest first, each ad labelled with the end of
  its id, its start date and days running. Look at the sheets. Structure can't be read from text.
- Some ads come back with no `preview` or `format`. Skip them. Skip `dpa` (catalogue) ads too.

**Reading the sheets.** You want ads that are probably working:

- 30 days or more is probably a winner, 90 or more almost certainly.
- The same arrangement in several ads, or one ad with many `versions`, means the brand keeps
  paying for that structure. Count repetition as a second signal.
- Skip ads tied to a date: a sale, a holiday, a launch. The calendar set their running time.
- Just after a big sale period most ads are days old, and the search comes back nearly empty.
  Run it again without `min_days_running`, take the oldest that are not about the sale, lean on
  repetition, and say on delivery that the evidence is weaker.

`meta/ad-library/get` takes an ad's id or url, returns every version or card, and saves them as
assets that don't expire. Use it for a pick with several versions. Otherwise the preview is enough.

## 4. Name the structure in one sentence

Every ad has three layers. From a stranger's ad you take the first.

| Layer | What it is | From an unrelated niche |
|---|---|---|
| The structure | What sits where, how many parts, the device it uses, the kind of proof | Take it |
| The look | Colours, type style, photo style, light, mood, tone of voice | Leave it |
| The identity | Their product, pack, people, logo, name, words, claims, numbers | Never |

Your look comes from your own brand. That is what makes the result native.

**Write each candidate as one sentence**: what is arranged how. No noun from their category, no
colour, no brand, none of their words. Sentences that travelled in testing:

- The product alone on one flat colour, its name in capitals above, a strip of four specs below.
- The offer as one giant number that fills the frame, one short line above and one below.
- A split down the middle: the old way with three crosses, this way with three ticks.
- A photograph of the product with three hand-drawn arrows, each to a short proof point.
- A till receipt that lists what you get line by line and ends in a total.
- Two pills joined by an arrow: what goes in, what comes out.
- A photograph on top and a strip of three cards below, each one piece of proof.
- One small gesture on a plain backdrop under a short quiet line.

**Three checks on the sentence:**

- **Sketch it.** Could someone who never saw the ad draw the layout from your sentence? "A
  product photo with a headline" is every ad: nothing was taken.
- **Move it.** Does it make sense for three other categories? If it still needs their product
  ("a mattress cut into layers"), go up a level ("a cut-away with each layer labelled").
- **Count the slots.** Write down the parts the structure has to fill: three arrows, two columns
  of three, six lines and a total. You fill every one in step 5.

Then say in a line what job the structure does in its home niche: makes an offer impossible to
miss, turns a feature list into one glance, makes a bundle countable. A structure travels when
your brand needs the same job done.

## 5. Decide what transfers

Do this in writing, before any picture is made. Write a transfer card for each candidate:

1. **Source:** the advertiser, its niche, the ad's id and link, days running, versions.
2. **Structure:** your sentence, its slots, and the job it does there.
3. **Slots filled from your site.** One true fact for each slot, with its qualifiers. If the
   structure has four slots and the site gives three facts, shrink it or drop it. An empty slot
   is never filled with an invented number, review, comparison or name.
4. **The look:** your colours, your fonts, your kind of photograph, your voice. Name one of the
   brand's own ads or pages it will match.
5. **The headline,** benefit first, in your brand's voice. It is easy to keep the shape of their
   headline with one word swapped. Write a new one. And the picture, in a line.

**What does not travel:**

- **A borrowed voice.** A review card, a search result, a press cutting, an expert, a founder's
  note: these put words in someone's mouth. Use them only with real words from the brand's site,
  word for word, or leave them. Never write a note for a real founder.
- **A structure that carries its home's meaning.** A clinical grid says "medicine". On a
  supplement that reads as a claim to treat.
- **Proof you don't have.** No rating, no rating card. No offer, no offer poster.
- **A signature.** If people would name one brand on seeing the device, it is identity.
- **A structure your brand or its category already uses.** Check your sheet from step 1.

**Two tests before you generate:**

- **Native.** Picture the ad among your brand's own posts. If it looks like a bank made an ad
  for your dog chews, the look came across. Dress it again.
- **Read it cold.** A stranger gets what your brand offers in a second or two. A structure that
  makes the ad a puzzle is a gimmick. Add the plain noun, or drop it.

Pick five, one from each niche, no two with the same structure. Name them A to E and write what
each tests. If anyone is there to look, show the cards and get a yes.

## 6. Make the ads

Make each one the way `meta-static-ads` steps 3 and 4 describe. The short version: people come
from `higgsfield/soul-v2` (four takes, a specific styled outfit) and are placed with
`google/nano-banana-3`. The product is drawn into the scene from the brand's real photos passed
as references, with `openai/gpt-image-2.6/sunburst` when the label has fine detail. Objects are
real, named ones. All copy is typeset in HTML in the brand's font files and rendered by Chrome.

What is different here:

- **Don't give the source ad to an image model.** It carries the colours and the product across
  with the layout. The structure is a sentence: describe your own picture in words.
- **Most borrowed structures are layout.** Splits, strips, callouts and number posters are built
  in HTML: the arrangement, the type, the rules, ticks and arrows (draw arrows as SVG paths).
  Image models make only what goes in the picture slots.
- **Give placement as fractions of the frame**, and expect to be only roughly obeyed: "the jar
  stands in the lower 45 percent, the top 40 percent is plain backdrop". Fit the type to the
  picture you got. Regenerate with positions restated only if the type can't fit.
- **Where a picture meets flat colour**, ask for a seamless plain backdrop in a named hex colour.
- **Small devices cross unnoticed.** An arrow in a round badge, a style of tick, a row of stars.
  Redraw each one your brand's way.
- **If the source's colours are close to your brand's**, set that ad on another of your brand's
  colours. Otherwise the pair looks copied by accident.
- **A giant number carries its unit** in the same breath: "$", "%", "day". Alone it reads as a
  price or a count.
- **A structure that hides the product** (a gesture, a mood) still needs the pack in the frame
  and the product's name and kind in the type.
- **An arrow points at the thing its note is about.** A note about fonts lands on the headline.
- **A printed object** (a receipt, a note, a ticket) is photographed blank, flat and straight
  on, and its print is set over it by code. It will not be the size you asked for: find the
  paper's edges in the picture by code, scale it and fit the print to them. Print on an object
  uses the type that object really has, such as a monospaced face on a receipt.
- **For software and services** the picture is the real result or the real prices, taken from
  the brand's site. Don't invent an interface. Look at what a sample picture from the site shows
  before reusing it: another brand's name or a restricted product makes it unusable. Expect more
  type-led ads, and keep at least two with a real picture.
- **Size.** 4:5, rendered at 1440 by 1800. Ask image models for 4:5 at 2K.
- **Type.** At 1440 wide a headline usually sits between 100 and 140 pixels, labels and support
  lines at 40 or more, required small print at 30 or more. Break headline lines by hand.
- Rendering that works: `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars
  --window-size=1440,1800 --screenshot=out.png page.html`, a fresh `--user-data-dir` for each
  render and a time limit.

Also write the text around each ad: two primary texts with the point in the first 125
characters, a headline of about 27 characters, and a button from Meta's list.

## 7. Check every ad

Look at each one at full size, then in the phone mockup, where 40 pixels is about 11 points.

- **Native:** set beside the brand's own ads, it belongs.
- **Nothing of theirs came across:** not the product, the colours, a person, a phrase, a number,
  an icon.
- **The structure is still there.** The same sentence describes source and new ad. If yours
  drifted into an ordinary product shot, nothing was borrowed.
- Every slot holds a fact from your brand's site today, with its qualifiers and small print.
- A stranger can say what the brand offers, and what kind of product it is, in a second or two.
- The brand's rules are met. The real logo and fonts. Every word spelled right.
- No signs of generation: a pasted-looking pack, warped label text, an airbrushed animal.
- The file is exactly 1440 by 1800.

Then two outside looks with `google/gemini-4-argon`, in two separate calls. A viewer who has
seen the pairs names every source.

1. **The new ads alone**, on one sheet. For each: what is it selling, what kind of company made
   it, does it remind you of any other brand's ads, and does anything look wrong or hard to
   read? If it names the source, the look came across. Naming a format ("a receipt") is fine.
2. **The pairs**, source beside new ad, with nothing else on the sheet. What do the two share,
   and does anything in the second look copied beyond the arrangement?

Treat what it says as a lead to check, not as a verdict. If the endpoint is down, do the first
look with any fresh viewer that has not seen the sources, and say so on delivery.

Fix what fails, with up to two retakes of a picture.

## 8. Deliver

- **A side-by-side sheet,** one row for each ad: the source ad with its brand, niche, start date
  and days running; what was taken, as your one sentence; and the new ad. All rows in one image.
- **The five ads** as files in a folder and a zip. Upload the sheet and the mockup with
  `asset_upload` for links to share.
- **A mockup in place:** the ads in a phone feed on an iPhone 17 Pro. Build a plain feed post in
  HTML (the brand's logo and name, "Sponsored", the ad, the button) inside a drawn phone frame
  and screenshot it, so the type stays true. No app's name or logo, nobody else's posts. Check
  the brand's small logo mark is not a drawing of a real person's face.
- **A table:** each ad's source, niche, days running, structure sentence, headline, and what it
  tests. With it, the text for each ad: primary texts, headline, button.
- **What it cost,** from `spend_get` with the job's budget tag.
- **What didn't transfer and why.** The structures you dropped are findings too.
- **What to confirm:** any claim the brand should check, any font licensed only to its site, and
  how strong the evidence was for each source.
- Say that the side-by-side is a working document. It shows other brands' ads, so it is for the
  team, not for publishing.
- Offer more: the strongest structure in three versions, five more niches, or the same five
  structures for a second product.

## Watch out for

- Running time is evidence, not proof. Say "probably".
- Their numbers, offers, ratings and words are theirs. Yours come from your brand's site.
- No invented statistics, reviews, quotes, prices, awards, customers or comparisons.
- No real people's faces. Nobody from the source ad, and no look-alike.
- Never name, show or hint at the source brand in the ad.
- A comparison with "other brands" needs the brand's own published comparison behind it, in its
  words. Flag it for the brand to confirm.
- Health, finance and other regulated products need the brand's own wording and required small
  print. A structure that works for a bank does not make its claims safe for you.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
