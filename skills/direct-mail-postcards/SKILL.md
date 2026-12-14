---
name: direct-mail-postcards
description: "Make a print-ready direct mail postcard from a brand's website (a postcard maker for mailers or Every Door Direct Mail): 6x9 by default, front and back, three fronts to test, offer on both sides, a QR code that scans, and the address side laid out to US Postal Service rules. CMYK PDF with bleed. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Direct-mail postcards"
  tags: "direct-mail, postcard, print, print-ready, usps, eddm, qr-code, static"
  homepage: "https://www.hypesonic.com/playbooks/direct-mail-postcards"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Direct-mail postcards

Use this when someone wants a postcard mailed to homes in the United States: to a list of
addresses, or to every door on a mail route. It makes the two-sided files a printer or a mail
house accepts, with the address side laid out the way the US Postal Service asks.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the card
in a stack of mail, carried from the mailbox to the recycling bin. It gets about a second, and
you don't choose which side lands face up. So each side says on its own who it is from, what is
offered and what to do next.

Three things make a postcard work and get delivered:

- **The offer is on both sides.** The front sells with one picture, one line and the offer.
  The back says the offer again, then the details, the action and the small print.
- **The address side belongs to the post office.** The right part of the back stays clear for
  the address, the postage and the sorting barcode. Artwork there can get a mailing refused.
- **Type is typeset and every file is measured.** Words are set in HTML in the brand's fonts,
  the QR code comes from `hypesonic/qr-code`, and the sizes and clear areas are checked on the
  finished file. Paper can't be fixed after a print run.

The print recipe (bleed, CMYK, 300 dpi, the QR code, the colour check, the commands) is in
`flyers-and-posters`: read it with `playbook_get` before your first render. This playbook covers
what a mailed card adds. It needs a shell with Chrome and Python with Pillow. Without them,
stop after the pictures and hand over the pictures and the copy.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once, in one message, and go with the defaults if nobody answers:
  - **The offer.** Default: the main offer on the site today, in the site's words.
  - **How it is mailed.** To a list of addresses (the default), or to every door on chosen
    routes with Every Door Direct Mail, which needs another size.
  - **Who prints and mails it.** Get their postcard template. Where it disagrees with this
    playbook, the template wins.
  - **A return address.** The brand's real postal address. Default: none, and say so.
  - **The link for the QR code, and a tracked link or an offer code for each version.** Default:
    the page on the brand's site that the card is about.
  - **When the offer ends.** Only a date the site or the person gives.
- Defaults: one postcard, 6 by 9 inches, in three versions that differ in the front, each with
  a two-page print file and previews, plus one overview image and a mockup on a doormat.
- Agree a spending cap and quote with `estimate: true` before you spend. On every `run` call
  pass `playbook: "direct-mail-postcards"` and one `budget_tag`, so `spend_get` can report the
  job, and an `idempotency_key` on paid ones. Keep a progress note.

## The specs

Read on 3 December 2026 in the Postal Service's Domestic Mail Manual on Postal Explorer
(pe.usps.com): section 201 for sizes and cards, 202 for the address side, 604 for postage, and
Quick Service Guide 140 for Every Door Direct Mail. Re-check them before a real mailing: the
rules usually change in January and July. Prices are in the Postal Service's Notice 123.

**Sizes.** Every card is a rectangle, 1.3 to 2.5 times as long as it is high. Files carry 0.125
inch of bleed on every side. Pixels are the whole file at 300 dpi.

| Finished size | How it mails | File | Pixels |
|---|---|---|---|
| 4 x 6 in | With a stamp, at the postcard price | 6.25 x 4.25 in | 1875 x 1275 |
| 6 x 9 in (default) | To addresses, in bulk | 9.25 x 6.25 in | 2775 x 1875 |
| 6.25 x 9 in | Every Door Direct Mail only | 9.25 x 6.5 in | 2775 x 1950 |

- **6 by 9 is the largest card** that gets the postcard price in a presorted First-Class
  mailing. In a Marketing Mail mailing it is a letter (letters go up to 6.125 by 11.5). Sent one
  at a time with a stamp it pays the letter price: the stamped postcard price stops at 4.25 by 6.
- **Card stock:** 0.009 to 0.016 inch thick for a card over 4.25 by 6 at the postcard price.
  Printers call these 9 point and 16 point. 14 point is a usual choice.
- **Every Door Direct Mail** goes to every address on the routes you pick, with no names. The
  piece has to be longer than 10.5 inches, or higher than 6.125 inches, or thicker than 0.25
  inch, and at most 15 by 12 inches and 3.3 ounces. A 6 by 9 card is none of those, so it does
  not qualify; 6.25 by 9 does. A mailing is 200 to 5,000 pieces a day for each ZIP Code.

**The address side of a 6 by 9 card.** Hold the card with its long side level. Measurements are
from the edges of the finished card, not of the file.

| Area | Where | What goes there |
|---|---|---|
| Message area | The left 4.25 in | The offer, the details, the action, the code |
| Mail panel | The right 4.75 in, top to bottom | Plain white. No picture, tint or pattern |
| Postage | The panel's top right 1.5 by 1.5 in | Nothing. The mailer adds it |
| Return address | The panel's top left, in the top 3 in | The brand's real address, or nothing |
| Address block | 4 by 1.5 in, 0.875 in up, 0.5 in from the right | Nothing. The mailer adds it |
| Barcode clear zone | The panel's bottom 0.625 in | Nothing at all, ever |

Why: sorting machines read the address in a band from 0.625 to 2.75 inches above the bottom edge
and print a barcode in the bottom right 4.75 by 0.625 inches. Nothing is printed above the
postage or to its right. An address along the short side makes the card count as taller than
long, and it costs more.

- A mail house may want a larger clear panel, or no gloss coating on the address side so the
  address ink dries. Ask, and use their template.
- **For Every Door Direct Mail** the panel carries the Postal Service's own postage mark in the
  top right and "Postal Customer" in place of an address. Download the mark from the Postal
  Service's Every Door Direct Mail page and place it as it comes. Don't retype it.

## 1. Research the brand

- **The site.** Read the home page and the offer's page. Write down the offer in the site's
  exact words with every qualifier, the small print, any end date, and what happens when a free
  trial ends. This is the only source of facts for your copy. Load pages in a headless browser:
  many sites refuse a plain fetch. A site can also show visitors different versions of a page,
  one with the offer's terms and one without. If you see both, keep the terms.
- **Fonts, logo, colours, product photos.** Take the real ones, as in `flyers-and-posters`.
  Upload product photos with `asset_upload`, and check each is the product the offer covers.
- **What the brand already says.** `meta/ad-library/search` with the brand's name and one word
  about the product, or `google/ad-library/search` with the site as `domain`. The card should
  make the offer the reader may have seen in ads.

## 2. Write the card

Do this before any picture is generated.

**The front: one picture, one line, the offer.**

- **The headline** says what the reader gets or what the product is, in eight words or fewer.
  If the picture can't show what kind of product it is, the headline names it.
- **The offer strip** is one short line with the offer, and the web address, in a band of flat
  colour along the bottom. It is the same on every version.
- **The logo,** once, as the full wordmark. Nothing else: no bullets, no small print, no code.

**The back: the message area.** Top to bottom, in the left 4.25 inches:

1. **The logo.**
2. **The offer again,** as the back's headline, in the same words as the front's strip.
3. **Three or four details** that make the offer safe to take: what you get, a guarantee, how to
   cancel. Each one a fact from the site, with its qualifier.
4. **The action:** the QR code, a line beside it that says what scanning gets you, and the web
   address in words for people who won't scan.
5. **The small print,** as the site words it. If a free trial turns into a paid plan, or the
   offer is a subscription, say so here. On the site that fact is one click from the offer. On a
   card it has to be on the card.

Keep the back under about 70 words, small print aside. An end date goes by the action. A
deadline lifts response, but never invent one: say on delivery that there is none.

**Three versions that differ in the front only.**

- Usually the headline: A names the product and who it is for, B states the benefit, C leads
  with the guarantee or the reader's situation. The picture and the offer strip stay the same.
- Or the picture: one headline over three pictures, such as three uses of the product.
- The offer and its terms are the same in all three.

**Tell the versions apart in the results.** A test by mail is worth running only if someone can
count which card worked. Use the tracked link or offer code the person gave for each version.
With neither, add a tag to the QR link, `?utm_source=postcard&utm_content=a` (then b and c),
load each in a headless browser to check it opens the offer, and say that you did. The printed
web address stays short. Never invent an offer code.

**Type sizes on 6 by 9,** read in the hand: the front's headline 34 to 40 points, the offer
strip 17 to 20, the back's headline 21 to 25, the details 10, the small print no smaller than
6.5. The headline shares the front with the picture, so it has about 4.2 inches of width. In a
wide display font at 34 to 38 points that is 13 to 15 characters a line: write it as three or
four short lines and choose the breaks yourself.

**Copy.** Clear beats clever: concrete nouns, the customer's words. For the craft of ideas and
lines, read `meta-static-ads` with `playbook_get`. Write out every line of both sides first. If
anyone is there to look, get a yes before you generate.

## 3. Make the picture

Read each endpoint's schema with `endpoint_get` before its first run.

- **Shape and size.** The picture fills the front above the offer strip: 9.25 by about 5.2
  inches on a 6 by 9, which is 16:9 and needs 2,775 pixels across for 300 dpi. Ask for 16:9 at
  4K and measure what comes back: in tests `openai/gpt-image-2.6/sunburst` gave 3,840 by 2,160
  and `google/nano-banana-3` returns 5,440 by 3,060.
- **Say where things go, as fractions of the frame:** "The subject sits entirely in the right 45
  percent. The left 55 percent is plain backdrop with nothing in it. The subject's feet are 10
  percent above the bottom edge and its head 8 percent below the top." Loose wording puts the
  subject under the headline.
- **The backdrop behind the headline** is plain and light, or plain and dark, in all three
  pictures, so one type colour works on all. For a studio look, ask for a seamless backdrop in a
  named hex colour and take the flat colour for the back from the picture itself. A bright
  window in the outer 3 percent reads as a white sliver once the card is cut.
- **People:** make the person with `higgsfield/soul-v2` (four takes, pick one, a specific styled
  outfit), then pose and place them with `google/nano-banana-3`. Say "plain shoes, no stripes,
  no side marks": trainers come back with a sports brand's stripes.
- **Products:** pass the brand's real product photos as references and have the product drawn
  into the scene, with its real size in words ("a jar about 9 cm tall"). Never paste a photo
  on. `openai/gpt-image-2.6/sunburst` when the label has fine detail. A service has no
  product: show the person getting the result.
- **Look at every picture at print size.** Hands, feet, label text, marks on clothes, and
  equipment or a pose done wrong: someone who does the sport will notice. Fix one small fault
  with an edit that names it and ends "keep everything else exactly the same". To change a pose
  or move a subject, generate again: in tests an edit returned the same picture. Allow two
  retakes, then choose a simpler pose.

## 4. Make the QR code

Make it with `hypesonic/qr-code`, as in `flyers-and-posters` step 4: the link as `content`, `error_correction: "Q"`, the rest at its defaults, and the SVG it returns placed as it comes, black on a white panel with its white margin four squares wide. Each link is one run. If the endpoint fails twice, use the local library that step names. On a postcard:

- **Size.** The card is scanned in the hand, from 12 to 16 inches. Print the code at least 0.9
  inch across its squares, and 1 inch when it has 37 squares or more: `modules` in the run's
  `data` is that count. A tagged link is long: at level Q one of 56 characters makes a code 37
  squares across, and one of 98 characters 49. The whole image, margin included, must be at
  least the run's `min_print_width_mm` wide.
- **Place.** In the message area, never in the mail panel: a second barcode near the address
  can confuse a sorting machine.

## 5. Lay out and render

Build one HTML file for each version with two pages, the front then the back, each the size of
the file with bleed, in inches and points.

```
@page { size: 9.25in 6.25in; margin: 0 }    /* 9 x 6 plus 0.125in bleed on every side */
body  { margin: 0; -webkit-print-color-adjust: exact; print-color-adjust: exact }
.page { position: relative; width: 9.25in; height: 6.25in; overflow: hidden;
        break-after: page }
.mail { position: absolute; top: 0; right: 0; bottom: 0; width: 4.875in; background: #fff }
.msg  { position: absolute; top: 0; left: 0; bottom: 0; width: 4.375in }
```

- **Front.** The picture runs from the top of the file down 5.2 inches, edge to edge. Below it
  the offer strip fills the last 1.05 inches in a dark brand colour: the offer on the left, the
  web address on the right. The logo sits top left on the plain part of the picture, the
  headline under it. Keep words 0.375 inch or more from the file's edge.
- **Back.** The message area is a flat brand colour, or white with a thin rule beside the mail
  panel. Its contents stay 0.375 inch from the file's edge and 0.25 inch clear of the panel.
- **Guides.** Add the postage box, the return address, the address block and the barcode clear
  zone as dashed, labelled boxes at the measurements in the specs plus 0.125 inch for the bleed.
  Hide them in the print files. Show them for one extra preview of the back, so the person and
  the printer see what is reserved.
- Use one headline size for all three versions and stop lines wrapping on their own. Look again
  after every change.

**Make the files in this order,** so they can't disagree:

1. **The vector PDF:** print the HTML to PDF with headless Chrome. Two pages, RGB, live type.
2. **A 300 dpi picture of each page:** `pdftoppm -r 300 -png` gives one PNG for each page.
3. **The CMYK print file:** convert both PNGs with a CMYK colour profile and save them as one
   two-page PDF. With Pillow: save the front with `save_all=True`, `append_images` holding the
   back, and `resolution=300`. Some printers want two one-page files instead: ask.
4. **Previews:** crop the 38 pixels of bleed off each PNG and save both about 1,650 pixels
   wide. Render the back once more with the guides shown.

Bright blues, greens and oranges print duller: check each brand colour as in
`flyers-and-posters`, and keep a bright one to a small accent such as a button.

## 6. Check every file

Measure the finished files with tools. Don't trust the page you built.

- **Pages and size.** `pdfinfo`: two pages, each 666 by 450 points for a 6 by 9. On the CMYK
  file `pdfimages -list` shows two images, each 2,775 by 1,875, "cmyk", 300 ppi. On the vector
  PDF `pdffonts` shows every font embedded.
- **The mail panel is empty.** On the back's 300 dpi PNG, count the pixels in the right 4.75
  inches: all white, except a return address you placed on purpose. Count the barcode clear
  zone on its own: all white, no exceptions.
- **Bleed.** The front's outer 38 pixels carry the picture or the strip, not white.
- **The QR code scans.** Read it from the CMYK file itself with `hypesonic/qr-read`, as in
  `flyers-and-posters` step 6. It does not read PDFs, so turn the back into a JPG first
  (`pdftoppm -r 300 -jpeg -f 2 -singlefile`) and upload it: 5 megapixels, far inside the
  reader's limits. Its `text` is the exact link for that version. Then shrink the back to what
  a phone sees from 16 inches (about 180 pixels to the inch), blur it a little and read that
  copy too: once is enough when the three codes have the same number of squares. This is a test
  on the file, not on paper: say so.
- **Each side alone** says who it is from, what it is and the offer. The offer is worded the
  same on the front, on the back and on the page the code opens. Every claim and term is on the
  brand's site, with its qualifiers.
- Every word is spelled right and readable at 100 percent. Nothing overlaps the subject. No
  signs of generation, and nothing of another brand's: check shoes, clothes and equipment.
- The three versions differ in the one thing they are meant to, and the backs only in the code.

Then have `google/gemini-4-argon` look, in one question, at the overview image and the mockup,
as someone sorting their mail: who is this from, what is offered, what should I do next, is any
word misspelled, does anything in the pictures look wrong, is anything printed where the
address goes? Treat what it says as a lead, not a verdict. If the endpoint refuses, do this
look yourself on crops at print size, and say so.

## 7. Deliver

- **For each version:** the two-page CMYK print file, the two-page vector PDF, and previews of
  both sides, named like `acme_a-product_6x9_print_cmyk.pdf`. A folder and a zip.
- **One overview image:** the three fronts, one back, the back with its guides, and the brand
  colours on screen and as they print. Upload it with `asset_upload`.
- **A mockup in place,** also uploaded: the card on a doormat among the day's mail, or in a hand
  at a mailbox. Where the brand may not show generated people, hands included, use the doormat.
  - Make the scene with `google/nano-banana-3` at 2K. A doormat: a photograph looking straight
    down at a coir doormat inside a front door, with one blank pure white card, three units wide
    and two high, lying flat, nothing on top of it, and two or three kraft-brown envelopes
    around it, not touching. A hand: the hand holds the blank card by the middle of its short
    edge, away from the corners, square to the camera. No logos, no readable words.
  - Place the real front preview onto the blank card with code, so the type stays the real
    type. Take as the card only pixels that are bright and nearly colourless (every channel
    above 205 of 255 and less than 14 apart): pale skin in sunlight is as bright as the card,
    and joined it in a test. Find that area's four corners and check its width over its height
    is within 10 percent of 1.5. Then warp the preview to the corners, multiply it by the
    scene's own light so shadows stay, and keep every pixel inside that is not card (a thumb).
  - If the card came out small, crop the scene so it takes about half the width.
- **A table** of every file as measured: pages, page size, pixels, colour mode, weight.
  **What each version tries,** and which link each code opens.
- **What to tell the printer or mail house:** 6 by 9 inch postcard, two sides, full bleed 0.125
  inch, no crop marks, 14 point card stock, no gloss coating on the address side, and the
  address, postage and barcode are theirs to add in the blank panel. Suggest a printed proof,
  and a free review by a Postal Service Mailpiece Design Analyst, before a large run.
- **How it can be mailed,** from the sizes table, and that postage is a separate cost.
- **Honest notes:** the date the postal rules were read, any brand colour that shifts in CMYK,
  the picture's real dpi (its pixels over the inches it prints at), that the CMYK file is a flat
  300 dpi picture made with a general profile, fonts licensed only to the brand's site, no
  return address or end date if there was none, and every claim the brand should confirm.
- **What it cost,** from `spend_get`. Offer more: the Every Door Direct Mail size, a 4 by 6.

## Watch out for

- Never print anything in the barcode clear zone, the address block or the postage corner.
- Never invent an address, a return address, a permit number, a postage mark or an offer code.
- Never invent a deadline, a price, a statistic, a review, an award or a customer.
- Health, finance, alcohol and other regulated products need the brand's own wording and any
  required small print.
- No real people's faces, in the picture or in a logo mark.
