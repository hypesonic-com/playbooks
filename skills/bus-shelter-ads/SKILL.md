---
name: bus-shelter-ads
description: "Make a bus stop ad from a brand's website (bus shelter poster, transit shelter panel, out-of-home): one idea in three lines, a print-ready 47.5 x 68.5 in shelter panel that can carry an offer, its terms and a QR code, a 1080 x 1920 digital copy, and a mockup in a real-looking bus shelter. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Bus shelter ads"
  tags: "bus-shelter, bus-stop, transit, out-of-home, print, print-ready, mockup, static"
  homepage: "https://www.hypesonic.com/playbooks/bus-shelter-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Bus shelter ads

Use this when someone wants an ad at a bus stop: the printed poster in a shelter's lit frame, or
the same design on a digital shelter screen. It makes the file a transit printer accepts, a copy
for digital screens, and a picture of the design in place in a shelter. That picture is half
the product: it gets the idea approved, and people post it.

Work on your own as far as you can: ask only for what you can't find, then go. A shelter panel
is read twice. Drivers and people across the street give it a glance. The person waiting stands
beside it for minutes, a few feet away. So it carries a headline big enough for the glance, and
one action for the wait: an offer, its terms, a QR code. Where this says "maybe" or "usually",
use your judgment.

Three things make it work: one idea and one action; type, logo and code sized in real inches
for the distance; and measured files, with the design placed into the street picture by code
so its type is the real type, not a model's redrawing.

This needs a shell with Chrome and Python with Pillow. The print steps (CMYK, the QR code) come
from the `flyers-and-posters` playbook: read it with `playbook_get`. Only what differs for a
shelter is spelled out here.

A roadside billboard is made with `billboard-ads`. For a campaign that runs both, read that
playbook with `playbook_get` and make the board first: its seven-word line is the hard one.
Then reuse its idea, line and picture here. For a job that is only digital screens, read
`digital-screen-ads`. If either is missing, carry on with this one.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once, and go with the defaults if nobody answers. **Is space booked?** If so, ask for the
  panel's spec sheet: shelter sizes differ from city to city, and the sheet overrules every
  number here. **Printed or digital?** Default: both. **Where should the QR code lead?**
  Default: the brand's home page, or the offer's own page when there is an offer.
- Defaults: one idea in three versions that differ in the line. Each version as a
  47.5 x 68.5 in panel with a CMYK print file, a vector PDF, a 1080 x 1920 digital copy and a
  preview. For the set: one overview image and one mockup in a bus shelter.
- Agree a spending cap. Quote before you spend: every `run` call takes `estimate: true`. If the picture already exists, the job pays only for its street scenes, and the QR code and its checks.
- Pass `playbook: "bus-shelter-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: what is done, the run ids, what was spent.

## The specs

Read from the trade association's shelter page and print production cheat sheet (the Out of
Home Advertising Association of America, oaaa.org) and from a transit agency's shelter media
kit. There is no single standard, so before a real run get the panel's own spec sheet from the
media owner.

| Where it is from | Sheet | Kept for words |
|---|---|---|
| The cheat sheet and the transit agency | 47.5 x 68.5 in | 44 x 65 in |
| The association's shelter page | 48 x 69 in | 46 x 67 in, the part that shows |
| One city's sheet | 48 x 70 in | 42.5 x 65.5 in |

- **The default file** is the first row at half size: 23.75 x 34.25 in at 300 ppi, 7125 x 10275
  pixels. One real inch is half an inch in the file, or 150 pixels. It is seen from a few
  feet, so pictures want 80 to 100 of their own pixels to the real inch.
- **No extra bleed.** The frame covers the sheet's edges, about an inch on each side, so build
  to the sheet's size and run the background to all four edges. Until you have the panel's own
  sheet, keep every word, the logo and the QR code 2.75 real inches from the sides and 2.25
  from the top and bottom.
- **Backlit.** Most shelter frames are glass-fronted and lit from behind. The printer handles
  that from your one file: backlit paper or film, laminated, in one piece, and for big runs
  printed on the back as well so the light comes through evenly. If colour matters, ask for a
  proof on the real material.
- **File type.** A press-ready CMYK PDF at exactly the sheet's size. Fonts outlined or
  flattened. No crop marks unless the sheet asks.
- **Small print.** On a panel read at eye level, legal text can be as small as 1 real inch
  tall.
- **Digital shelters.** RGB, a JPG or PNG, 1080 x 1920 pixels. That shape is taller than the
  printed sheet, so it is its own render, not a resize.
- **Dates and copies.** Panels are usually posted for four weeks at a time, and files are due
  10 working days to two weeks before. Printers add spare copies, 10 to 20 percent for each
  four weeks. Tell the person.

## 1. Research the brand

- **The site.** Write down what they sell, every claim with its qualifiers exactly as written,
  and today's offers with their terms word for word. This list is the only source of facts for
  your copy. If the site refuses a plain fetch, load it in headless Chrome and read the page it
  renders.
- **Fonts, logo, colours, product photos.** Take the real ones: the font files behind the
  headlines, the full wordmark as an SVG, clean photos of the exact product, uploaded with
  `asset_upload`. Fonts served by the brand's site are licensed to that site: say so on delivery.
- **Check the colours for print** before you design: convert each to CMYK and back, as in
  `flyers-and-posters`. Bright blues, greens and oranges print duller than on a screen. If the
  main colour moves a lot, carry the design on white, black and dark tones, keep the bright
  colour inside the photograph, and tell the person.
- **What the brand already says.** Find it with `meta/ad-library/advertisers`, then list its ads
  with `meta/ad-library/search` and the `advertiser_id`. A search by name alone returns other
  advertisers. One lookup is enough. There is no lookup for outdoor ads: use the layouts in
  step 4.

## 2. Write the panel

Before any picture is generated.

**One idea.** What the brand sells and one reason to want it, as a picture and a line that need
each other.

**The headline.**

- **Seven words or fewer.** It has to work for the driver's glance, and the same line can then
  run on a roadside board. A number counts as a word. The action below is not counted.
- **The stranger test.** Headline, picture and logo together must say what kind of thing is
  sold. If they don't, add two or three words beside the logo that name it.
- **Break the rows yourself, and keep them short.** Two to four rows, about 15 characters each
  at a readable size. If a line needs longer rows, rewrite it. Don't shrink it.
- **True with no footnote.** A claim that needs a qualifier or small print does not go in the
  headline. It goes in the action, with its terms.

**Three versions** differ in the headline and in nothing else. Usually: one states the claim,
one states the result for the customer, one talks to the person waiting. Name them A, B, C.

**The action.** One, the same on all three versions:

- **A QR code,** a short line saying what scanning gets you ("Scan to shop", "Scan for your
  free trial"), and the web address in words for people who won't scan.
- **The link** is a page on the brand's own site, typed exactly, starting with https. Open it
  first. Ask for a campaign link if they have one. Never a link shortener of your own: it can
  expire, and the print can't be changed. Keep the link short: a shorter link makes a code with
  fewer, larger squares.
- **An offer needs its terms on the panel,** exactly as the site words them, under the action.
  In testing a free trial "for new members only" ran this way, and stayed off the headline.
- **The offer must outlast the posting.** Check its end date against the four weeks or more the
  panel will be up. No prices that may change in that time.

Write out the kit and, if anyone is there to look, get a yes before you generate.

## 3. Make the picture

Read each endpoint's schema with `endpoint_get` before its first run.

**An upright sheet.** Put the subject on a seamless plain backdrop: ask for "a seamless plain
studio backdrop in" a named hex colour, "the same flat colour to every edge". The panel then
continues the backdrop upward in flat colour. Take that colour from the picture's own edge:
it never comes back as the exact hex.

- **One subject, large, with a clear outline.** Ask for it whole, with air round it, near 4:5.
  The bottom of the picture may end up behind the action: ask for the face or the product in
  the upper 60 percent of the frame.
- **Pick the backdrop for contrast twice:** against the subject, and against the type that will
  sit on it. Mid tones fail both.
- **Pixels.** This is the demanding part: 3,800 pixels across the sheet's full width for 80 to
  the real inch. "4K" is not one size. At 4:5, `google/nano-banana-3` returns 3,634 x 4,544
  and `openai/gpt-image-2.6/sunburst` 2,560 x 3,216. A picture that spans less than the full
  width needs fewer: in testing a person 38 inches wide came to 98 pixels to the inch. To get
  more, give the finished picture to `google/nano-banana-3` at 4K and ask for "the same
  photograph, larger and sharper, nothing changed". In testing with the model before it that
  reached 78 to the inch, but smoothed a knit texture and shifted the backdrop's colour a
  little: compare the two at full size. Report the picture's real pixels to the inch. Never round up.

**Which model makes what** (the short version; `meta-static-ads` has the craft):

- **Products:** `openai/gpt-image-2.6/sunburst` with two to four real product photos as
  references, the product drawn into the scene at a stated real size. Never pasted on.
- **People:** make the person with `higgsfield/soul-v2` (four takes, pick one, a specific styled
  outfit), then pose and place them with `google/nano-banana-3`. The first model adds small
  logos to sportswear: tell the second "completely plain, no logo, no lettering".
- **Software and services:** the person getting the result, or one big real screen.

Look at every picture at full size, because people stand next to this one: hands, skin, the
product against its photos, things held the way a person holds them. Fix one fault with an
edit that names it and ends "keep everything else exactly the same". Allow two retakes; then
simplify.

## 4. Lay out

One HTML page per version. Type is text in the brand's font files and the logo is its SVG. An
image model draws neither. Write every size in real inches and let one CSS variable turn a real
inch into a page length: half an inch for the print page, 1080/47.5 of a pixel for the digital
copy. The digital page is taller, so give the picture the extra height.

**The panel** (page 23.75 x 34.25 in):

- **An upright poster:** the headline at the top, the picture below it, the logo and the action
  at the bottom.
- **Headline capitals 3.5 to 6 real inches tall,** so it also reads from a passing car. A
  capital is about 0.7 of the font size, but fonts differ: render an "H" and measure.
- **The action line** 1.5 real inches or more, the web address a little smaller, the logo about
  3.5 inches tall.
- **With no terms,** logo and action sit on the backdrop itself: the logo bottom left, the code
  bottom right with its line beside it.
- **With terms,** put logo, action, code and terms on one solid band across the bottom, about a
  quarter of the height: logo and code at the top of the band, the action line and address
  under the logo, the terms last across the full width in capitals 1 real inch tall.
- **The QR code** comes from `hypesonic/qr-code`, never from an image model. Follow step 4 of `flyers-and-posters`: the link as `content`, `error_correction: "Q"`, and the SVG it returns placed as it comes, black on a white panel with its white margin four squares wide. One run; if it fails twice, use the local library that step names. People scan from 3 to 6 feet: make it 4 to 5 real inches across, not counting the margin, and keep it out of the bottom few inches, which sit near the ground.
- **Contrast.** Work out the contrast ratio between the type and what is behind it (the web's
  accessibility formula) and aim for 7 to 1 or more. Type goes on flat colour, never on a busy
  part of a photograph.

**Sizing and measuring:**

- Set the headline size once, to fit the longest row of the three versions. Stop rows from
  wrapping on their own. A character count is only a guess: wide display fonts run a fifth wider.
- **Have the page measure itself.** A few lines of script read the box of each text block, the
  logo and the code, turn them into real inches, and report any that cross the safe margins or
  overlap. In testing it caught a row running off a panel and an address sitting on top of the
  terms. A small preview hid both.
- An SVG logo with no viewBox does not scale: in testing one rendered at favicon size. Add a
  viewBox from its width and height.
- A model's "flat" backdrop is a little darker toward its corners. Fade the picture's cut edges
  into the flat colour over a tenth of its width or more, and look for a faint box at full size.
- Look at every page again after every change.

## 5. Make the files

The commands are in step 5 of `flyers-and-posters`. For each version:

1. **The vector PDF:** a page-size rule of the file's size (23.75 x 34.25 in), printed to PDF
   by headless Chrome.
2. **The 300 ppi picture of the page,** with `pdftoppm -r 300 -singlefile`, at exactly
   7125 x 10275 pixels. That is 73 million pixels: leave off the PNG option and take the plain
   PPM file, which Pillow opens. In testing that took 20 seconds a page instead of four minutes.
3. **The CMYK print file:** that picture converted from sRGB with a CMYK profile (Pillow's
   ImageCms, with its pixel limit lifted) and saved as a one-page PDF at 300 ppi: one flat
   picture, a general profile, 16 to 35 MB in testing. For live type, send the vector PDF.
4. **The digital copy:** a Chrome screenshot of the 1080 x 1920 page at a scale factor of 1,
   saved as an RGB JPG at quality 95 with colour subsampling off.
5. **The preview:** the 300 ppi picture at 1,400 pixels wide.

Build each background as one image with Pillow: the flat colour, then the picture resized with
a Lanczos filter, its cut edges faded in.

## 6. Build the mockup

One picture: one version in a bus shelter. Usually the strongest line.

**Make the street with a blank in it.** Draw a template by code: a grey 4:5 frame with one flat
pure magenta rectangle (#FF00FF, a colour no street has) in the artwork's shape, half the
frame's height. Give it to `google/nano-banana-3` at 2K as image 1: "Turn image 1 into a
real photograph. The magenta rectangle is the poster panel of a bus stop shelter: keep it flat
pure magenta with straight sharp edges, nothing drawn on it, nothing overlapping it. Build the
photograph around it."

- **The scene:** "a glass and steel bus stop shelter on a city pavement, seen straight on from
  the kerb, the upright poster panel in a slim frame at its end", by day or at dusk on wet
  pavement, maybe one person waiting, seen from behind.
- End it: "no other billboards or posters, no signs, no shop names, no logos, no brand names,
  no readable words anywhere".

**Place the artwork by code.** Find the magenta area, fit a straight line to each of its four
sides and take the corners where they cross. Warp the preview to those corners, and keep the
scene's own pixels wherever something stands in front.

- **Fix the blank's shape first.** The model redraws it too narrow, whatever the template and
  the prompt say: shelter panels by 12 to 25 percent in tests, and a stricter prompt did no
  better. Squeezed type shows at once, so never warp the artwork to a wrong shape. Compare the
  blank's width over height with the artwork's. Within 3 percent, place it. Otherwise stretch
  the whole scene sideways, by up to 12 percent: a street hides that. If the blank is still
  too narrow, keep its width, end the artwork higher up at its true shape, and fill the strip
  left below with the frame's own colour. It reads as the panel's plinth. In testing a daytime
  scene needed both, the full stretch and a plinth of 11 percent. If the strip would be more
  than a sixth of the blank, generate again.
- Shrink the artwork to about twice the blank's size before the warp, soften it by half a pixel
  and multiply it by the blank's own shading. Give a lit panel at dusk a faint glow. Take the
  colour out of any magenta left at the edges.
- If the panel came out small, crop the finished picture round it: the panel about half the
  picture's height.

## 7. Check everything

Measure the files with tools. Don't trust the page you built.

- **Page size:** `pdfinfo` gives points; divide by 72. One page each, 23.75 x 34.25 in.
- **Pixels and colour:** `pdfimages -list` on each print file shows one image, 7125 x 10275,
  "cmyk", 300 ppi. The digital files are exactly 1080 x 1920, RGB.
- The background runs to all four edges. The page's own measurement reports nothing past the
  safe margins and no overlaps. Letter heights are in the ranges of step 4.
- **The QR code** reads back as the exact link from the print file itself. `hypesonic/qr-read`
  does this, as in step 6 of `flyers-and-posters`: it takes a picture, not a PDF, so turn the
  print file into a JPG (`pdftoppm -r 300 -jpeg -jpegopt quality=90 -singlefile`), upload it and
  compare the `text` it returns. The page is 73 megapixels, inside the reader's limit of 80; if
  the JPG is over its 40 MB, render at 150 ppi. Then read the same file shrunk to what a phone
  sees at 6 feet (about 40 pixels to the real inch) and blurred a little: one version is enough.
- **The glance.** Put the three previews side by side at about 220 pixels wide each. Can you
  read each headline and name the brand?
- **The wait.** At full size, read the action and the terms against the site, word for word.
  The offer is live today and for the whole posting. Every other claim is on the site and
  true with no small print. Every word spelled right. The real logo and fonts.
- The three versions differ in the headline and in nothing else.

Then have `google/gemini-4-argon` look once at that small sheet, one full preview and the
mockup, as a person waiting at the stop: what does it say, who is it from, what would scanning
get me, is any word wrong, does anything look odd or pasted on? Treat what it says as a lead,
not a verdict. If the run fails, try once more later, then do the look yourself and say so.

## 8. Deliver

- **For each version:** the CMYK print file, the vector PDF, the digital JPG and the preview,
  named like `acme_a-claim_shelter-47x68_print_cmyk.pdf`. A folder and a zip.
- **One overview image** and **the mockup**, uploaded with `asset_upload` so there are links to
  share. Say the street is a generated scene, not a photograph of a real site.
- **A table:** every file with its page size, pixels, colour mode and weight as measured, the
  real height of the headline, action and terms, what each version tries, the link in the code.
- **For the media owner:** "built at half size, 300 ppi, background to the edge, no crop
  marks". Ask for the panel's own spec sheet, whether the frame is backlit and how many copies
  they need, and offer to refit the files.
- **Honest notes:** any brand colour that shifts in CMYK, the picture's real pixels to the inch,
  the general CMYK profile, fonts licensed only to the brand's site, the offer's end date,
  claims to confirm.
- **What it cost,** from `spend_get` with the job's budget tag. Offer a second idea, the
  roadside board with `billboard-ads`, or the same idea as feed ads with `meta-static-ads`.

## Watch out for

- A second message, or a second action.
- An offer without its terms, or with terms reworded from the site's.
- An image model drawing the headline, the logo or the QR code, in the artwork or the mockup.
- A QR code near the ground, or leading to a link that may expire.
- Another brand's name, logo, shopfront or product in the picture or the street.
- Invented statistics, reviews, prices, awards or customers. Real people's faces.
- Alcohol, gambling, health, finance and political ads have their own rules outdoors, and
  transit agencies add their own. Tell the person to ask the media owner.
