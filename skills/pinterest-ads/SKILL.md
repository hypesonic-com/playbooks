---
name: pinterest-ads
description: "Make Pinterest ads (promoted Pins) from a brand's website: three 2:3 image pins at 1000 x 1500 built to be saved, a look, a how-to and a set-up, each with a keyword title and description written around a real Pinterest search phrase, plus an overview and a phone mockup of the grid. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Pinterest ads"
  tags: "pinterest, promoted-pin, pin, static, image, vertical, keyword, search"
  homepage: "https://www.hypesonic.com/playbooks/pinterest-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Pinterest ads

Use this when someone wants a Pinterest ad: a promoted Pin made of one still image. It does not
make Pinterest's video, carousel or collections ads, though its search and copy steps apply to them.

Work on your own as far as you can: ask only for what you can't find, then go. Picture where the
pin runs. Someone has typed "rainy day outfit" or "small balcony ideas" into a search box, or is
browsing a feed built from what they saved before. They are planning something. The screen is a
grid of ideas, two columns wide, and they save the ones they want to come back to. Your pin is one
tile in that grid.

Everything below is what usually works, not a script: where it says "maybe" or "usually", use
your judgment for this brand.

Three things make a pin work:

- **It answers a search.** Pick the phrase people type before you pick the picture. The pin is an
  answer to that phrase, and the phrase goes in the title, the description and usually the image.
- **It is worth saving.** A look to copy, a how-to to follow, a set-up to borrow. The pin is useful
  even to someone who never clicks. A hard sell gives nobody a reason to keep it.
- **The brand is quiet but present.** The product is in the picture, in use. The logo is small. A
  viewer knows whose pin it is without being shouted at.

The words on the pin and the logo are typeset in HTML in the brand's own font files and rendered
by a browser, never drawn by an image model. This needs a shell with Chrome. Without one, stop
after the pictures and hand over the pictures and the copy.

## How this differs from an Instagram ad

- **People are searching, not scrolling past.** An Instagram ad interrupts. A pin is found, by a
  phrase or by a picture like it. Start from the search, not from the product.
- **It is polished, not phone-shot.** The grid is full of styled, well-lit pictures: outfits, flat
  lays, step-by-step cards. The "shot on a phone by a friend" look that helps in Stories reads as
  low quality here, and Pinterest's ad rules turn away poor selfies and screenshots.
- **It is small.** Two columns on a phone, so the pin shows at about a fifth of its real size. Type
  has to be large, and the picture has to read as a thumbnail.
- **Nothing covers the image.** No safe-zone bands, no button over it. The title, "Promoted by"
  and the brand's name sit under the pin, drawn by the app.
- **The words around it are for matching.** About 40 characters of the title show. The description
  does not show in the grid: Pinterest reads it to decide which searches the pin fits.
- **A saved pin stays saved.** It sits on a board after the campaign ends, so it should still be
  true in six months. Usually no dated offer on the image.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask which page each pin should open. If nobody says, use the page of the product shown.
- Defaults: three pins, each a different kind of idea in one design, at 1000 by 1500 pixels.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "pinterest-ads"` on every `run` call, an `idempotency_key` on paid ones, and one
  `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: what is done, the run ids, what was spent.

## The specs

Pinterest's own numbers for a standard image ad, from three pages: the Business Help Center
article "Review ad specs" (help.pinterest.com), "Creative best practices"
(business.pinterest.com) and the Advertising guidelines (policy.pinterest.com). Check them before
a big job: they change.

- **Shape and size:** 2:3, recommended 1000 x 1500 pixels. Taller pins may be cut off in the grid.
- **File:** PNG or JPEG, up to 20 MB.
- **Title:** up to 100 characters. The first 40 are the most likely to show.
- **Description:** up to 800 characters. Not shown in the home or search grid. Used for matching.
- **White or black backgrounds:** Pinterest may lay a faint colour over an image pin whose
  background is plain white or black. Use a tinted or photographic background.
- **Where things go:** Pinterest advises the main message at the top, the picture in the middle,
  details at the bottom, and the logo visible on every ad without taking it over.
- **Not allowed on the image:** fake buttons, play marks, search bars or notification dots;
  anything that mimics Pinterest's own controls; text too small to read; more than about two type
  styles or colours; rows of capitals and symbols.
- **Claims:** no exaggerated results, no unrealistic cosmetic results, no claim to cure or prevent
  a disease, no weight-loss talk, no before-and-after bodies. The image, the description and the
  page it opens must match. A promotion shows its conditions and comes down when it ends.
- **Generated pictures:** Pinterest reads a file's metadata, runs its own detectors, and may mark a
  pin as AI modified. On an ad the note sits behind the menu beside the pin. Some searches offer
  people a "Less AI" filter. Don't strip metadata to dodge this. Tell the brand.

## 1. Research the brand

Keep this short. The `meta-static-ads` playbook has the long version: read it with `playbook_get`.

- **The site.** Read the home, product and about pages. Write down every claim and number with its
  qualifiers exactly as written, the product's own directions for use, and how they talk. This is
  the only source of facts for your copy. If the site refuses a plain fetch, load it in headless
  Chrome. Font and picture files usually still download when the request names the site as referrer.
- **Fonts, logo, colours.** The real font files behind the site's headlines, and the real wordmark
  in a light and a dark version. Fonts from a font service are licensed to the brand's own site:
  say so when you deliver.
- **Product photos.** Clean photos from several angles of the exact product and colour you will
  show, not a similar-named one. Upload them with `asset_upload`.

## 2. Find the searches

This is the step other playbooks don't have. Do it before any idea is written.

- **Start from what the customer is planning, not from the product.** Nobody plans "a foundation
  stick". They plan a "5 minute makeup routine". List six to ten seed phrases of two to four words:
  the occasion, the look, the room, the problem, the season. Add one that names the product type.
- **Check each seed with `pinterest/pins/search`.** Read its schema with `endpoint_get` first, then pass each phrase as `query`, all the seeds in one `run` call. A lookup returns a page of pins: each one's title, what its picture shows, a link to the full-size image, the page it leads to, and `promoted` if it ran as an ad.
  - A page of pins on your subject, with titles close to the phrase, usually means a real search.
    Pins about something else mean people use other words for it: take theirs.
  - Read the titles for the words people add to the seed, such as "work", "casual" or "step by
    step". Call these the related words. They stand in for the suggestions under Pinterest's own
    search box, which no lookup returns yet.
  - A related word plus the seed is a narrower phrase ("rainy day outfit casual"). Narrower
    usually suits a brand better: fewer pins compete, and the person knows what they want. Maybe
    search the two best narrower phrases as well.
  - Note what kinds of pin come back: worn looks, flat lays, numbered steps, lists with a title on
    top. The titles and the lines on each picture usually say. To see for yourself, pass a few
    image links to `google/gemini-4-argon`. That tells you which kind of pin this search rewards.
- **Trends have no lookup yet either.** For which season is coming, go by the calendar.
- **If the lookup fails twice,** go on with your seeds and say they were not checked.
- **Pick three phrases, one for each pin,** each a different thing to plan. Write down each
  phrase, three to five related words, and the kind of pin its results showed.
- What you saw is reference for structure only: the layout, the angle, how a title is set.
  Nobody's picture, product, person or words come across.

## 3. Write the three pins

Do this before any picture is generated. It costs nothing to drop an idea here.

**The three kinds.** By default the set is one of each, so the person can test which kind of idea
this audience saves:

- **A look.** The result, worn or lived in: the outfit on a street, the face in morning light.
  One photograph, a few words. Answers "show me".
- **A how-to.** Three or four numbered steps a person can follow, taken from the brand's own
  directions. A picture and a short steps panel. Answers "how do I".
- **A set-up.** The pieces laid out: what is in the bag, what goes with what, the kit for the job.
  A flat lay seen from above. Answers "what do I need".

If one kind can't be made honestly for this product, make two of another. Name the pins A, B, C.

**For each pin, write:**

1. **The search phrase** it answers.
2. **The picture,** in one line: what someone searching that phrase hopes to find, with the
   product in it, in use.
3. **The words on the image.** Two to six words that hold the phrase or its heart, written like a
   magazine cover line or a recipe title, not an ad headline: "The 5-minute morning face". Then
   one small line, six words or fewer, that names the benefit or the product type. A stranger
   should know from the image alone what the idea is and what kind of product it is.
4. **The steps,** for a how-to. Three or four, each five words or fewer, each something the person
   does, each from the brand's directions. If the directions only fit this brand's product, say
   so in the small line ("Care steps for Acme knit sneakers").
5. **The title.** Up to 100 characters. The search phrase comes first. The first 40 characters
   must make sense alone and break at a whole word. The brand's name follows.
6. **The description.** Two or three plain sentences, usually 200 to 350 characters. Say what the
   pin shows, name the product and its benefit, and use the phrase once and two or three related
   words, in sentences a person would write. No keyword lists and no hashtag strings.
7. **The page it opens.** It must match the pin.
8. **Starter keywords.** The phrase and its related words, eight to twelve. Pinterest suggests
   at least 25 for an ad group, so the person will add more at set-up.

**Copy rules.**

- Every fact is on the brand's site today, with its qualifiers. No invented numbers or reviews.
- Benefit first, in plain words. Avoid unlock, elevate, seamless, effortless.
- Leave the sale off the image. If the person wants the offer in, put it in the description with
  its conditions and note the date it must come down.
- No drawn button. Sentence case. No em dashes.
- **When the picture is the proof,** a generated one claims a result that never happened: make-up
  on a face, a stain gone, a room after. Use the brand's own real photo for that pin if there is
  one. If you generate it, say on delivery that the brand should swap in a real photo before it
  runs.

Write out the kit: each pin's kind, phrase, picture, words, title and description, then the
colours, the fonts and where the logo goes. If anyone is there to look, get a yes first.

## 4. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. Send the three pictures in
one `run` call at 2K.

**Decide the layout first, then say it in the prompt as fractions of the frame.**

- **A look or a set-up fills the pin: ask for 2:3.** The words and logo need the top quarter.
  Models give less room than you ask for, so ask for a third and give a number for the subject's
  highest point: "the top 34 percent of the frame is only plain backdrop, flat and empty. The
  highest point of her hair is 36 percent of the way down."
- **A how-to picture sits in a band across the middle: ask for 3:2,** subject centred and large.
- If the logo goes in a bottom corner, ask for that corner calm too: "the bottom left corner, the
  left 35 percent of the width and the bottom 12 percent of the height, is only plain pavement".
- Make the product large. A small product in a wide scene disappears at thumbnail size. Where a
  look would shrink it (shoes on a full figure), the small line names it.

**Make it look styled, not staged:** "an editorial lifestyle photograph, natural daylight, real
textures, styled but lived in, the kind of picture people save". For a flat lay: "shot from
directly above, soft daylight from the left, soft real shadows, objects neatly spaced". Ask for
linen, stone, wood or a named hex colour behind it, never pure white or black.

**Which model makes what:**

- **Scenes with the product and no face** (a flat lay, feet on a street, hands at a sink):
  `google/nano-banana-3` with two to four real product photos as references. Describe the
  product's telling details in words too.
- **Small print that comes back garbled:** one pass with `openai/gpt-image-2.6/sunburst`, the
  picture as image 1 and the clean pack shot as image 2: "change only the printed label: redraw it
  exactly as in image 2. Keep everything else exactly the same."
- **People with a face:** cast with `higgsfield/soul-v2` (four takes, pick one, a specific styled
  outfit), then pose and place with `google/nano-banana-3` and the product photos. Use the same
  person in the look and the how-to. For make-up, pick the shade photo that suits the cast's skin.
  A look with the face hidden (an umbrella, a crop at the shoulders) needs no cast.
- **The product is drawn into the scene, never pasted on,** at its real size. Say the size.
- **Real objects, not invented ones.** Name each prop exactly ("a tan leather tote"). Never
  another brand's product. In a set-up everything but the product is plain: "no logos and no
  lettering on anything except the product".

**Look at every picture with the words laid over it** before anything else. Then the product,
part by part, the hands, the lettering. **To move the subject, generate again** with the positions
restated. With the last take as a reference, "framed from further back so she is smaller and lower
in the frame" works for a person. A flat lay keeps its old layout when it sees the old take:
start that one fresh. Allow two retakes, then change the idea.

## 5. Lay out and render

Build one HTML page for each pin at 1000 by 1500 CSS pixels.

- **Size the type for the grid.** A phone shows the pin about 190 points wide. So the words on
  the image are 84 to 130 pixels, the small line and step labels 46 or more, nothing under 44.
  Break the lines by hand.
- **A look or a set-up:** the picture fills the page, the words sit in the top quarter straight
  on the picture. If it is not calm enough there, lay a soft gradient behind them or retake.
  Don't shrink the type.
- **A how-to:** three bands. A title band in a brand colour, about a quarter of the height, with
  the words and the small line. The picture, about 40 percent, edge to edge. A steps panel in a
  pale brand colour, about a third: a number in a circle and a label, one step to a row.
- **The logo.** The real wordmark, 34 to 52 pixels tall, in the same place on all three. Two
  places work: above the words at the top, where the picture is already calm, or a bottom corner
  you asked the picture to keep calm. Not the bottom right, where the app has long laid its own
  controls. A logo that lands on an object looks printed on it.
- **One or two type families, as the brand uses them, and two colours at most.** The same sizes
  and positions across the three, so they look like one brand's board.
- Fit each picture first: resize to its shown size with a Lanczos filter, cutting overflow evenly.

**Render** with headless Chrome: `chrome --headless=new --force-device-scale-factor=1
--hide-scrollbars --window-size=1000,1500 --screenshot=out.png page.html`. A fresh
`--user-data-dir` and a time limit for each render, one at a time. Save as JPG at quality 92 with
colour subsampling off, named like `acme_a-look_1000x1500.jpg`.

**Build the overview.** One image: the three pins side by side, and under each its kind, search
phrase, title with the part the grid shows in bold, description, and the page it opens.

**Build the mockup.** Show the strongest pin in a search grid on an iPhone 17 Pro, drawn in HTML
and rendered at a scale factor of 3.

- The phone: a dark rounded frame round a screen of 402 by 874 points, time and battery on top.
- A plain rounded search field holding the pin's phrase, then two columns of tiles 189 points
  wide, 8 point gaps, corners rounded by 16 points.
- Your pin goes top left, shown from the finished file. Under it, the title cut at the last whole
  word within 40 characters, then "Promoted by" and the brand's name in small type beside a
  circle with the brand's initial.
- **The neighbours.** Empty tiles make it a wireframe. Make six pictures in one
  `google/nano-banana-3` run at 1:1: "a contact sheet of six separate photographs in a grid of
  three columns and two rows, thin white gutters, each a 2:3 upright picture on the theme of [the
  search]: [six subjects, one line each]. No text, no logos, no brands." Cut it apart by code
  along the white gutters. Under each neighbour, grey bars where a title would be.
- Draw the app as plain shapes: no Pinterest logo, no real account names. Say on delivery that it
  is a drawing, not a screenshot.

## 6. Check every pin

Look at each pin at full size, then at 190 pixels wide, which is how the grid shows it.

- The file is 1000 x 1500, JPG or PNG, under 20 MB. Measure it.
- At 190 pixels wide the words still read and the picture still says what it is.
- A stranger can say what the idea is and what kind of product it is.
- The product is the real one, in use. The logo is there, small, and not on top of an object.
- The search phrase opens the title. The first 40 characters make sense alone.
- The description reads as writing. It, the image and the page it opens say the same thing.
- No drawn button, play mark, search bar or anything that mimics the app.
- Two type styles and two type colours at most. No pure white or black background.
- No waxy skin, extra fingers, warped lettering or invented logos.
- Every claim is on the brand's site today. A how-to's steps match the brand's directions.
- The three pins differ in kind and search and share one design.

Then have `google/gemini-4-argon` look at the overview and the mockup in one question, as someone
searching for ideas: what is each pin about, whose is it, would you save it and why, can you read
it at grid size, and what looks wrong or generated? Treat its answer as leads to check. If it
fails, try `google/gemini-4-neon`. If both fail, go on, and say so on delivery.

Fix what fails before you deliver.

## 7. Deliver

- **The three files** as a folder and a zip. **The overview and the mockup** uploaded with
  `asset_upload`, so there are links to share.
- **A table:** each pin with its kind, search phrase, words on the image, title, description, the
  page it opens and its starter keywords.
- **What it cost,** from `spend_get` with the job's budget tag.
- Claims the brand should confirm, fonts licensed only to the brand's site, any phrase that was
  not checked, any pin that needs a real photo, and known flaws.
- Say that the pictures are generated and that Pinterest may mark them as AI modified.
- Offer more: the winning kind made three more ways, the same ideas for the coming season, or a
  carousel of two to five images from the how-to's steps.

## Watch out for

- An Instagram ad cropped to 2:3. If the pin is a product, a price and a button, start again from
  the search.
- Small type. It is the most common fault: what reads at full size vanishes in the grid.
- A title that opens with the brand's name or a slogan. The phrase goes first.
- No real people's faces. No other brand's product, logo or name, in the pin or in the mockup.
- Beauty, health and food need the brand's own wording. "Looks like skin" is not "erases
  wrinkles".
- For plain clothes, say "plain, no print, no numbers, no lettering", or the model adds its own.
