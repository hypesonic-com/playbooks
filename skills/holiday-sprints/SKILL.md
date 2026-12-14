---
name: holiday-sprints
description: "Plan and make the ads for one holiday or sale (Christmas, Black Friday, Valentine's Day, Mother's Day): a calendar worked back from the date and six static Facebook and Instagram ads, from gift ideas to the offer, the shipping deadline and after. Use for holiday ads or a seasonal campaign. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Holiday sprints"
  tags: "holiday, seasonal, sale, black-friday, gifting, campaign-calendar, meta, static"
  homepage: "https://www.hypesonic.com/playbooks/holiday-sprints"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Holiday sprints

Use this when someone wants ads for one holiday or one sale: "we need Valentine's Day ads", "plan
our Black Friday". A holiday has a clock. The shopper asks a different question each week, and
one ad can't answer them all. This playbook works back from the date, decides what each stretch
of the calendar says, and makes an ad for each.

This is a strategy playbook. It decides what to make and when each ad runs. The making is done the
way the `meta-static-ads` playbook describes, so read that one too with `playbook_get` before
step 6.

Work on your own as far as you can: ask only for what you can't find, then go. Everything below is
what worked in testing. Where it says "maybe" or "usually", use your judgment.

Three things make a sprint worth running:

- **The clock is the idea.** Each phase answers one question: what do I give, is now the time,
  will it arrive, is it too late, what now. An ad that answers last week's question is wasted.
- **Every date and every offer is on the brand's site today.** A cut-off you worked out yourself
  is a promise the brand never made. If the site doesn't say it, the ad doesn't say it.
- **The season is a layer over the brand, not a costume.** Shoppers see a hundred red and green
  ads in December. The one they place in a second is the one that still looks like its brand.

This needs a shell with a browser (Chrome) to render the ads. Without one, stop after step 4
and hand over the calendar and the copy.

## Before you start

- You need the brand's website and the holiday or sale. If none was named, take the next one the
  site already talks about (a banner, a gift guide). Failing that, the next big gifting date in
  the brand's country. Say which you chose.
- Defaults when nobody says otherwise: one sprint. That is a calendar, six static ads at 4:5
  spread over its phases, the text around each, an overview in running order and a mockup.
- Start six weeks out if you can. With less time, don't refuse and don't squeeze six weeks
  into two: see "Starting late" in step 3.
- Ask once: which country the ads run in (cut-offs differ by country), whether anything is
  planned that the site doesn't show yet (an offer, a cut-off, an end date), and what the brand
  may not say or show (supplements, health, alcohol and finance always have rules). A planned
  offer goes in an ad only when the person confirms it, and that ad is marked "run only once
  the site shows this".
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "holiday-sprints"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: the facts you found, the run ids, and what was spent.

## The five phases

Call the holiday itself "the day". For a gift holiday the phases are:

1. **Gift ideas.** From six weeks before the day to about three weeks before. The shopper asks
   "what do I give?" The ad shows the product as a gift for one kind of person.
2. **The offer.** While the offer is live. "Is now the time?" The ad states the real offer in the
   site's own words.
3. **The deadline.** The five to seven days up to the shipping cut-off. "Will it arrive?" The ad
   says: order by this day for delivery by that day.
4. **The last days.** From the cut-off to the day. "Is it too late?" The ad says what still gets
   there: a faster shipping method with its own cut-off, store pick-up, an e-gift card.
5. **After.** The two to three weeks after the day. "What now?" Exchanges for gifts that didn't
   fit, gift cards waiting to be spent, and the brand's everyday message with the season gone.

The default six ads: two for gift ideas, and one for each other phase. The two gift-idea ads
differ in one thing a marketer can test, usually who the gift is for or the price point.

A sale with no gift day (Black Friday, a summer sale) runs on the same clock. The last day of the
sale stands in for the cut-off: early access if the site announces it, the offer, best sellers
mid-sale, the last day, and after. "Extended" is said only when the site says it.

## 1. Learn the brand and its season

**The brand.** Read the site and collect its claims, fonts, logo, colours and product photos as
`meta-static-ads` step 1 describes. If the site refuses a plain fetch, load it in headless Chrome
and read the page it renders. Fonts served by a font service are licensed to the brand's own
site: say so when you deliver.

**The season sheet.** This is what a sprint adds. Write down every dated or priced fact with its
exact wording, the page it is on, and today's date. Look at the announcement bar, the home
banner, the sale page, the gift guide, the shipping policy, the returns page, the questions page
and the gift card page. You want:

- The offer: its name, the amount, the words "up to" if they are there, what it covers and
  excludes, any code, and when it starts and ends.
- Each shipping cut-off: the method, the day, the hour and time zone, the country, and the
  delivery day it promises.
- Anything that arrives at once: an e-gift card, a digital product, store pick-up.
- The returns or exchange window for gifts.
- Standing offers: the free shipping threshold, a guarantee, a bundle price, a subscription
  saving.
- Price points and how the gift guide groups things ("for her", "under $99").
- What the site calls the season. If it says "Holiday", don't write "Christmas".

**When the site lacks something**, the sprint changes shape. It never fills the gap.

- No seasonal offer: the offer ad carries a standing offer under its own name (the guarantee,
  free shipping over an amount). Never dress it as a holiday sale.
- No published cut-off: do not work one out for the ad. The deadline ad quotes the shipping
  policy's own words ("allow 3 to 5 business days to process your order") and says "order
  early". Ask the brand for a date and mark the ad "needs a date". The calendar still needs a
  stop day for every ad that implies arrival by the day: set a cautious one from the policy's
  longest time, label it "assumed", and never print it.
- Nothing that arrives at once: skip phase 4 and give its ad to the phase with the most days
  left. Don't promise late delivery the site doesn't.
- An offer or code in the brand's live ads but not on its site: leave it out and report it. In
  testing a brand's ads still carried an autumn code its site no longer showed.

## 2. Read the ad library for the season

Three looks. Read each endpoint's schema with `endpoint_get` first. Find the brand with `meta/ad-library/advertisers`: try the shortest form of its name, and choose the page by category, followers and Instagram handle, not by the verified mark.

**This season, the brand's own ads.** `meta/ad-library/search` with the `advertiser_id`, the
`country` and `sort: "newest"`. Ads whose `started` falls in the last eight weeks are this
season's. They tell you three things:

- Which phases are already covered. In testing a brand had 26 gift-idea ads live and nothing for
  its sale, its cut-offs or its gift card. The sprint went where the gaps were.
- The seasonal look the brand has chosen this year. If there is one, yours follows it (step 5).
- Which offers it advertises, to check against the site.

To check one phase in a brand with many ads, add `contains` with its words, such as "order by":
only the ads whose copy or headline has them come back, with a `skipped` count for the rest.

**Last season, the brand's own ads.** The same search with `status: "all"`, a `start_date` eight
weeks before last year's day, an `end_date` three weeks after it, and no `country`. Be ready for
nothing. Meta keeps a stopped ad only if it ran in the EU within the last year, or is political.
So a brand that only advertises in the US comes back with `total: 0`: its old ads are gone from
the library. That is not an error, so don't retry.

**Last season, someone else's.** When the brand's own history is empty, read a neighbour's clock:

- A brand in the same category that sells in Europe, by its `advertiser_id` with the same dates.
- Or a phrase search: `query` such as "order by for Christmas delivery" with the same dates and
  no `country`. This returns last year's deadline ads from many shops.

Read `started` and `ended` on each ad: together they are the calendar that brand ran. In testing
a pet food brand began its seasonal ad eight weeks out and stopped it two days after the day.
Shops began "order by" ads five to nine days before their cut-off and stopped them on it. New
year ads began in the first week of January with every seasonal cue gone, and standing offer
ads ran straight through. Take the timing and the kinds of message. Never the offer, the dates,
the words or the look: they are last year's, and someone else's.

Results are long: a full page is about 30 ads and 45,000 characters. On the two last-season
looks you are reading dates, so pass `previews: false`, which leaves out the preview links, about
a third of the answer. Copy one line per ad into your note (id, started, ended, headline). Where
you kept the previews, each ad's `preview` link expires: download the ones you want at once and
look at them on one contact sheet, labelled with their dates.

## 3. Build the calendar

Start from the day and write in every dated fact from the season sheet. The phases fall between
them. Make a table with one row for each ad: the phase, the start day, the stop day, the message,
and the fact it rests on with its page.

- **Every dated ad has a stop day.** An ad that says "order by Dec 10" and is still running on
  Dec 11 is the worst mistake in this format. The stop is the cut-off's own hour and time zone.
  If the site gives a day and no hour, stop the evening before, or ask.
- **An offer with no end date** runs until the site drops it. Say so, and say that someone has to
  look at the site each morning.
- **A deadline ad starts five to seven days before its cut-off.**
- **Leave time for review.** Meta's help pages say most ads are reviewed within 24 hours and some
  take longer, so submit each ad two days before it starts. They also say a big edit sends an
  ad set back into its learning phase, so add each phase's ad as a new ad. Don't edit a live one.

**Starting late.** With fewer than six weeks, drop the phases that are past and spread the six
ads over what is left, most ads to the phase with the most days. If the brand already runs ads
for a phase, leave that phase to them. With under a week to the cut-off, lead with the deadline.
Say in the calendar what was skipped and why.

## 4. Write the six ads

Do this before any picture is made.

**One campaign, six moments.** Give the set one system: the same logo position, the same type,
the same place for the headline. A shopper who saw the first ad should know the third at a
glance. What changes is the line, the picture and the **clock line**: one short line in a fixed
place that carries the phase's fact ("Holiday Sale: up to 30% off", "Standard shipping, order by
11:59am PT").

**What each phase's ad says:**

- **Gift ideas.** Who it is for, and what they get from it, benefit first. Name the kind of
  product: a stranger should know what is in the box. No urgency yet.
- **The offer.** The offer as the site words it. "Up to" stays "up to". Type a code exactly.
  Exclusions go in small print of 30 pixels or more. If they don't fit, lead with another fact.
  Picture a product the offer covers, not a full-price one.
- **The deadline.** The date is the headline: "Order by Dec 10 for delivery by Dec 24." The
  method, hour and time zone go in the clock line. This ad can be mostly type.
- **The last days.** What still works, with its own cut-off. For an e-gift card, the site's
  words on how it arrives. Picture its card art on an iPhone 17 Pro screen: a plastic card in
  the picture says something ships.
- **After.** A fact that is true after the day: the exchange window, with the purchase dates it
  covers. No "sale" unless the site publishes one.

**Rules for dates and urgency:**

- Write dates as dates: "Dec 10", not "Thursday", "tomorrow" or "3 days left". The ad runs for
  days, and a countdown in a still picture is wrong the next morning.
- The only urgency is real: a published cut-off or a published end. No "selling fast", no
  "limited stock", no "last chance" without an end date.
- One claim per ad. Don't stack the sale, the deadline and the guarantee in one.

Write the text that goes around each ad as well: primary text of 50 to 150 characters with the
point first, a headline of about 27 characters, and a button from Meta's list. The same rules
for dates apply.

If anyone is there to look, show the calendar and the six lines and get a yes first.

## 5. Decide how seasonal the look goes

**If the brand has a seasonal look this year, follow it.** Its site and its live ads (step 2)
show how far it goes: a seasonal colour, snow, a ribbon. That choice is the brand's, even where
it breaks the rules below: in testing a brand with a blue logo ran it in red for the season. Use
only the font files you can get. If the look uses a script face you have no file for, leave it
out. Don't imitate it.

**If it has none, add one layer and no more.** The brand stays in everything that is designed:
the fonts, the colours, the logo, the layout, the voice. The season enters only through things
that could be in the photograph:

- First choice: the setting and the light. Snow on a doormat, a low winter sun.
- Second: one prop. A ribbon or paper in the brand's own colours, a stocking.
- A seasonal colour only if it is already in the brand's palette.

**Never:** a hat on the logo, a recoloured logo, a script "Merry Christmas" in a font the brand
doesn't own, snowflake borders, clip-art, red and green on a brand that is neither.

**Two tests.** Cover the seasonal prop: is it still plainly this brand's ad? Then cover the logo:
would someone who knows the brand still name it? Fail the first and the season is a costume.

**The season fades as the clock gets louder.** Gift-idea ads carry the most season. Deadline ads
are mostly type. After the day there is none.

**A gift is the product, not a box.** A closed wrapped box could hold anything. Show the product
with a ribbon, or half out of its wrapping.

## 6. Make the ads

Make each one the way `meta-static-ads` steps 3 and 4 describe. The short version:

- People come from `higgsfield/soul-v2` (four takes, pick one, a specific styled outfit), then
  are posed and placed with `google/nano-banana-3`. Many seasonal ads need no person.
- The product is drawn into the scene from the brand's real product photos, passed as
  references, at its real size. `google/nano-banana-3` does this well for a simple product.
  Use `openai/gpt-image-2.6/sunburst` when the label has small text.
- Real objects, not invented ones. Nothing is blank.
- All copy is typeset in HTML in the brand's own font files and rendered by headless Chrome.
  Image models never draw it.

What is different here:

- **Size.** 4:5 at 1440 by 1800, JPG or PNG. Meta's Ads Guide (image ad, Facebook Feed) gave this
  when checked. Read it again before a big job. Ask the image models for 4:5 at 2K.
- **Say where the type goes, in fractions.** "The top 40 percent is plain snow, out of focus"
  works. "Leave room at the top" puts the product under the headline. Keep the subject out of
  the strip where the clock line sits as well.
- **Give sizes against something in the picture.** Centimetres alone get ignored: in testing,
  18 cm treat bags came out as big as the dog beside them. "No taller than the dog's head is
  long, at the same distance from the camera" fixed it.
- **Name the seasonal layer in the prompt and stop there.** "One red satin ribbon across the
  toe" gets one. "Festive" or "holiday" gets baubles, pine, lights and a red bow together.
  Give ribbon and paper as hex colours from the brand's palette.
- **Type sizes.** At 1440 wide: headline 100 to 140 pixels, clock line 40 or more, small print
  30 or more. Break lines by hand and keep a date together on one line. Set the longest
  headline first and use its size for all six: a wide display face holds only about 18
  characters a line at 112 pixels. If a line won't fit, or the subject reaches into the type,
  shorten the headline. Don't shrink one ad's type.
- **Keep each ad's HTML.** A changed cut-off is then a one-line edit and a new render.
- Rendering that works: `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars
  --window-size=1440,1800 --screenshot=out.png page.html`, with a fresh `--user-data-dir` for
  each render and a time limit.

## 7. Check the sprint

Load the site again on the day you deliver. Offers change in the middle of a season.

- Every date, hour, amount and code in every ad, and in the text around it, matches the site
  today, word for word. "Up to" is still there.
- Each cut-off names its shipping method, and the hour and time zone where the site gives them.
- Every dated ad has a stop day in the calendar.
- No date you worked out. No urgency the site doesn't state. No offer from an old ad.
- The six look like one campaign, and none looks like another.
- Both tests from step 5 pass, and the after ad carries no season.
- A stranger can say what the brand sells, and what to do by when, in a second or two.
- The real logo and fonts. Every word spelled right. The brand's rules are met. A real pack
  brings its own printed claims into the ad: read them against the rules too.
- No signs of generation: warped text, a product that is not quite the real one, a blank label,
  a ribbon that passes through the product, a pack the wrong size for what is next to it.
- Each file is exactly 1440 by 1800.

Then put the six on one sheet, with nothing on it but the ads, and ask `google/gemini-4-argon` as an ordinary shopper: for each ad, what is offered and by when? Are any two dates or offers in conflict? Do these look like one brand? Does anything look wrong or hard to read? Treat what it says as a lead to check, not as a verdict. If the endpoint is down, do this look yourself at full size, and say that you did.

Fix what fails, with up to two retakes of a picture. To move a subject, generate again with the
positions stated. An edit often returns the same picture.

## 8. Deliver

- **The calendar** as a table, and as one image: a strip of days with each ad over the days it
  runs, and the cut-offs marked.
- **The six ads** as files, and one overview that shows them in running order with each one's
  phase and dates under it. Upload the overview and the ads with `asset_upload` for links.
- **A mockup in place:** three ads from different phases, side by side, each in a phone feed on
  an iPhone 17 Pro. Build a plain feed post in HTML (the brand's logo and name, "Sponsored", the
  ad, the button) inside a drawn phone, and screenshot it. No app's name or logo. Check the
  small round logo is not a drawing of a real person's face.
- **For each ad:** the start day, the stop day and hour, the text around it, the fact it rests
  on with its page, and what it tests.
- **A swap list:** what changes if the brand publishes a new offer, cut-off or end date, and
  which ads are marked "needs a date" or "run only once the site shows this".
- **What you found:** which phases the brand already covers, what last season's ads showed, and
  any offer in its ads that its site no longer shows.
- **What it cost,** from `spend_get` with the job's budget tag.
- **What to confirm:** every date and offer, again, on the morning each ad starts.
- Offer more: the deadline ad at 9:16 with `stories-ads`, a video with `meta-video-ads`, or the
  next holiday's sprint, with the day its six weeks begin.

## Watch out for

- Never work out a cut-off, an end date or a saving. Quote the site or leave it out.
- No invented statistics, reviews, prices, awards or customers. No real people's faces.
- Other brands' seasonal ads give timing and structure, never identity.
- Health, finance and other regulated products need the brand's own wording and small print.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
