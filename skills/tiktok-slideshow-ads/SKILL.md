---
name: tiktok-slideshow-ads
description: "Make a TikTok slideshow ad (photo carousel, Carousel Ads, photo mode) from a brand's website, as five to seven swipeable 9:16 slides that look like a creator's photo post, in three versions with different first-slide hooks, plus the caption and a music note. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "TikTok slideshow ads"
  tags: "tiktok, slideshow, carousel, photo-mode, static, image, hook-test"
  homepage: "https://www.hypesonic.com/playbooks/tiktok-slideshow-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# TikTok slideshow ads

Use this when someone wants a TikTok ad made of still pictures that people swipe through. TikTok
calls the paid format Carousel Ads; people call it a slideshow, a photo carousel or photo mode. For
a TikTok video ad, use `tiktok-video-ads`: read it with `playbook_get`.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the ad where
it runs: full screen on a phone, between two videos, with a thumb already moving. The first slide
has about a second. If it looks like an advert, it is gone. If it looks like a post from someone
worth a second, the thumb stops, and then each slide has to earn the next swipe.

Everything below is how strong slideshows were made. Treat it as what usually works, not as a
script: where it says "maybe" or "usually", use your judgment for this brand.

Three things make a slideshow work:

- **It looks like a photo post, not a banner.** Phone photos of real moments, in one home, one
  light, one pair of hands. The words sit on the photo the way the app's own text tool puts them
  there. No logo on slide 1, no brand typeface, no button drawn on the picture.
- **Slide 1 is the whole ad for most people.** Most viewers never swipe. So slide 1 alone must say
  who this is for and why they should care, and it is the one thing worth testing. The default job
  is one slideshow in three versions that differ only in slide 1.
- **One point per slide, and a reason to swipe.** Each slide says one thing in a few words and
  leaves the next one wanted. The last slide says what to do.

This playbook needs a shell with a browser (Chrome) to set the words on the slides. Without one,
stop after the pictures are made and hand over the pictures and the copy.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask which product or offer the ad is for, if the site sells many things, and which page it
  clicks through to. The link, the caption and the button are set in TikTok Ads Manager, not in
  the files.
- Ask whether a real creator or the brand's own account will post it (TikTok calls that a Spark
  Ad) or it will run as a plain ad. It changes the caption rules below, nothing else.
- Defaults when nobody says otherwise: one slideshow of six slides (five to seven is the range),
  in three versions that differ only in slide 1, one caption, and a note on music.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`.
- Pass `playbook: "tiktok-slideshow-ads"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

These are TikTok's rules for a Standard Carousel ad, read on 3 December 2026. Check them against
TikTok's own help pages before a big job, because they change: "Specifications for Carousel Ads"
for the pictures and music, "How to create a Carousel Ad in TikTok Ads Manager" for the cover
setting, "TikTok Auction In-Feed Ads" for the caption and the safe zone file, and "About ad
disclaimers in TikTok Ads Manager" for the AI label.

- **Pictures:** 2 to 35 in one ad. JPG or PNG.
- **Shape:** vertical 9:16 fills the screen. TikTok also takes square and horizontal, and shows
  them with black bands. Make 9:16.
- **Size:** TikTok lists 720 x 1280 for vertical and says 720p or higher. Make 1080 x 1920.
- **Weight:** TikTok suggests 100 KB or less a picture. It is a suggestion, not a limit, and a
  detailed photo can't get there without visible damage. Deliver the 1080 x 1920 files, and beside
  them a light set at 720 x 1280 that is as close to 100 KB as it gets while still looking clean.
- **Caption:** one for all slides. In a plain ad: up to 100 characters, shown in white in the app's
  own type, with no hashtags, no @ and no links. About four lines show before "See more". In a
  Spark Ad the caption is the post's own, and hashtags and @ work.
- **Button and link:** one call-to-action button and one link for all slides, chosen in Ads
  Manager. (Slides that each link to their own product need a product catalog. That is a different
  job.)
- **Music is required.** The track loops while people swipe. It is either picked in Ads Manager
  from TikTok's Commercial Music Library, or uploaded: an MP3, 2 seconds or longer, 10 MB or less.
  Chart songs are not cleared for ads. Library music does not play outside TikTok itself, so an ad
  that also runs on TikTok's partner apps needs an uploaded track.
- **The cover.** Ads Manager has a setting, on by default, that picks which slide is shown first
  by how each performs. For a hook test it must be turned off, or TikTok reorders the slides and
  the test means nothing.
- **AI label.** TikTok requires its "AI-generated content" label on ads whose pictures are fully
  made by AI. It is a switch in Ads Manager when the ad is created. Say so on delivery.

**The safe zone.** The app lays its own things over every picture: tabs at the top, the account
name, caption, music line and button at the bottom, and a column of buttons down the right. On a
1080 x 1920 slide (TikTok's file is drawn at 720 x 1280; these are its numbers times 1.5):

| Area | Keep clear | Covered by |
|---|---|---|
| Top | 240 px | Tabs, search |
| Bottom | 660 px | Name, caption, music, button, the row of dots |
| Left and right edges | 120 px each | Cropping on narrower phones |
| Right side, lower 1080 px | 300 px from the right edge | Like, comment, save, share |

So every word goes inside the box from 120 to 960 across and 240 to 1260 down, and anything lower
than 840 down also stops at 780 across. The picture itself still runs edge to edge. The covered
areas should hold more of the scene, never a face or the product's name. A longer caption covers
more, so keep the caption short.

TikTok also warns against white or very pale pictures: its own words and icons are white and
vanish on them.

## 1. Research the brand

- **The site.** Read the home, product, pricing and about pages. Write down what they sell and to
  whom, every claim and number with its qualifiers exactly as written, their offers today, and how
  they talk. This list of claims is the only source of facts for your copy. If the site refuses a
  plain fetch, load it in a headless browser and read the page it renders.
- **Product photos.** Take the real ones, several angles if they exist, and upload them with
  `asset_upload`. They are the references that make the product in your pictures the real product.
- **Logo.** Take the real wordmark file. It appears once, small, on the last slide. Check that a
  small logo mark is not a real person's face before you use it.
- **Colours and fonts.** Note the brand colours. You will not need the brand's font files for the
  slides (step 4 explains why), so don't spend time on them unless the person asks for a
  brand-font version.
- **Their own TikTok.** `tiktok/posts/by-account` with the brand's handle and `sort: "popular"`
  lists what their audience already responds to. The site's footer usually links to the account.
  An empty result usually means the handle is wrong. Note the subjects and the way they talk.
- **Slideshows to learn from.** `tiktok/posts/search` finds organic posts by words or hashtag. Use
  the category's own words in the shape people title list posts with, such as "makeup worth the
  money", "dog supplements things I wish I knew", "rainy day shoes must haves", with
  `sort: "most-liked"` and `posted: "last-6-months"`.
  - The results mix videos and photo posts and don't say which is which. A photo post usually
    shows a short length, about 5 to 15 seconds, and a caption that reads like a list. A high
    number of saves next to the likes is the sign of a list people wanted to keep.
  - To see one, pass its `url` to `hypesonic/media-fetch`. A photo post comes back as a short clip
    of its first slide held still. That is the slide that matters most. Pull a frame from it and
    look, or pass the asset to `google/gemini-4-argon` and ask what the first slide shows and says.
  - Keep three to five first slides. For each, note the one thing worth taking: the shape of the
    line, where the words sit, the kind of photo (things laid out on a bed, a bag tipped open, a
    hand holding the product, a pet mid-action).
  - A reference is for its structure. Its people, products, logos and words stay behind. And leave
    behind the tricks: a made-up notice from a vet or a doctor, a fake review, a fake screenshot.
  - If a few turn up nothing good, go on without.

## 2. Write the slideshow

Do this before any picture is generated. Write the body first, then the three hooks.

**The body (slides 2 to the last).** Usually four points and a closing slide.

- One point per slide: one benefit, one fact, one step, one moment. Each is a claim from the
  brand's site, said the way a person would say it.
- Put the strongest point on slide 2. Many who swipe once stop there.
- Give people a reason to keep going: tell it in an order (before, during, after), go from the
  obvious point to the surprising one, or let each line set up the next.
- Don't number the points unless all three hooks announce a list. "1." on slide 2 reads oddly
  after a hook that promised no list, and the slides read as a list without the numbers anyway.
- Up to about 14 words a slide. Fewer is better. If a point needs a qualifier or small print, it
  goes on the same slide.
- **The last slide** shows the product clearly and says what to do in words: the product's name,
  where to go, and the offer exactly as the site states it today. Don't draw a button: TikTok puts
  its own button under every slide, and a second one painted on the picture looks fake. The real
  logo sits here, small.
- TikTok's own guide says slideshows of 3, or of 7 to 9, tend to do a little better than other
  counts. If you are torn between six and seven slides and have a seventh true point, use it.

**The three hooks (slide 1).** Three first slides for the same body, each a different way in. The
person runs all three and learns which hook stops their audience.

- Usually: A names a moment or a feeling the viewer knows ("POV: it's pouring and you wore
  sneakers anyway"). B promises a short list about this product ("4 things to know about this
  foundation stick"). C shows proof, or says it straight: a picture in which the claim is visibly
  true (a knit sneaker held under a running tap), or the plainest statement of what the product is.
- Proof you can see beats a plain statement. If the claim can be shown in one photo, make that C.
- A list hook promises what the body delivers. "Things to know before you buy dog vitamins"
  promises general advice; if the slides are about this product, say "about these dog vitamins".
- Up to about 10 words. It must make sense alone, to a stranger, in a second: say the kind of
  product or the kind of person it is for.
- Each hook may have its own picture, or share one picture with a different line. Give a hook its
  own picture when its line describes a different moment.
- The body must follow from any of the three. Read each hook, then slide 2: if slide 2 only makes
  sense after one of them, rewrite it.
- A hook must not use up a body slide. Read each hook against every slide and the caption: if one
  says the same thing in other words, give the hook a different way in, or move that point out of
  the body. A slide that answers the hook ("you want X" then "it does X") is fine.
- Name them A, B and C and write down what each is testing.

**Voice.** Write as the brand's own account posting the way a person does: "you", "we", lists,
tips, plain lower-key lines. Not as an invented customer. "I tried this for 30 days", "my vet told
me" and "honest review" are made-up testimonials when no real person said them, and they are the
quickest way to get an ad refused or a brand embarrassed. If a real creator will post it, they
write their own words.

**Copy.** Clear beats clever.

- Concrete over abstract. Use the customer's words. Avoid unlock, elevate, seamless, effortless.
- No em dashes. Sentence case or lower case, the way people type. One emoji at most on a slide,
  and none is fine.
- No invented numbers, reviews, prices or awards. A number from the site keeps its qualifier.

**The caption.** One caption, the same on all three versions, so the hook is the only thing that
differs. For a plain ad: 100 characters or fewer, no hashtags, no @, no link. It carries the
plainest statement of what the product is and the offer, so every version has it under slide 1
whatever the hook says. Also write one longer version with three to five hashtags, for a Spark Ad
or an organic post.

**The music note.** Music is required, and you can't put it in a picture. Write two lines the person can act on in Ads Manager: the mood and pace that suit the slides ("warm, unhurried, soft keys, around 90 BPM") and three or four words to search the Commercial Music Library with. Offer an original loop to upload instead: `elevenlabs/music`, instrumental, 15 to 30 seconds, asked to start and end on the same chord so it loops. It comes back as an MP3. Make it only if they say yes, or if the ad will run outside TikTok itself.

Write it all out: the slides with the line and the picture for each, the three hooks, the
caption, the music note. If anyone is there to look, show it and get a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. Ask for 9:16 at 2K: the
picture is then larger than the 1080 x 1920 slide, so you can zoom in up to about 1.3 times and
slide it to place the subject. `run` takes up to twelve requests at once: send the slides together.

**One camera roll.** The slides should look like one person took them in one week on one phone.
Write a short paragraph that fixes the world, and put it in every prompt: the home (a small flat
with oak floors and white walls), the light (overcast daylight from a window), the surfaces (a
linen duvet, a tiled bathroom shelf), and the camera ("a casual photo taken on an iPhone 17 Pro,
no studio lighting, slightly imperfect framing"). If hands appear, describe them the same way
every time: whose they are, the nails, a ring, the sleeve. Leave that out and one slide gets a
different person's arm.

**Kinds of photo that read as a real post:**

- The product laid out with a few everyday things, shot from above on a bed, a towel or a floor.
- A hand holding the product up, the room soft behind it.
- The product where it lives: by the sink, by the door, in a bag, next to the dog's bowl.
- The moment the point is about: a puddle, a paw, a swatch on the back of a hand, shown close.
- A pet or a person mid-action, a little off-centre.

Avoid a studio sweep, a floating product, perfect symmetry and anything that looks lit for a
catalogue. Those say "advert" before a word is read.

**Say where things go, in numbers.** "Leave the top empty" is not enough: the model fills the
frame with the subject and the words end up on top of it. Write it like this, in every prompt:
"Composition for a vertical phone screen: the top 38 percent of the picture is only plain floor
with nothing on it (words will be added there later). The dog sits lower, between the 40 percent
line and the 66 percent line. The bottom 30 percent is only more floor."

- Name what fills the empty areas (floor, wall, bedding), or the model puts cupboards there.
- Put the subject centre or centre-left. The lower right is where the app's buttons sit.
- On the last slide the product should be about a fifth of the picture's height, so its name is
  readable and the words still fit above it.
- Cropping can move a subject up the slide, never down. A subject that comes back too high needs
  a retake, not a crop.
- No text in the picture.

**Which model makes what:**

- **Products:** give the real product photos as references and have the product drawn into the
  scene at its real size and in the scene's light, never pasted on. `google/nano-banana-3`
  usually keeps a simple product faithful. Use `openai/gpt-image-2.6/sunburst` when the label has
  fine detail or small text, and write the label's wording in the prompt.
- Say the product's proportions in words too ("a stout cylinder, about four times as tall as it
  is wide"). Left alone, it comes back a little taller, thinner or shorter from slide to slide.
- **People:** most slides need no face. Hands, feet, a shoulder or someone seen from behind are
  enough, and they look more like a real photo post. If a face is needed, make the person once
  with `higgsfield/soul-v2` (four takes, pick one, a specific styled outfit), then pose and place
  them with `google/nano-banana-3`, and use that same person in every slide they are in.
- **Pets:** make the animal once, pick the take, and pass that picture as a reference to every
  later slide ("the dog from image 1, same coat, same collar") so it is the same animal each time.
- For more on making people, products and screens look real, read the `meta-static-ads` playbook
  with `playbook_get`.

**Real objects, not invented ones.** Name the exact thing ("an iPhone 17 Pro", "a flat-top kabuki
foundation brush with a black handle"): a loose word such as "makeup brush" can come back as a
shaving brush. Nothing is blank: bottles, bags and boxes carry print, so write the label's wording
in the prompt. Real objects stay props, never a competitor's product, never the hero. Leave a phone
out of the picture unless the idea needs one: with "no logos" in the prompt it comes back as a
phone nobody sells.

**Look at every picture before you use it.** Hands and paws. Garbled text. A product that is not
quite the real one: compare it with the real photo, label by label, and compare its shape from
slide to slide. A subject sitting too high, or in the lower right. A prop that is not what you
asked for. A picture that looks too clean to be a phone photo. Allow two retakes; if it still
fails, choose a simpler kind of photo.

## 4. Set the words and render

**Use the app's look, typeset in a browser.** The words on a real photo post are added in TikTok's
own text tool, in TikTok's own typeface. That look is what makes a slide read as a post. So the
words on these slides are set in HTML in TikTok Sans, the app's typeface, which TikTok publishes
under an open licence (it is on Google Fonts), and rendered by a browser. This keeps the usual
rule, that image models never draw copy and every word is sharp and spelled right, and it changes
one thing: on this format the brand's own font is not used. The brand shows in the product, the
colours and the last slide.

Two looks, both from the app. Pick one and use it on every slide:

- **Label:** each line on its own rounded white box with black words. This is the default. It
  reads on any photo, busy or pale.
- **Plain:** white, bold, centred, with a thin dark outline and a soft shadow. Use it only when
  every picture is dark and calm behind the words. On pale or busy pictures it is hard to read.

Sizes on a 1080 x 1920 slide: the hook 64 to 76 px, the body lines 56 to 64 px, small print 36 px
or more. Use one size for all the body slides.

- Break the lines yourself and stop the browser from wrapping them: a wrapped line leaves one word
  alone on a row. About 22 characters a line at most. Two to four lines a slide.
- The words sit in the upper-middle, centred, starting about 280 px down, above the subject. If
  they touch the subject, move the picture (zoom and slide), shorten the line, or retake.

**Build each slide** as an HTML page at 1080 x 1920: the picture filling the page, the words as
text inside the safe box from the specs. On the last slide add the real logo file, small, above
the words. On a busy picture give the logo the same white box as the words.

- Scale and crop each picture to 1080 x 1920 with a good filter such as Lanczos before the page
  uses it.
- If the bottom third of a picture is pale, lay a soft dark gradient over the bottom 800 px, from
  nothing to about 30 percent black, so the app's white caption can be read over it.
- Put the font file inside the page itself (as a data URL), not behind a link. A font that loads
  late is silently replaced by another, and the render still looks plausible. Look at the first
  render and check it is the typeface you asked for.
- Render with headless Chrome at a device scale of 1: `chrome --headless=new
  --force-device-scale-factor=1 --hide-scrollbars --window-size=1080,1920 --screenshot=out.png
  page.html`. Give each render its own fresh `--user-data-dir` and a time limit.
- Don't draw any of the app on the slide: no heart, no fake caption, no "swipe" arrow made to look
  like a button.

**Save two sets.**

- The main set: 1080 x 1920 JPG at a quality of about 92 with colour subsampling off (4:4:4).
  Expect 400 KB to 1 MB a slide.
- The light set: the same slides at 720 x 1280, JPG, stepped down in quality until each is 100 KB
  or less, but no lower than a quality of 70. Plain pictures get there. Linen, fur, wet pavement
  and other fine texture land between 100 and 190 KB at 70: leave them there and say so. A
  crushed picture costs more than the extra kilobytes.

Each version gets its own folder holding the full run of slides in order, numbered from 01, so a
folder can be uploaded as it is. The body slides are the same files in all three.

Make the overview image and the phone mockup now as well (step 6 describes them). The check uses
both.

## 5. Check every slide

Look at each slide at phone size, and at slide 1 of each version longest.

- 1080 x 1920 exactly, JPG, and the light set at 720 x 1280. Measure with a tool.
- Draw the safe zone over every slide and look: every word inside the box, no word touching the
  subject, and no face or product name under the top, the bottom or the right-hand column.
- Slide 1 alone tells a stranger what this is about. It carries no logo and doesn't look like an
  advert.
- Each hook leads into slide 2 without a bump, and no hook repeats a body slide or the caption.
- One point per slide, every word spelled right, no word alone on a line.
- The slides look like one camera roll: same place, same light, same hands, same animal.
- The product is the real product in every slide it is in, the same shape and size each time.
- No signs of generation: extra fingers, warped print, a paw with too many toes, waxy skin, a
  phone or gadget that is no real model.
- Every claim is on the brand's site, with its qualifiers. No invented customer is speaking.
- The last slide names the product, says what to do, and its offer is on the site today.
- The caption is 100 characters or fewer, with no hashtag, @ or link.
- No picture is mostly white, and a pale bottom has its gradient.

Then have `google/gemini-4-argon` look at the mockup of the three first slides and the one image of the whole slideshow, as someone scrolling: does each first slide look like a post or an advert, would you swipe, does slide 2 follow from each slide 1, does anything repeat, is the product the same in every slide, and does anything look wrong or fake? In testing it caught numbering that only suited one hook, a hook that repeated a slide, and a product drawn too thin. Treat what it says as a lead to check, not as a verdict.

Fix what fails.

## 6. Deliver

- **The slides**, in a folder for each version (A, B, C), the light set beside them, and one zip of
  everything, wherever the person asks for them. `asset_upload` takes pictures, not zips, so hand
  over the zip itself.
- **One image of the whole set**: a row for each version, every slide in order. Upload it with
  `asset_upload` so there is a link to share.
- **A mockup in place**, also uploaded: slide 1 of each version on an iPhone 17 Pro, in a feed
  drawn in HTML. Lay the app's furniture where the safe zone says it goes: plain icons down the
  right, the brand's name and a "Sponsored" tag, the caption, a music line, a button, and the row
  of dots. No TikTok logo, no real account's name or picture other than the brand's own name, and
  no like or comment counts (those would be invented numbers).
- **The copy:** the caption, the longer Spark or organic caption, and the suggested button text.
- **The music note**, and the MP3 if one was made.
- **A table:** every slide with its line and its weight in KB, and what each hook is testing.
- **How to set it up**, in a few lines: three Carousel ads in one ad group, the same caption,
  button, link and music on each; the setting that picks the cover turned off; the AI-generated
  content label turned on.
- **What it cost**, from `spend_get` with the job's budget tag.
- Any claims the brand should confirm before the ad runs, any offer that will go out of date, and
  the slides in the light set that are over the suggested weight.
- Offer more: a second body for the winning hook, a version in the brand's own typeface, a seventh
  slide, an original music loop, or the same idea as a video with `meta-video-ads`.

## Watch out for

- Slide 1 with a logo, a brand typeface or a product on a studio backdrop is a banner. Start over.
- No invented customers, reviews, vets, doctors, notices or screenshots. The brand speaks as
  itself.
- No invented statistics, prices, awards or partnerships. No real people's faces.
- Never draw the app: no fake buttons, counts, captions or notifications on a slide.
- The three versions differ in slide 1 only. A different caption or a different slide 3 spoils the
  test.
- Health, finance and other regulated products need the brand's own wording and any required
  small print, readable on the slide. Supplements may not claim to treat, cure or prevent
  anything. Check TikTok's ad policy for the category before a big job.
- A reference post is for its structure. Its people, products, logos and words stay behind.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
