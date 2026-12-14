---
name: testimonial-ads
description: "Turn a brand's real customer reviews into static image ads for Facebook and Instagram. Use for review ads, customer quote ads, star rating ads and social proof ads. Every quote is copied word for word from the brand's own site, kept with its source and listed for the brand to confirm permission. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Testimonial ads"
  tags: "meta, testimonial, reviews, social-proof, customer-quotes, star-rating, static, strategy"
  homepage: "https://www.hypesonic.com/playbooks/testimonial-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Testimonial ads

Use this when someone wants ads built on what customers say: "turn our reviews into ads", "review
ads", "social proof ads", "an ad with our star rating". It reads the reviews on the brand's own
site, picks the ones worth an ad, and sets each in the format that suits it.

This is a strategy playbook. It decides which words to use and how to frame them. The making is
done the way the `meta-static-ads` playbook describes, so read that one with `playbook_get` before
step 5.

Work on your own as far as you can: ask only for what you can't find, then go.

Three things make a testimonial ad honest and worth running:

- **Every word in quotation marks is a real customer's.** Copied exactly from a public review on
  the brand's own site, or from a source the person gave you, and kept with where it came from.
  You never write a quote, tidy one, or join two. You never invent a name, a rating or a count.
- **A quote is a claim, and the brand owns it.** Regulators read a customer's words in an ad as
  the advertiser's own claim. A review that says more than the brand may say itself can't be
  used, however real it is.
- **Nobody stands in for the customer.** A person or a pet pictured beside a quote reads as the
  one who said it. A generated one is a made-up customer. So the picture is the product.

This playbook needs a shell with a browser (Chrome): to read the reviews, which load after the
page, and to render the ads. Without one, stop after step 3 and hand over the quotes table.

## Before you start

- You need the brand's website. Ask once whether they also have a review export, or customers who
  already agreed to be quoted. Those beat anything you can find.
- Defaults when nobody says otherwise: one product (the bestseller, or the one with the most
  reviews), and five static ads at 4:5 from five reviews, each about a different benefit.
- Under about twenty reviews, say so and offer three ads or another playbook. The gap is never
  filled with invented ones.
- The ads are drafts. Nothing runs until the brand has confirmed the table in step 7.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "testimonial-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: the quotes you chose, run ids and spend.

## The rules this rests on

Re-check these before a big job. In the US: the FTC's "Endorsement Guides: What People Are
Asking" page and its questions and answers on the Consumer Reviews and Testimonials Rule. For the
size: the Meta Ads Guide (image ad, Facebook Feed). Other countries have their own versions.

- A fake review or testimonial is unlawful: one from someone who doesn't exist, who didn't use the
  product, or that misstates their experience. That covers testimonials in ads.
- An endorsement can't make a claim the brand couldn't lawfully make itself.
- An unusual result reads as what everyone can expect, and "results not typical" does not fix
  that. Either the brand can prove the result is typical, or the ad states the typical result.
- People shown as actual customers must be actual customers.
- A reviewer who got the product free, was paid, or works for the brand has to be disclosed.
- Meta's guide recommends 4:5 at 1440 by 1800 pixels for a feed image, JPG or PNG, no smaller
  than 600 by 750, with a headline of about 27 characters and primary text of 50 to 150.

## 1. Learn the brand

- **The site.** Read the home page and the product's page. Write down every claim and number with
  its qualifiers exactly as written, every offer live today, and how the brand talks. If a plain
  fetch is refused, load the page in headless Chrome and read what it renders.
- **Fonts, logo, colours, product photos.** Take the real ones, as `meta-static-ads` step 1
  describes. Upload the product photos with `asset_upload`.
- **Its rules.** Ask once for anything the brand may not say or show. Regulated products
  (supplements, health, skincare, finance, anything for children or pets) always have some.

The list of claims is what you hold each quote against in step 3.

## 2. Gather the reviews

**Where a quote may come from.** Reviews shown publicly on the brand's own site, and anything the
person hands you: an export from their review tool, emails, survey answers. Not marketplaces,
review sites or social comments you found yourself: those sit under other platforms' terms.

**How to read them.** Reviews are loaded by a widget after the page, so a plain fetch returns
none, and a one-shot dump of the page returns only the first screen.

- The first screen is about five reviews, usually the newest. You need 60 to 100 to choose from.
  Drive the browser (its remote debugging port, or an automation library): press the widget's own
  "show more" or next-page control the way a visitor would, and read the text after each press.
  A button's label may be upper-cased by styling, so find it by its `aria-label` or class.
- Read what the page shows. Don't call the review tool's data feed with the store's key: that key
  is the brand's, not yours.
- A long review is cut short with "Read more" or three dots. Open it, or use only whole sentences
  that are fully shown. You also need the rest to judge the quote in context.
- If the widget can sort, read "most helpful" as well as the newest. It brings up the critical
  reviews, and those tell you which points customers dispute.

**Write down for each review:** the text exactly, its title, its stars, the name as shown, whether
the site marks it as a verified buyer, the date as shown, which product and version it was written
for, and the page link. Save the rendered text with today's date. Reviews get edited and removed,
and the saved copy is your proof, and what the check in step 6 runs against.

**The rating and the count.** Take them from the product's own page, with the date. Three traps:

- A count often pools colours, sizes, older versions, even other products. In testing, one
  product's list held reviews of an oil, a drink powder and a T-shirt. Say what the count covers.
- The home page may show a bigger figure for the whole shop. Don't mix the two.
- The "customers say" summary many widgets show is written by software. Never quote it.

## 3. Choose the quotes

Read all of them first, the one and two star reviews included. Don't build an ad on a point many
reviews argue with: if the site itself says "runs small", a "fits perfectly" quote invites the
comments to correct it.

**What makes a quote worth an ad:**

- **Specific.** "My clothes and hair were soaked, my feet were completely dry" beats "great
  shoes". Look for a detail only a user would know.
- **About one benefit.** Each ad carries one. Five ads, five different benefits.
- **Plain words, and short.** 6 to 16 words for a headline. Up to about 45 for a review card.
- **It stands alone.** A stranger gets it without the rest of the review.
- **Recent, and about the product on sale now.** Usually from the last year. Check which product
  and version the review was written for. Another colour is fine unless the quote is about the
  colour.

**The claim test.** For each quote ask: could the brand say this itself, on its site, today? Find
the claim from step 1 that it matches and write it beside the quote. Plain liking ("my fourth
pair", "she loves them") is the customer's own experience and needs no match. Anything about what
the product does needs one. Leave out:

- A named illness, symptom, medicine or treatment, or a result that sounds like a cure. On health,
  supplement, skincare and pet products this removes many of the warmest reviews. That is the job.
- A measured or timed result ("in two weeks", "lost 20 pounds") the brand can't show is typical.
- A comparison with a named brand, or any other company's name.
- An expert brought in second-hand ("my vet asked what I give them").
- Anything private about the reviewer: their health, age, family or where they live.
- Staff, the founder or another real person named in the review.
- Reviews marked as given for a free product or a reward, unless the ad says so.

**Exact means exact.**

- A quote is one unbroken run of the customer's words. Whole sentences where you can. A review's
  title counts as the customer's words too.
- Nothing inside the run changes: not a word, a capital, a comma or a typo. If a sentence has a
  typo, stop the quote before it or choose another. Never join two parts, or two reviews.
- If you stop early, what you leave out must not change what the kept part means. Praise cut from
  a review that goes on to complain is a lie told with real words. One tester praised the comfort
  and added that he had not tried the waterproofing yet: fine for comfort, never for waterproof.
- Only four and five star reviews whose overall verdict matches the quote.
- Don't translate, and don't bold or highlight part of a quote: the emphasis would be yours.

**The name.** Show it exactly as the site does, usually a first name and an initial, in the same
capitals, and "Verified buyer" only if the site marks the review that way. Never a surname, a
town, an age or a photo the site doesn't show. If the site shows no name, write "Verified buyer"
or "Customer review". Never invent one.

Shortlist ten to twelve, then pick five that differ in benefit, plus four or five very short ones
(two to twelve words) for the wall. If anyone is there to look, show the list with the matched
claims and get a yes before you make anything.

## 4. Give each quote its format

| Format | Use it for | What is on it |
|---|---|---|
| Quote headline | A short, vivid line | The quote large over a product picture, stars, the name |
| Review card | A fuller review, to 45 words | The review as written: stars, title, text, name |
| Wall of reviews | Short ones on different points | Five or six short quotes, each with its name |
| Rating with count | A high average, many reviews | The average, exact stars, count, date, quote |

- **Default set of five:** two quote headlines (A and B), a review card (C), a wall (D) and a
  rating (E). A and B share one layout and differ only in the benefit, so that pair tests which
  benefit pulls. C, D and E test the kind of proof: one voice in full, many voices, the number.
- **Skip the rating ad** under about a hundred reviews or an average of about 4.3, or when you
  can't say what the count covers. Make a third quote headline.
- **Every ad carries the brand's own line**, outside the quotation marks: the product's name and
  what kind of thing it is ("Acme Daily Chews for dogs"), and maybe one fact from the site such as
  a guarantee. Customers rarely name the category. Without it a stranger reads "melts right into
  my skin" and can't tell a cream from a foundation.
- Anything outside quotation marks is the brand speaking, and comes from the site like any ad
  copy. Never put quotation marks around the brand's words.

## 5. Make the ads

Make each one the way `meta-static-ads` steps 3 and 4 describe. The short version:

- The product is drawn into a scene from the brand's real product photos, passed as references,
  at its real size and in the scene's light. `openai/gpt-image-2.6/sunburst` kept labels and knit
  faithful in testing. `google/nano-banana-3` costs about the same and also suits a simple pack.
- Real objects, not invented ones: name the exact thing, and nothing is blank.
- All copy is typeset in HTML in the brand's own font files and rendered by headless Chrome.
  Image models never draw the quote, the name, the stars or the numbers.

What is different here:

- **No people and no pets in the picture.** Not a face, not a hand holding the product, not a dog
  beside "my dog loves these". Beside a first-person quote each reads as the customer or their
  pet. So `higgsfield/soul-v2` is not used here. Show the product in the moment the quote
  describes, with nobody in it: the sneakers on a wet doorstep in the rain, the jar beside a
  filled bowl on the counter, the stick on a pouch by the keys.
- **Customers' own photos** on the site belong to them. Use one only if the brand hands it over
  with the customer's permission, and then as it is, never through an image model.
- **Only the two quote headlines need a generated picture.** The card, the wall and the rating
  sit on flat brand colour with a real pack shot: a cut-out, or the brand's photo on a backdrop of
  the same colour with its edges faded, or it shows as a box.
- **Size.** 4:5, rendered at 1440 by 1800. Ask the image models for 4:5 at 2K. That returns 2048
  by 2560: resize it with a Lanczos filter.
- **Leave room for the words.** A quote, its name and the product line take half the frame. Say
  so as fractions: "the top 52 percent is a plain wall in #EFEDE8 with nothing on it, no window
  or door; the product sits only in the lower 40 percent". If a window still lands under the
  type, mirror the picture when nothing in it has lettering, or crop in.
- **Type.** Use the font's real curly quotation marks. With left-aligned type, hang the opening
  mark outside the left edge. Break the lines by hand at the pauses. At 1440 wide a quote
  headline usually sits between 92 and 112 pixels, the name at 40 or more, the product line at 48
  or more, and a source or date line at 32 or more. Smaller than that vanishes on a phone.
- **The quote is the biggest thing.** Then the product. Small stars above a quote headline say
  "review" before a word is read. The logo is the real wordmark.
- **The review card** is your design in the brand's fonts and colours. Don't screenshot the
  site's widget, and don't imitate the look of a known review site or app store: that borrows
  someone else's authority. Show that review's own stars, title, text and name.
- **Dates.** Show a review's date only if the site gives a real one. "2 months ago" stays in the
  table, with the day you read it.
- **Stars** are drawn as shapes in HTML, all five the same size. On a card they show that
  review's rating. On a rating ad they are filled to the exact average: for 4.4, the fifth star
  is 40 percent filled. Never five full stars beside a 4.4.
- **The numbers.** Write the average as the site shows it and never round it up. Write the exact
  count. Add what it covers and the date in small type: "Acme Runner, all colours, acme.com, as
  of 3 December 2026".
- **The wall.** Five or six quotes from different customers, each on a different point, in two
  sizes so the eye has an order. Three ways of saying "love it" is one quote.

Also write the text around each ad: two or three primary texts, a headline of about 27
characters and a button from Meta's list. A primary text may open with a quote, in quotation
marks and exact, then go on in the brand's words. The headline is the brand's words. Never
paraphrase a review and present it as a quote.

### When there is a video

A video testimonial needs the customer's real footage, handed over by the brand with the
customer's permission. There is no generated version of this.

- Upload the clip with `asset_upload`. Ask `google/gemini-4-argon` for a word-for-word transcript
  with times, and for the strongest 10 to 20 seconds.
- You may cut it down, crop it to 4:5 or 9:16, and add captions that match the words exactly, the
  logo, a product line and an end card. `meta-video-ads` has the sizes and the caption method.
- You may not generate a person, a face or a voice to deliver a review, lip-sync one, clone the
  customer's voice, or cut words together into a sentence they never said.
- A written review can become a video of type and product shots. No voice reads it out as "I":
  a generated voice saying a customer's words is a generated customer.

## 6. Check every ad

Look at each one at full size, then at phone size in the mockup.

- **Word for word, by code.** Keep each quote as one string. Check that the string is found in
  the saved page text, that your hand-broken lines joined by spaces equal the string, and that
  every quoted run in the primary texts is inside one.
- The name, the stars, the average, the count and the date match the page as read today.
- Each quote passes the claim test, and the matched claim is written down.
- No person or pet in any picture. No customer photo the brand did not supply.
- A stranger can say what the product is, from the product line or the picture.
- Everything outside quotation marks is on the brand's site today, with its qualifiers.
- The brand's rules are met, and any required small print is there at 32 pixels or more.
- Nothing sits on the type: no window frame behind a quotation mark, no product under a line.
- The pack and its label match the real ones. Each file is exactly 1440 by 1800.

Then put the five ads on one sheet and ask `google/gemini-4-argon`, as an ordinary viewer: what is each ad selling, who is speaking in the large text, does anything look invented or exaggerated, is any text hard to read, and does anything look wrong? Treat what it says as a lead, not a verdict. If the endpoint fails, try once more later, then do the look yourself at phone size and say so.

Fix what fails, with up to two retakes of a picture. To move a product, generate again with the
positions stated: an edit often returns the same picture.

## 7. Deliver

- **The quotes table.** One row for every quote used, the short ones on the wall included: the
  ad, the quote exactly, the name shown, the stars, the review date, the product it was written
  for, the link, the matched claim, a note on what was left out, and what to confirm.
- "To confirm" always holds: that the brand may use this review in advertising (its review
  tool's terms, or the customer's own yes), that the name may be shown, and that the reviewer got
  nothing free. Add anything specific, such as a claim that needs a second look.
- **A plain statement at the top:** these are drafts, and no ad runs until the brand has
  confirmed every row. You checked that the words are real. Only the brand can check permission.
- **The ads** as files, uploaded with `asset_upload` for links to share.
- **An overview:** all five in one image, each labelled with its format and what it tests.
- **A mockup in place:** ads in a phone feed, on an iPhone 17 Pro. Build a plain feed post in
  HTML (the brand's logo and name, "Sponsored", the ad, the button, the primary text) inside a
  drawn phone frame and screenshot it, so the type stays true. No app's name or logo, nobody
  else's posts. Check that the brand's small icon is not a drawing of a real person's face.
- **The rating line:** the average, the count, what it covers and the date read, with a note to
  read it again before each run.
- **The text for each ad,** and what each ad tests.
- **What it cost,** from `spend_get` with the job's budget tag.
- **What you left out and why.** The brand should know its warmest reviews can't run, and why.
- **Fonts** licensed only to the brand's own site, if any.
- Offer more: the winning benefit in the other formats, a second product, a 9:16 version with
  `stories-ads`, or a video cut if they have a customer's footage.

## Watch out for

- No invented reviews, names, stars, counts, awards or customers. No "sample" quote to be swapped
  later: a placeholder gets shipped.
- A real review can still make a false ad. Hold every quote to the claim test.
- A picture can overstate a quote. "Bought three pairs" beside three pairs is fair. A pristine
  result beside "works well" is not.
- Never put a publication's or review site's logo beside a quote it did not give.
- If there are too few usable reviews, deliver fewer ads and say so.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
