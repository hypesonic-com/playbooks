---
name: shop-window-posters
description: "Make a print-ready poster for a shop window or storefront from a brand's website: a sale, an offer or news in very few, very large words, readable from across the street through glass. 24x36, 18x24 or A1, three versions of the line, CMYK PDF with bleed, and a mockup in a shop window. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Shop window posters"
  tags: "poster, shop-window, storefront, retail, sale, print, print-ready, window-cling"
  homepage: "https://www.hypesonic.com/playbooks/shop-window-posters"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Shop window posters

Use this when someone wants a poster for a shop window: a sale, an offer, an opening or a new
arrival, hung inside the glass and read from the street. For a sheet read at arm's length (a
flyer, a notice board, a poster indoors), use `flyers-and-posters`. Read any playbook named here
with `playbook_get`.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the poster
where it will hang. The reader is on the far pavement, forty feet away or more, behind a sheet
of glass that shows the sky and the street. They are not looking for it, and give it a second.

What follows is what usually works, not a script: where it says "maybe" or "usually", use your
judgment for this brand. Three things make a window poster work:

- **Distance sets the type.** How far away the reader stands gives a letter height, and the
  letter height gives the number of characters that fit on a line. On a poster 24 inches wide
  that is about seven. The headline is written to that budget, not shrunk to fit.
- **The glass is part of the design.** A reflection lays a veil of light over the poster. Dark
  areas turn into a mirror; thin strokes and soft colours vanish. A light ground, heavy dark
  letters and one plain picture come through.
- **It is print.** Every word is typeset in HTML in the brand's own font files and printed to a
  PDF by a browser. Every file is measured. An image model never draws the words.

This playbook needs a shell with Chrome and Python with Pillow.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once, in one message, and go with the defaults if nobody answers:
  - **How far away is the reader?** Default: 40 feet, across an ordinary two-lane street. A
    pedestrian lane or a mall walkway is nearer 20; a street with parking on both sides, 60.
  - **What is it about?** One offer or one piece of news that is true inside the shop.
  - **Whose window?** The brand's own shop, or a shop that stocks the brand.
  - **Paper or cling, and what size?** Default: paper, 24 by 36 inches, upright. A1 outside North
    America.
  - **What does the shop have to say?** An end date, exclusions, an age limit, a licence line.
- Defaults: one poster in three versions that differ in the line, each as a CMYK print file with
  bleed, a vector PDF and a preview, plus one overview image and a mockup in a shop window.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
  Pass `playbook: "shop-window-posters"` on every `run` call, an `idempotency_key` on paid ones
  and one `budget_tag` for the job, so `spend_get` reports it alone.

## The specs

These were read on the poster and window-cling pages of four large printers and print counters.
Before a real order, read the product page and the "file setup" or "artwork guidelines" page of
the printer the person will use: each has its own template.

| Name | Finished size | File with bleed | Pixels at 300 dpi |
|---|---|---|---|
| Small poster | 18 x 24 in | 18.25 x 24.25 in | 5475 x 7275 |
| Poster (the default) | 24 x 36 in | 24.25 x 36.25 in | 7275 x 10875 |
| A1 | 594 x 841 mm | 600 x 847 mm | 7087 x 10004 |

- **Bleed:** 0.125 inch on every side, 3 mm for A1. The ground runs to the edge of the file. A
  copy counter may print with no bleed at all: ask, and send what it wants.
- **Safe area:** every word, the logo and any code at least 0.75 inch inside the cut line. Tape,
  hooks and the window frame cover the edges.
- **Resolution and colour:** a CMYK PDF at 300 dpi (printers accept 150 at this size). The
  picture inside it needs only 100 dpi or more: nobody sees it from closer than the pavement.
- **Paper** hangs inside the glass, facing out. Ask for matte paper or a matte laminate: the
  glass already shines. Paper is for a few weeks, and in direct sun it fades and curls.
- **A window cling** is printed vinyl that holds by static and can be used again, so it suits
  a message that returns each season. Order white film (colours on clear film are see-through)
  and the kind that mounts inside the glass and reads from outside, sold as "inside glass" or
  "apply behind window". Some printers want the artwork mirrored for that: read their page.
- **Many towns limit window signs.** Sign codes read while writing this let signs cover 10 to 25
  percent of a window, some for 30 days at most. Landlords add their own rules. Tell the person.

## 1. Research the brand

- **The site.** Write down the offer in the site's exact words with every qualifier, any end
  date, the small print, and what the brand sells in three words. This list is the only source
  of facts for your copy. If the site refuses a plain fetch, load it in a headless browser.
- **Does the offer hold in the shop?** Look in the terms for "in store" or "retail locations",
  and for a store page. Free shipping, a code at checkout or a gift with a first online order
  are not window offers. If no offer is true in a shop, make the poster about the product and
  say so.
- **Fonts, logo, colours, product photos.** Take the real ones: the heaviest weight of the
  brand's font that is still in character, the logo as a vector, the colours as hex codes. Check
  each product photo is a product the offer covers, then upload it with `asset_upload`. Fonts
  served by the brand's site are licensed to that site: say so on delivery.
- **What the brand already says.** `meta/ad-library/search` lists public ads by words: search
  the brand's name and one word about the product, and note the short lines that repeat.

## 2. Turn the distance into type

Do this before you write a word. It tells you how many characters you have.

**The rule.** A capital letter 1 inch tall reads comfortably from 10 feet. That is the sign
trade's rule of thumb. Road signs are designed to 30 feet for each inch, for a driver who is
looking for the sign. Through glass, for someone who is not looking, aim for 10 feet for each
inch in the headline, accept 20 at the least, and count on nothing past 30.

So a headline for a 40 foot street wants capitals 4 inches tall, and never less than 2. In most
fonts a capital is about 0.7 of the point size: a 1 inch capital is about 100 points, a 4 inch
one about 400.

**From letter height to characters.** A line of n characters, spaces included, across a safe
width of W inches can have capitals about 1.3 x W / n inches tall. In all capitals, which are
wider, about 1.1 x W / n. On the default poster W is 22.5:

| Longest line | Capitals on 18 x 24 | On 24 x 36 or A1 | At a glance from |
|---|---|---|---|
| 5 characters | 4.3 in | 5.8 in | 43 or 58 feet |
| 7 characters | 3.1 in | 4.2 in | 31 or 42 feet |
| 10 characters | 2.1 in | 2.9 in | 21 or 29 feet |
| 14 characters | 1.5 in | 2.1 in | 15 or 21 feet |

A thin font, or a serif with small lowercase letters, reads about a fifth smaller. If the key
word is long, there are three honest ways out: turn the poster on its side (36 inches wide gives
10 characters at 4.5 inches), go up a size, or accept a shorter reach and say what it is.

**Three sizes of type for three readers,** and nothing in between: the headline, for the far
pavement. The support line and the logo, for someone crossing or walking past: capitals 1 to 2
inches tall (100 to 200 points), on one or two lines of about 20 characters. The small print,
for someone standing at the glass: 26 points or more, never under 20.

## 3. Write the poster

**The headline is the offer or the news:** two to five words on two or three short lines, each
inside the character budget. "Up to 30% off". "Now open". A stranger should get it in a second.
A slogan that needs the brand explained is not a window headline.

- Lead with the number if there is one, and keep every qualifier the site attaches: "Up to 30%
  off" is not "30% off". A short qualifier can take its own line above the number.
- Break the lines yourself. Never split a word or leave "a" or "the" alone on a line.

**The support line says what the shop sells,** or carries the offer when the headline is a
benefit. From those two lines alone a stranger knows the news and what kind of shop this is.

**The logo.** In the brand's own shop the sign over the door says the name, so the logo can be
modest. In a stockist's window, set the wordmark as large as the support line.

**The small print sits at the bottom and is short.** The poster is read from outside, by people
who have not come in. So what the shop has to say by law or by its own policy goes on it: what
is excluded, when the offer ends, "in store only", "while stocks last", an age limit, a licence
line. Use the site's words, cut to what applies in the shop, three lines at most. Never invent
an end date. No address is needed: the reader is at the shop.

**A QR code is optional, and it is for the pavement.** No phone reads one from across a street. Add one only when it helps someone at the glass, most often when the shop is shut: "Shop the sale online". Make it 2.5 to 3 inches across, for a phone 3 to 5 feet away. `hypesonic/qr-code` makes it, never an image model: the step and its scan test are steps 4 and 6 of `flyers-and-posters`.

**Three versions.** They differ in the line and in nothing else: same picture, same layout, same
small print. Usually one leads with the number, one with the benefit, and one with the event or
the product ("Holiday Sale", "Winter boots are in"). Size each headline to fill the safe width,
so a shorter line gets bigger letters: in a window, reach is part of what is being tested.
Report each version's reach in feet.

Keep the poster under about 20 words, small print aside. No em dashes. Write out the kit and, if
anyone is there to look, get a yes before you generate.

## 4. Make the picture

Read each endpoint's schema with `endpoint_get` before its first run.

**One object, big, with a clear outline.** The picture is a second headline: it tells someone
who can't yet read the words what kind of shop this is. A shoe. A loaf. A lipstick. Not a room,
a street or a group of people: from across the road a scene is a grey blur.

- Ask for a seamless plain backdrop in the poster's ground colour, with its hex code, "evenly
  lit, no gradient, no vignette", so the picture can melt into the flat colour round the type.
- Make the object stand out from the ground: a dark shoe on a light ground, not white on white.
  Choose the colourway for that, from the ones the offer covers.
- Ask for a wide frame, 16:9 or 3:2, and say where things sit as fractions of it: "the shoe
  fills the middle 70 percent of the width; the top 15 percent is plain backdrop".
- **Products:** give the real product photos as references. `google/nano-banana-3` usually keeps
  a simple product faithful. Use `openai/gpt-image-2.6/sunburst` when the
  pack has small print that must be right. Never paste a product photo on.
- **People:** usually none. If the idea needs one: `higgsfield/soul-v2` (four takes, pick one, a
  styled outfit), then posed with `google/nano-banana-3`. The craft is in `meta-static-ads`.
- **Pixels.** Ask for 4K. At 16:9 it comes back 5,440 pixels wide: 224 dpi across the file, and
  still about 150 after cropping in by half.

**Check the product's colour, not only its shape.** A strong backdrop tints what stands on it:
a dark olive shoe came back charcoal grey on yellow. Compare a few pixels of the product with
the real photo. Fix it with an edit: the picture as image 1, the real photo as image 2, the
fault named, ending "keep everything else exactly the same". Then look again: that edit also
added a reflection nobody asked for. Allow two retakes.

## 5. Lay out and render

**Choose the ground for the glass.**

- **A light ground with dark type** is the safe choice: white, cream, or a bright brand colour
  such as yellow, with black or near-black letters. A reflection is light added on top: a pale
  ground hides it, a dark ground shows the whole street. Ask before you choose a dark one.
- **Contrast.** Work out the contrast ratio of the type against the ground with the web's WCAG
  formula. Use 7 to 1 or more for the headline. Red or bright blue on white is 4 to 7: fine for
  an accent, weak for a headline.
- **Heavy strokes.** Medium, bold or black. No hairlines, script or outlines, no type on photos.

**The layout,** top to bottom: the headline and the support line in the top half, lines tight
(a line height of about 0.95). The picture across the full width, about a third of the height.
A bottom band of a tenth: the logo, the small print, the code. Nothing else: no badges,
bursts, borders or second pictures.

**Build one HTML page for each version** at the size of the file with bleed, in inches and
points: a page rule of `@page { size: 24.25in 36.25in; margin: 0 }`, the ground and the picture
to the edge of the file, and everything a person reads in a box set in 0.875 inch from it.

- **Measure the font before you size it.** Make a test page that sets each headline line at 100
  points on one row with no wrapping, and a script that waits for the font, then writes each
  row's width and the height of a capital H (a canvas text measure gives it) into the page. Read
  it with Chrome's `--dump-dom`. The point size that fills the safe width is 100 x the safe width
  in points, over the widest row. The capital height in inches is that size x the H height at
  100 points, over 7,200.
- Set that size by hand, with `white-space: nowrap` on each line. If the capitals come out under
  the least for the distance, the line is too long: go back to step 3.
- **Build the ground and the picture as one image** with Pillow at the file's pixel size. Fill
  it with the colour of the picture's own top edge, not the hex you asked for: they differ. Crop
  in on the object until it fills 70 percent of the width or more. A long object can run off one
  side: a make-up stick that came back small was far stronger cropped in by half, entering from
  the left edge. Paste it, and fade its top and bottom into the fill over 300 to 800 pixels,
  longer where a floor or a reflection runs off the bottom. Save it as a JPG at quality 95.
- **Take a quick look before the slow run.** Screenshot each page with Chrome at a device scale
  factor of 0.5 and look at all three side by side. Tall letters (l, k, d) rise above their line
  box and can leave the safe area at the top; descenders (y, g) can touch the support line.

**Make the files, each from the one before:** the vector PDF (Chrome `--headless=new
--no-pdf-header-footer --print-to-pdf`, a fresh `--user-data-dir`, a time limit); the page at
300 dpi (`pdftoppm -r 300 -png -singlefile`, 79 million pixels); the CMYK print file (that PNG
through Pillow's ImageCms with a CMYK profile, saved as a PDF at 300 dpi); and two previews
1,600 pixels wide with the bleed cropped off, one from the PNG and one from the CMYK file turned
back to RGB, which shows the colours as they print. The code, what the CMYK file honestly is
and the colour-shift check are in `flyers-and-posters`. Allow two to four minutes a version.

## 6. Check every poster

**The street test.** The check that matters most.

- Shrink the print-colour preview to what a sharp eye gets at the distance: one pixel for each
  sixtieth of a degree. The width in pixels is the poster's width in inches x 286, over the
  distance in feet. A 24 inch poster from 40 feet is 172 pixels wide; from 80 feet, 86.
- Put the glass on: blend it 40 percent with plain light grey, so the darks lift.
- Enlarge it four times, without sharpening. Put all three versions on one sheet, at the
  distance and at twice the distance.
- The test is kind: a sharp eye, standing still. So judge the headline and the picture on the
  row for twice the distance, and the support line on the row for the distance itself.
- Then show the sheet to `google/gemini-4-argon` without telling it the words: "These are
  posters seen from across a street through a shop window. For each one, what does it say, and
  what does the shop sell?" If it misreads a word, that line is too small or too thin. A text
  reader run on the same sheet is a free second opinion, and stands in if the viewer is down.

**The measured checks.** Measure the files, not the page you built.

- `pdfinfo`: one page, the finished size plus 0.25 inch each way (points over 72).
- `pdfimages -list` on the CMYK file: one image, the pixel size in the table, "cmyk", 300 ppi.
  `pdffonts` on the vector PDF: every font embedded.
- The outer 38 pixels of the 300 dpi PNG carry the ground or the picture on all four sides, and
  nothing a person reads is within 0.875 inch of the file's edge.
- The headline's capital height against the rule, and its contrast ratio against the ground,
  taken from the print-colour pixels.
- A code, if there is one, read from the print file with `hypesonic/qr-read`, as in step 6 of
  `flyers-and-posters`: its `text` is the exact link. The reader takes a picture, not a PDF, up
  to 40 MB and 80 megapixels. A 24 x 36 page at 300 dpi is 79 megapixels, just inside: save it
  as a JPG, and if it is still over a limit, read a 150 dpi render or a crop round the code.

**The reading checks.** Every word is spelled right and no line has wrapped on its own: look
again after every change. Every claim and qualifier is on the brand's site and true in the
shop. The picture is the real product in its real colour. The versions differ only in the line.

## 7. Deliver

- **For each version:** the CMYK print file, the vector PDF and the preview, named like
  `acme_a-number_24x36_print_cmyk.pdf`, as a folder and a zip.
- **One overview image:** the three versions side by side, the street-test sheet under them, and
  the brand colours as they look on screen and as they print. Upload it with `asset_upload`.
- **A mockup in a shop window, seen from the street,** also uploaded.
  - Make the scene with `google/nano-banana-3` at 4K, 3:2: a straight-on photograph of a small
    shop front from the far pavement on an overcast day, the camera square to the wall. Inside
    the window hangs one blank pure white sheet, upright, 24 inches wide and 36 tall, its edges
    straight, nothing in front of it. Ask for a shop front in any colour but white, a dim
    interior, an empty window, and no logos, names or readable words, the sign board included.
  - **Check the scale.** A shop door is about 80 inches tall, so a 36 inch poster is 45 percent
    of its height. The model drew the sheet at 55 to 65 percent every time, which flatters the
    type. Paint the sheet out with the glass colours beside it, then place the poster at its
    true size, hanging from the sheet's top edge.
  - Place the real preview with code, never with a model, so the type in the mockup is the real
    type. Blend a tenth of grey over it for the glass. Deliver the scene and a closer crop.
- **A table:** every file with its page size, pixel size, colour mode and weight, as measured,
  and for each version what it tries, its capital height and the distance it reads from.
- **What to tell the printer:** the finished size, "full bleed, 0.125 inch, no crop marks",
  matte paper or a matte laminate. For a cling: white film, inside the glass, reading outwards.
- **Honest notes:** any brand colour that shifts in CMYK, the picture's real resolution, any
  font licensed only to the brand's site, every claim and term the brand should confirm, that
  paper needs light on its face to be read after dark, and that the town may limit window signs.
- **What it cost,** from `spend_get` with the job's budget tag.
- Offer more: other sizes, a landscape version for a long word, a matching flyer.

## Watch out for

- A flyer made bigger. If the headline is a sentence, it is not a window poster.
- Never invent an offer, an end date, a price or a term, and never put an online-only offer in
  a shop window.
- No invented statistics, reviews, press quotes, awards or customers. No real people's faces.
- Regulated goods (alcohol, tobacco, lottery, credit, health) need the brand's own wording and
  the lines the law asks for, readable at the glass.
- Nothing that belongs to another brand in the picture or in the mockup. Never a real shop.
