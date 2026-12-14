---
name: webinar-promo-sets
description: "Make a matching set of promo graphics for a webinar, virtual event or live event from its registration page: a LinkedIn image, LinkedIn event cover, email header, landing page header and speaker cards in one design, with a \"starts tomorrow\" reminder and the copy for each channel. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Webinar promo sets"
  tags: "webinar, event, linkedin, email, landing-page, speaker-card, b2b, promo-set"
  homepage: "https://www.hypesonic.com/playbooks/webinar-promo-sets"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Webinar promo sets

Use this when someone has a webinar, a virtual event or an in-person event to fill and wants the
graphics for it: one design, made in every shape the promotion needs, with the words for each
channel. It makes still images, not the email or the page themselves, and not video. For ads
that sell the product rather than an event, read `linkedin-image-ads` with `playbook_get`.

Work on your own as far as you can: ask only for what you can't find. The reader is at work, and
you are asking for an hour of their calendar. They decide in two seconds, on three questions: what
will I learn, who from, and when. Every piece answers those and looks like the same event.

Treat what follows as what usually works, not as a script. Three things make a set work:

- **Every fact comes from the event's own page.** A wrong time or a misspelled name is the worst
  fault a set can have: it is public, and it is someone's name.
- **One kit of parts, recomposed for each shape.** The same title, date line, speakers, button and
  logo, laid out again for a square, a wide cover and a thin header. Never one image cropped.
- **Type is typeset, not generated:** set in HTML in the brand's own font files and rendered by a
  browser. So this needs a shell with Chrome. Without one, hand over the fact sheet and the copy.

## Before you start

- You need the brand's website. Find its events or webinars page and the page for one event. If
  several are coming up and nobody said which, take the next one and say so.
- Ask who the event is for and where they are, if the person knows: it decides the time zones.
- Defaults: one set for one event. Three LinkedIn images, an event cover, an email header, a
  landing page header, a card for each speaker and a "starts tomorrow" reminder, with the copy.
- Agree a spending cap, and quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "webinar-promo-sets"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report it.

## The shapes

Checked against each platform's own pages. Check again before a big job: they change.

| Piece | Make it at | Shape | File |
|---|---|---|---|
| LinkedIn image | 1200 x 1200 | 1:1 | JPG or PNG, 5 MB or less |
| LinkedIn event cover | 1920 x 1080 | 16:9 | JPG or PNG |
| Email header | 1200 x 600, shown 600 wide | 2:1 | JPG or PNG, 1 MB or less |
| Landing page header | 2400 x 1000 | 12:5 | JPG or PNG, plus an art-only copy |
| Speaker card | 1200 x 1200 | 1:1 | JPG or PNG, 5 MB or less |

- **LinkedIn image.** From "Single Image Ads specs" in LinkedIn's ads guide. Around it: intro text
  cut after about 150 characters, a headline of 70, and a button from LinkedIn's list, which
  includes Register and Attend. The same file works as an ordinary post, as does a speaker card.
- **LinkedIn event cover.** From "Create a LinkedIn Event" in LinkedIn Help: the ratio must be
  16:9 and the width at least 480 pixels. LinkedIn names 1280 x 720; 1920 x 1080 is the same shape
  and sharper. If an upload refuses it, export 1280 x 720. An Event Ad uses the cover as its
  image; the ads guide lists 4:1 for it, but those running today carry 16:9 covers.
- **Email header.** No one rule covers every email tool. Most templates are 600 pixels wide and
  take images up to twice that, at 1 MB or less. Check the tool the person sends with.
- **Landing page header.** No platform sets this. Match the brand's current event page.

## 1. Read the event

**Write the fact sheet.** A file, `facts.md`, with a row for each fact and the page's exact words
beside it: the title with its capitals and punctuation; the format; the date, start and end time,
zone and length; each speaker's name, title and company, and whether the page shows their photo;
what attendees learn; the register button's wording. Note anything with conditions (a prize draw,
credits, a sponsor) and leave it out of the graphics unless the person asks: a prize needs terms.

**Five traps, each met in testing:**

- **Event pages are often built in the browser.** A plain fetch returns an empty shell. Load the
  page in headless Chrome and save the rendered page and a tall screenshot.
- **The time on the page may be in your zone, not the event's.** Many event pages rewrite the time
  for whoever is looking, and a headless browser looks from the machine's zone. One page showed
  2:00 AM for a 10:00 AM event. Find the true start in the page source (`startTime` or
  `startDate`, usually in UTC, and any named zone), convert with code, and check it against any
  time the page's own sentences state. If two sources disagree, ask.
- **A page may name no zone at all.** Then the zones in the date line are your choice: choose for
  the audience (a 10:00 UTC start is a European morning) and list them for the brand to confirm.
- **The page's code can hold another event's leftovers.** One page carried four hidden speaker
  tiles from an older event. Only what a visitor sees counts: read the speakers off the screenshot.
- **Work out the day of the week with code.** A wrong weekday sends people to the wrong day.

**The brand.** Take it from the event page first: the set has to match the page people land on.

- The font files behind the page's headings. A site declares more fonts than it uses: set the
  title in each candidate file, lay the results beside a crop of the page's heading, and pick
  the match, with its weight and letter spacing. Fonts from a foundry or a font service are
  licensed to the brand: say so when you deliver.
- The real logo, and the page's colours: its ground, its text, its button. A one-colour logo may
  be turned black or white by code to suit the ground, never another colour.
- **The event's own art:** the picture in the page's header, and the image the page gives when its
  link is shared (`og:image` in the source). One event's art still carried an older episode's
  number: take the drawing, never the words inside it.

**Their earlier event promotions.** Two places, both read by the brand's LinkedIn page (its url, or the name in it).

- **Its event ads.** `linkedin/ad-library/advertisers` with the page as `company` returns the
  advertiser id. Then `linkedin/ad-library/search` with that `advertiser_id` and
  `keyword: "webinar"` lists that company's ads and no one else's. A search by name as `company`
  matches loosely and has returned the wrong company. The result is long: save it to a file, and
  download a few of the images while their links are fresh.
- **Its event posts.** `linkedin/posts/by-account` with the page as `company` lists its posts,
  newest first: each one's words, link and date, but not its picture. Pick out the posts about
  earlier events by their words, then open two or three of their links in headless Chrome to
  see the graphics. If a post will not open, `linkedin/posts/search` with the brand's name and
  "webinar" as `query` returns links to pictures, for a sample of posts.

A brand that runs many webinars usually has a series look: follow it. A reference is for
structure. Its people, logo, art and words stay behind.

**Speaker photos.** These are real, named people, so the rules are strict.

- Use a speaker's photo only if the event page shows it, or the person sends it, at the largest
  size offered.
- Never make a face for a named person, and never run a real photo through an image model: one
  that "cleans up" a face changes it. Crop, resize and tone it with code only.
- If any speaker has no photo, or one under about 200 pixels, or one turned away from the camera,
  set every speaker in type: the name large, the title under it. All speakers get the same
  treatment.

## 2. Plan the kit and write the copy

The kit has seven parts. Write each once and reuse it word for word in every piece.

1. **The label.** Two or three words for what this is: "Live webinar", "In person, Austin". A
   short length is worth adding: "Live webinar · 30 min".
2. **The title.** The event's real title, never rewritten: the post, the email and the page must
   name the same event. If it is long, break it at its colon: one part large, the other small.
   The large part is the one a stranger understands fastest.
3. **The date line.** One line, the same everywhere: "Fri, Dec 11 · 1:00 PM ET".
   - Day of the week, month in letters, time, zone. "12/11" is two different days in two
     countries.
   - Write it as the audience does: "Fri, Dec 11 · 1:00 PM" in the United States, "Fri 11 Dec ·
     13:00" in most of Europe. Leave the year out unless the event is months away.
   - Show the audience's zone, or two for an audience across two: "1:00 PM ET / 10:00 AM PT".
     Never more than two.
4. **The speakers.** The name, then the title and company on one line, exactly as on the fact
   sheet. A title that is too long is left out, not shortened into one the person doesn't hold.
5. **The button.** One shape, one colour, the page's own wording. It is drawn on the landing page
   header and, small, on the LinkedIn images. Not on the event cover, where LinkedIn puts its
   own under it, and not in the email header: an email needs a real button that works when
   images are off.
6. **The logo.** The full wordmark, in the same corner everywhere.
7. **The key visual.** One picture or motif that every piece shares. Step 3 makes it.

**When room runs out, parts leave in this order:** the button, the speakers' titles, the speakers,
the label. The title, the date line and the logo stay in every piece.

**The three LinkedIn images** differ in what leads, so the person can test which fills seats:

- **A, the title.** The event's name and the date line, large.
- **B, the takeaway.** What a person leaves with, in the page's words: its strongest promise cut
  to ten words or so, or for a round-up its list as three short lines, the title small above.
- **C, the speakers.** Who is talking, with the title smaller. This is the line-up card.

**The reminder** is the same design with two parts changed, the label and the date line.

- **Starts tomorrow:** the label becomes "Tomorrow", set on the button's colour so the change is
  seen. The date line keeps its date, "Tomorrow, Dec 11 · 1:00 PM ET", because "tomorrow" alone
  is wrong for half the world. The line is now longer: break it after the date, don't shrink it.
- **Today:** "Live today · 1:00 PM ET". **On demand now:** the label "On demand", the date line
  "Watch the recording" with its length, the button "Watch now", and nothing that was true only
  live. Make it only once the page offers the recording.
- A reminder is true on one day: put that day in the file name. The default set makes "starts
  tomorrow" from image A. Offer the rest.

**The copy for each channel,** with a character count beside each line:

- **LinkedIn post or ad,** for each of A, B and C: intro text whose point lands inside 150
  characters, a headline of 70 or fewer, the button (Register for a webinar, Attend in person).
  The intro says who it is for and why now. It doesn't repeat the image.
- **LinkedIn event:** the name, a short description, alt text for the cover.
- **Email:** a subject of 50 characters or fewer, a preview line, alt text for the header, two or
  three sentences, the list of what attendees learn, and the button's label, colour and corner
  radius. Many inboxes hide images at first, so the title and date line are also live text.
- **Landing page:** the heading, the date line, one support sentence, the button.
- **Each speaker:** a short first-person post, marked as a draft for them to change: the event,
  the date, what it covers. Never write an opinion or a quote for a named person.
- **The reminder:** two lines for the post.

## 3. The key visual

One subject on a flat ground can be placed in any shape. A full scene can't: a crop that works at
1:1 fails at 12:5. So the key visual is one object or drawing, placed by code.

**The ground first.** Take it from the page's own colours. A feed is white, so the page's dark
tone or its strongest colour usually holds an edge better than white does.

**Then choose the visual, in this order:**

1. **The event's own art.** If the page has a picture made for this event, use it: nothing matches
   the page better, and it is free. A drawing on a flat colour can be cut out by code (make
   every pixel near that colour clear), or take that colour as your ground.
2. **The brand's series look.** If their earlier event graphics share a kind of picture (a line
   drawing, a glass shape, a pattern), make a new one of that kind.
3. **The real product,** for a walkthrough: one real screen, cropped to one part, as in
   `linkedin-image-ads`.
4. **A new picture:** one object that stands for the topic, in the brand's own style.

To make one (cases 2 and 4), read the endpoint's schema with `endpoint_get` first.

- A photographic or glassy object for a black or white ground: `google/nano-banana-3` at 1:1
  and 2K, with two of the brand's own pictures as references. Ask for "the same material as the
  shapes in image 1 and image 2", the subject "whole, in the centre, clear space on every side",
  and a "seamless plain backdrop in exactly #000000 pure black, no floor, no cast shadow".
  Place it with a blend, screen on black or multiply on white, and no edge shows.
- A drawing or an object for a coloured ground: `google/nano-banana-3` with
  `background: "transparent"` and the brand's own drawings as references: "the same line weight
  and flat colours as image 1, a new subject".
- One subject, in plain words. No people standing in for the speakers, no audience, no laptop
  showing a video call, no glowing shape for "AI", no words.
- Trim the picture to its subject with code, so the page places it by its true box.

## 4. Lay out and render

Build one HTML page for each piece at its CSS size, from one shared stylesheet, so no piece can
drift: one ground, type family, logo corner and button shape, and a margin of 6 to 10 percent
of the short side. The date line takes the accent colour or the heaviest weight, so the eye
finds it second.

**Each shape, and what it holds.** Sizes are for the canvas named.

- **LinkedIn image, 1200 x 1200.** A phone shows it at a third of its size, so nothing is under
  36 pixels. Logo top left, label top right, the title at 110 to 150, the date line at 44 to 50
  under it, the key visual lower right and running off the edge, the button small at lower left.
- **Line-up card (C), 1200 x 1200.** The title at 56 to 76 and the date line, then a row for each
  speaker down the left: the name at 56, the title line at 34 or more, and a photo circle of 120
  to 170 if there are photos. Beyond four speakers, names only.
- **Speaker card, 1200 x 1200.** The label "Speaker", the name at 100 to 120 with the title line
  under it (and the photo above it, a circle of about 380), then at the foot the event title at
  50 and the date line. One for each speaker.
- **Event cover, 1920 x 1080.** The feed shows it about 550 pixels wide: the title at 160 or
  more, the date line at 60, nothing under 44. Logo, label, title, date line, key visual.
- **Email header, 1200 x 600.** A phone shows it about 350 wide: the logo, the title at 86 or
  more, the date line at 48, a small key visual, nothing under 44. Give it a solid ground, never
  a clear one: inboxes in dark mode put clear images on black.
- **Landing page header, 2400 x 1000.** A small logo, the label, the title at 140 or more, the
  date line at 60, the button, the key visual large on the right. Keep the words in the left 55
  percent. Also save an **art-only copy**, the same ground and key visual with no words: the
  page's builder sets the title over it as live text, which a phone can reflow.

**Rules that hold across shapes:**

- Break the title's lines, and a long name, by hand in each shape.
- The key visual sits in the same corner in every piece. Words never run over it: if they meet,
  move or shrink the visual, not the type.
- Speakers' photos: circles of one size, cropped by hand so the face fills about half the circle
  and the eyes sit at the same height. Sent photos never match, so make them all greyscale with
  code: that alone makes them look like one set.
- **Have each page check itself:** a few lines of script that report any text box or logo that
  crosses the margin, touches the key visual's box, overlaps another, or is under the smallest
  size for that shape. It caught a date line over the picture, a logo under a label and a
  button off the canvas, each missed by eye.

**Render** each page with headless Chrome:

- `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars --window-size=1200,1200
  --screenshot=out.png page.html`, with the window set to the piece's size, a fresh
  `--user-data-dir` for each render and a time limit.
- Save flat colour and type as PNG, anything photographic as JPG at quality 92 with colour
  subsampling off. Name each file with the brand, the event, the piece and the size, such as
  `acme_q4-update_linkedin-a_1200x1200.png`. A reminder's name carries the day to post it.

## 5. Check the set

Lay every piece on one sheet beside the screenshot of the event page. Then check:

- Every fact matches the fact sheet, letter by letter: the title, each name, each job title, the
  date, the weekday, the time, the zone. Search the saved page for each string with code.
- The time is the event's, not your machine's. Convert it once more from the page source.
- The title and the date line read the same in every piece. The reminder is true for its day.
- Each file is its exact size and under its limit, measured with a tool.
- At a third of its size, every word in the LinkedIn images and the email header still reads.
- One family: one ground, one type family, the logo in one corner. No word touches the key
  visual or an edge. The art-only header has no words in it.
- Speakers are all shown the same way. Every photo is the page's own. No generated face.
- No prize, credit, partner logo or "free" that nobody asked for or the page doesn't state.

Then have `google/gemini-4-argon` look at the sheet and the page's screenshot in one question: "List every difference between the event page and the graphics: title, date, time, zone, names, job titles. Then, as a stranger to this brand: what is this, when is it, and what looks wrong?" Treat its answer as a lead, not a verdict. If it can't run, say so when you deliver. Fix what fails.

## 6. Deliver

- **The files** in one folder, and a zip of it. `asset_upload` takes pictures, not zips, so hand
  over the zip itself.
- **One image of the whole set**, uploaded with `asset_upload` so there is a link to share.
- **A mockup of the set in place**, also uploaded: the same event on three screens, drawn in HTML
  at a device scale of 2, with the finished files placed by code.
  - A phone with a feed post holding image A: the brand's mark and name, "Promoted", the intro
    text, the image, the headline with the page's domain, the button.
  - A phone with the email open: the subject, the header, then the title, date line, list and
    button as live text. And a browser window with the landing page header at the top.
  - The phone is an iPhone 17 Pro: a screen of 402 by 874 points in a dark rounded frame with the
    pill-shaped camera cut-out. Grey placeholder rows fill the rest. Never LinkedIn's name or
    logo, an email app's name, or any name but the brand's and the speakers'.
  - It is also a test: if the intro text is cut or the header's words are too small, fix them.
- **The copy sheet** from step 2, with character counts and alt text for each image.
- **The fact sheet**, and what the brand should confirm before posting: each speaker's name,
  title and photo, the time in each zone, any zone you chose, anything on the page that looks
  out of date, and any font licensed only to the brand.
- **When to post each piece.** LinkedIn advises setting an event up two to four weeks ahead;
  the reminder goes out the day before.
- **What it cost**, from `spend_get` with the job's budget tag.
- Offer more: the "today" and "on demand" versions, or the image the page gives when its link
  is shared (1200 x 627, laid out like the email header).

## Watch out for

- A wrong time: the costliest fault, and the one a machine in another zone makes most easily.
- "Limited seats", "selling fast", a count of people registered: only if the page says so today.
- Another company's logo or product, a customer's name or a sponsor: only when asked.
