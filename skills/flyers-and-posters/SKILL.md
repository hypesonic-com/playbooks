---
name: flyers-and-posters
description: "Make a print-ready flyer or poster for an offer or an event from a brand's website (an AI flyer generator and poster maker for a small business or a marketer): Letter, A4, 11x17, 18x24 or 24x36, with headline, offer, when and where, and a QR code that scans. PDF with bleed, CMYK, 300 dpi. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Flyers and posters"
  tags: "flyer, poster, print, print-ready, qr-code, event, small-business, static"
  homepage: "https://www.hypesonic.com/playbooks/flyers-and-posters"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Flyers and posters

Use this when someone wants a flyer or a poster on paper: a sheet handed out, pinned to a notice
board, taped in a shop window or framed on a wall. It makes the files a print shop accepts, and a
plain version for an office printer. It is the first print playbook, so the print steps here
(bleed, 300 dpi, CMYK, the QR code) are the ones the other print playbooks point back to.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the sheet
where it will hang, among other sheets, read by someone walking past. It answers five questions, in
this order of size: what is it, who is it for, when, where, and what do I do next.

Everything below is how strong sets were made. Treat it as what usually works, not as a script:
where it says "maybe" or "usually", use your judgment for this brand.

Three things make a flyer look like a designer made it and print the way it looked:

- **One picture, one headline, then the details.** A flyer is not a brochure. The offer or the
  event is the biggest thing on the sheet. Everything else gets smaller in the order above.
- **Type is typeset, not generated.** Every word is set in HTML in the brand's own font files and
  printed to a PDF by a browser, so it stays sharp at any print size. The QR code is made by
  `hypesonic/qr-code`. An image model never draws either: a drawn code does not scan.
- **Every file is measured.** The page size in inches, the bleed, the pixels, the colour mode and
  the QR code are each checked with a tool on the finished file. Paper can't be fixed after a print
  run.

This playbook needs a shell with a browser (Chrome) and Python with Pillow. Without them, stop
after the picture is made and hand over the picture, the copy and the link for the QR code.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once, in one message, and go with the defaults if nobody answers:
  - **What is it for?** An offer, or an event. Default: the main offer on the site today.
  - **Who prints it?** A print shop or an online printer needs bleed and CMYK. An office printer
    needs neither. Default: make both, they come from the same page.
  - **What size?** Default: Letter, 8.5 by 11 inches, upright. A4 for a brand outside North
    America.
  - **Where should the QR code lead?** Default: the page on the brand's own site that the flyer is
    about. Say which link you used.
- **An event needs a real date, time and place**, from the site or from the person. Never invent
  one, and never guess a year. If there is none, make an offer flyer and say that you did.
- Defaults when nobody says otherwise: one design in three versions that differ in one thing. For
  each version: a print file with bleed, a file for an office printer and a screen preview. For the
  set: one overview image and one mockup in place.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`.
- Pass `playbook: "flyers-and-posters"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

These numbers were read from the file-preparation pages of three large online printers and the
print services of two retail chains. They agree closely, but each printer has its own
template. Before a real print run, read the "file preparation", "file setup" or "design
guidelines" page of the printer the person will use, and the template for the exact product.

**For a print shop or an online printer:**

- **Bleed:** 0.125 inch on every side (3 mm for A sizes). The file is the finished size plus 0.25
  inch each way. The printer cuts the bleed off, so the background and the picture must run to the
  very edge of the file, or a white sliver shows after cutting.
- **Safe area:** keep every word, the logo and the QR code at least 0.25 inch inside the cut line.
  That is 0.375 inch from the edge of the file. Cutting can shift by a millimetre or so. For a
  poster, usually 0.5 inch: tape, pins and frames cover the edge.
- **Resolution:** 300 dpi at the finished size (one printer asks for 350). For large posters and
  signs seen from a distance, printers accept 150 dpi.
- **Colour:** CMYK. Most printers also take RGB and convert it themselves, and say the colours may
  shift.
- **File type:** PDF is preferred everywhere. JPG and PNG are also accepted. Upload limits run
  from 75 MB to 150 MB a file.
- **Fonts:** embedded in the PDF, or the text flattened into the picture. A font the printer
  doesn't have gets swapped.
- **Crop marks:** not needed when the file is exactly the finished size plus bleed, which is what
  online printers ask for. If a local shop wants marks, they go outside the artwork.
- **Black:** small black text prints sharpest in black ink alone. Large black areas look deeper as
  "rich black", about C60 M40 Y40 K100 on coated paper. See step 5 for what your file contains.
- **Thin borders near the edge:** avoid them. A small cutting shift makes them look uneven.

**Sizes.** The pixel sizes are the whole file, bleed included, at 300 dpi.

| Name | Finished size | File with bleed | Pixels at 300 dpi |
|---|---|---|---|
| Letter (the default flyer) | 8.5 x 11 in | 8.75 x 11.25 in | 2625 x 3375 |
| A4 | 210 x 297 mm | 216 x 303 mm | 2551 x 3579 |
| Tabloid | 11 x 17 in | 11.25 x 17.25 in | 3375 x 5175 |
| Small poster | 18 x 24 in | 18.25 x 24.25 in | 5475 x 7275 |
| Poster | 24 x 36 in | 24.25 x 36.25 in | 7275 x 10875 |

**For an office printer:** none of the above. It needs a Letter or A4 PDF, in RGB, with a white
margin of at least 0.25 inch, because most office printers can't print to the edge of the sheet.
Step 5 makes this file from the same page.

## 1. Research the brand

- **The site.** Read the home page and the pages about the offer or the event. Write down the
  offer in the site's exact words with every qualifier, any date it ends, the terms in the small
  print, and where it applies. This list is the only source of facts for your copy. If two pages
  word the offer differently, use the page the QR code will open. If the site refuses a plain
  fetch, load it in a headless browser and read the page it renders.
- **Fonts.** Find the brand's real font files: the ones the person sent, or the files behind the
  site's font rules. A site often declares more fonts than it uses, so check which one the
  headlines use and which one the body text uses. Never use a look-alike without saying so. Fonts
  served by the brand's site are licensed to that site: say so when you deliver.
- **Logo.** Take the real logo file, as a vector (SVG) if there is one, so it prints sharp at any
  size. Use the full wordmark. Check that a small mark or icon is not a real person's face before
  you use it.
- **Colours.** Take the real ones, then run each through the colour check in step 5 before you
  design with it. Bright blues, greens and oranges can't be printed as they look on a screen. If
  the brand's main colour is one of them, plan for it: carry the design on white, black, dark
  tones and the photograph, keep the bright colour for one small accent, and tell the person.
- **Product photos.** Take the real ones and upload them with `asset_upload`. Check each photo is
  of the product the offer covers: file names for different models look alike.
- **What already works for the brand.** `meta/ad-library/search` lists public Facebook and
  Instagram ads by words: search the brand's name and one word about the product, because a long
  query finds nothing. `google/ad-library/search` takes the website as `domain`. Note which
  offers and lines repeat: a flyer should say the same thing.
- **References.** Keep two or three posters or poster-like ads worth learning from, the brand's
  own or another brand's. For each, note the one thing to take: how big the headline is against
  the picture, where the details sit, how the code is handled. A reference is for its structure.
  Its product, logo, people and words stay behind. If a few lookups turn up nothing, go on.

## 2. Write the flyer

Do this before any picture is generated.

**The five questions, in order of size.** Largest first:

1. **What is it?** The headline: the offer, or the event's name. A stranger should get it in two
   seconds. "14 days of classes, free" is a headline. "Find your flow" is not.
2. **Who is it for?** Usually the picture answers this, with one supporting line. If the offer is
   only for some people ("new members"), say so beside the action, not only in the small print.
3. **When?** An event: the date and the time, with the day of the week. An offer: a date from the
   site, such as when it ends or the last day to order, only if the site gives one.
4. **Where?** An event: the place and the street address. An offer: the website, or the shop.
5. **What do I do next?** One action: scan the code, visit the page, bring this flyer in. The QR
   code, a short line beside it that says what scanning gets you, and the web address in words for
   people who won't scan.

Then the logo, and the offer's terms in small print, exactly as the site words them.

**Reading distance sets the type.** Design at the real size, in inches and points.

- **A flyer** is read at arm's length. On Letter: the headline usually 45 to 90 points, the
  details 14 to 24, small print no smaller than 7.
- **A poster** is read from across a room. The headline has to work from 10 feet or more. A rule
  of thumb: a letter is readable from about 10 feet for every inch of its height. On 24 by 36:
  the headline 200 points or more, the details 40 to 90, small print 20 or more.
- A poster is not a flyer scaled up to fill the paper. Use the room for a bigger picture and a
  bigger headline, not for more words.

**The picture.** One picture that says what kind of thing this is.

- A physical product: the product, or a person or animal with the product.
- A service or an app: the person getting the result, or the real screen made from real
  screenshots. Read `meta-static-ads` with `playbook_get` for how to make those look real.
- An event: what people will see or do there. Never a made-up venue passed off as the real one.

**Three versions.** They differ in one thing only, so the person can pick or test:

- Usually the headline: one that states the offer, one that states the benefit, one that speaks
  to the reader's situation. The picture, the layout and the details stay the same.
- Or the picture: the same headline over three different pictures.
- Name them A, B and C and write down what each one tries.
- The offer and its terms are the same in all three. One claim is one claim everywhere.

**Copy.** Clear beats clever.

- Could a stranger say what is offered, and by whom, after two seconds? If the line only works
  once you know the brand, add the missing noun.
- Write each headline as two lines and choose the break yourself. Display fonts are wide: on
  Letter at 50 points, a line holds about 20 characters. Never leave one word alone on a last
  line.
- Concrete over abstract. Use the customer's words. Avoid unlock, elevate, seamless, effortless.
- Keep the whole sheet under about 60 words, small print aside. No em dashes.
- No invented deadlines. "Ends Sunday" is a fact, and it has to be on the site.

Write out the kit: three headlines, the supporting line, when, where, the action line, the link,
the small print, the picture in a line, the colours. If anyone is there to look, show it and get a
yes before you generate.

## 3. Make the picture

Read each endpoint's schema with `endpoint_get` before its first run.

**Work out how many pixels the picture needs before you ask for it.** Pixels needed equal the
printed inches times the dpi. "4K" is not one size: it depends on the model and the shape, so
measure what comes back. Measured in tests:

| Made with | Long side in pixels | 300 dpi up to | 200 dpi up to | 150 dpi up to |
|---|---|---|---|---|
| `openai/gpt-image-2.6/sunburst` at 4K | 2,880 (square) to 3,216 (4:5) | 10.7 in | 16 in | 21 in |
| `google/nano-banana-3` at 4K | 4,096 (square) to 4,544 (5:4) | 15 in | 23 in | 30 in |

- **Letter and A4:** a picture that fills the sheet prints 11.25 inches on its long side. Ask for
  4K. A 2K picture (about 2,300 pixels on its long side) holds 300 dpi only up to 7.5 inches.
- **Tabloid:** a 4K picture fills the sheet at 190 to 270 dpi. **18 x 24:** at 130 to 190 dpi, so
  use the model that returns more pixels.
- **24 x 36:** a picture across the full width needs 3,638 pixels to hold 150 dpi. Keep the
  picture to part of the layout, such as a square across the top, and let flat colour and type
  fill the rest. Fill the whole sheet with one picture only when the poster will be seen from six
  feet or more, and say on delivery what dpi the picture prints at.
- **To get more pixels:** give the finished picture to `google/nano-banana-3` at 4K and ask for
  "the same photograph, larger and sharper, nothing changed". In a test with the model before it,
  a 2,880 pixel square came back 4,096 pixels with the product intact. It redraws fine detail, so
  compare it with the original at full size, and don't use it on a label with small print.
- Never claim 300 dpi for a picture that was enlarged to get there. The file is 300 dpi; the
  picture inside it is whatever its own pixels give. Report that number.

**Ask for the shape of the space it fills,** and say where the empty area for the type should be.
A picture that bleeds off the sheet loses 0.125 inch on those sides, so keep the subject and
anything that matters well inside.

**Ask for colours that print.** Natural light and real materials survive CMYK. Neon, glowing
screens and electric blue skies do not. Where the picture meets flat colour, ask for a seamless
plain backdrop in the brand colour with its hex code, then take the colour from the picture
itself for the flat area.

**Which model makes what:**

- **People:** make the person with `higgsfield/soul-v2` (ask for four takes and pick one, in a
  specific styled outfit), then pose and place them with `google/nano-banana-3`.
- **Products:** give the real product photos as references and have the product drawn into the
  scene at its real size, in the scene's light. `openai/gpt-image-2.6/sunburst` when the label has
  fine detail or small text. Never paste a product photo onto a scene.
- **Screens:** `openai/gpt-image-2.6/sunburst`, with the real screenshots as references.
- Real objects, not invented ones: name the exact thing ("an iPhone 17 Pro"), nothing is blank,
  labels carry believable print. Never another brand's product or logo.
- For the full craft, read `meta-static-ads` with `playbook_get`.

**Look at every picture before you use it,** at the size it will print. Hands, eyes and teeth.
Garbled text. A product that is not quite the real one. Equipment used the wrong way: someone who
does the sport will notice a strap held wrongly. Fix one fault with an edit that names it and ends
"keep everything else exactly the same". Allow two retakes; then simplify the picture.

## 4. Make the QR code

- **Make it with `hypesonic/qr-code`.** Pass the link as `content` and `error_correction: "Q"`, the level the endpoint advises for print, and leave the rest at its defaults. A run returns an SVG asset and a PNG asset: save the SVG beside the page, where it stays sharp at any size. In `data`, `modules` is the number of squares across, and `min_print_width_mm` is the smallest width for the whole image, margin included, at which one square still prints 0.4 mm wide.
- **The link.** The page on the brand's own site that the flyer is about, typed exactly, starting
  with https. Open it first and check it loads. Ask the person for the link if they have a
  campaign page or a tracking link, and say which link you used. Never a link shortener of your
  own choosing: it can expire, and the print can't be changed.
- **Keep the link short.** A longer link makes a denser code that has to print larger. At level Q
  a link of up to 20 characters makes a code 25 squares across; up to 32 characters, 29 squares;
  up to 46, 33; up to 60, 37. Go by the `modules` the run returns.
- **Black on white, with a white margin.** Dark squares on a white panel, never the reverse: the
  endpoint refuses light on dark, and colours too close to scan. The SVG carries a white margin
  four squares wide on every side, which is what the QR standard asks: keep it empty. No logo
  in the middle. Place the SVG as it comes, never stretched or recoloured.
- **Size on the sheet.** What decides whether a phone can read it is the size of one square
  against the distance. In tests a code read reliably once one square was about a thousandth of
  the distance. Allow one and a half to two times that:
  - A flyer, scanned from two feet: at least 1 inch across the squares, not counting the white
    margin. 1.25 inches when the code is 33 squares or more.
  - A poster, scanned from six feet: 3 to 4 inches. From ten feet: 5 to 7 inches. People usually
    step closer, but don't count on it.
  - With its margin, the SVG on the page is the code's size times (`modules` + 8) over
    `modules`. Never give it less than `min_print_width_mm`, the floor for a code read in the
    hand.
- **Say what it does.** Put a short line beside it ("Scan to start your free trial") and the web
  address in words under it. If the link is long, write the home address instead.
- **If the endpoint fails twice,** make the SVG in a shell with the Python `qrcode` library at
  the same settings (error correction Q, a border of 4), and say that you did.

## 5. Lay out and render

Build one HTML page for each version, at the size of the file with bleed, in inches and points.

```
@page { size: 8.75in 11.25in; margin: 0 }          /* finished size plus 0.25in each way */
html, body { width: 8.75in; height: 11.25in; margin: 0 }
body { position: relative; overflow: hidden;
       -webkit-print-color-adjust: exact; print-color-adjust: exact }
.bleed { position: absolute; inset: 0 }             /* background and picture: to the file edge */
.safe  { position: absolute; inset: 0.375in }       /* every word, the logo and the QR code */
```

- The background colour and the picture fill `.bleed`. Everything a person reads sits in `.safe`.
- Load the brand's font files with font-face rules. Size type in points. Place the logo as SVG,
  on a calm part of the picture or on flat colour.
- Place the QR code as its SVG, at the size from step 4.
- Before the page uses a picture, save it as a JPG at quality 95 at the pixel size it prints at
  (its printed inches times 300), resized with a Lanczos filter.
- Keep to plain layout. Blur, drop shadows, masks and blend modes get turned into pictures by the
  browser when it prints, sometimes badly.
- When the picture has to melt into flat colour (a studio backdrop, a dark street), build the
  whole background as one image with Pillow at the file's pixel size: fill it with the colour
  sampled from the picture's own edge, paste the picture, and fade the picture's edge into the
  fill over 100 to 500 pixels. Then the page is one background image and type.
- Set the headline size once, to fit the longest of the three, and use it for all three. Stop
  its lines from wrapping on their own: a headline that slips to a third line pushes the details
  into the bottom band.
- Usual order down a flyer: the picture across the top half or behind everything, the headline,
  the supporting line, then a bottom band with the QR code and the action on one side and the
  logo on the other, when and where beside the action, and the small print last.
- A poster in another shape is a new layout, not this one stretched.

**Make the files, in this order.** Each one is made from the one before, so they can't disagree.

1. **The vector PDF.** Print the page to PDF with headless Chrome:
   `chrome --headless=new --no-pdf-header-footer --print-to-pdf=flyer_vector_rgb.pdf page.html`,
   with a fresh `--user-data-dir` and a time limit. The page-size rule above makes the PDF exactly
   the file size. The type stays as outlines with the fonts embedded, so it is sharp at any size.
   The colours are RGB.
2. **The 300 dpi picture of the page.** `pdftoppm -r 300 -png -singlefile flyer_vector_rgb.pdf
   page_300` turns the PDF into a PNG at exactly the pixel size in the table. Without pdftoppm,
   take a Chrome screenshot of the page with `--force-device-scale-factor=3.125` and a window of
   96 pixels to the inch (840 by 1080 for Letter with bleed): it gives the same pixels. For a
   24 x 36 page use pdftoppm, and allow five minutes.
3. **The CMYK print file.** Convert that PNG with a CMYK colour profile and save it as a PDF:

```
from PIL import Image, ImageCms
Image.MAX_IMAGE_PIXELS = None                      # a 24 x 36 page is 79 million pixels
rgb = Image.open("page_300.png").convert("RGB")
cmyk = ImageCms.profileToProfile(rgb, ImageCms.createProfile("sRGB"), CMYK_PROFILE,
    outputMode="CMYK", renderingIntent=ImageCms.Intent.RELATIVE_COLORIMETRIC,
    flags=ImageCms.Flags.BLACKPOINTCOMPENSATION)
cmyk.save("flyer_print_cmyk.pdf", "PDF", resolution=300, quality=95, subsampling=0)
```

   `CMYK_PROFILE` is the path of a CMYK profile file. A Mac has one at
   `/System/Library/ColorSync/Profiles/Generic CMYK Profile.icc`. Better still is the profile the
   printer names on its file-preparation page, if it offers one to download.
4. **The office-printer file.** The same artwork on a page of the finished size with no bleed:
   scale the artwork to 94 percent with a CSS transform, centre it on white, and print to PDF the
   same way. Leave it in RGB.
5. **The screen preview.** Crop 0.125 inch (38 pixels at 300 dpi) off each side of the PNG from 2
   and save it about 1,650 pixels wide.

**What the CMYK file is, said honestly.** It is one flat picture of the page at 300 dpi. Type in
it is as sharp as 300 dpi allows, which is what printers ask for, and no font can go missing or
be flagged. Black type in it is a four-colour black (about C75 M71 Y65 K80 with the Mac's
profile), not black ink alone. The profile is a general one, not the printer's own. If a printer
asks for live type, or converts colour itself, send the vector PDF from 1 instead.

**Check the colour shift.** Convert each brand colour to CMYK and back to RGB with the same
profile, and compare. Measured with the Mac's general profile: pure blue #0000ff comes back as a
dusty #2d5697, a bright brand blue #0055ff as #3969a5, a bright green #00c853 as #61b76e, a
bright orange #ff6d00 as #e6783e. Reds dull a little. Greys, dark greens, yellows and pastels
hardly move. Put the two swatches side by side in the overview image. If a brand colour moved a
lot, say so on delivery in plain words: "your blue prints duller than on screen; ask the printer
for a proof".

**If you can't convert to CMYK** (no profile, no Pillow with colour management): deliver the
vector PDF with bleed, name it RGB, and say that the printer will convert it and bright colours
will dull. Never name a file CMYK without measuring it.

## 6. Check every file

Measure the finished files with tools. Don't trust the page you built.

- **Page size.** `pdfinfo` gives it in points: divide by 72. It must be the finished size plus
  0.25 inch each way for the print files, and the finished size for the office file. One page.
- **Pixels and colour mode.** `pdfimages -list` on the CMYK file must show one image, the pixel
  size from the table, "cmyk", and 300 in both ppi columns.
- **Fonts.** `pdffonts` on the vector PDF: every font says "yes" under "emb".
- **Bleed.** Look at the outer 38 pixels of the 300 dpi PNG on all four sides. They must carry
  the background or the picture, not white, unless the design is white there.
- **Safe area.** Nothing a person reads is within 0.375 inch of the file's edge.
- **The QR code scans.** `hypesonic/qr-read` finds every QR code in a picture and returns, for each, its `text`, its place and size in pixels, its `modules` and `square_px`, the width of one square. It does not read PDFs, so turn the CMYK print file itself back into a picture: `pdftoppm -r 300 -jpeg -jpegopt quality=90 -singlefile flyer_print_cmyk.pdf qr_check`. Upload the JPG with `asset_upload` and pass it as `image`.
  - `text` must be the exact link, character for character. Anything else, or an empty `codes`
    list, must not go to print.
  - `square_px` times `modules`, over 300, is the code's printed width in inches. Check it
    against step 4.
  - The reader takes up to 40 MB and 80 megapixels. A 24 x 36 page at 300 dpi is 79 megapixels,
    just inside. If a file is over either limit, render it at half size (`-r 150`, where
    `square_px` is half as well), or crop the picture to the part with the code.
  - Then the phone test. Shrink the whole page to what a phone sees from the reading distance
    (about 120 pixels to the inch from two feet, 40 from six feet, 24 from ten), blur it a
    little, lower the contrast, and read that copy the same way. One version is enough when all
    three carry the same code at the same size. Say that this is a test on the file, not on
    paper.
  - If the reader fails twice, decode the same pictures with a QR decoding library in the
    shell, and say so.
- **The picture's real resolution**: its own pixels divided by the inches it prints at.
- Every word is spelled right, and readable at 100 percent on the 300 dpi PNG. No text overlaps
  other text. Look again after every change, however small.
- The five questions are answered, largest first. A stranger can say what is offered in two
  seconds.
- Every claim, date and place is on the brand's site, with its qualifiers and its small print.
- No signs of generation: waxy skin, extra fingers, warped text, invented logos.
- The three versions differ in the one thing they are meant to, and nothing else.

Then have `google/gemini-4-argon` look, in one question, at one full preview and the overview image, as an ordinary passer-by: who is this from, what is offered and to whom, what should I do next, is any word misspelled, does anything in the picture look wrong, do the versions differ in anything but the one thing? Treat what it says as a lead to check, not as a verdict.

## 7. Deliver

- **For each version:** the CMYK print file with bleed, the vector PDF with bleed, the
  office-printer PDF and the screen preview. Name each with the brand, the version and the size,
  such as `acme_a-offer_letter_print_cmyk.pdf`. Hand them over as a folder and a zip.
- **One overview image** of the three versions side by side, with the brand colours as they look
  on screen and as they print, uploaded with `asset_upload` so there is a link to share.
- **A mockup in place,** also uploaded: the flyer on a notice board, in a shop window or on a
  wall.
  - Make the scene with `google/nano-banana-3` at 2K: a straight-on photograph, the camera
    square to the wall, with one blank pure white sheet of the right proportion where the flyer
    goes, pinned or framed, taking about half the picture's height, its edges straight and
    nothing overlapping it. Ask for the wall and every other paper to be any colour but white,
    and for no logos, brand names or readable words.
  - Place the real preview onto the blank sheet with code: find the corners of the white area,
    warp the preview to them, multiply it by the scene's own light so shadows stay, and keep the
    scene's coloured pixels (pins, tape). The type and the QR code in the mockup are then the
    real ones, not a model's redrawing.
- **A table:** every file with its page size in inches, its pixel size, its colour mode and its
  weight, as measured.
- **What each version tries,** in a line each.
- **Which link the QR code opens,** and that it was decoded from the print file.
- **What to tell the printer:** the finished size, "full bleed, 0.125 inch, no crop marks", and
  the paper if the person has a wish. Suggest a printed proof before a large run.
- **Honest notes:** any brand colour that shifts in CMYK, the picture's real resolution if it is
  under 300 dpi, that the CMYK profile is a general one, any font licensed only to the brand's
  site, and every claim the brand should confirm.
- **What it cost,** from `spend_get` with the job's budget tag.
- Offer more: the other sizes, a poster, a second design.

## Watch out for

- Never let an image model draw the QR code, the headline, the logo or the small print.
- Never invent an event, a date, an address, a price or a deadline.
- Never call a file CMYK, 300 dpi or print-ready without measuring it.
- A poster is a new layout at its own size, not a flyer enlarged.
- No invented statistics, reviews, press quotes, awards, customers or partnerships.
- No real people's faces, in the picture or in a logo mark.
- Health, finance, alcohol and other regulated products need the brand's own wording and any
  required small print, readable at print size.
- Nothing that belongs to another brand in the picture or in the mockup.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
