---
name: billboard-ads
description: "Make a billboard design from a brand's website (out-of-home ad, billboard design, billboard mockup): one idea in three lines of seven words or fewer, a print-ready file for a 14 x 48 ft bulletin, a digital board copy, and a mockup on a real-looking roadside. Other standard board sizes on request. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Billboard ads"
  tags: "billboard, out-of-home, bulletin, digital-billboard, print, print-ready, mockup, static"
  homepage: "https://www.hypesonic.com/playbooks/billboard-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Billboard ads

Use this when someone wants a roadside billboard: a printed bulletin beside a highway, a poster
on a city street, or the same design on a digital board. It makes the file an out-of-home
company's printer accepts, a copy for digital boards, and a picture of the design in place
beside a road. That picture is half the product: it gets the idea approved, and people post it.

Work on your own as far as you can: ask only for what you can't find, then go. A driver passes
a board at 60 miles an hour and gives it about three seconds, in glances. Nobody can stop, scan
a code or write anything down. Where this says "maybe" or "usually", use your judgment.

Three things make it work: one idea in seven words or fewer; type, logo and subject sized in
real inches for the distance; and measured files, with the design placed into the road picture
by code so its type is the real type, not a model's redrawing.

This needs a shell with Chrome and Python with Pillow. The print steps (bleed, CMYK) come from
the `flyers-and-posters` playbook: read it with `playbook_get`. Only what differs for a
billboard is spelled out here.

A bus stop panel, which can carry an offer, its terms and a QR code, is made with
`bus-shelter-ads`. For a campaign that runs both, make the board here first, then read that
playbook with `playbook_get` and reuse this idea, line and picture there. For a job that is
only digital screens, read `digital-screen-ads`. If either is missing, carry on with this one.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once, and go with the defaults if nobody answers. **Is space booked?** If so, ask for the
  board's spec sheet: it overrules every number here. **Printed or digital?** Default: both.
  **Which size?** Default: the 14 x 48 ft bulletin, the standard highway board.
- Defaults: one idea in three versions that differ in the line. Each version as a 14 x 48 ft
  bulletin with a CMYK print file, a vector PDF, a 1400 x 400 digital copy and a preview. For
  the set: one overview image and one mockup on a roadside board.
- Agree a spending cap. Quote before you spend: every `run` call takes `estimate: true`. If the picture already exists, the job pays only for its road scene.
- Pass `playbook: "billboard-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: what is done, the run ids, what was spent.

## The specs

Read from the spec sheets of two large out-of-home companies and from the trade association's
pages (the Out of Home Advertising Association of America, oaaa.org: its pages for bulletins,
posters and digital billboards, and its print production cheat sheet). Before a real run, get
the exact board's spec sheet from the media owner.

| Format | Real size | Print file | Scale | Pixels |
|---|---|---|---|---|
| Bulletin | 48 x 14 ft | 24.5 x 7.5 in | half inch to the foot, 300 ppi | 7350 x 2250 |
| Smaller bulletin | 36 x 10.5 ft | 18.5 x 5.75 in | the same | 5550 x 1725 |
| Poster | 22 ft 8 in x 10 ft 5 in | 22.9 x 10.65 in | one inch to the foot, 216 ppi | 4945 x 2299 |
| Junior poster | 11 x 5 ft | 11.16 x 5.16 in | one inch to the foot, 300 ppi | 3348 x 1548 |

The association also lists 40 x 10 ft as a standard bulletin, and 60 x 20 and 60 x 16 ft as
"spectacular" sizes. The bulletin rule below gives their files.

- **Bulletin.** The vinyl wraps round the board, so the file carries 6 real inches of bleed on
  every side: a 14 x 48 ft face is a 15 x 49 ft sheet. One real inch is 1/24 inch in the file,
  or 12.5 pixels. Fill the bleed with the background, and keep every word and the logo 12 real
  inches inside the face (the sheets ask for 6). A white design still needs a white rectangle
  out to the bleed size.
- **Poster.** 0.75 inch of bleed, and words 6 real inches inside the face. The frame takes one
  sheet size, to within half an inch, so the file must be exact. Junior poster: 1 inch of bleed.
- **File type.** A press-ready PDF or CMYK TIFF at exactly the bleed size. No crop marks unless
  the sheet asks. Fonts embedded or flattened.
- **Digital boards.** RGB, a JPG at top quality, 72 ppi, no bleed, no animation. Bulletins
  1400 x 400 pixels. Posters and junior posters 840 x 400. A 60 x 20 ft board 1800 x 600.
  Networks vary, and a file must stay within 3 percent of the listed shape. These shapes
  differ a little from the printed ones, so each is its own render, not a resize. A screen
  makes black by switching off: set black to R0 G0 B0.
- **A digital board is shared.** Typically six to eight advertisers take turns, each for six to
  eight seconds. A driver may catch only the end of yours.
- **Letter height.** One company's guide: letters read from 100 to 200 feet at 4 to 8 inches
  tall, from 200 to 350 feet at 8 to 15, from 350 to 500 at 15 to 20, from 500 to 600 at 20 to
  24. A car at 60 miles an hour covers 88 feet a second, so a line readable from 600 feet gets
  about six seconds. Legal text may be 2 inches tall: no driver can read that.
- **Dates.** Printed vinyl is usually due 10 working days before posting; one company asks for
  artwork 30 days ahead. A "rotary" bulletin is moved to a new site about every 60 days.

## 1. Research the brand

- **The site.** Write down what they sell, every claim with its qualifiers exactly as written,
  and today's offers with their terms. This list is the only source of facts for your copy. If
  the site refuses a plain fetch, load it in headless Chrome and read the page it renders.
- **Fonts, logo, colours, product photos.** Take the real ones: the font files behind the
  headlines, the full wordmark as an SVG, clean photos of the exact product, uploaded with
  `asset_upload`. Fonts served by the brand's site are licensed to that site: say so on delivery.
- **Check the colours for print** before you design: convert each to CMYK and back, as in
  `flyers-and-posters`. Bright blues, greens and oranges print duller than on a screen. If the
  main colour moves a lot, carry the design on white, black and dark tones, keep the bright
  colour inside the photograph, and tell the person.
- **What the brand already says.** Find it with `meta/ad-library/advertisers`, then list its ads
  with `meta/ad-library/search` and the `advertiser_id`. A search by name alone returns other
  advertisers. One lookup is enough. There is no lookup for outdoor ads: use the layout in
  step 4.

## 2. Write the board

Before any picture is generated.

**One idea.** What the brand sells and one reason to want it, as a picture and a line that need
each other.

**The line.**

- **Seven words or fewer, counting everything on the board except the logo.** Fewer is better. A
  number counts as a word.
- **The stranger test.** Line, picture and logo together must say what kind of thing is sold. A
  sneaker in a puddle says "waterproof shoes" without a word. If the three don't say it, add two
  or three words beside the logo that name it. They count toward the seven.
- **Break the rows yourself, and keep them short.** One to three rows. At a readable size a row
  holds about 16 characters beside the picture. If a line needs longer rows, rewrite it. Don't
  shrink it.
- **A claim that is true with no footnote.** One that needs a qualifier or small print ("14
  days free", for new members only) can't go on a roadside board. No prices or offers that may
  change while the vinyl is up. An offer with terms belongs on a bus shelter panel.
- Plain, concrete words. No phone number, street address or QR code. People look the brand up
  later, so the name is the call to action.

**Three versions** differ in the line and in nothing else. Usually: one states the claim, one
states the result for the customer, one talks to the person on that road. Name them A, B, C.
Don't name a place in the line unless the board is booked at one fixed site.

Write out the kit and, if anyone is there to look, get a yes before you generate.

## 3. Make the picture

Read each endpoint's schema with `endpoint_get` before its first run.

**A picture for a very wide shape.** A bulletin is three and a half times as wide as it is tall.
Don't ask a model for that shape. Put the subject on a seamless plain backdrop: ask for "a
seamless plain studio backdrop in" a named hex colour, "the same flat colour to every edge".
The board then continues the backdrop sideways in flat colour. Take that colour from the
picture's own edge: it never comes back as the exact hex.

- **One subject, large, with a clear outline.** Ask for it whole, with air round it, near 4:5,
  facing the side the line will be on.
- **Pick the backdrop for contrast twice:** against the subject, and against the type that will
  sit on it. Mid tones fail both.
- **Pixels.** The board shows only a band of the picture, scaled to the file's 2,250 pixels of
  height. Ask for 4K; "4K" is not one size. At 4:5, `google/nano-banana-3` returns
  3,634 x 4,544: a band 60 percent of its height is 2,726 pixels, enough.
  `openai/gpt-image-2.6/sunburst` returns 2,560 x 3,216: in testing its band was enlarged 1.17
  times, about 10.7 picture pixels to the real inch against the file's 12.5. Report the real
  figure. Never round up. A bus shelter panel needs far more pixels: `bus-shelter-ads` says
  how to get them from the same picture.

**Which model makes what** (the short version; `meta-static-ads` has the craft):

- **Products:** `openai/gpt-image-2.6/sunburst` with two to four real product photos as
  references, the product drawn into the scene at a stated real size. Never pasted on.
- **People:** make the person with `higgsfield/soul-v2` (four takes, pick one, a specific styled
  outfit), then pose and place them with `google/nano-banana-3`. The first model adds small
  logos to sportswear: tell the second "completely plain, no logo, no lettering".
- **Software and services:** the person getting the result, or one big real screen.

Look at every picture at full size: hands, the product against its photos, things held the way
a person holds them. Then at 300 pixels wide: if the subject is not obvious there, it is not
obvious from the road. Fix one fault with an edit that names it and ends "keep everything else
exactly the same". Allow two retakes; then simplify.

## 4. Lay out

One HTML page per version. Type is text in the brand's font files and the logo is its SVG. An
image model draws neither. Write every size in real inches and let one CSS variable turn a real
inch into a page length: 1/24 inch for the print page, 400/168 of a pixel for the digital copy.

**The bulletin** (page 24.5 x 7.5 in; the face is the middle 24 x 7):

- **Three parts:** the picture on about 40 percent of the width, the line on about half, the logo
  under the line.
- **Crop the picture to the band that holds the subject** and scale that band to the full height,
  so the subject fills 80 percent of it or more. In testing a product used the middle 60 percent
  of its picture and a person was cropped from head to waist: a whole figure on a board is
  mostly legs. Keep the subject's highest point 12 real inches below the top of the face.
- **Headline capitals 24 to 40 real inches tall.** A capital is about 0.7 of the font size, but
  fonts differ: render an "H" and measure. Three rows of 24 inch capitals and a logo fill the
  face from margin to margin. Two rows leave room for bigger letters: use it. Nothing on a board
  is shorter than 15 real inches.
- **A big logo:** 20 to 30 real inches tall. A thin wordmark wants the top of that range.
- **Contrast.** Work out the contrast ratio between the type and what is behind it (the web's
  accessibility formula) and aim for 7 to 1 or more. Type goes on flat colour, never on a busy
  part of a photograph, in a medium or bold weight.
- **The digital bulletin** is the same layout at 1400 x 400: headline capitals near 60 pixels,
  nothing under 36. Look at it at 100 percent. The association's rule: if it can't be read at
  actual pixel size, it can't be read from the street.

**Sizing and measuring:**

- Set the headline size once, to fit the longest row of the three versions. Stop rows from
  wrapping on their own. A character count is only a guess: wide display fonts run a fifth wider.
- **Have the page measure itself.** A few lines of script read the box of each text block and
  the logo, turn them into real inches, and report any that cross the 12 inch margin or
  overlap. A small preview hides both.
- An SVG logo with no viewBox does not scale: in testing one rendered at favicon size. Add a
  viewBox from its width and height.
- A model's "flat" backdrop is a little darker toward its corners. Fade the picture's cut edges
  into the flat colour over a tenth of its width or more. In testing a faint lighter strip
  stayed at the far right of one board, where the picture met the fill: look at the ends of the
  board at full size.
- Look at every page again after every change.

## 5. Make the files

The commands are in step 5 of `flyers-and-posters`. For each version:

1. **The vector PDF:** a page-size rule of the file's size (24.5 x 7.5 in), printed to PDF by
   headless Chrome.
2. **The 300 ppi picture of the page,** with `pdftoppm -r 300 -singlefile`, at exactly the
   pixels in the table.
3. **The CMYK print file:** that picture converted from sRGB with a CMYK profile (Pillow's
   ImageCms) and saved as a one-page PDF at 300 ppi. It is one flat picture, made with a general
   profile. For live type, send the vector PDF.
4. **The digital copy:** a Chrome screenshot of the 1400 x 400 page at a scale factor of 1,
   saved as an RGB JPG at quality 95 with colour subsampling off.
5. **The preview:** the 300 ppi picture with 75 pixels of bleed cut off each side, 2,400 wide.

Build each background as one image with Pillow: the flat colour, then the picture's band
resized with a Lanczos filter, its cut edges faded in.

## 6. Build the mockup

One picture: one version on a roadside board. Usually the strongest line.

**Make the road with a blank in it.** Draw a template by code: a grey 16:9 frame with one flat
pure magenta rectangle (#FF00FF) in the artwork's shape, about 60 percent of the frame's width.
Give it to `google/nano-banana-3` at 2K as image 1: "Turn image 1 into a real photograph. The
magenta rectangle is the face of a roadside billboard: keep it flat pure magenta with straight
sharp edges, nothing drawn on it, nothing overlapping it. Build the photograph around it."

- **The scene:** "a large highway bulletin billboard on a single steel pole, seen straight on
  from across a multi-lane highway with a long lens", or on a low building beside a city avenue.
  Match the road to the idea: rain for a rain product.
- End it: "no other billboards or posters, no signs, no shop names, no logos, no brand names,
  no readable words anywhere".
- Magenta, because nothing else beside a road is that colour.

**Place the artwork by code.** Find the magenta area, fit a straight line to each of its four
sides and take the corners where they cross. Warp the preview to those corners, and keep the
scene's own pixels wherever something stands in front.

- **Fix the blank's shape first.** The model redraws it too narrow, whatever the template and
  the prompt say: boards by 4 to 11 percent in tests, and a stricter prompt did no better.
  Squeezed type shows at once, so never warp the artwork to a wrong shape. Compare the blank's
  width over height with the artwork's. Within 3 percent, place it. Otherwise stretch the whole
  scene sideways, by up to 12 percent: a road hides that. If the blank is still too narrow, keep
  its width, end the artwork higher up at its true shape, and fill the strip left below with
  the frame's own colour. It reads as the board's apron. If that strip would be more than a
  sixth of the blank, generate again.
- Shrink the artwork to about twice the blank's size before the warp, soften it by half a pixel
  and multiply it by the blank's own shading. Lift it 3 or 4 percent toward the sky's colour,
  for distance. Take the colour out of any magenta left at the edges.
- If the board came out small, as in the city scene in testing, crop the finished picture
  round it, keeping 16:9: the board about half the picture's width.
- **An extra:** a three-quarter view made from words alone also worked in testing and looked
  more dramatic. A slanted blank's true shape can only be estimated, so offer it beside the
  straight-on mockup, never instead.

## 7. Check everything

Measure the files with tools. Don't trust the page you built.

- **Page size:** `pdfinfo` gives points; divide by 72. One page each, the size in the table.
- **Pixels and colour:** `pdfimages -list` on each print file shows one image, the table's
  pixels, "cmyk", 300 ppi. `pdffonts` on each vector PDF says "yes" under "emb" for every font.
  The digital files are exactly 1400 x 400, RGB.
- **Bleed:** the outer 75 pixels on every side carry background. **Safe margins and overlaps:**
  the page's own measurement reports none. **Letter heights** are in the ranges of step 4.
- **The three-second test.** Put the three previews on one sheet at 300 pixels wide, about how
  a 48 foot board looks from 400 feet. Can you read each line, name the brand and say what it
  sells? In testing all six boards read on it, and a thin wordmark, 27 inches tall, was the
  weak point.
- Every claim is on the brand's site today and true with no small print. Every word spelled
  right. The real logo and fonts. Seven words or fewer.
- The three versions differ in the line and in nothing else.

Then have `google/gemini-4-argon` look once at that small sheet and the mockup, as a driver
with three seconds: what does each say, who is it from, what do they sell, which is clearest,
does anything look wrong or pasted on? Treat what it says as a lead, not a verdict. If the run
fails, try once more later, then do the look yourself on the same sheet and say that you did.

## 8. Deliver

- **For each version:** the CMYK print file, the vector PDF, the digital JPG and the preview,
  named like `acme_a-claim_bulletin-14x48_print_cmyk.pdf`. A folder and a zip.
- **One overview image** and **the mockup**, uploaded with `asset_upload` so there are links to
  share. Say the road is a generated scene, not a photograph of a real site.
- **A table:** every file with its page size, pixels, colour mode and weight as measured, the
  real height of the headline letters and the logo, and what each version tries.
- **For the media owner:** "built at a half inch to the foot, 300 ppi, 6 inches of bleed, no
  crop marks". Ask for the board's own spec sheet and offer to refit the files to it.
- **Honest notes:** any brand colour that shifts in CMYK, the picture's real pixels to the inch,
  the general CMYK profile, fonts licensed only to the brand's site, claims to confirm.
- **What it cost,** from `spend_get` with the job's budget tag. Offer another board size from
  the table, a second idea, the bus stop panel with `bus-shelter-ads`, or the same idea as feed
  ads with `meta-static-ads`.

## Watch out for

- More than seven words, or a second message.
- An offer, a price or a claim that needs small print. A QR code, phone number or address.
- An image model drawing the line or the logo, in the artwork or in the mockup.
- Another brand's name, logo, shopfront or product in the picture or beside the road.
- Invented statistics, reviews, prices, awards or customers. Real people's faces.
- Alcohol, gambling, health, finance and political ads have their own rules outdoors. Tell the
  person to ask the media owner.
