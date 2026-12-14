---
name: meta-static-ads
description: "Make one or more agency-level static image ads for Facebook and Instagram from a brand's website, built from generated picture layers with the copy typeset in the brand's own fonts. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Static Meta ads"
  tags: "meta, static, image, instagram"
  homepage: "https://www.hypesonic.com/playbooks/meta-static-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Static Meta ads

Use this when someone wants image ads for Facebook or Instagram: one ad or a batch of fifty.

Work on your own as far as you can: ask only for what you can't find, then go. Go all out. Picture
each ad on a phone, in a feed, next to the best ads in the world and the brand's own best work. It
has to stop the thumb, be understood in a second, and make a creative director nod.

Everything below is how strong batches were made. Treat it as what usually works, not as a script:
where it says "maybe" or "usually", use your judgment for this brand.

Three things make these ads look real instead of generated:

- **Pictures are made in parts.** Each part comes from the model best at that kind of thing, fed
  real references: the brand's own product photos and screenshots. Whatever belongs in the scene is
  drawn into one photograph, pass by pass. Only graphics sit on top as cut-outs.
- **Headlines are typeset, not generated.** Every headline, subline and legal line is set in HTML in
  the brand's own font files and rendered by a browser. The type is crisp, aligned and never misspelled.
- **Ideas come from references.** Every new idea borrows concrete elements from one to three real
  ads or images: the structure, never the identity. Invented looks read as off; proven formats read
  as native.

This playbook needs a shell with a browser (Chrome) to render the ads. Without one, stop after the
layers are made and hand over the layers and the copy.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Deliver as many ads as the person asked for. If they gave no number, deliver five and offer more.
- Make more than you deliver, then keep the best. Usually that is one and a half to two times the
  number: for five ads, write and make eight to ten. For a single ad, make three.
- Defaults when nobody says otherwise: 4:5 only, at 1440 by 1800, the size Meta's ads guide
  recommends. Make another size, such as 1:1 or 9:16, only when asked. For a Stories ad use the
  `stories-ads` playbook, and for a carousel `instagram-carousel-ads`: read either with
  `playbook_get`.
- Ask whether these are demos or ads that will actually run. Demos want more new ideas; live ads
  lean on what already works for the brand.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`. Work out the cost of one ad first, then multiply by the number you will make,
  extras included.
- Pass `playbook: "meta-static-ads"` on every `run` call, and an `idempotency_key` on paid ones.
- Keep a progress note as you go: what is done, the run ids, and what was spent. A long batch
  outlives one sitting, and the note stops you paying for the same layer twice.

## 1. Research the brand

This step costs almost nothing and decides the quality of everything after it.

- **The site.** Read the home, product, pricing and about pages. Write down what they sell and to
  whom, every claim and number with its qualifiers exactly as written, their offers, and how they
  talk. This list of claims is the only source of facts for your copy.
- **Fonts.** Find the brand's real font files: the ones the client sent, or the files behind the
  site's font rules. Never use a look-alike without saying so. Brands reject ads over type.
- **Logos, colours, product photos, app screens.** Take the real ones. Upload the photos and
  screens with `asset_upload`. They are the references that make the product look real.
- **Their live ads.** Look them up in the Meta Ad Library with three endpoints.
  `meta/ad-library/advertisers` finds the brand's page from its name. A short form of the name
  often finds what the full name misses, and the Instagram handle and follower count tell you it
  is the right page. `meta/ad-library/search` with that `advertiser_id` lists its ads with the
  day each started. `meta/ad-library/get` opens one ad in full and saves its pictures and videos
  as assets. Study which messages repeat, which ads have run longest, and which formats and
  offers they use.
- **References.** Collect great ads and images to borrow from.
  - Where to look: the same three endpoints, for competitors, nearby brands and a few
    best-in-class brands from any category. Ads that have run for months are the proven ones:
    sort by impressions and read the start dates. For photo styles and props, maybe Pinterest or
    the brands' Instagram. `hypesonic/media-fetch` can bring in an Instagram post.
  - How many: for a batch, six to nine brands. For one to five ads, three to five good references
    are usually enough.
  - Keep each one. `meta/ad-library/get` saves an ad's pictures as assets; upload an image from
    anywhere else with `asset_upload`. Note where it came from and the one thing worth taking:
    the layout, the photo style, the light, the prop, the shape of the line.
- You may ask `google/gemini-4-argon` to look at a set of reference ads and say what they share.

## 2. Write the ideas

Do this before any picture is generated. It costs nothing to drop an idea here.

**The shape of a batch.** A batch is judged by its range and by its worst ad.

- **Demo batch.** Mostly new ideas: a few of the brand's own ads upgraded, many fresh ideas, and
  some big swings. Every ad is a different idea, not one idea in different clothes.
- **Ads that will run.** Lean on what already works: more remakes of proven ads with one deliberate
  improvement each, fewer swings.
- **Spread.** Vary the theme, the format and the tone. Two ads that share both a theme and a format
  are one ad made twice.

**Formats to draw from:** a photograph with one line, a product still life, an unexpected object, a
real-world thing such as a receipt, a sign or a badge, a screen shown in a real scene, a big type
poster, a native format such as a message thread, a note, a review or a notification, a
comparison, an offer, a billboard photographed in a real street.

**Build each idea in this order:**

1. **The benefit.** One claim from the brand's site, said plainly: what the customer gets.
2. **A true moment** where that benefit matters. Something specific that happens to the customer:
   the sleeve that is always too long, splitting the bill, the eleventh browser tab.
3. **The picture and the line.** The line states the benefit. The picture shows the moment and
   carries any twist. Together they make one idea.
4. **The references.** Which real ads or images this borrows from, and what it takes from each:
   the layout, the photo style, the prop.
5. **The layer plan.** What goes in the photograph, what sits on top of it, which model makes
   each, and where the type goes.

List every ad you plan to make, extras included, as one line per ad: the idea, the format, the
headline and the picture. If anyone is there to look, show the list and get a yes before you
generate.

**Copy.** Clear beats clever.

- **Benefit first.** The headline says what the customer gets, in plain words. Let the picture
  carry the wit. A twist is welcome only on a line that already works without it.
- **A stranger test.** Could someone who has never heard of the brand say what it offers after two
  seconds? If the line only works once you know the product, add the missing noun.
- **Concrete over abstract.** "Your sleeves end at your wrist" beats "Perfect fit, every time".
- If an idea needs explaining, it is too clever. Make it literal or drop it.
- Write three headlines for each ad and pick the clearest. Usually eight words or fewer.
- Use the customer's words. Avoid unlock, elevate, seamless, effortless, game-changer.
- Set each headline in one style: never one plain line followed by one italic line. No em dashes
  in headlines.
- Vary the shape of headlines across the batch. Clipped pairs such as "X. Y." and "Not X. Y." are
  fine once or twice. A batch full of them reads as machine-written.
- Also write the text that goes around the ad: three primary texts of 50 to 150 characters with
  the point first, three headlines of about 27 characters, and a call to action from Meta's list.

## 3. Make the layers

Read each endpoint's schema with `endpoint_get` before its first run. `run` takes up to twelve requests
at once, so send layers in groups.

**Two kinds of layer.** Decide which each part is before you make it.

- **In the photograph.** Anything that would be in the room when the photo was taken: the person,
  the product, a phone or laptop showing a screen, props, a sign. These end up in one flat picture,
  made in passes. Each pass is an edit: give the picture so far as image 1 and the real references
  after it, ask for the one thing to be added in the scene's light, and say "keep everything else
  exactly the same".
- **On top of the photograph.** Graphics that sit on the surface of the ad: the copy, the logo, and
  maybe a sticker, a badge, an arrow, or a notification or app card floating over the picture.
  Make these as transparent cut-outs and place them in the layout in step 4.
- **The test:** would it cast a shadow in the scene? Then draw it into the photograph. A cut-out
  of a person or a product placed over a photo looks pasted.
- Most ads are one photograph and the copy, with maybe one or two graphics on top. More than that
  usually looks busy.

**Which model makes what:**

- **People:** make the person with `higgsfield/soul-v2`, then pose and place them with
  `google/nano-banana-3`.
  - Soul gives natural skin and clothes, but follows instructions loosely. It has no 4:5, so use
    3:4. It returns one image or four: ask for four and pick the best. The takes differ a lot.
  - Dress every person in a specific, styled outfit: garment, cut, fabric, colour and one
    accessory. "Casual clothes" reads as stock.
  - Then give the chosen photo to `google/nano-banana-3` as a reference and describe the pose,
    the scene and the framing you need. It keeps the face and the outfit.
- **Products:** `openai/gpt-image-2.6/sunburst`, as a pass: the scene as image 1, the real product
  photos after it, the product drawn in at its real size and in the scene's light. Never paste a
  flat product photo or a label onto a scene.
- **Screens:** `openai/gpt-image-2.6/sunburst`, with the real app screenshots as references so the
  screen is faithful to the real app. A screen on a device in the scene is a pass into the
  photograph. A screen or card floating over the picture is a transparent cut-out. Screens drawn
  in HTML look fake.
- **Stickers, badges and graphic props:** `google/nano-banana-3` with
  `background: "transparent"`. Ask for the object whole, with clear space on every side, and
  crisp edges with no outline, glow or drop shadow.
- **Scenes and objects without people:** either model. Maybe try `google/nano-banana-3` for
  photographic scenes and `openai/gpt-image-2.6/sunburst` where there is fine detail or small text.
- Leave room in every picture for the headline. Say where the empty area should be.
- Maybe make two takes of each hero layer and keep the better one. It costs little.

**Real objects, not invented ones.** A made-up object is one of the quickest tells that a picture
was generated: a bottle with no label, a phone nobody sells, a car that is no real model. Wherever
an everyday object appears, make it a real one the audience knows.

- **Name the exact thing.** "A phone", "a car" or "a pill bottle" gets you an invented one. Ask
  for "an iPhone 17 Pro", "a silver 2020 Toyota Camry", "an amber pharmacy prescription bottle
  with a white child-proof cap and a printed label". The same goes for laptops, earbuds, game
  controllers, card readers, shopping bags, parcels, coffee cups and anything else people handle
  every day. Usually pick the one most of the audience owns, not the most expensive.
- **Give the model a photo of it.** For anything that has to be right, find a real photo of it
  online (the maker's site, a shop listing, Wikimedia Commons), look at it, upload it with
  `asset_upload` and add the object as a pass: "Make the car the Toyota Camry in image 2, same
  angle, same damage. Keep everything else exactly the same." Common objects often come out
  right from the name alone. The photo fixes the ones that don't.
- **Nothing is blank.** Real bottles, bags, boxes, envelopes, receipts and forms carry print. Give
  each one a label with specific, believable wording, and write that wording in the prompt: a
  shop name, a product and size, a barcode, a price. Check the spelling when it comes back.
- **Say the size.** Models draw familiar objects too small or too large. For a phone in a hand:
  "about 150 mm long, a little more than twice as long as it is wide".
- **Keep it a prop.** A real object sits in the scene the way it would in life. It is never the
  hero, and nothing suggests its maker has anything to do with the ad. Badges stay small, where
  they naturally fall. Don't enlarge one, and don't add one the angle wouldn't show.
- **Where a real brand name would be a problem, keep the real kind of thing and invent the
  name.** Food, drink, medicine, shops and banks: use the true container with a made-up business
  on it ("Maple St. Pharmacy"), not a real chain. Never a competitor's product. Never a real
  person's name, address, number plate or account number.
- This is about everyday props. A reference ad still gives only its structure: another brand's
  product never comes across from its ad.

**Using a reference ad or image.** You can give the model a reference from step 1 as an image, not
only describe it. Put it first, the brand's own photos after it, and say exactly what to take:
"Use image 1 only for the composition, the camera angle and the light."

- **Take the structure:** the layout, the framing, the light, the photo style, the colour mood,
  the kind of prop, the native format.
- **Never take the identity:** the person or actor in it, their face or likeness, the other
  brand's product, packaging, logo, mascot or characters, its exact words, or a look so tied to
  that brand that people would name it.
- Say so in the prompt: "Do not copy the person, the product, the logo or any text from image 1."
- If the reference is mostly a recognisable person or another brand's product, maybe don't pass it
  at all. Describe what you want from it in words, or crop it to the part you are borrowing.
- Compare the result with the reference. If the face, the product or a logo came across, retake
  it without the reference image.

**Look at every layer before you use it.** Hands, eyes and teeth. Garbled text. Logos the model
invented on clothes or products. A product that is not quite the real one. A blank label, or a
phone, car or gadget that is no real model. The wrong framing for the type. Allow two retakes for a layer; if it still fails, change the idea, not the prompt.

## 4. Lay out and render

- Build each ad as an HTML page at the final size: the layers as images, the copy as text in the
  brand's font files, the real logo file.
- HTML is for layout, the copy, a soft gradient behind text where it needs one, and the brand's own
  simple shapes. It is not for drawing screens, stickers or products.
- Image models never draw the headline or the body copy. Small text inside a generated screen, sign
  or sticker is fine; check its spelling.
- Render each page to a PNG with a headless browser, then look at it. Adjust the crop, the type
  size and the spacing until it reads at a glance.
- Keep text and logos at least 4% of the width from the edges, about 58 pixels at 1440 wide,
  unless they bleed on purpose.
- A 9:16 ad, when one is asked for, is 1440 by 2560, and the app covers part of it. Keep the copy
  and the logo out of the top 14%, the bottom 35% and 6% at each side. Those are the numbers in
  Meta's ads guide for Stories and Reels: check them there before a big job.

## 5. Check every ad

Look at each finished ad at full size, not as a thumbnail. Check all of these on every ad:

- It reads at phone size. A stranger gets the headline.
- No signs of generation: waxy skin, extra fingers, warped text, melted logos, objects passing
  through each other, a reflection that doesn't match, a screen with the wrong proportions.
- Every everyday object is a real, recognisable one at its true size. No blank labels, no
  invented phones, cars or gadgets.
- The real logo, the real fonts, and every word spelled right.
- Every claim is on the brand's site, with its qualifiers.
- The picture and the line make one idea.
- It doesn't look like another ad in the batch.
- Nothing that belongs to someone else came across from a reference: a face, a product, a logo, a
  line of copy.

You may ask `google/gemini-4-argon` to look at an ad once as an ordinary viewer and say what it is
selling. Treat what it says as a lead to check, not as a verdict. For a last look at the ads you
care most about, you may use `google/gemini-4-neon` instead: it notices more, at about four times
the cost.

Fix or replace what fails. A weak ad is better left out than shown. This is what the extras are
for: drop the weakest and still deliver the number asked for.

## 6. Deliver

- Upload the finished ads with `asset_upload` and share the links, or put them wherever the person
  asks.
- For a batch, give a short list: each ad's headline, its idea in a line, what it borrowed from,
  and its copy options. Maybe make one image that shows the whole batch as a grid.
- Say what it cost from `spend_get`, in total and per ad.
- List any claims the brand should confirm before the ads run, and any known flaws.
- If more ads passed the check than were asked for, deliver the best and say the spares exist.
- Offer more: more ads, or other sizes of the winners only.

## Watch out for

- No invented statistics, reviews, press quotes, prices, awards, customers or partnerships.
- Never put a real company's logo next to a quote it didn't give.
- No real people's faces.
- A reference ad is for its structure. Its people, product, logo and words stay behind.
- Health, finance and other regulated products need the brand's own wording and any required
  small print.
- For plain clothes, say "plain, no print, no numbers, no lettering", or the model adds its own.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
