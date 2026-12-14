---
name: competitor-ad-remakes
description: "Find a competitor's longest-running Facebook and Instagram ads in the Meta Ad Library (the Facebook Ad Library), say why each one works, and make your own brand's versions as static image ads. Use for competitor ad research, \"spy on competitor ads\" and \"make ads like theirs\". Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Competitor ad remakes"
  tags: "meta, ad-library, competitor-ads, competitor-research, facebook-ads, instagram-ads, remake, static"
  homepage: "https://www.hypesonic.com/playbooks/competitor-ad-remakes"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Competitor ad remakes

Use this when someone wants ads based on what already works for a competitor: "what is X running?",
"find their best ads", "make us ads like theirs". Meta lists every ad a brand is running on
Facebook and Instagram in its public Ad Library. This playbook finds the ones a competitor has kept
running longest, says why each probably works, and remakes the idea for your brand.

This is a strategy playbook. It decides what to make. The making is done the way the
`meta-static-ads` playbook describes, so read that one too with `playbook_get` before step 5.

Work on your own as far as you can: ask only for what you can't find, then go. Everything below is
what worked when this was tested. Where it says "maybe" or "usually", use your judgment.

Three things make a remake worth running:

- **Pick by time, not by taste.** The library shows no results, only dates. An ad a brand is still
  paying for after a month or more is one that is probably earning its keep. Your favourite is not
  evidence. The oldest ad still running is.
- **Borrow the idea, never the layout.** What you take from a direct competitor is the thinking:
  which worry or benefit the ad leads with, and what kind of proof it shows. How the ad looks
  stays with them. A remake that looks like theirs reads as a knock-off, to shoppers and to them.
- **Everything in the remake is true for your brand.** Their numbers, awards and offers are their
  facts. Each one has to be replaced by a fact from your brand's own site, or the idea is dropped.

This playbook needs a shell with a browser (Chrome) to render the ads. Without one, stop after
step 4 and hand over the picks and the remake cards.

## Before you start

- You need the brand's website and one or more competitors. If the person named none, propose three
  direct competitors (brands a shopper would weigh against this one) and get a yes. If nobody is
  there to answer, pick the largest one and say so.
- Defaults when nobody says otherwise: one competitor, its three to five strongest long-running
  image ads, and one remake of each as a static 4:5 ad. That gives three to five ads that each test
  a different borrowed idea.
- Decide which of the brand's products the remakes are for. Usually its bestseller, or the one
  closest to what the competitor's winners sell.
- Ask whether a video remake is wanted if the competitor's winners are mostly video. Video costs
  dollars an ad, not cents, so don't start one unasked. See "When the winner is a video".
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes `estimate: true`. The pictures are most of the cost.
- Pass `playbook: "competitor-ad-remakes"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: the ads you picked, the run ids, and what was spent.

## What the Ad Library can and can't tell you

Check these against Meta's own pages before a big job, because they change: the "Ad Library tools"
page on Meta's transparency site for what the library holds, and the Meta Ads Guide (image ad,
Facebook Feed) for the sizes.

- **It lists every ad that is running now**, for any brand, in any country.
- **It mostly forgets ads that have stopped.** Meta keeps stopped ads mainly for political ads and ads
  shown in the EU. For an ordinary brand in the US, a search for stopped ads comes back empty. So
  "longest running" means: still running, with the earliest start date.
- **It shows no spend, reach or results** for ordinary ads. Running time is the only signal you get.
- **The size to make:** Meta's guide recommends 4:5 at 1440 by 1800 pixels for a feed image, JPG or
  PNG, and no smaller than 600 by 750. Around the ad it recommends a headline of about 27
  characters and primary text of 50 to 150 characters. If `meta-static-ads` gives a smaller size,
  use this one.

## 1. Learn your own brand first

Do this before you look at the competitor, so you judge their ads by what your brand can truly say.

- **The site.** Read the home page and the pages of the products you will advertise. Write down
  every claim and number with its qualifiers exactly as written, every offer live today, and how
  the brand talks. This list is the only source of facts for the remakes. If the site refuses a
  plain fetch, load it in a headless browser and read the page it renders.
- **Fonts, logo, colours, product photos.** Take the real ones, as `meta-static-ads` step 1
  describes. Upload the product photos with `asset_upload`. Fonts served by a font service are
  licensed to the brand's own site: say so when you deliver.
- **Its own ads.** Look the brand up the same way you will look up the competitor (step 2) and
  make the same contact sheet. You need this for two things. Its own ads show its look, which is
  where your layouts will come from. And they show which ideas it already runs: in testing, two of
  a competitor's four long-running ideas were ones the brand had been running for longer.
- **Its rules.** Ask once for anything the brand may not say or show. Regulated products
  (supplements, health, finance, alcohol) always have some.

## 2. Find the competitor's ads

Read each endpoint's schema with `endpoint_get` before its first run.

**Find the advertiser.** `meta/ad-library/advertisers` takes a name and returns the pages that
match: each with a name, a category, whether it is verified, its likes, its Instagram handle and
followers, and an `advertiser_id`.

- Many pages share a name: country pages, shops, fans, fakes. Choose the one in the right category
  with the most followers, and check its Instagram handle against the one on the brand's site.
  Don't rely on the verified mark: well-known brands' main pages often come back unverified.
- Try the shortest form of the name. "Acme" finds a brand that "Acme Beauty" misses, and the other
  way round a longer name can return only salons and fan pages.

**List its ads.** `meta/ad-library/search` with that `advertiser_id`. Also pass `country` (where
your brand sells), and `media_type: "image"` when you want statics. You get:

- `total`, the number of ads that match, and up to 30 `ads` on the first page and 10 on each later
  one. If there are more, a `next_cursor` to pass back as `cursor` with the same filters.
- For each ad: `id`, `url` (its page in the library), `started`, `ended`, `active`,
  `days_running`, `format`, `headline`, `body`, `link_description`, `cta`, `link` (where it clicks
  to), `platforms`, `versions` and `preview`.
- `started` is the day it began. For a running ad, `ended` is only the last day it was seen.
  `days_running` is how long it has run so far.
- `format` is one of: `image`, `video`, `carousel`, `dco` or `dpa`.
  - `dco` is one ad with several versions of its picture or text that Meta mixes. Most brands'
    statics show up as this, and an image filter includes them. `versions` counts them.
  - `dpa` is a catalogue ad, filled in from the product feed. Skip these: nobody designed them.
- `preview` is a link to the first version's picture at full size, or to one frame of a video. A
  plain download fetches it. It expires, so download every preview straight away.
- An image search can still return a video: a `dco` ad may hold videos, and you only learn that
  from its preview frame or from the full lookup in step 3.

**Ask for the long-runners.** The library has no "sort by oldest": the default order puts the
most-seen ads first, without numbers, and the oldest can sit on any page. So don't read every
page. Pass `min_days_running: 30` and leave `status` as `active`: only ads live now that started
30 days ago or more come back. It sets `end_date` for you, so don't pass both. For your own brand
in step 1, leave it out and read the first page or two: you want every idea it runs.

**Keep the answers small.** A full page is about 30 ads and 45,000 characters, and each page costs
a lookup. A big advertiser can have a few hundred ads. So size the list first: add
`previews: false` (the preview links are about a third of an answer) and `limit: 10`, and read
`total`. If it is far above 30, raise `min_days_running` to 90 and look again. Then run the search
you settled on in full, with previews, and follow `next_cursor` to its end. Don't page with a
`limit`: `next_cursor` moves on a whole page, so the ads cut off are passed over. Sort by
`days_running`, copy what you need into your progress note (id, started, days running, format,
versions, headline, the first line of the body, the link) and work from that.

**Make a contact sheet.** Put every downloaded preview into one image, oldest first, each labelled
with the last digits of its id, its start date and its format. Look at it. Ads can't be judged from
their text alone, and the sheet shows at a glance which ideas the brand repeats.

**If there is little to find.** Some brands refresh everything monthly, and some barely advertise.

- Fewer than three ads past 30 days: lower `min_days_running` to 14, then 7, take the
  longest-running ones there are and say how long each has run. Three weeks is weaker evidence
  than three months. Say that too.
- Nothing useful at all: use a second competitor, and say which and why.
- Don't search for stopped ads to fill the gap. See above: they are not there.

## 3. Pick the winners

**How to read running time:**

- 30 days or more: probably a winner. 90 days or more: almost certainly one. Brands stop paying for
  ads that lose.
- A survivor says more than a batch. One ad from August still running among ads from November was
  kept on purpose. Twelve ads that all started on the same day last month say only that a campaign
  launched.
- The same idea in several ads, or one ad with many versions, means the brand is putting more
  money behind that idea. Count it as one idea, and a strong one.

**What to skip:**

- Catalogue ads (`dpa`).
- Ads tied to a date: a holiday set, a sale, a launch. Their running time is set by the calendar.
- Ads for a kind of product your brand doesn't sell.
- Ads whose whole point is a fact your brand can't match. "Number one at a big retailer" is no use
  to a brand that isn't.
- Ideas your brand already runs. Don't remake those: report them. "Their longest-running idea is
  one you have run since July" is a finding the person wants, and it frees a slot for a new idea.

**Pick three to five, each a different idea.** Two ads that make the same argument are one pick.

**Get each pick in full.** `meta/ad-library/get` takes the ad's `id` or `url`. It returns the same
fields, plus `images` for a single-image ad, or `cards` for the rest: one entry for each version or
carousel card, with its own picture or video link, headline, body and link. It also saves the
pictures and videos to your library as assets, up to ten, which don't expire. Look at every version
at full size. If a pick turns out to be a video, see "When the winner is a video".

**Say why each one probably works, in one line.** Name the idea, not the look. Ideas come in
familiar kinds, and naming the kind makes the next step easier:

- **A worry named.** It opens on something the buyer already frets about.
- **The product in its hardest moment.** A rain shoe in a puddle. A stain on a white shirt.
- **A stack of proof.** Ratings, counts, awards, test results.
- **The range.** Every shade, size or flavour at once: "there is one for you".
- **A use.** The product claimed for one occasion: travel, the commute, a gift.
- **A routine.** The product as one small daily habit.
- **A lesson.** Signs to look for, a mistake to avoid, with the product as the answer.
- **A before and after, or with and without.**
- **Someone else saying it.** A review, a comment, a message, in a format people know from their
  phones.
- **An offer.**

Write "probably". You are reading dates, not results. `google/gemini-4-argon` can look at an ad as an ordinary viewer and say what it takes from it, if you want a second opinion.

## 4. Decide what to borrow

Do this in writing, before any picture is made. Every ad has three layers, and a direct
competitor's ad gives you only the first.

| Layer | What it is | From a direct competitor |
|---|---|---|
| The idea | What it leads with, who it talks to, the kind of proof, offer and format | Take it |
| The look | Layout, crop and camera angle, backdrop, setting, colours, type style, props | Leave it |
| The identity | Their product, pack, people, pets, logo, name, words, claims and numbers | Never |

**Why this is stricter than the usual rule.** Other playbooks say a reference ad gives its
structure, never its identity, and structure there includes the layout and the light. That holds
when the reference comes from another category: nobody mistakes a soap ad for the bank ad whose
layout it borrowed. A direct competitor is different. The same shoppers see both ads in the same
feed in the same week. The same kind of product in the same layout reads as a copy, makes your
brand look like the follower, and gives the competitor grounds to complain. So from a direct
competitor, only the idea crosses.

**Where the look comes from instead.** From your own brand first: its site, its packaging, its own
ads, its fonts and colours. If the brand has no look to build on, take the layout from a reference
outside the category, under the usual rule in `meta-static-ads`: structure, never identity.

**When the idea brings a setting with it.** A rain shoe wants rain, a sunscreen wants a beach. If
the competitor used the obvious setting, yours will look like theirs however you arrange it. Put
the same proof somewhere else: the water test in a studio on your brand's colour, not under their
storm sky.

**When the format is the idea.** A reminder on a phone, a reply to a comment, a checklist, a
comparison table: formats like these belong to nobody. You may use the same kind of format. Build
it your own way: a different arrangement, your own scene, your own words.

**Write a remake card for each pick:**

1. **Their ad:** the id, the link, the days running, and your line on why it works.
2. **Borrowed:** one sentence that names no visual detail. "Shows the whole shade range so every
   shopper finds theirs" is an idea. "A grid of dots on white" is a layout.
3. **The same job, done with your facts.** Find the fact on your brand's site that does what
   theirs did. Their "30 shades" becomes your real range, in your site's own words. Their rating
   becomes yours, with its source. If your brand has no fact for the job, the idea doesn't
   transfer: pick another ad. Never fill the gap with an invented number, review or comment.
4. **Changed:** how your version differs in composition, in setting or backdrop, in colour and in
   type. All four should differ. If only the product and the logo changed, it is a knock-off.
5. **The headline,** benefit first, in your brand's voice. It shares no phrase of three or more
   words with theirs, and none of their coined words.
6. **The picture,** in a line.

**Two tests before you generate:**

- **Cover the logos.** Picture their ad and yours side by side, small, with the logos and products
  covered. Would a shopper say one brand made both? Then it is too close. Change the look again.
  Do this test once more on the finished ad. A plan that differs on paper can still come out in
  the same colours and mood.
- **Read it without theirs.** A stranger who never saw their ad should get yours in a second or
  two. A remake that only makes sense as an answer to the original is the wrong ad.

Don't name or show the competitor in the remake. An ad that compares brands needs proof for every
comparison and is a different job.

If anyone is there to look, show the cards and get a yes before you generate.

## 5. Make the remakes

Make each one the way `meta-static-ads` steps 3 and 4 describe. Read it with `playbook_get`. The
short version:

- The picture is made in passes into one photograph. People come from `higgsfield/soul-v2` (four
  takes, pick one, a specific styled outfit), then are posed and placed with
  `google/nano-banana-3`.
- The product is drawn into the scene from the brand's real product photos, passed as references,
  at its real size and in the scene's light. `google/nano-banana-3` often does this well for a
  simple pack. Use `openai/gpt-image-2.6/sunburst` when the label has fine detail or small text.
- Real objects, not invented ones: name the exact thing ("an iPhone 17 Pro"), and nothing is blank.
- The headline, any subline, the button and the small print are typeset in HTML in the brand's own
  font files and rendered by headless Chrome. Image models never draw the copy.

What is different here:

- **Never give the competitor's ad to an image model as a reference.** In `meta-static-ads` you
  may pass a reference ad for its composition. Here the composition is exactly what must not come
  across, and models carry it over, with the product. Describe your own picture in words from the
  remake card.
- **Size.** 4:5, rendered at 1440 by 1800. Ask the image models for 4:5 at 2K, so the picture is
  not stretched to fill it.
- **Leave room for the type.** Say in the prompt where the empty area is, and ask for a plain
  backdrop in a named hex colour where the picture has to meet flat colour.
- **Make the pack sit in the scene.** A jar or bottle drawn in straight on, evenly lit and too
  large reads as pasted. Give its real height against something in the picture ("about 9 cm tall,
  lower than the dog's bowl is wide"), ask for it turned a little, lit from the same side as the
  subject, with a shadow on the floor. If it still looks stuck on, fix it with one edit pass: the
  picture as image 1, the pack photo as image 2, and only the pack to change.
- **Stage products the way people keep them.** Shoes come in pairs, by the door. Four odd shoes in
  a row on a bench reads as generated.
- **Type sizes.** At 1440 wide, a headline usually sits between 100 and 140 pixels and a support
  line at 44 or more. Set each headline in one style.
- **Small print.** A footnote or a required legal line has to be readable on a phone: at this
  size, set it at 30 pixels or more. If the claim needs more small print than fits, choose another
  claim.
- **One remake for each pick.** That is the test: three to five ideas, each proven for a
  competitor, now in your brand's look. Name them A, B, C and write down what each one tests.
  Don't make three layouts of one idea unless asked.
- Rendering that works: `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars
  --window-size=1440,1800 --screenshot=out.png page.html`, with a fresh `--user-data-dir` for each
  render and a time limit.

Also write the text that goes around each ad: two or three primary texts with the point in the
first 125 characters, a headline of about 27 characters, and a button from Meta's list. Write them
from your brand's claims. Their primary text stays with them, like their headline.

### When the winner is a video

Many brands' longest-running ads are videos. Don't flatten one into a still without saying so.

- List them with `media_type: "video"` and the same `min_days_running`. The `preview` is a single
  frame. `meta/ad-library/get` saves the video itself as an asset.
- Give that asset to `google/gemini-4-argon` and ask for the hook in the first two seconds, each
  beat with its time, every word said or shown, and the call to action.
- Write the same remake card. For a video, the idea is the kind of hook, the kind of proof and the
  order of the beats. The look is the shots, the setting, the casting and the edit. The identity
  adds the talent, the voice, the lines and the music.
- Then follow `meta-video-ads`. Collect the look frames and the movement clip as its step 2 says,
  from the ad you remake and others of its format, then go on from its step 3, with your card
  standing in for the reference its step 2 asks for. It makes ads with one speaker: a skit or a
  scene with two people needs a new idea, not a remake. Quote it first: that playbook gives the
  cost of an ad.
- A static that carries a video's idea is a fair cheaper option. Offer it as that.

## 6. Check every remake

Look at each one at full size, then at phone size.

- **Side by side with the original, logos covered:** nobody would say the same brand made both.
  Look at the colour and the mood as well as the layout.
- Nothing of the competitor's came across: not the product, the pack, the colour scheme, a person,
  a pet, a phrase, a claim or a number.
- Every claim is on your brand's site today, with its qualifiers and any small print it needs.
  Every offer is live today.
- A stranger who never saw the original can say what your brand offers, in a second or two.
- The brand's rules are met.
- The real logo and the real fonts. Every word spelled right.
- No signs of generation: waxy skin, extra fingers, warped text, a product that is not quite the
  real one, a blank label, a phone or car that is no real model.
- The file is exactly 1440 by 1800.

Then give `google/gemini-4-argon` each pair, the original and the remake, and ask as an ordinary viewer: are these from the same brand, what is the second one selling, does anything in the second look copied from the first, and does anything look wrong or hard to read? One image that holds all the pairs in rows, with nothing on it but the ads, does this for the whole job in one look. In testing it caught a pasted-looking jar, an odd line-up of single shoes and a footnote too small to read. Treat what it says as a lead to check, not as a verdict.

Fix what fails, with up to two retakes of a picture. A remake that still fails is better left out
and named than delivered weak.

## 7. Deliver

- **A side-by-side for each remake:** their ad on the left with the brand's name, the start date
  and the days running; yours on the right; and under them three short lines: why theirs probably
  works, what you borrowed, what you changed. Put all of them in one image.
- **The remakes** as files, uploaded with `asset_upload` for links to share.
- **A mockup in place:** each remake in a phone feed, on an iPhone 17 Pro. Build a plain feed post
  in HTML (the brand's logo and name, "Sponsored", the ad, the button) inside a phone frame, and
  screenshot it. No app's name or logo, and nobody else's posts. For the small round picture
  beside the brand's name, use the logo, and check first that the brand's icon is not a drawing
  of a real person's face.
- **A table:** each competitor ad with its link, its start date and days running, the idea in a
  line, and the remake's file and headline.
- **The text for each ad:** the primary texts, the headline and the button.
- **What each remake tests,** in a line each.
- **What it cost,** from `spend_get` with the job's budget tag.
- **What you found on the way:** which of the competitor's ideas the brand already runs, which
  ones didn't transfer and why, and which winners were videos.
- **What to confirm:** any claim the brand should check before the ads run, any customer review
  you quoted, any font licensed only to the brand's site, and how strong the evidence was (how
  long the picked ads had run).
- Say that the side-by-side is a working document. It contains the competitor's ad, so it is for
  the team, not for publishing.
- Offer more: a second competitor, two more versions of the strongest remake, the video winners,
  or the same search again next month to see which of their ads survived.

## Watch out for

- Running time is evidence, not proof. Big brands leave weak ads on. Say "probably".
- Never copy a layout from a direct competitor. Never pass their ad to an image model.
- Their numbers, awards, ratings and offers are theirs. Yours come from your brand's site.
- No invented statistics, reviews, comments, press quotes, prices, awards or customers. If the
  borrowed idea is "someone else saying it", use a real review from the brand's site, word for
  word and without the reviewer's name, or pick another idea.
- No real people's faces. Nobody from the competitor's ad, and no look-alike.
- Don't name, show or hint at the competitor in the ad.
- Health, finance and other regulated products need the brand's own wording and any required small
  print. A competitor getting away with a claim doesn't make it safe for you.
- A lookup that finds no advertiser is usually the wrong form of the name, not a brand with no ads.
- For plain clothes, say "plain, no print, no numbers, no lettering", or the model adds its own.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
