---
name: meme-ads
description: "Make meme ads for Instagram and Facebook from a brand's website: five funny 4:5 image ads in five meme formats (caption over a picture, top and bottom text, two panels, labelled picture, starter pack, group chat, chart), with new generated pictures only, never a famous meme image, and a feed mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Meme ads"
  tags: "meme, memes, humor, funny-ads, meta, instagram, facebook, static"
  homepage: "https://www.hypesonic.com/playbooks/meme-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Meme ads

Use this when someone wants meme ads, funny ads, or ads that "look like something people share":
still images for the Instagram and Facebook feeds that tell one joke in a format everyone already
knows how to read.

Work on your own as far as you can: ask only for what you can't find, then go. Where this says
"maybe" or "usually", use your judgment.

Three things make a meme ad work, and safe to run:

- **Borrow the format, never the picture.** A famous meme is somebody's photograph, film still or
  drawing, and usually a real person's face. None of that can go in an ad. What you can use is the
  way the joke is built. Every picture here is made new for this job.
- **The joke is about the customer's day. The brand only helps.** People share a meme because it is
  true about them. The product is why the punchline comes out well, or it just signs the joke. An
  ad where the product is the hero of its own joke is a slogan in a funny hat.
- **Plain meme type, and one line that says what is sold.** The joke is set as if someone made it
  in a minute. Under it, a slim strip in the brand's own font carries the logo and a few words
  naming the product. Without the strip it is a joke, not an ad.

This playbook needs a shell with Chrome to render the ads.

## When not to make meme ads

Say so and offer the `meta-static-ads` playbook instead when:

- **The product is regulated or the stakes are high:** medicines and health conditions, lending,
  insurance, investing, legal help, alcohol, gambling. A joke there can read as a claim, or as
  making light of a risk. If the brand still wants one, as a supplement brand might, the joke is
  about the customer's ordinary day, never a symptom, a result, money trouble or a danger.
- **The subject is serious** (illness, grief, debt, safety, a crisis in the news), or the brand
  never jokes. If its site and posts are all gravity, ask.

## Before you start

- You need the brand's website.
- Ask which page the ad opens and which call to action fits. Both are set in Ads Manager.
- Defaults when nobody says otherwise: five ads at 4:5, each in a different meme format, all selling
  the same product on the same benefit. That makes the format the one thing being tested.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "meme-ads"` on every `run` call, an `idempotency_key` on paid ones, and one
  `budget_tag` for the whole job, so `spend_get` can report this job on its own.

## The specs

Meta's own numbers for a single image in the feed, from the Meta Ads Guide
(facebook.com/business/ads-guide), format "Image", placements "Instagram Feed" and "Facebook Feed".
Check them before a big job.

- **Shape and size:** 4:5, and Meta recommends 1440 x 1800 pixels. JPG or PNG, 30 MB or less.
- **Text around the ad:** on Instagram, primary text of 125 characters and a headline of 40. On
  Facebook, primary text of 50 to 150 and a headline of 27. Write to the shorter of each.
- **Rules that bite memes,** from Meta's Advertising Standards (transparency.meta.com):
  - An ad may not contain anything that infringes someone else's copyright or trademark.
  - An ad may not assert or imply something personal about the viewer: their health, money
    troubles, age, body, beliefs. "You, broke again" breaks it. "Me, checking the forecast" doesn't.

## What you may borrow and what you may not

This is the heart of the job. It is not legal advice: the brand's own lawyer has the last word.

**You may borrow the structure:** how many panels and how they are arranged, where the words sit,
the plain type, and stock phrases nobody owns: "expectation / reality", "nobody: / me:", "the ...
starter pack", "when you ...", "a moment of silence for ...".

**You may never use:**

- A famous meme picture, a crop of it, a redrawing of it, or a restaging close enough that people
  would name the original. The same pose, outfit, setting and colours with a new face is a copy.
- Any real person, or anyone made to resemble one. The people in famous memes are real, did not
  agree to sell anything, and some have taken advertisers to court.
- Film, TV, game, cartoon or comic characters, their stills, a line of their dialogue, or song
  lyrics. Drawn meme characters count too: the frog, the stick-figure faces.
- Another brand's product, logo or packaging, in the joke or in the background. A comparison is
  with a kind of thing ("canvas sneakers"), never a named rival.

**The test:** show the picture alone, with no words, to someone who knows memes. If they can name a
meme from what is in the picture, it is too close. If they can only name the format once the words
are on, you borrowed the right thing.

**Two habits keep you clear of it:**

- Never name a meme, a film, a show, a character or a person in a picture prompt. Name one and the
  model redraws it. Describe a new scene from nothing: who, where, doing what, shot how.
- Prefer animals, objects and the viewer's own feet to faces. They are funnier, they show fewer
  signs of generation, and they cannot look like somebody.

## The formats

These seven do not date. A format built on this month's trending image is somebody's picture, and
stale before the ad stops running.

Sizes are on a page of 1080 x 1350: the meme in the top 1080 x 1240, the strip under it.

- **Caption over a picture.** One to three short rows of plain black type on a white band, and
  under it a picture that is the reaction or the proof. "Nobody: / My dog, when ...:".
  - Picture: one, at 1:1. One subject, big, doing one thing that reads at thumbnail size: a dog
    sitting bolt upright and staring, not a dog being vaguely pleased.
  - Layout: the band is as tall as the rows plus 44 above and below. Type 60, left-aligned, 48
    from the edge. The picture fills the rest.
- **Top and bottom text.** The set-up across the top, the punchline across the bottom.
  - Picture: one, at 4:5, filling the meme area. Ask for the top and bottom 25 percent of
    the frame plain and calm.
  - Layout: white capitals at 100 to 110, centred, 36 from the top and 36 above the strip.
- **Two panels.** Two pictures stacked, each with a label: expectation and reality, then and now,
  "what it is" and "what he thinks it is".
  - Pictures: two, at 16:9, the subject in the right two thirds so the top-left corner is free.
  - Layout: two panels of 1080 x 616 with a white gap of 8. Each label is bold, 48, on a white
    box in the panel's top-left corner.
- **Labelled picture.** One scene with plain labels on three or four things in it. Each label is
  two or three words. The last one, by the product, is the punchline.
  - Picture: one, at 4:5, usually looking straight down. Name where each thing sits ("in the top
    left quarter", "in the bottom centre") and ask for clear ground between them, for the labels.
  - Layout: labels are bold, 52, white with a black outline, beside each thing and never over
    the product. Place them, render, look, and move them.
- **Starter pack.** A title, "the '...' starter pack", and four objects on white with a few words
  under each: the kit of a kind of person the customer recognises as themselves.
  - Picture: one, not four. Ask for "four separate objects on a pure white background, laid out
    in a two by two grid, each object centred in its own quarter with clear white space around
    it, a soft shadow under each, no text, no logos". Name three objects, ask for the fourth
    quarter empty, then cut the quarters by code and trim each to its object.
  - The fourth object is the product: the brand's real pack shot with its background removed,
    used as it is. A starter pack is a collage of cut-outs.
  - Layout: white page. The title bold, 62, centred, on two rows. A two by two grid, each object
    up to 430 wide, with a caption of 40 under it.
- **Group chat.** A flat message thread: four to six short bubbles and maybe one photo.
  - Picture: none, or one phone photo at 4:3 and 1K, shown about 560 wide.
  - Layout: draw it flat in HTML: a chat screenshot is only type and shapes. A light
    grey header with a back arrow, a round avatar and the chat's name. Grey bubbles on the left,
    blue on the right for "me", type 48 to 50, bubbles up to 70% of the page wide. Fill the page
    from top to bottom.
  - Names are roles ("Mum", "The Dog"), never full names. No app's logo. Nobody in the chat
    praises the product: a made-up friend saying "best shoes I've owned" is an invented review.
- **Chart.** A bar chart, a pie chart or two overlapping circles, where the labels are the joke.
  - Picture: none, so it costs nothing.
  - Layout: white page, a bold title at 58 on two rows, then two or three bars in a spreadsheet's
    default colours (flat blue, orange, grey), labels at 38. One bar can be almost nothing.
  - No numbers anywhere. A bar with "87%" on it is an invented statistic.

Pick five different formats. Include a chart or a group chat. Put the product in the picture in two
or more.

## 1. Research the brand and its audience

- **The site.** Read the home, product and about pages. Write down what they sell and to whom, and
  every claim with its qualifiers exactly as written. This list is the only source of facts. Read
  the product's warnings too. They rule out pictures, such as a dog beside a jar marked "keep out
  of reach of pets". If the site refuses a plain fetch, load it in a headless browser.
- **The audience's own words.** This is where the jokes come from. Read the reviews on the product
  pages for small true things that repeat: what annoyed them before, what they do every day, what
  their dog or their kid does. "She looks forward to them every morning" is a joke waiting.
- **How the brand talks.** List its posts with `instagram/posts/by-account` and read one page
  of captions. See whether it already jokes, and how dry it is. Match that.
- **The audience's words in comments.** Read these as you read the reviews. Each lookup returns one page of comments with their likes or score, and leaves out who wrote them. Five to seven lookups is plenty.
  - **On the brand's own posts.** From that list, take the two posts with the most comments and
    pass each one's url as `post` to `instagram/comments/by-post`. Instagram turns away about
    one lookup in ten: run it again. A post on the brand's TikTok account goes to
    `tiktok/comments/by-post` the same way.
  - **On posts about the category.** `tiktok/posts/search` with the kind of product or the
    problem as `query` and `sort: "most-liked"`, then `tiktok/comments/by-post` on one or two
    with many comments. An empty page doesn't prove a post has none. And `reddit/posts/search`
    with the same words and `sort: "most-comments"`, then `reddit/comments/by-post` with a
    thread's url as `post`: it returns the post and the comments straight under it.
  - Take moments and turns of phrase. A comment is never a fact about the product and is never
    quoted in an ad. Reviews are still read from the brand's site.
- **Fonts, logo, colours, product photos.** Take the real ones. The font is for the strip only.
  Upload two to four clean product photos with `asset_upload`, and check each is the product on
  offer. Find a pack shot with a clear or plain background for the starter pack.
- **Pick one product and one benefit** for the whole set, usually the claim the site leads with.

## 2. Write the jokes

Do this before any picture. It is free.

**Build each joke in this order:**

1. **A true moment.** Something small that happens to this customer: the puddle you only see once
   you are in it, the dog who can hear one particular lid from upstairs.
2. **The turn.** What is funny about it: what was expected against what happened, a reaction far
   too big for its cause, a thing taken for something it is not.
3. **Where the product stands.** It caused the good ending, or it is one object in the scene, or it
   only signs the joke from the strip.
4. **The format** that tells it in the fewest words. A gap wants two panels. A big reaction wants a
   caption over a picture. A kind of person wants a starter pack. A pattern wants a chart.

**Rules for the words:**

- Short. A caption is twelve words or fewer. A top or bottom line is five or fewer.
- Written like a person, not a brand: plain, low-key, first person. "Me", "my dog", "my socks".
  Not "you": see the rule on personal attributes.
- The joke lives in the product's world, so the strip lands as the answer. A joke about rain can
  end on waterproof shoes. A joke about Mondays cannot.
- Laugh with the customer, at the situation. Nobody is mocked: not the customer, not a group, not
  a rival's buyers.
- No claim hides in the joke. "My socks are dry" is the site's claim. "Never get wet again" is a
  promise the site does not make.
- No slang the brand's own posts would not use. No explaining the joke.

Write ten to twelve jokes, read them aloud, and keep the best five that fall into five different
formats and five different moments. One observation in two formats is one joke told twice. Then
write the **strip line**, the same on all five: three to six words that name the product by its
category and its benefit, such as "100% waterproof sneakers". Also write a primary text of 125
characters or fewer that says plainly what the product is, and a headline of 27 or fewer.

If anyone is there to look, show the five and get a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. Ask for 2K unless a format
above says otherwise, and send the whole set in one `run` call.

- **Make it look like a phone photo,** not a glossy one. Say so: "an ordinary phone photo,
  handheld, natural light, slightly imperfect framing, no studio light, no background blur".
- **Scenes:** `google/nano-banana-3`. When the product is in the scene, pass two to four of the
  brand's real product photos as references and name its telling details in words too. It is
  drawn into the scene at its real size, never pasted on.
- **A pack with print on it:** the first model can get the big words right and garble the small ones.
  If the pack is large enough for its small print to be read, run one pass with
  `openai/gpt-image-2.6/sunburst`: the picture as image 1, the clean pack shot as image 2, "change
  only the printed label: redraw it exactly as in image 2, every word spelled as in image 2. Keep
  everything else exactly the same." If the pack is small in the background, skip it.
- **A person with a face,** if a joke truly needs one: `higgsfield/soul-v2` (four takes, pick one,
  a specific styled outfit), then pose them with `google/nano-banana-3`. Never describe them by
  likeness to anyone. For more on people and products, read `meta-static-ads` with `playbook_get`.
- **Everyday objects are real kinds of things with no brand on them:** "a plain black folding
  umbrella", "plain grey cotton socks, no logo, no lettering". Otherwise the model invents a mark.

**Look at every picture before you use it.** Paws, hands and eyes. A product that is not quite the
real one. Whether everything the words name is in the picture, in the state they say: a sock joke
shows socks, a jar that "opens" is open. Lettering or a logo the model added, often on a mug or a
mat at the back: crop it out or cover it with a label before you pay for a retake. And the borrowing
test: does this picture, alone, look like a known meme, a film still or a real person? If so, make a
different scene.

To make a subject bigger or move it, generate again with positions stated as fractions, and pass
the last take as a reference so the subject stays the same. An edit usually returns the same
picture. Allow two retakes, then change the joke. If a picture comes back empty or refused, reword
the scene: it is usually a harmless word read the wrong way.

## 4. Lay out and render

Build each ad as an HTML page of 1080 x 1350 CSS pixels and render it at 1440 x 1800.

**The strip, the same on every ad.** A band across the bottom, 110 tall, in a brand colour. The
real wordmark at the left, about 40 tall. The strip line at the right in the brand's own font, 30
to 38. Nothing else on it.

**Meme type.** Two faces only, and never the brand's:

- For captions, labels, charts and chats: the plain system sans (Helvetica or Arial), black on
  white.
- For top and bottom text: Impact if the machine has it, or Anton, which is free under an open
  licence. White capitals with a black outline. Set `-webkit-text-stroke: 12px #000` with
  `paint-order: stroke fill`, which leaves 6 pixels of outline showing. Labels on a picture use
  the bold sans with the same outline at 9.
- No shadows, gradients, badges or brand colours on the joke. A polished meme reads as an advert.
- Break every row by hand, at the pause in the joke, captions under objects included. Otherwise
  a row ends on one lone word.

**Render** with headless Chrome: `chrome --headless=new --force-device-scale-factor=1.3333333333
--hide-scrollbars --window-size=1080,1350 --screenshot=out.png page.html`, with a fresh
`--user-data-dir` and a time limit for each. Resize each picture to its shown size with a Lanczos
filter first. Save ads with a photograph as JPG at quality 92 with colour subsampling off, and the
chart, the chat and the starter pack as PNG.

**Make the overview.** One image with the five ads side by side, and under each its format and a
line on what was borrowed and what is new ("two stacked panels with labels; both photos new").

**Build the mockup.** Show the strongest ad in a feed on an iPhone 17 Pro, drawn in HTML and
rendered at a device scale of 3.

- The phone: a dark rounded body round a screen of 402 x 874 points, with the pill-shaped camera
  cut-out, the time and the battery.
- The feed: the end of the post above as grey blocks, then the ad's header (a round avatar with
  the brand's initials, its name, "Ad" under it), the finished ad file at the full width of the
  screen (402 x 502.5 points), a bar with the call to action, plain line icons, the primary text.
- Never a real app's name or logo, and no account name but the brand's. Place the finished file
  by code. A model that redraws the ad changes it.

## 5. Check every ad

Look at each ad at full size, then about 400 pixels wide, as on a phone. Check all of these:

- The file is 4:5, 1440 x 1800, JPG or PNG. Measure it.
- **The borrowing test, on the picture alone.** No famous meme picture or anything close to one, no
  real person or look-alike, no character, no other brand's logo or product anywhere. No lyric
  or film line in the words.
- The joke reads in two seconds at phone size with the strip covered. With the strip, a stranger
  can say what is sold.
- Nobody is mocked, and nothing in the words says something personal about the viewer.
- Every claim is on the brand's site, with its qualifiers. No numbers that read as data.
- Meme type on the joke, brand type on the strip only, and the strip is the same on all five.
- Every label sits beside the thing it names. No row ends on a lone word. Every word is spelled
  right. Nothing touches the strip or an edge: the last chat bubble, a tall bar, a caption.
- No signs of generation: extra toes, warped print, an invented logo, a product that is not the
  real one. No fake working parts: no play mark, no button, no notification badge.

Then have `google/gemini-4-argon` look at all five on one sheet, as a stranger scrolling a feed.
Ask, for each: explain the joke in one sentence; what is sold and by whom; does the picture remind
you of any existing meme image, film, show, character or famous person; could anyone feel mocked;
what looks wrong or generated?

- If its account of the joke is not yours, the joke did not land. Rewrite it; don't explain it.
- If it names a meme because of what is in the picture, remake the picture. Naming the format is
  fine.
- Treat the rest as leads to check. If the endpoint refuses every request, try again later. If it
  still does, say on delivery that no second viewer saw the set.

Fix what fails, or swap in a spare joke.

## 6. Deliver

- **The five files, the overview and the mockup**, uploaded with `asset_upload` so there are links
  to share, and as a folder.
- **A table:** each file with its format, what was borrowed, the words, the strip line, the
  primary text and headline, and the call to action.
- **Where the pictures came from:** every picture was generated for this job, the product shots
  are the brand's own, and no existing meme image, real person, character or other brand appears.
  The brand's own legal reviewer should still pass the set.
- **What it cost**, from `spend_get` with the job's budget tag, any claims the brand should
  confirm, any font licensed only to the brand's site, known flaws, and a reminder to check the
  platform's current rule on labelling generated pictures.
- Offer more: more jokes in the winning format, the winner full-screen with the `stories-ads`
  playbook, or the same benefit told straight with `meta-static-ads`.
