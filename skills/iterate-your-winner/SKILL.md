---
name: iterate-your-winner
description: "Take a brand's best ad on Facebook or Instagram and make five test variants that each change one thing (hook, picture, offer, proof, format, call to action or colour) and keep the rest identical, named for Meta Ads Manager so a media buyer can read back what beat the winner. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Iterate your winner"
  tags: "meta, iteration, creative-testing, variants, winner, static, ab-test, strategy"
  homepage: "https://www.hypesonic.com/playbooks/iterate-your-winner"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Iterate your winner

Use this when a brand already has an ad that works on Facebook or Instagram and wants to know what
would beat it. You take the winner apart, then make a small set of variants. Each variant changes
one thing and keeps everything else the same, so when one of them wins, the brand knows why.

This is a strategy playbook. It decides what to make. The making itself follows `meta-static-ads`
for a still image and `meta-video-ads` for a video: read the one you need with `playbook_get`.

Work on your own as far as you can: ask only for what you can't find, then go. Everything below is
how good rounds were made. Treat it as what usually works, not as a script: where it says "maybe"
or "usually", use your judgment for this brand.

Three things make a round of variants worth running:

- **One change each.** A variant that changes the headline and the picture can win or lose and
  teach nothing, because nobody can say which change did it.
- **Everything else really is identical.** The same picture, the same fonts at the same size in
  the same place, the same logo. You change the winner's own file, you don't make a look-alike.
- **Names that can be read back.** Each file is named so a media buyer can paste the name into
  Ads Manager and, weeks later, read from the name alone what was changed.

This playbook needs a shell with a browser (Chrome) to render the variants. Without one, stop
after step 4 and hand over the plan: the table of variants, their names and their copy.

## Before you start

- You need the brand's website and the winning ad. Ask for everything in one message, then go on
  with what you get.
- **The winner.** Any of these will do:
  - The file itself. Best of all is the working file, or the picture without the type on it.
  - A link. For an ad in the Meta Ad Library, pass the link or the id to `meta/ad-library/get`.
    For a public Instagram or TikTok post, use `hypesonic/media-fetch`. If it brings back no
    picture for a still post, ask for the file.
  - A description ("the one with the white sneaker on the cobbles"). Find it among the brand's
    ads as described under "If nobody can name the winner".
- **The results, if they have them.** Ask which number made it the winner (click-through rate,
  cost per purchase, return on ad spend, or simply the most spend), over what period, and whether
  it is still strong or fading. This is not required. It changes which elements you test first.
- **Their naming habit.** Ask for one ad name from the account. If they have a convention, yours
  has to fit inside it.
- Defaults when nobody says otherwise: a static winner, five variants, in the winner's own ratio.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`.
- Pass `playbook: "iterate-your-winner"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

**If nobody can name the winner**, propose one and say how you chose it:

1. Find the brand with `meta/ad-library/advertisers`. Several pages can share a name: check the
   Instagram handle and the follower count against the website before you trust an id. If the full
   name finds nothing, try the shortest form of it.
2. List its ads with `meta/ad-library/search`: pass the `advertiser_id`, `status` of `active`,
   `media_type` of `image`, the `country` the brand sells in, and `min_days_running` of 90, so
   only ads that started 90 days ago or more come back. If nothing does, try 60, then 30. Add
   `previews: false` for a smaller answer, unless you are looking for an ad from a description.
3. Read `days_running` on each ad. The proposal is the designed ad that has been active longest:
   brands switch off what doesn't pay, so an ad still running after months is usually a winner.
4. Skip catalogue ads (`format` of `dpa`). Meta fills those from a product feed, so there is no
   designed picture to iterate. A `format` of `dco` is fine: it means Meta mixes a few pictures or
   texts inside one ad.
5. Fetch it with `meta/ad-library/get`, which saves its pictures as assets. One ad often comes
   back with two or three pictures: a square or 4:5 one for feeds and a tall one for Stories.
   Work on the feed picture unless asked otherwise, and look at the others: they show what the
   brand is already trying.
6. Say plainly that "longest running" is a stand-in for "best performing", show the ad, and ask
   for a yes. If nobody is there to answer, go on and write the assumption down.

## The specs

Checked against Meta's own pages. Re-check before a big job: the Meta Ads Guide pages for image
ads in Facebook Feed and Instagram Feed, and the Marketing API reference page for the Ad object.

- **File:** JPG or PNG, up to 30 MB.
- **Ratio:** keep the winner's. A new ratio is a second change. Feeds take 1:1 and 4:5 (Meta
  recommends 4:5), Stories and Reels take 9:16.
- **Size:** render at the winner's own pixel size, which is usually 1080 wide. Meta's guide
  recommends 1440 by 1800 for 4:5 and asks for at least 600 wide. Go larger only when you have
  the winner's source file at that size: enlarging a 1080 file adds nothing.
- **Ad names:** Meta's reference says an ad's name is required, is free text and may hold emoji.
  It states no length limit. The tools that push names into Meta cut ad and campaign names at 400
  characters and ad set names at 100. Stay under 100, and aim for under 60 so the whole name shows
  in the Ads Manager column.
- **Ads per ad set:** at most 50. Meta's creative testing tool has compared up to five ads at a
  time, which is why the default round is five. Some accounts allow more: check in the account.
- **URL parameters:** Meta can write the ad's name into the landing page link with
  `utm_content={{ad.name}}`. It stores the name the ad had when it was first published, so the
  names must be right before the ads go live.

## 1. Research the brand

Short, because the winner already tells you most of it.

- **The site.** Read the home page, the page the winner links to, and any offers page. Write down
  every claim and number with its qualifiers exactly as written, every offer on show today, the
  rating and the review count, the guarantee. This list is the only source of facts for new copy.
  If the site refuses a plain fetch, load it in a headless browser and read the page it renders.
- **The winner's fonts.** The winner is the reference, not the website: ads are often set in a
  different typeface, or a different cut of the same family, from the site.
  - Look first in the files the client sent and the files behind the site's font rules.
  - To choose between candidates, set one word of the ad in each and compare its width divided
    by its height with the same word in the ad. The right font matches with no stretching.
  - If the ad's typeface is not among the brand's files, ask `google/gemini-4-argon` to name it
    and test it the same way. Use it if it is a free font, and say so. If it is a licensed font
    you can't get, ask the brand for the file. Never swap in a look-alike without saying so.
  - Fonts served by a font service are licensed to the brand's own site: say so on delivery.
- **Logo, colours, product photos.** Take the real ones. Upload the product photos with
  `asset_upload`.
- **What the brand has already tried.** Look at the winner's other pictures and at the brand's
  other ads for the same product in the search results. If the brand already runs an offer
  headline on this product, or already has this message in a second layout, that element is
  tested. This saves a variant.

## 2. Take the winner apart

Before you change anything, write down what the winner is made of. Open the picture at full size
and fill in this table. For each element note what it is, where it sits (a box in pixels: left,
top, right, bottom), and how much of the first glance it owns: large, medium or small.

| Code | Element | What to write down |
|---|---|---|
| `HOOK` | The hook or headline | The main line, and any subline that belongs to it |
| `PIC` | The picture | The subject, the scene, the light, the crop. A real person in it? |
| `OFFER` | The offer | A price, a discount, a free gift, free shipping. Often there is none |
| `PROOF` | The proof | A rating, a number, a guarantee, a badge, a list of features |
| `FMT` | The format | The kind of ad: a photo with one line, a split panel, a poster, a list |
| `CTA` | The call to action | The button in the picture and its words. Often there is none |
| `COL` | The colour | The ground or panel colour, the type colours, the button colour |

Also write down:

- **The copy around the picture:** the primary text, the headline, the description and the button
  Meta shows under the ad. `meta/ad-library/get` returns them. They stay exactly as they are in
  every variant, so the picture is the only thing that differs.
- **What the eye meets first, second and third.** Maybe ask `google/gemini-4-argon` to look at the winner as a stranger and say.
- **Why it probably works**, in one sentence. For example: "It names one specific moment, walking
  on wet cobbles, and shows the shoe in that exact place." Every variant is a question about that
  sentence.
- **How much room each line has.** Count how many characters fit on each line of the headline,
  the subline and any list at the winner's type size before the type would run into the subject.
  New copy has to fit that room. It saves writing a line you then can't set.

Things you never change, in any variant: the product, the logo, the fonts, the ratio, the copy
around the picture, and the page it links to.

## 3. Choose what to change

Five variants, five different elements. Choose them with three questions.

1. **Is there a true alternative?** An offer variant needs a second real offer on the site today.
   A proof variant needs a real number or guarantee. If the site can't supply one, skip the
   element. Never invent one to fill the slot.
2. **Has the brand already tried it?** If the library shows this product already running with an
   offer headline, skip the offer and spend the variant elsewhere.
3. **How much does it own?** An element the eye meets first moves results more than one it meets
   last.

**The default order**, when you have no results to go on: `HOOK`, `PIC`, `OFFER`, `PROOF`, `FMT`,
`CTA`, `COL`. Go down the list and take the first five that pass questions 1 and 2. The first two
are usually the strongest levers. The last two are cheap and usually move least, so they come in
when something above them drops out, or when the button or the colour owns a large part of this
particular ad.

**If the person gave you results**, let them reorder the list:

- Many clicks but few sales: the ad stops people, then loses them. Keep the hook and the picture.
  Test `OFFER`, `PROOF` and `CTA` first.
- Few clicks, but those who click buy: the promise is right and too few people stop. Test `HOOK`,
  `PIC` and `FMT` first.
- It was strong and is fading: people have seen it too often. Keep the message and change the
  look: `PIC`, `COL` and `FMT` first.

**What counts as a real change.** A variant has to be different enough that the result can be
read. If you can't tell it from the winner at thumbnail size, it is not a test. A change tucked
into the small print is the usual way this goes wrong: a new offer or proof point should be at
least as large as the subline and sit on a calm part of the picture.

- `HOOK`: a different reason to care. Move from the result to the problem, from a feeling to a
  specific fact, from the product to the moment it is used. Changing a word or the punctuation is
  not a hook test. The new line must not bring in an offer or a proof point the winner didn't
  have: that would be two changes.
- `PIC`: the same product in a different picture. The product alone becomes the product in use,
  outdoors becomes indoors, wide becomes close. The type stays where it was, so the new picture
  needs its quiet areas in the same places.
- `OFFER`: add the site's current offer where there was none, or swap one for another, such as a
  free gift for a percentage off. Use the site's exact wording and terms.
- `PROOF`: add or swap one proof point, such as the rating with its review count, the guarantee,
  or a study result with its footnote.
- `FMT`: a different kind of ad built from the same words and the same picture. A full photo with
  a line becomes a split panel, a poster of type with a small product, or the product with short
  labels pointing at it. A flat panel is a brand colour used on purpose, not a grey taken from the
  photo. If the new layout forces the type to change colour, say so in the table.
- `CTA`: button words that promise a different next step ("Shop now" becomes "Find my shade"),
  or a button where there was none.
- `COL`: a different ground, panel or type colour from the brand's own palette. Light becomes
  dark, neutral becomes the brand's strongest colour.

**Write a hypothesis for each**, in one line: what changes, what you expect, and why. "Leading
with dry socks instead of cobblestones will stop more people, because rain is a problem everyone
has and a trip abroad is not." The reason should come from the winner or the site, not from taste.
A variant you can't write a reason for is not worth making.

List the round as a table: the element, what the winner has, what the variant has, the
hypothesis. If anyone is there to look, show it and get a yes before you build.

## 4. Name them

Use one pattern for the control and every variant. Six fields, joined by underscores:

    brand_source_ELEMENT_version_change_ratio

- **brand:** the brand, short and lower case: `acme`.
- **source:** a one-word handle for the winner, the same in every name of the round, so all its
  descendants sort together: `cobblestones`.
- **ELEMENT:** the code from step 2, in capitals so it stands out in a long column: `HOOK`, `PIC`,
  `OFFER`, `PROOF`, `FMT`, `CTA`, `COL`. The untouched winner is `CTRL`.
- **version:** `v1` for the first test of that element on this winner, `v2` for the next round's.
  The control is `v0`.
- **change:** what the variant has now, in one to three words joined by hyphens: `dry-socks`.
- **ratio:** `1x1`, `4x5` or `9x16`.

For example: `acme_cobblestones_HOOK_v1_dry-socks_1x1` and, for the winner itself,
`acme_cobblestones_CTRL_v0_original_1x1`.

Rules that keep the names safe everywhere they end up (a column, an export, a link, a
spreadsheet formula):

- Letters, digits and hyphens inside a field. Underscores only between fields. No spaces, commas,
  slashes, ampersands, accents or emoji.
- Every name has all six fields in the same order, so splitting on the underscore gives the same
  columns for every ad.
- Under 60 characters where you can, never over 100.
- The file is named the same as the ad, plus `.jpg` or `.png`. Tools that create ads in bulk take
  the ad's name from the file.
- If the account has its own convention, keep its fields and its order and put these six in as
  the creative part of the name. Don't replace a habit a team already reads fluently.

## 5. Build the two base files

Read each endpoint's schema with `endpoint_get` before its first run.

**The clean plate: the winner's picture with nothing on it.** If the person sent the picture
without type, use it. Otherwise make it:

- Give the winner to `google/nano-banana-3` as image 1, in the winner's ratio, at 2K. Name every
  piece of type and every graphic to remove, say what was behind each one, and end with "Keep
  everything else exactly the same: the same product with the same lettering on it, the same
  framing, the same light. Do not add anything." Lettering printed on the product stays: say so,
  or it goes.
- Check it against the winner. Resize the plate to the winner's size and compare the two away
  from where the type was. The product, its label and the framing should line up. If the product
  drifted, retake with the brand's product photos as extra references.
- **Put the shading back.** Designers darken a picture behind the type, and the model removes
  that along with the type, so the plate comes back lighter there. Measure it: divide the winner
  by the plate, pixel by pixel, ignore the boxes where the type was, and blur the result heavily.
  That map is the shading. Multiply the plate by it, and later any new picture too.

**The type sheet: every piece of type in the winner, measured.** For each one write down the
font file, the size, the line spacing, the letter spacing, the colour and the position. Do the
same for the logo (the real file), any button, any panel and any badge.

- Measure, don't judge by eye. Find the box of each line in the winner by its colour (the left,
  top, right and bottom of the pixels in that colour). Render your version, find the same box
  the same way, and correct by the difference: the height gives the font size, the width gives
  the letter spacing, the corner gives the position. Two or three rounds brings every line to
  within a pixel or two.
- Take each colour from the winner's own pixels.

**Prove both with a rebuild.** Lay the type sheet over the shaded plate and render it. Put it
beside the winner. If a stranger couldn't say which is the original, the base files are good. If
they could, fix the plate or the type sheet before you make anything else. Keep this file: it is
`CTRL` with `rebuild` in the change field.

**If the winner's picture shows a real person**, the plate can't keep them. Make a new picture
with a generated person in the same role, pose, framing and light: the person with
`higgsfield/soul-v2` (four takes, pick one, a specific styled outfit), then posed and placed with
`google/nano-banana-3`, with the real product drawn in from the brand's photos. `meta-static-ads`
has the method. Every variant then uses the new picture, and you say so on delivery: the round
no longer tests against the exact winner, so the rebuild must run beside the variants as the
control.

## 6. Make the variants

Build one HTML page that takes its parts from a short list of settings (the picture, each line of
copy, each colour, which parts are shown), and render it once for each variant with one setting
changed. A page written by hand for each variant drifts.

**Where you can, keep the winner's own pixels.** This is what makes "everything else identical"
true, and it works for `HOOK`, `OFFER`, `PROOF`, `CTA` and most `COL` changes.

- Start from the winner's file. Lift out only the element you are changing: inside its box, with
  a soft edge, put back what was behind it. Then set the new element there from the type sheet.
  Everything outside the box is the original, untouched.
- What was behind it comes from the rebuild rendered with that element switched off. This matters
  when the type sits on a panel or a button: the patch has to be the panel, not the photograph.
- Match the patch before you place it. Compare the patch and the winner in a thin ring around
  the box and scale the patch's brightness and colour to the winner's. Without this the box
  shows as a faint rectangle.
- An element you are adding, such as a badge or a rating line, needs no lifting: the winner's
  file with one thing set on top.
- This also keeps the winner's layering. If the product overlaps a panel in the winner, a full
  rebuild can't put it back in front. A lifted variant never moved it.

**The words.** Use the type sheet's font, size and position.

- If a new line is longer, let it take another line or cut words. Don't shrink the type: a
  smaller headline is a second change. If a claim's exact wording can't fit, choose another
  claim. Don't trim a qualifier to make it fit.
- A new offer or proof line goes where the eye will find it without moving anything else: an
  empty corner, under the subline, or beside the button. Check it reads there. Type over a busy
  or bright patch disappears.

**`PIC`.** Make one new picture of the same product and put the whole type sheet over it.

- Give the clean plate to `google/nano-banana-3` as image 1 and ask for the new scene, keeping
  the product: "Keep the product exactly as it is: the same position, the same size, the same
  label." For a product that has to change pose, or a label with fine print, use the method in
  `meta-static-ads`: the real product photos as references, drawn in with
  `openai/gpt-image-2.6/sunburst`.
- Say where the picture must stay quiet: the places the type sits in the winner.
- Keep the product about as large in the frame as it was. In a real scene that often means
  putting it close to the camera, so its size reads as perspective and not as pasted on.
- A person with no face in the frame, such as hands or legs, needs no cast photo. Anyone whose
  face shows is made with `higgsfield/soul-v2` first.
- Look for things that came across from the plate and make no sense now, such as a loose lace
  that was styling on a still life and is odd on someone walking.
- Multiply the new picture by the winner's shading map before the type goes on.

**`FMT`.** Lay the same words and the same picture out as a different kind of ad. Reuse the clean
plate, cropped or moved, and keep the type at the type sheet's sizes. Maybe borrow the structure
from a real ad that has run for months: find one with `meta/ad-library/search` and
`min_days_running: 90`, and take its layout only, never its product, logo, people or words.

**Render** each page with headless Chrome at the winner's pixel size: `chrome --headless=new
--force-device-scale-factor=1 --hide-scrollbars --window-size=W,H --screenshot=out.png page.html`.

- Make the window a couple of hundred pixels taller than the ad and crop to W by H. A window of
  the exact height sometimes comes back with a black band along the bottom.
- Give each render its own fresh `--user-data-dir` and a time limit.
- Save as JPG at a quality of about 92 with colour subsampling off, which keeps type sharp.

Image models never draw the headline, the button or the logo.

## 7. Check every variant

Look at each one at full size beside the winner.

- **One change.** Compare each lifted variant with the winner, pixel by pixel, and find the box
  around every pixel that differs. It should sit inside the box of the element you changed. If
  anything else moved, fix it. For `PIC` and `FMT` the type must still match the type sheet.
- **A whole file.** The right pixel size, no black band at an edge, no faint rectangle where a
  patch went in.
- **A real change.** Shrink the variant and the winner to 300 pixels wide. Can you tell them apart
  at once?
- **Every claim** is on the brand's site today, with its qualifiers and any small print.
- **Every word** is spelled right and readable at phone size.
- **The real logo and the right fonts.**
- **No real person's face.**
- **No signs of generation** in a new picture: waxy skin, extra fingers, warped text, a product
  that is not quite the real one.
- **The name** has six fields, matches the file name, and says what actually changed.

Then put the winner and the variants on one sheet at full size, numbered, with no names on it, and give it to `google/gemini-4-argon`. Ask it, as an ordinary person scrolling a feed, to list every difference between number 1 and each of the others, to say what each ad offers, to say what looks wrong or pasted on, and to say which it could not tell from the original at a glance. It should name your one change for each and nothing else. Treat what it says as a lead to check, not as a verdict.

Fix what fails. A variant that can't be made clean is better left out and named than delivered.

## 8. Deliver

- **The files:** the untouched winner as `CTRL`, the rebuild, and the five variants, each named as
  in step 4, in one folder and one zip. `asset_upload` takes pictures, not zips, so hand over the
  zip itself.
- **One image of the round:** the winner first, then the variants, each with its name under it.
  Upload it with `asset_upload` so there is a link to share.
- **A mockup in place:** one variant in a feed on a phone.
  - Build a phone-sized page in HTML, about 402 by 874, for a made-up app: the brand's name as
    the account, "Sponsored" under it, the ad, the winner's button and the first line of its
    primary text. Never a real app's name or logo, and never a person's face as the account
    picture. Screenshot it at three times the size.
  - Make the phone once with `openai/gpt-image-2.6/sunburst` at 2K: "an iPhone 17 Pro held
    upright in one hand, seen exactly straight on with no tilt, the screen a completely flat pure
    green (#00FF00) from edge to edge, no reflections, the thumb not covering the screen".
  - Place your screenshot over the green yourself, using the green pixels as the mask, so the
    rounded corners and the camera cut-out stay. The ad on the screen is then the real file, not
    a redrawing.
- **The table:** for each ad its name, the element, what changed in a few words, and the
  hypothesis.
- **The copy around the picture:** the winner's own primary text, headline, description and
  button, to paste unchanged into every variant.
- **How to run it,** in a few lines for the media buyer:
  - Put the control and the variants in one test with the same audience, budget and dates, so the
    only difference is the file. Meta's creative testing tool does this for up to five ads.
  - Run the winner's file again as a fresh ad beside them. The old ad has months of history and
    comments that a new ad doesn't.
  - `PIC` and `FMT` variants are built on the rebuild, not on the winner's own pixels. If the
    rebuild is not a perfect match, say so, and offer it as a second control.
  - Decide the number that picks the winner before the test starts, and how long it runs.
  - Set `utm_content={{ad.name}}` on the link so the names show up in analytics.
- **What comes next:** the variant that beats the control becomes the new control. The next round
  changes a different element, with the version number counting up.
- **What it cost,** from `spend_get` with the job's budget tag.
- Any claim the brand should confirm before the ads run, any offer with an end date, any font
  that is licensed only to the brand's site, and anything about the winner you assumed.

## When the winner is a video

Don't remake the film. The middle of a winning video is the part that works, and a remake changes
everything at once. Keep the original file and change one of the three parts that can be swapped
without touching the rest:

- `OPEN`: the first two or three seconds. A new first shot or a new first line, cut onto the
  front of the untouched film. This is the video's hook and usually its strongest lever.
- `CAP`: the words on screen. A new opening caption, or a different caption style. This only
  works if you have the film without captions burned in: ask for it.
- `END`: the end card. A different offer, line or button, built in HTML in the brand's fonts.

Have `google/gemini-4-argon` watch the winner first and list every shot with its times and every
word said and shown. Then read `meta-video-ads` with `playbook_get` and make only the new part by
its method: its cast, voice and video steps for a new opening, its edit step
for captions and the end card. Join the new part to the original with ffmpeg and leave every other
frame as it was. Name the files by the same pattern, with `OPEN`, `CAP` or `END` as the element
and `9x16` as the ratio.

If the winner shows a real person, don't output a file with them in it. Deliver the new part on
its own (an opening with a generated cast, an end card, a caption file) with an edit sheet that
says where it goes, and let the brand's own editor join it.

## Watch out for

- One change per variant. If you catch yourself improving something else on the way, stop.
- Don't fix the winner. If its kerning is odd or its picture is plain, the control keeps that,
  and so does every variant that isn't testing it.
- No invented statistics, reviews, press quotes, prices, awards, customers or offers. An offer
  variant uses an offer the site shows today, with its terms.
- No real people's faces. A founder, a creator or a customer in the winner does not carry over.
- Health, finance and other regulated products need the brand's own wording and any required
  small print. Don't strengthen a claim to make a better hook.
- A reference ad is for its structure. Its product, logo, people and words stay behind.
- "Longest running" is a guess at "best performing". Say which one you were given.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
