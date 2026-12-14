---
name: stories-ads
description: "Make full-screen 9:16 still image ads for Instagram Stories and Facebook Stories from a brand's website, three vertical Story ads that look at home between friends' stories, with the type inside Meta's safe zones, plus a safe-zone check and a phone mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Stories ads"
  tags: "stories, instagram, facebook, meta, vertical, static, image, safe-zone"
  homepage: "https://www.hypesonic.com/playbooks/stories-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Stories ads

Use this when someone wants a Stories ad: a still image that fills the whole phone screen on
Instagram Stories or Facebook Stories. It makes still images only. A Stories ad that moves is a
vertical video: make that with the `meta-video-ads` playbook, which covers 9:16 video. Read it with
`playbook_get`.

Work on your own as far as you can: ask only for what you can't find, then go. Picture where the ad
runs. Someone is tapping through their friends' stories with one thumb, about a second each. Your ad
is the next tap. It fills the screen, the app lays its own bar over the top and its own button over
the bottom, and it is gone in a few seconds or less. The first glance carries everything.

Everything below is how strong sets were made. Treat it as what usually works, not as a script:
where it says "maybe" or "usually", use your judgment for this brand.

Three things make a Stories ad work:

- **It lives in the middle of the screen.** The app covers the top and the bottom of every Story.
  The picture fills the whole frame, but every word and the logo sit in the middle band that stays
  clear. An ad with its headline under the app's button is a wasted ad.
- **It looks like it belongs there.** The stories on either side were shot on a phone by people the
  viewer knows. A polished brand poster reads as an ad before it is read at all, and gets tapped
  past. A picture that could have come off a phone, with one line on it like a caption, often holds.
- **One picture, one line.** There is no time for a second idea. The picture shows a moment, the
  first line says what the customer gets, and the app's own button says what to do.

The type is still typeset, not generated: the line and the logo are set in HTML in the brand's own
font files and rendered by a browser. This playbook needs a shell with a browser (Chrome) to render
the ads. Without one, stop after the pictures are made and hand over the pictures and the copy.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask which page the ad opens, and which call to action fits it. The button is not part of your
  image: the app draws it, with wording picked from Meta's list when the ad is set up.
- Defaults when nobody says otherwise: three ads, each a different idea in the same design, at
  1440 by 2560 pixels, for both Instagram Stories and Facebook Stories.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`.
- Pass `playbook: "stories-ads"` on every `run` call, an `idempotency_key` on paid ones, and one
  `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

These are Meta's own numbers for a still image in Stories. They come from the Meta Ads Guide
(facebook.com/business/ads-guide), format "Image", placements "Instagram Stories" and "Facebook
Stories", and from the Business Help Center article "About text overlays and the safe zone for ads
on Facebook and Instagram". Check both before a big job: they change, and many other guides on the
web still quote older numbers.

- **Shape:** 9:16, upright. Meta allows the ratio to be off by 1% at most.
- **Size:** Meta recommends 1440 x 2560 pixels. The least it takes is 500 pixels wide. 1080 x 1920
  is the same shape and still accepted: make it only when asked.
- **File:** JPG or PNG, 30 MB or less.
- **How long it shows:** on Facebook Stories, eight seconds or until the viewer moves on. On
  Instagram Stories, between 5 and 16 seconds, or until the viewer moves on. Most move on sooner.
  Plan for one second.
- **Text around the ad:** primary text of 125 characters. Facebook Stories also lists a headline of
  40 characters. Don't count on either being seen in a Story: the image has to carry the message
  alone.
- **Call to action:** picked from Meta's list when the ad is set up, not drawn by you. On both
  apps: Shop now, Learn more, Sign up, Order now, Book now, Subscribe, Download, Get quote, Contact
  us, Apply now, See details, Watch more, Listen now, Send message, Send WhatsApp message, Call
  now, Get directions, Request time, See menu, Get showtimes, Try in Camera. Meta says not all of
  them are open to every advertiser.

**The safe zone.** Meta asks you to keep "text, logos, or other key creative elements" out of three
bands, because the app covers or crops them:

| Band | Share | At 1080 x 1920 | At 1440 x 2560 | What happens there |
|---|---|---|---|---|
| Top | 14% | 269 px | 358 px | Progress bar, profile picture, name, the "Ad" label, close |
| Bottom | 35% | 672 px | 896 px | The call-to-action button and what the app draws round it |
| Each side | 6% | 65 px | 86 px | Cut off when a tall phone zooms the ad to fill its screen |

- What is left is the **safe box**: 950 x 979 pixels starting 65 from the left and 269 from the
  top, on a 1080 x 1920 frame. Just over half the height. Everything a viewer must read goes there.
- Meta gives the same three numbers for Stories and for Reels today: one rule for every 9:16
  placement. Older guides give Stories a much smaller bottom band. Follow Meta's page.
- It is a recommendation, not a rejection rule. Meta will run an ad that ignores it and simply
  cover what is there. Plenty of live ads still put type lower. Don't copy that.
- On a phone taller than 9:16, which is most new phones, Meta either zooms the ad to fill the
  screen, which cuts the sides, or shows it whole with black above and below. That is why the
  sides matter too.

## 1. Research the brand

- **The site.** Read the home, product, pricing and about pages. Write down what they sell and to
  whom, every claim and number with its qualifiers exactly as written, the offers showing today,
  and how they talk. This list is the only source of facts for your copy. Read the product's
  directions and warnings too. If the site refuses a plain fetch, load it in a headless browser and
  read the page it renders. Its font and picture files usually still download directly when the
  request names the site as the referrer.
- **Fonts.** Find the brand's real font files: the ones the client sent, or the files behind the
  site's font rules. A site often declares more fonts than it uses, so check which one the headlines
  actually use. Never use a look-alike without saying so. Fonts served by a font service are
  licensed to the brand's own site: say so when you deliver.
- **Logo, colours, product photos.** Take the real ones, the white version of the logo included.
  Upload the photos with `asset_upload`. Clean product photos from several angles are the most
  useful thing you can find. Check that a small logo mark is not a real person's face before you
  use it.
- **Their own Stories ads.** Find the brand with `meta/ad-library/advertisers` (several pages can
  share a name: check the category and the follower count), then list its image ads with
  `meta/ad-library/search`, passing the `advertiser_id` and `media_type: "image"`.
  - The list does not say which placement an ad ran in. It names the apps, not Stories or feed.
  - This is how to tell. An ad with `versions` of 2 or more usually has one image for each shape.
    Open it with `meta/ad-library/get`, which saves every version as an asset, and measure the
    saved images. The one that is 9:16 was made for Stories and Reels. An ad with only a square or
    4:5 image has no Stories version.
  - Skip the catalogue ads, where `format` is `dpa`: Meta assembles those from a product feed.
  - Open three to five of the longest-running ads this way.
  - In each 9:16 you find, note where the type sits, how many words it uses, how the product is
    shown, and whether it looks shot on a phone or built in a studio.
  - If the brand has no 9:16 versions, its other ads still tell you which messages and offers it
    leans on. Take the message from those and the Stories craft from this playbook.
- **References.** Maybe do the same for two or three other brands: competitors, or brands known
  for good advertising. Search by advertiser. A search by words mostly returns shops' catalogue
  ads, which teach nothing.
  - For each 9:16 you keep, note the one thing worth taking: the camera angle, how the line is
    set, how little copy it uses.
  - A reference is for its structure. Its product, logo, people and words stay behind.
  - If a few lookups turn up nothing good, go on without. Don't stall here.

## 2. Write the three ads

Do this before any picture is generated. It costs nothing to drop an idea here.

**Build each idea in this order:**

1. **The benefit.** One claim from the brand's site, said plainly: what the customer gets.
2. **A true moment** where that benefit matters, small enough to be one phone photo: the puddle
   at the kerb, the dog waiting by the cupboard, the parcel on the mat.
3. **The picture and the first line.** The picture shows the moment. The first line says the
   benefit and names the product. Together they make one idea.

**The picture should look like a story, not a poster.** Ask what this customer would really post.

- A view the phone's owner would have: looking down at their own feet, their own hand holding the
  thing, the dog looking up at them, the bowl on the floor.
- Real places in ordinary light: a pavement, a kitchen floor, a sink. Not a studio sweep.
- One clear subject, large, in the middle of the frame. The product is in the picture, in use.
- Shots with no face are the easy win. They look more like a real story, and feet, hands and
  pets carry fewer signs of generation than a face does.
- Don't show a use the product's own label warns against. A dog helping itself from a jar that
  says "keep out of reach of pets" is a picture the brand can't run.
- It is still honest. It is the brand's ad, with the brand's logo on it. Don't dress it up as a
  friend's account or a stranger's review.

**The first line.** It is the headline, and usually the only line.

- Three to seven words. A stranger should know what the brand sells from the line and the picture
  together, in one second. If the line only works once you know the product, add the missing noun.
  "Dry socks" names no product. "Waterproof sneakers. Dry socks." does.
- Write it like a caption a person would type, not a slogan: "Standing in a puddle. Socks are
  dry." Concrete over abstract. Avoid unlock, elevate, seamless, effortless.
- The type gets a small space: about a fifth of the frame's height, under the app's top bar. That
  is room for a short line on one or two rows and one small line more. Write to fit it.
- Maybe one support line under the first: the offer's terms, or the fact behind the claim. Seven
  words or fewer. Leave it out if the first line stands alone.
- A claim keeps its qualifiers. "Save 15%" needs "when you subscribe" if that is the condition.
  If the true version doesn't fit, pick another claim.
- No em dashes. No full stop needed on a short line.

**Three variants.** The set is three ads that differ in one thing, so the person can test it.

- Usually the thing is **the idea**: three different moments, each with its own picture and first
  line. The design stays the same in all three: the same product, the same type style, the same
  place for the line and the logo, the same call to action.
- If the person wants to test wording only, hold one picture and change **the first line**: one
  that states the benefit, one that leads with the offer, one that leads with proof.
- Name them A, B and C, and write down what each one is testing.
- Each ad makes one claim. Don't stack a benefit, an offer and a rating in one Story.

**The call to action.** Pick one from Meta's list in the specs, the same for all three. Don't draw
a button in the image: the app adds the real one, and a second button drawn above it looks like two
ads.

**Also write the text that goes around the ad:** one primary text of 125 characters or fewer and
one headline of 40 or fewer for each ad. A Story may never show them, but the same ad often runs in
other placements that do.

Write out the kit: the three ideas in a line each (the moment, the picture, the first line, the
support line), the call to action, the colours, the font. If anyone is there to look, show it and
get a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. Ask for 9:16 at 2K: the ad is
delivered 1440 pixels wide and the picture fills all of it.

**Compose in three bands, and say so in the prompt.** The picture runs to all four edges. Never
bars, a frame or a border. But the app's bands decide where things go, and a model follows the
plan when you spell it out as thirds of the frame:

- **Top third: calm.** The app's bar takes the first 14% and your line takes the rest. Ask for
  plain ground there: "Top third: only plain wet pavement, nothing else."
- **Middle third: the subject.** Everything the viewer must see: the product, its label, a face,
  the dog. "All of it between one third and two thirds of the way down the frame." Name the
  tallest part and cap it, or it climbs into your line: "the tip of the dog's raised ear is no
  higher than 35 percent of the way down the frame."
- **Bottom third: the rest of the subject, running out of the frame.** Legs, a dog's chest and
  paws, a forearm, the front of a table. The app's button lands here, so nothing that matters, but
  not an empty field either: a third of the screen showing bare floor looks dead. "The trouser legs
  come in from the bottom edge and fill the whole bottom 40 percent of the frame."
- Keep the subject centred and away from the left and right edges. A tall phone crops them.
- For a view down at the viewer's own feet or lap, add "the phone is held low, near the waist".
  Otherwise the feet land in the bottom band.
- The subject can and should be big. Only its key part has to sit in the middle third.

**Make it look shot on a phone.** Say it in the prompt: "an ordinary phone photo, handheld, taken
by the person in it, natural light, nothing staged, slightly imperfect framing, no studio light, no
background blur". If no person should appear, say that too: "no hands, no feet, no legs".

**Which model makes what:**

- **Scenes with the product and no face** (feet, hands, a pet, a table): `google/nano-banana-3`
  with two to four of the brand's real product photos as references. Describe the product's
  telling details in words as well: the colour, the tag, the sole, the lid.
- **Packaging with print on it:** make the scene the same way, then run one pass with
  `openai/gpt-image-2.6/sunburst`. Give the picture so far as image 1 and the clean pack shot as
  image 2, and ask it to "change only the printed label: redraw it exactly as in image 2, every
  word spelled exactly as in image 2. Keep everything else exactly the same." The first model can get
  the large words right and garble the small print. This pass fixes it and leaves the photo
  alone. At 9:16 and 2K it returns exactly 1440 x 2560.
- **People with a face:** make the person with `higgsfield/soul-v2` (ask for four takes and pick
  one), in a specific, styled outfit, then pose and place them with `google/nano-banana-3`.
- **The product is drawn into the scene, never pasted on,** at its real size and in the scene's
  light. Say the size: "about 10 cm tall".
- For more on making people, products and screens look real, read the `meta-static-ads` playbook
  with `playbook_get`.

**Real objects, not invented ones.** Name the exact thing in the prompt ("an iPhone 17 Pro", "a
plain white ceramic dog bowl"). Nothing is blank: bottles, bags and boxes carry print, so write
the wording in the prompt. Real objects stay props, never the hero, and never a competitor's
product.

**Look at every picture before you use it.** Lay Meta's three bands over it first: that shows at
once whether the subject sits in the middle and whether there is calm room for the line. Then look
closely. Hands, feet, paws and eyes. Garbled text. Logos the model invented. A product that is not
quite the real one: compare it with the real photos, part by part.

**To move the subject, generate again. Don't edit.** Asking a model to "retake it with everything
higher" returns the same picture. Write a fresh prompt with the positions as fractions of the
frame, and pass the last take as a reference so the subject stays the same. Allow two retakes. If
it still fails, change the moment, not the prompt.

## 4. Lay out and render

Build one HTML page for each ad at 1080 by 1920 CSS pixels: the picture filling the page, the line
as text in the brand's font files, the real logo file. Work in these 1080 x 1920 numbers
throughout, and let the render scale them up.

- **Fit the picture first.** Resize it to fill 1440 x 2560 with a good filter such as Lanczos,
  cutting the overflow evenly. A 2K picture often comes back near 9:16 but not exactly on it.
- **Mark the safe box.** Put one box on the page at left 65, top 269, 950 wide and 979 tall, and
  put every word and the logo inside it. Nothing you add may cross its edges.
- **Stack the type at the top of the safe box, left-aligned:** a small brand strip, the first
  line, then the support line if there is one. The whole stack usually ends by 640 to 690 pixels
  from the top, a third of the way down, where the subject begins.
- **The brand strip** is the logo on a solid block in a brand colour, maybe with three or four
  words beside it that say what the product is ("100% waterproof sneakers"). Use the white
  wordmark, about 30 to 36 pixels tall. On a block it reads on any picture; a bare logo vanishes
  on white tiles or busy grass. The app shows the brand's name at the top too, but tiny.
- **The first line** is set like a caption: each row on its own solid block with rounded corners
  that hugs the words, white with dark type or the other way round. Usually 76 to 110 pixels, on
  one or two rows. One typeface. A stack of styles, outlines and badges is what a poster looks
  like.
- **The support line** sits right under it at 40 pixels or more, on its own block in a second
  brand colour. Nothing on the page is smaller than 36.
- **Don't cover what explains the picture.** A caption over the joint of a tap, the hand that
  holds the thing or the tip of an ear makes a real object look broken. If the stack touches the
  subject, shorten the line, put it on one row, or make the picture again with the subject lower.
- **The bottom 35% holds picture and nothing else.** No button, no web address, no small print.
  If a claim needs small print, it goes in the safe box at 36 pixels or more, or the claim goes.
- Use the same positions, sizes and treatment in all three ads.
- Have the page measure itself: a few lines of script that compare each text block's box with the
  safe box and report any that cross it. It is exact, and it catches a long line you didn't see.

**Render** each page with headless Chrome.

- This gives 1440 x 2560 from a 1080 x 1920 page: `chrome --headless=new
  --force-device-scale-factor=1.3333333333 --hide-scrollbars --window-size=1080,1920
  --screenshot=out.png page.html`. With a scale factor of 1 it gives 1080 x 1920.
- Give each render its own fresh `--user-data-dir` and a time limit. A shared profile can hang.
- Save as JPG at a quality of about 92 with colour subsampling off (4:4:4), which keeps type sharp
  on strong colours. The file comes out at one or two megabytes, far under the limit.
- Name each file with the brand, the variant and the size, such as `acme_a-puddle_1440x2560.jpg`.

**Draw the safe-zone check.** Make one overview image: the three ads side by side, and under each
the same ad with Meta's three bands laid over it in a see-through colour, labelled top 14%, bottom
35% and sides 6%, with the safe box outlined. This is the proof that nothing is covered, and it is
what a reviewer looks at first.

**Build the mockup.** Show one ad, usually the strongest, full screen on an iPhone 17 Pro, drawn in
HTML and rendered the same way at a scale factor of 3.

- The phone: a dark rounded frame round a screen of 402 by 874 points, with the time and the
  battery at the top.
- The ad sits under the status bar at the full width of the screen, 9:16, with black below it.
  That is how a tall phone shows a Story it does not zoom.
- Over the top of the ad, draw what the app draws: a thin progress bar, a small round picture with
  the brand's own logo mark or initials, the brand's own name, the word "Ad", and a close mark.
- Over the bottom, draw a white rounded button with the call to action you chose.
- Draw these as plain shapes. No app logo, and no account name except the brand's own.
- Use the finished ad file itself as the picture, so the mockup shows truly where the bar and the
  button fall. Say it is a drawing of the app, not a screenshot of it. The real button sits lower
  than Meta's 35% band suggests, so the mockup looks roomier than the check does. Both are right.

## 5. Check every ad

Look at each finished ad at full size, then at the size of a phone in your hand, about 400 pixels
wide. Check all of these on every ad:

- The file is 9:16, 1440 x 2560, JPG or PNG. Measure it; don't trust the page you built.
- Every word and the logo are inside the safe box. Check it on the overview with the bands drawn.
- Nothing that matters in the picture is under a band: not the product's label, not a face.
- The picture fills the frame to all four edges, and the bottom third is not an empty field.
- A stranger can say what the brand sells after one second at phone size.
- The first line reads at phone size, at arm's length.
- It looks like a story, not a poster: one picture, one line, one typeface.
- No caption block hides the part of the picture that explains it.
- No signs of generation: waxy skin, extra fingers or toes, warped text, melted logos, a product
  that is not the real one. Read every word on the product's label.
- No drawn button and no fake parts of the app: no poll, slider, reply bar, notification or play
  mark. They don't work when tapped. That misleads the viewer, and it risks rejection under Meta's
  Advertising Standards.
- The real logo and the real fonts, every word spelled right.
- Every claim is on the brand's site today, with its qualifiers.
- The three ads differ in the one thing you set out to test, and in nothing else.

Then have `google/gemini-4-argon` look at the mockup and the three ads in one question, as someone tapping through stories: who is each from, what is it selling, does it look posted by a person or made in a studio, and what looks wrong or generated? It catches real faults, such as a caption that hid the joint of a tap. Treat what it says as a lead to check, not as a verdict: it also reports things that are fine.

Fix what fails. Remake a picture before you deliver a weak one.

## 6. Deliver

- **The three files**, uploaded with `asset_upload` so there are links to share, and put wherever
  the person asks for them.
- **The safe-zone overview** and **the mockup**, uploaded the same way.
- **A short table:** each file with its variant, its first line, what it is testing, its primary
  text and headline, and the call to action.
- **What it cost**, from `spend_get` with the job's budget tag.
- Any claims the brand should confirm before the ads run, any font that is licensed only to the
  brand's site, and any known flaws.
- Tell them to turn on the safe zone guide in the Ads Manager preview before publishing. It shows
  the real bands on the real ad.
- Offer more:
  - **A moving version.** Video usually holds a Story longer than a still. Offer to make the
    winning idea as a 9:16 video with the `meta-video-ads` playbook.
  - The same ideas at 4:5 for the feed, with the `meta-static-ads` playbook.
  - A 1080 x 1920 copy of the files, a second round on the winning idea, or a wording test on the
    winning picture.

## Watch out for

- Type or a logo in the top 14% or the bottom 35%. It is the most common fault and the easiest to
  check.
- A poster. If it looks like a print ad cropped tall, start again from a phone photo.
- More than one message. One picture, one line.
- No invented statistics, reviews, press quotes, prices, awards, customers or partnerships.
- No real people's faces, in the picture or in the logo mark.
- Don't imitate a friend's story to trick the viewer: no made-up usernames, no fake replies.
- Health, finance and other regulated products need the brand's own wording and any required small
  print, inside the safe box and readable. For supplements, "supports" is not "treats".
- A reference ad is for its structure. Its product, logo, people and words stay behind.
- For plain clothes, say "plain, no print, no numbers, no lettering", or the model adds its own.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
