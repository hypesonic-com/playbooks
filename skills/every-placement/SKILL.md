---
name: every-placement
description: "Resize one approved static ad into all the sizes for every placement and channel. Recomposes it from its own parts, never stretched or blindly cropped, into eight files for Meta feed, Stories and Reels, TikTok, Pinterest, LinkedIn, X and Google responsive ads, with safe zones kept. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Every placement"
  tags: "resize, placements, aspect-ratios, safe-zones, static, meta, google-display, strategy"
  homepage: "https://www.hypesonic.com/playbooks/every-placement"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Every placement

Use this when a brand has one finished, approved ad and needs it everywhere: "resize this for
Stories", "we need all the sizes", "make it work on LinkedIn and Google too". You carry that exact
ad, unchanged in idea, words and look, into every shape the platforms ask for.

This is a strategy playbook. It decides which files to make and how each is arranged. Taking an
ad apart follows `iterate-your-winner`, and setting type follows `meta-static-ads`: read them with
`playbook_get` when a step points there.

Work on your own as far as you can: ask only for what you can't find, then go. Where this says
"maybe" or "usually", use your judgment.

Three things make a resize worth running:

- **Recompose, never stretch.** Each shape is laid out again from the ad's own parts. Nothing is
  squeezed to fit, and nothing is cropped without looking at what the crop removes.
- **The approved pixels stay.** In every file the product, and everything around it that the
  approved ad showed, is that ad's own pixels. A model only fills the empty backdrop a new shape
  needs. It never redraws the product, and it never draws the type.
- **Nothing new.** The same words, fonts, colours and picture. A part may drop out of a small
  shape. Nothing is added, reworded or improved, because the ad was approved as it is.

This playbook needs a shell with a browser (Chrome) and Python with an image library. Without one,
stop after step 3 and hand over the plan: the parts, and the layout of each shape.

## Before you start

- You need the brand's website and the approved ad. Best is the working file, or the picture
  without type plus the fonts. Usually you get one flat JPG or PNG, and that is enough. For a
  link, `meta/ad-library/get` fetches an ad from Meta's library and `hypesonic/media-fetch` a
  public post.
- Ask where the ad will run and what the brand may not say or show. When nobody says, make the
  eight files in the table below. This is for a still image: for a video, see the end.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "every-placement"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own. Keep a
  progress note: the parts, the layout numbers, the run ids, what was spent.

## The shapes

Checked on 3 December 2026 against each platform's own pages. Re-check before a big job: the Meta
Ads Guide (image ads in feed, Stories and Reels), and the image ad spec pages in the help
centres of TikTok Ads Manager (carousel ads), Pinterest, LinkedIn (single image ads), X
(creative ad specs) and Google Ads (responsive display ads).

| File | Shape | Size | Where it runs | Limits |
|---|---|---|---|---|
| 1 | 4:5 | 1440 x 1800 | Meta feed, X, LinkedIn on phones | JPG or PNG. Meta 30 MB, others 5 MB |
| 2 | 1:1 | 1440 x 1440 | Meta feed, LinkedIn, X | LinkedIn and X suggest 1200 and take more |
| 3 | 9:16 | 1440 x 2560 | Meta Stories and Reels, TikTok | Safe zone, below |
| 4 | 2:3 | 1000 x 1500 | Pinterest | 20 MB. Taller than 2:3 gets cut off |
| 5 | 1.91:1 | 1200 x 628 | LinkedIn, X | 5 MB |
| 6 | 1.91:1, picture only | 1200 x 628 | Google responsive ads | 5120 KB, at least 600 x 314 |
| 7 | 1:1, picture only | 1200 x 1200 | Google responsive ads | At least 300 x 300 |
| 8 | 9:16, picture only | 900 x 1600 | Google responsive ads | Optional. At least 600 x 1067 |

- **The 9:16 safe zone.** Meta asks you to keep type, logos and "key creative elements" out of
  the top 14 percent, the bottom 35 percent and 6 percent at each side. At 1440 by 2560 that
  leaves a box 1268 wide and 1306 tall, starting 358 from the top. The product counts as a key
  element.
- **TikTok** takes pictures only as a carousel of 2 to 35 images with music, at 720 by 1280 or
  more. So one picture is half a TikTok ad: say so, and point to `tiktok-slideshow-ads` for the
  rest. Its pages give no fixed safe zone for pictures: check against the overlay in its Ads
  Manager. It asks for a label on generated pictures.
- **Google builds the ad itself** from pictures, logos and lines of text. Its guidance is to
  avoid text over the picture (unreadable in small slots), not to overlay a logo, to use no
  collages, and to keep blank space under 80 percent of the picture. So Google gets the picture
  alone, the logo as its own files (1:1 at 1200 by 1200, and 4:1 at 1200 by 300), and the ad's
  words as text: up to five short headlines of 30 characters, one long headline of 90, and up to
  five descriptions.
- **LinkedIn** shows vertical pictures only on phones. On **X**, 4:5 and 2:3 are newer shapes.
- If the approved ad is not 4:5, its own shape takes the place of file 1 and you make a 4:5.

## 1. Read the brand and the ad

- **The site.** Read the page the ad sells. Check that every claim, number and offer in the ad is
  still on the site today, with its qualifiers. If something is gone, stop and say so before
  you multiply it by eight. If a plain fetch is refused, load the page in a headless browser.
- **The fonts and the logo.** Take the real files: the ones the client sent, or the files behind
  the site's font rules. `iterate-your-winner` step 1 says how to tell which font file an ad is
  set in. Fonts from a font service are licensed to the brand's own site: say so on delivery.

## 2. Take the ad apart

**List the parts.** Open the ad at full size. For each part write down what it is, its box in
pixels (left, top, right, bottom), and its rank:

| Rank | Part | In the new shapes |
|---|---|---|
| 1 | The product or subject | In every file, at its true proportions |
| 1 | The headline | In every file with type, word for word |
| 1 | The logo | In every file with type |
| 1 | A legal line or footnote | Wherever the claim it belongs to appears |
| 2 | The line that says what the product is | Drops only if nothing else says it |
| 3 | A subline, a proof line, an offer line | Drops when it can't be read |
| 4 | A badge, a pill, a button, decoration | Drops first |

Find the boxes by measuring, not by eye: the rows and columns that hold pixels of the type's
colour. Then look at what you measured: in testing a stream of white water beside a white badge
made the badge's box 47 pixels too wide.

**The type sheet.** For every line: the font file, size, line spacing, letter spacing, colour and
position. Also the logo's height and the margins. `iterate-your-winner` step 5 has the method:
render your version, measure the same boxes, correct by the difference.

**The clean plate: the ad's picture with nothing on it.** If you were given the picture without
type, use it. Otherwise:

- Give the ad to `google/nano-banana-3` as image 1, in the ad's ratio, at 2K. Name every piece
  of type and every graphic to remove and say what is behind each. End with "Keep everything else
  exactly the same. Do not add anything." Lettering printed on the product stays: say so.
- **Don't use what comes back as it is.** The model's picture is never quite the ad. Its files
  may not be exactly the ratio you asked for (4:5 at 2K comes back 1817 by 2272, so measure
  them), it can shift the picture a few pixels, and its colours drift. In testing with the model
  before it, a fifth of the pixels away from the type differed visibly.
- **Line it up.** Compare small patches of the two pictures, away from the type, and fit a scale
  and a shift for each direction. Move the model's picture by that.
- **Keep the ad's own pixels.** Build the plate from the approved ad everywhere except inside the
  type boxes, grown by about 15 pixels with a soft edge. Only there use the model's fill, with
  its brightness matched to the ad in a ring around each box.
- If the type sits on a band the designer darkened, the model removes the darkening too. Take
  the model's picture for that whole band, and put the gradient back in HTML under the type.

**Prove both with a rebuild.** Lay the type sheet over the plate at the ad's size and render it.
Each line of type should land on the same pixel rows as in the ad. Don't go on until it does:
every shape inherits these two files.

## 3. Plan every shape before you make a picture

Do this on paper, with numbers. A picture made for the wrong layout is paid for twice.

**Start with the two hardest:** the 1.91:1, which has the least height, and the 9:16, which has
the least safe room.

**Four arrangements cover the eight files:**

- **Stacked** (4:5 and 2:3): as approved. The 2:3 has more height, so add picture above and below
  and let the type grow a little.
- **Square** (1:1 and 9:16). The safe middle of a 9:16 is close to a square: 88 percent of the
  width by 51 percent of the height. So lay out the square first. The 9:16 is then the square's
  arrangement inside the middle band, with more picture above and below. The product may rest on
  the bottom line of the band. If the approved arrangement fits the band as it is, keep it.
- **Side by side** (1.91:1): the type on one side, the product on the other, in the order the
  approved ad is read.
- **Picture only** (Google): the product centred and larger in the frame, no type, no logo.

**Rules for the type:**

- **One number scales the whole block.** Pick a scale for each shape and apply it to every line,
  the logo and the gaps. Never resize one line alone: the proportions between lines are part of
  the look. As a guide, headlines in testing were 8.6 percent of the file's width in the 4:5,
  7.3 in the square and 6.3 in the 1.91:1.
- **Nothing under 2 percent of the file's width** (30 pixels at 1440 wide, 24 at 1200). A phone
  shows each of these files across its whole screen, so that is a floor for reading. A line that
  would fall under it drops out, lowest rank first. In testing the 1.91:1 lost a pill and a
  subline for one brand and an offer line for the other.
- **Break lines by hand for each shape,** where the sense breaks. Four short lines usually
  become three in a wide shape.
- **Never reword to fit, and never drop a qualifier or footnote while keeping its claim.** If a
  claim and its small print can't both be read in a shape, leave that shape out and say so.

**Rules for the picture:**

- **One scale for both directions,** always.
- For each shape write down the canvas size, the scale of the plate on it, and where the plate's
  top-left corner goes. Then add it up: margin, type block, gap, product. Does it fit? In the
  9:16, does it all fit between 14 and 65 percent of the height?
- **An edge that cuts the product stays an edge.** If the approved ad crops the product at the
  right, keep that side on the frame in every shape, so no model has to invent the rest of it.
- **Make the fewest pictures.** Cut the in-between shapes from a bigger one: the 1:1 from the
  9:16, the 2:3 from the 9:16 when the scale is the same. It costs less, and the backdrop is
  then the same in every file.
- Google's landscape wants the product in the middle. If your 1.91:1 has it far to one side,
  plan a separate canvas with fill on both sides.

## 4. Extend the picture

Read the endpoint's schema with `endpoint_get` before its first run. For each canvas you planned:

1. **Build the canvas by code**, in a ratio the model offers: 9:16, 2:3, 1:1 or 16:9. Scale the
   plate, place it, and fill the rest with flat mid-grey (or any flat colour the picture doesn't
   contain). For the 1.91:1, work at double size on a 16:9 canvas, 2400 by 1350, and trim 47
   pixels from the top and the bottom afterwards.
2. **Ask for the fill.** Give the canvas to `google/nano-banana-3` as image 1 with the matching
   ratio, at 2K. A prompt that worked:

   > Image 1 is a photograph placed on a larger flat grey canvas. The grey is empty canvas, not
   > part of the scene. Fill every grey area by continuing the photograph outward so it becomes
   > one seamless photograph: [what continues on each side, in plain words]. Keep the new areas
   > the same colour and brightness as the edges of the photograph all the way out to the canvas
   > edges: no vignette, no dark corners, no glow, no gradient the photograph does not already
   > have. Do not move, resize, crop or change the photograph itself. No grey left anywhere, no
   > border, no frame, no visible seam, no new objects, no text.

3. **Put the plate back by code.** This is what keeps the approved pixels.
   - Resize the result to your canvas size and line it up with the canvas, as in step 2. It can
     be off a little one way, so measure it: 9:16 comes back 1530 by 2720, 16:9 as 2720 by 1530.
   - Before you move it, repeat its edge pixels outward a little. Otherwise a black sliver shows
     along one edge.
   - Even out the colour. Inside the plate's area, divide the plate by the model's version of
     it, both blurred heavily. Carry that correction outward from the seam, fading over about
     500 pixels.
   - Paste the plate's own pixels over the middle with a soft edge of about 60 pixels on the
     sides that don't touch the canvas edge.
4. **Look at every seam at full size,** and at the far edges.

What testing showed:

- **Colour drifts toward the far edges** when you don't forbid it: a warm glow at the bottom of
  one picture, a dark corner on another. The "same colour and brightness" sentence fixed both
  on the retake. A third picture stayed darker at its far side because the photograph itself
  darkens that way: measure the plate's own edge before you blame the model.
- A large plain fill can come back faintly blotchy. Look at it at full size on a bright screen.
- **Say what crosses the seam.** A stream of water, a shadow, the line where floor meets wall:
  name each and say how it carries on.
- **A real room extends too.** A doorway scene grew a second window pane and more floor that
  held up at full size. Ask for the new part to be "calm and plain: no more products, no
  furniture, no people", and check that nothing new competes with the product.
- **To move the product, build a new canvas.** Don't ask the model to move it.
- A person in the picture is like the product: the model may fill backdrop beside them and must
  never redraw them. If a shape can't be made without that, leave it out.

## 5. Lay out and render

- Build one HTML page that takes its settings from a short list for each shape: the picture, the
  scale of the type block, its position, the line breaks, and which parts are shown.
- Every line and the logo are set in HTML in the brand's own font files, as `meta-static-ads`
  describes. Image models never draw them.
- Lay out the 2:3 at 1440 by 2160 and the 1.91:1 at 2400 by 1256, render, then resize down with a
  Lanczos filter. The picture is then scaled once and the type stays crisp.
- Render with headless Chrome: `chrome --headless=new --force-device-scale-factor=1
  --hide-scrollbars --window-size=W,H --screenshot=out.png page.html`. Make the window 200 pixels
  taller than the page and crop, give each render a fresh `--user-data-dir`, and set a time limit.
- **File 1 is the approved file itself,** untouched. Don't deliver your rebuild in its place.
- **Google's pictures** are plain crops of the plate and the extended pictures: the product
  centred, a tighter frame than the versions with type. Render its two logo files from the real
  logo, centred on white, about 60 percent of the width.
- **Google's words** come only from the ad: the headline as a short headline if it has 30
  characters or fewer, otherwise split at a sentence; the headline plus the line that names the
  product as the long headline; the remaining lines as a description. Count the characters.
- Save photographs as JPG at quality 92 with colour subsampling off. Every file must be under 5
  MB for LinkedIn, X and Google.
- Name each file `brand_ad_shape_size`, such as `acme_guarantee_9x16_1440x2560.jpg`, and Google's
  as `acme_guarantee_google_1x1_1200x1200.jpg`.

## 6. Check the set

Look at each file at full size, then all of them together.

- Every file is exactly its size and under its limit.
- **The product is not stretched.** Its width divided by its height matches the approved ad in
  every file. A rough measure, to 2 percent, is enough to catch a stretch.
- **The same words,** fonts, colours and logo. The headline is word for word the same in every
  file with type. Every part that dropped out is on your list, with the reason.
- No line under 2 percent of the width. No type touching the product or closer to an edge than
  the approved ad's margin.
- **The 9:16:** measure the rows of the type, the logo and the product. All of them sit between
  14 and 65 percent of the height and 6 percent in from each side.
- **Seams:** no step in brightness, no leftover grey, no black sliver at an edge, no repeated
  pattern, nothing new in the filled areas.
- Google's pictures hold no type and no logo, and the product fills a fair part of the frame.
- **One ad:** put all the files on one sheet at the same width, the way a phone shows them. A
  stranger should say at once that it is one ad.

Then give `google/gemini-4-argon` one sheet with the files numbered and nothing else on it. Ask, as an ordinary person scrolling a phone: is this one ad; what differs from number 1 besides the shape; is the product stretched or cut anywhere; where is there a seam or a change of brightness; which line is hard to read; which file is weakest? Treat what it says as a lead to check. If it is unavailable, do the same look yourself and say so.

Fix what fails, with up to two retakes of a picture. A shape that still fails is better left out
and named than delivered weak.

## 7. Deliver

- **The files** in one folder and one zip. `asset_upload` takes pictures, not zips.
- **An overview image:** every file at the same width, with its name, size and where it runs
  under it, what was left out, and the safe zone shaded on the 9:16. Upload it with
  `asset_upload` for a link to share.
- **A mockup in place:** three phones drawn in HTML, each an iPhone 17 Pro: the 4:5 in a feed, the
  9:16 full screen under a made-up app's controls (a progress bar, the account, a button), and
  the 1.91:1 as a link card. Place the real files by code. No real app's name or logo, nobody
  else's posts, and the logo, not a face, as the account picture.
- **A table:** file, size, where it runs, what was left out. With it, the words for Google's
  text fields and their character counts.
- **The copy around the ad:** the approved ad's own primary text, headline and button, unchanged,
  with a note where a platform will cut it shorter.
- **What to confirm:** any claim that has changed on the site; fonts licensed only to the brand's
  site; that the added backdrop is generated, which matters where a platform asks for a label;
  that TikTok needs a second image and music; any shape left out, and why.
- **What it cost,** from `spend_get` with the job's budget tag.
- Offer more: fixed banner sizes (look for a display banner playbook with `playbook_search`, and
  carry on without it if it is not there), or test variants with `iterate-your-winner`.

## When the ad is a video

This playbook is for stills. A video needs its own crop for each shot, and its captions set
again. Recompose the end card with the steps above, since it is a still, and ask before doing
more. `meta-video-ads` describes how vertical video is made.

## Watch out for

- Never let a model redraw the product, a person or the type. It fills empty backdrop only.
- Don't fix the ad. Odd spacing or a plain picture was approved along with the rest.
- No new claims, numbers, offers or lines, even true ones from the site. This job adds nothing.
- A claim never travels without its small print, in a picture or in Google's text fields.
  Regulated products keep every required line in every shape, however little room there is.
