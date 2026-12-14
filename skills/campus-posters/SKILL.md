---
name: campus-posters
description: "Make a print-ready 11x17 college campus poster from a brand's website, for student marketing on a campus notice board or bulletin board: three headlines, the brand's real student offer or student discount, a QR code that scans and tear-off tabs. PDF with bleed, CMYK, 300 dpi, and a mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Campus posters"
  tags: "campus, college, students, poster, print, qr-code, tear-off-tabs, static"
  homepage: "https://www.hypesonic.com/playbooks/campus-posters"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Campus posters

Use this when someone wants a poster for college campuses: an 11 by 17 inch sheet pinned to a
notice board in a corridor, a student union or a residence hall. The print recipe (bleed, 300
dpi, CMYK, a QR code from `hypesonic/qr-code`, measuring every file) lives in the
`flyers-and-posters` playbook. Read that with `playbook_get` first and use its steps 4 to 6 for
the commands. This one spends its words on the campus.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the board.
Thirty sheets overlap on cork: club nights, tutoring, a sublet. Students pass at walking pace,
six to ten feet away, most of them looking at a phone. Your sheet has about two seconds, and it
hangs for maybe two weeks. What follows is what usually works, not a script.

Three things make a campus poster work:

- **One idea, readable from across the corridor.** A headline with letters an inch tall, one
  picture, and the brand's name. The board is full of small type.
- **An offer that is true for students.** Students check. A "student deal" that turns out to be
  the offer everyone gets costs the brand more than no poster.
- **Two ways to act.** A QR code for the student with a phone in hand, and tear-off tabs for the
  one whose hands are full: a slip with the link that goes home in a pocket.

Every word is typeset in HTML in the brand's own font files and printed to a PDF by a browser,
so this needs a shell with Chrome and Python with Pillow.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once, in one message, and go with the defaults if nobody answers:
  - **Which campuses, in which cities?** Offers and services differ by place. Default: no campus
    is named and nothing is said to be near one.
  - **Who will pin it up?** A student group, a campus rep or the brand's staff. Most campuses
    want that name on the sheet. Default: the brand, with its web address.
  - **Where should the code lead?** Default: the brand's own page for the offer you use.
- Defaults: one poster, 11 by 17 inches, upright, in three versions that differ in the headline,
  with tear-off tabs on one of them. For each version a print file with bleed, a file for a
  copier and a preview. For the set, one overview image and one mockup on a notice board.
- Agree a spending cap and quote first with `estimate: true`. Pass `playbook: "campus-posters"`
  on every `run` call, an `idempotency_key` on paid ones, and one `budget_tag` for the job, so
  `spend_get` can report it.

## The specs

A campus poster answers to two sets of rules: the printer's and the campus's.

**The sheet.** Read from a large online printer's file-preparation page; the numbers agree with
`flyers-and-posters`. Before a print run, read that page for the printer the person will use.

- **Finished size:** 11 by 17 inches (Tabloid), upright.
- **File with bleed:** 11.25 by 17.25 inches, 0.125 inch extra on every side, the background and
  the picture running to the edge: 3375 by 5175 pixels at 300 dpi. CMYK, as a PDF.
- **Safe area:** every word, the logo and the big code stay 0.5 inch inside the cut line. That
  is more than a printer asks: tape and the neighbours' sheets cover the edges on a board.
- **Two files:** a printer or a copy centre trims a bleed file to size. A copier loaded with
  11 by 17 paper can't print to the edge, so it needs a file with a white margin.

**The campus.** Read from the posting policies of four US universities. Every campus writes its
own, so find the real one before printing: search the university's name with "posting policy".
What the four had in common:

- 11 by 17 inches is the usual largest sheet on a general board. One copy on each board.
- Many want every copy stamped by a student life office first, often with a "valid through"
  date. It stays about two weeks, or until the day after an event.
- The sheet names the group or business behind it, with a way to reach it.
- **Outside businesses.** One campus allowed no commercial advertising on its boards at all. One
  kept separate boards for off-campus notices. Elsewhere a student group or a department has to
  sponsor the sheet. This decides whether the poster can hang, so tell the person early.
- Nothing may hint that the university is behind it, and nothing may promote alcohol or drugs.

What that means for the design:

- **Pins go through the top corners.** Keep a square of 0.75 inch clear at each. In the first
  test a pin sat on the logo's first letter.
- **Leave room for a stamp:** a calm patch about 2.5 by 1.25 inches with no type in it. The top
  right, beside the logo, usually works.
- **Print a small "Posted by" line** with the name and a contact.
- **Nothing of the university's:** not its name, logo, mascot or team colours, and never
  "official" or "partner". A campus name goes on only when the person gives it.

## 1. Research the brand

- **The site.** Read the home, pricing and product pages. Write down every claim with its
  qualifiers exactly as written, and the offers showing today. If the site refuses a plain
  fetch, load it in a headless browser.
- **Hunt for the student offer.** Look for pages named students, education or campus, and
  search the help centre for "student" and for "trial". Write down the offer in the site's
  words: who qualifies, how they prove it (a school email, a verification step), how long it
  lasts and what happens after. You will land in one of three places:
  1. **A real student offer.** Use it, with its conditions.
  2. **No student offer, but an offer for everyone** (a free trial, a sale). Use that, and aim
     it at students with the picture and the moment. Some help centres say outright that there
     is no student discount: write that down too.
  3. **No offer at all.** Lead with the benefit that matters most in student life.
- A deal listed only on someone else's student discount site is not the brand's own word. Leave
  it off, and tell the person you saw it.
- **Fonts, logo, colours, photos, app screens.** Take the real ones, as in `flyers-and-posters`
  step 1. A bright blue, green or orange prints duller than it looks: carry the sheet on white,
  black and the picture, with the colour as a small accent.
- **How the brand talks.** Find it with `meta/ad-library/advertisers`, then list its ads with
  `meta/ad-library/search` and the `advertiser_id`. A search by words alone returned only other
  advertisers in tests. The lookups hold feed ads, not posters: take the message from the ads
  and the structure from this playbook.

## 2. Write the poster

Do this before any picture is generated.

**The offer, said honestly.**

- Put the word "student" beside an offer only when the offer is for students. "Students get 14
  days free" misleads if everyone gets 14 days.
- Say who qualifies and how, beside the offer and large enough to read at the board: "with a
  school email", "new members". Not only in the small print.
- If a free trial becomes a paid plan unless it is cancelled, say so on the sheet in a plain
  sentence, and ask the brand to confirm the wording.
- The offer and its terms are the same in all three versions and on every tab.

**A reason to act now.** Use a true one or none: a real end date from the site, or a moment in
the term ("3 deadlines this Friday?"). A moment is timing, not a deadline, and it has to fit the
two weeks the sheet hangs. Never "ends soon" or a countdown the site doesn't show.

**What goes on the sheet, in order of size:**

1. **The headline.** Three lines of 12 characters or fewer, spaces counted. That is what fits
   across the sheet with capital letters an inch tall. Name the brand in it when you can: on a
   crowded board the logo is the last thing found.
2. **The offer line,** one short sentence that fits on one line, and under it who qualifies.
3. **The action:** the QR code, a few words on what scanning does, the web address in words.
4. **One supporting line** saying what the product is, in the site's own words.
5. **Small print** exactly as the site words it, the "Posted by" line, and the logo.

Keep it under about 45 words, small print and tabs aside.

**Three headlines,** so the person can pick or test. Everything else stays the same.

- **A states the offer:** "Your school email gets acme free."
- **B states the benefit,** in the site's own words where they are good.
- **C speaks to a moment in student life** where the product helps: syllabus week, three
  deadlines on one Friday, a study break. Plain, the way a student would say it to a friend,
  with no borrowed slang and no "Hey students!".
- Give all three the same number of lines and break them yourself, so the sheets line up.

**The tab.** Each tab has to make sense a week later, alone in a coat pocket. It carries the
brand's name, the offer in two or three words, its key condition, and the link.

Write out every line above. If anyone is there to look, get a yes before you generate.

## 3. Make the picture

Read each endpoint's schema with `endpoint_get` before its first run.

- **One picture, one subject, large.** The board around it is a patchwork of clip art and small
  photos. A single big subject against a calm background reads from across the corridor.
- **Shape and size.** The picture is a band across the sheet, 11.25 inches wide and about 6.3
  inches tall, or 4.6 with tabs. Ask for 3:2 at 4K. `google/nano-banana-3` returns
  4992 pixels across (about 440 dpi on the sheet) and `openai/gpt-image-2.6/sunburst` 3520
  (about 310). Report the real figure: the picture's pixels divided by 11.25.
- **Everything that matters goes in the top half.** The version with tabs shows only the top 60
  percent of the picture. Say it in fractions: "her head and both gloves sit between 8 and 50
  percent of the way down the frame; the bottom third is only floor and may be cut off".
- **People.** Make the person with `higgsfield/soul-v2` (four takes) in a specific styled
  outfit, then pose and place them with `google/nano-banana-3`. Ask for an adult of 20 to 22,
  and pick a take that shows the face: some crop it. Soul put crests and small logos on plain
  tops even when told not to, and the mark carried into the scene. Remove it with one edit that
  names it and ends "keep everything else exactly the same".
- **Software.** Show the real screen: `openai/gpt-image-2.6/sunburst` with one of the brand's
  real screenshots as the reference, on a named device ("a silver MacBook Air") on a real desk.
  Quote the screen's words in the prompt. When it comes back, read every word, and look for a
  stale year in a date and scrambled letters on the keyboard. One edit that named both fixed both.
- **Products** are drawn into the scene from the brand's real photos, never pasted. For the
  full craft of people, products and screens, read `meta-static-ads` with `playbook_get`.

Look at every picture at print size: hands, eyes, teeth, garbled text, an invented logo. To move
the subject, generate again with positions stated. Allow two retakes.

## 4. Make the QR code and the tabs

**The QR code.** Follow `flyers-and-posters` step 4. In short:

- Make it with `hypesonic/qr-code`: the link as `content`, `error_correction: "Q"`, the rest at its defaults, which give black on white with a white margin four squares wide. Use the SVG it returns, as it comes. One run serves the big code and every tab. An image model's code does not scan. If the endpoint fails twice, use the local library that step names.
- The link is on the brand's own domain, typed in full with https, opened once to check it
  loads. Prefer the brand's own short address if it leads to the right page. Never a link
  shortener: it can expire and print can't be changed.
- On a board it is scanned from two to four feet. Print the squares 2 inches across. The SVG
  carries its white margin: keep that margin off the picture.

**The tabs.** A row of slips along the bottom edge that a passer-by tears off.

- The row is 2 inches tall and runs the full width of the sheet, with 0.2 inch of white above.
- **Eight tabs,** each 1.375 inches wide, when the link is 15 characters or fewer. **Six tabs,**
  each 1.83 inches wide, when it is up to 21. For a longer one, write the home address on the
  tab and let the tab's code carry the full link.
- Divide the finished 11 inches, not the file: the first cut line is 0.125 inch plus one tab
  width in from the file's left edge. The two outer tabs run on into the bleed.
- **On each tab,** centred, the type running across so it reads on the board and in the hand:
  the brand's name in bold at 12 points, the offer at 10, its condition at 8.5, the link in bold
  at 10, then a small QR code for the same link, 0.7 inch across the squares. A phone reads that
  from a hand's distance. It is the same SVG as the big code. With its margin it must be at
  least the run's `min_print_width_mm` wide: if it is not, the link is too long for a tab.
- **Cut lines:** a dashed grey line between tabs, from the top of the row to the bottom edge of
  the file, and no line across the top, where the tabs tear. Keep 0.1 inch clear on each side
  of every cut line, and the codes 0.2 inch above the bottom.
- The tabs are cut by hand after printing. Printers don't do it.

## 5. Lay out and render

Build one HTML page for each version at the size of the file with bleed, in inches and points,
with everything a person reads inside a box inset 0.625 inch. The page rules, the commands and
the colour conversion are in `flyers-and-posters` step 5.

**The sheet from top to bottom,** measured on the finished 17 inches:

- **Logo row:** the full wordmark as SVG, about half an inch tall, starting 0.8 inch down so
  the pin misses it. The right corner stays empty for the stamp.
- **Headline, about 4.4 inches:** three lines, left-aligned, black on white or white on a dark
  flat colour.
- **Picture, about 6.3 inches:** edge to edge. With tabs it is about 4.6.
- **Action band, 3.65 inches:** the QR code at the left. Beside it the offer line, who
  qualifies, and the action with the web address. Under the code the supporting line across the
  full width, then the small print and "Posted by".
- **Tabs, 2 inches:** only in the version with tabs. The others end with the half-inch margin.

Sizes and rules:

- **Headline.** Capital letters an inch tall read from ten feet, the width of a corridor. That
  is about 100 points in most bold fonts. Find the size by measuring: render every headline line
  at 100 points on a test page, measure the widest line's ink, and scale it to fill the 10 inch
  safe width. Cap it at 105 points: a bigger headline takes its room from the picture. Under 95,
  shorten the longest line. One size for all three versions, and no line wraps on its own.
- **Other sizes:** the offer line 34 to 38 points in the headline font, who qualifies 19, the
  action and the web address 22, the supporting line 17, small print and "Posted by" 8.5.
- **The tabs take their room from the picture,** never from the headline or the action band.
  Fix the picture's top edge and crop it from the bottom, so the three versions line up.

**Make the files** in the order `flyers-and-posters` gives, each from the one before: the vector
PDF with bleed, a 300 dpi PNG of it, the CMYK print PDF, the copier PDF (the same artwork at 94
percent, centred on a white 11 by 17 page, in RGB), and a preview with the bleed cropped off.
Convert each brand colour to CMYK and back for the overview's swatches.

## 6. Check every file

Measure the finished files with tools, as in `flyers-and-posters` step 6: page size, pixels,
colour mode, fonts embedded, bleed on all four sides. Then the checks that belong to this format:

- **Squint from ten feet.** Shrink each preview to 165 pixels wide, about what it looks like
  from across a corridor. Can you still read the headline and tell whose poster it is? Does its
  ink end inside the safe area?
- **Board test.** In the mockup, is yours the sheet the eye goes to first? Do the pins miss the
  logo? If a neighbour wins, the headline is too small or the picture too busy.
- **The crop with tabs** still shows the whole subject: a face, both hands, the whole screen.
- **The big code scans.** Read it from the CMYK file itself with `hypesonic/qr-read`, as in
  `flyers-and-posters` step 6: turn the file into a JPG, upload it and pass it as `image`. The
  `text` must be the exact link. An 11 x 17 page is 17 megapixels, well inside the reader's
  limits. Then shrink the page to what a phone sees from four feet (about 60 pixels to the
  inch), blur it a little, lower the contrast and read that copy too: the big code must still
  come back. The tab codes are too small to read at that size, and are not meant to.
- **Every tab's code scans.** The full-size read of the version with tabs lists every code on
  the sheet: the big one and one for each tab, all with the same `text`. Count them. Each tab
  code's `square_px` should be 4.7 or more, which is 0.4 mm at 300 dpi. The tabs are equal
  across the finished width, with nothing readable within 0.1 inch of a cut line.
- **The offer is honest.** "Student" sits beside the offer only if the offer is for students.
  Who qualifies is readable at the board. A trial that turns paid says so.
- **Nothing of the university's** is on the sheet. The stamp patch is empty. "Posted by" is there.
- Every word is spelled right, every claim is on the site today, and the versions differ in the
  headline and the tabs only.

Then have `google/gemini-4-argon` look once, at the overview and the mockup together, as a
student walking past: whose poster is it, what is offered and to whom, what would you do next,
does anything look wrong or generated? Treat what it says as a lead, not a verdict. If the
endpoint is down, say on delivery that this look was not run.

## 7. Deliver

- **For each version:** the CMYK print PDF with bleed, the vector PDF with bleed, the copier PDF
  and the preview, named like `acme_a-offer-tabs_11x17_print_cmyk.pdf`, as a folder and a zip.
- **One overview image** of the three versions with the colour swatches, and **a mockup on a
  notice board,** both uploaded with `asset_upload`.
  - Make the scene with `google/nano-banana-3` at 2K, 3:4: a straight-on photograph of a
    crowded cork notice board in a college corridor, the camera square to the board, with one
    blank pure white sheet in the middle, 11 wide by 17 tall, about 55 percent of the picture's
    height, a pin at each top corner, nothing overlapping it. Ask for every other sheet on
    coloured paper, none of them white, some with a fringe of tear-off tabs, carrying drawings
    and scribbled wavy lines in place of words, with no readable words, logos or brand names.
  - Place the real preview onto the blank sheet with code: find the corners of the white area,
    warp the preview to them, multiply by the scene's own light and keep the scene's pins.
  - Use the version with tabs. Draw its cut lines, and maybe paint one tab out in the cork's
    colour as if torn off.
- **A table** of every file with its page size, pixels and colour mode, as measured.
- **What each headline tries.** The version with tabs differs from the others in two things:
  offer the same headline both ways for a clean test.
- **The offer and where on the site it came from,** and what you found about students: the
  student plan and its conditions, or that the brand has no student discount.
- **Which link the codes open,** decoded from the print file.
- **How to print and post:**
  - Finished size 11 by 17, full bleed 0.125 inch, no crop marks.
  - Cut the tabs along the dashed lines before posting, a few sheets at a time.
  - Find each campus's posting policy first: the stamp, the sponsor, the two weeks, and
    whether outside businesses may post at all.
  - Pin through the top corners. Maybe tear off one tab before you leave.
- **Honest notes:** any colour that shifts in CMYK, the picture's real dpi, any font licensed
  only to the brand's site, and every claim the brand should confirm.
- **What it cost,** from `spend_get` with the job's budget tag.
- Offer more: a Letter-size handout with `flyers-and-posters`, or a version for each campus.

## Watch out for

- A "student" offer that is not for students, or a condition hidden in the small print.
- An invented deadline, price, statistic, review, award or customer.
- An image model never draws the headline, the logo, the small print or a QR code.
- No real people's faces. Nothing that belongs to another brand, in the picture or the mockup.
- Alcohol and drugs are banned from the boards. Expect the same for nicotine and gambling.
