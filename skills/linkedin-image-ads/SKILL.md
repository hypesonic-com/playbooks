---
name: linkedin-image-ads
description: "Make single image ads for LinkedIn from a B2B brand's website: three sponsored content ads, each built on one sourced proof point, at 1200 x 1200 (1.91:1 and 4:5 on request), with the intro text, headline and call to action for each. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "LinkedIn image ads"
  tags: "linkedin, b2b, single-image, static, image, sponsored-content, saas"
  homepage: "https://www.hypesonic.com/playbooks/linkedin-image-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# LinkedIn image ads

Use this when someone wants image ads for LinkedIn: the single image ad, one picture in the feed
with a few lines of text around it, usually for a B2B product or service. It does not make
carousels, document ads, video ads or message ads. For those, look with `playbook_search`; if
nothing fits, say so and offer this format.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the reader.
They are at work, between two tasks, and they have seen every vendor slogan there is. On a phone
the picture is shown at about a third of its size. So the ad has one job: give this person one
concrete reason to believe, and say plainly what the thing is.

Everything below is how strong sets were made. Treat it as what usually works, not as a script:
where it says "maybe" or "usually", use your judgment for this brand.

Four things make a LinkedIn ad look like an agency made it:

- **One proof point, not a slogan.** A number, a named result or a named kind of customer, taken
  from the brand's site. "85,000+ businesses" beats "the future of finance".
- **Every claim has its source beside it.** You keep a claims sheet from the first minute, and
  every fact in every ad points to a line on it. B2B buyers check, and so do legal teams.
- **It says what the thing is.** A stranger can name the category (expense software, a payroll
  service, an ad tool) from the image alone.
- **Type is typeset, not generated.** The copy is set in HTML in the brand's own font files and
  rendered by a browser, large enough to read on a phone.

This playbook needs a shell with a browser (Chrome) to render the ads. Without one, stop after the
pictures are made and hand over the pictures, the copy and the claims sheet.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask who the buyer is (job title, size of company) and where the click goes (a page on the site,
  or a LinkedIn Lead Gen Form), if the person knows. If not, work both out from the site and say
  what you assumed.
- Defaults when nobody says otherwise: three ads, each on a different proof point, each one image
  at 1:1 (1200 x 1200), with intro text, a headline and a button for each. Other ratios only when
  asked.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`.
- Pass `playbook: "linkedin-image-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

These are LinkedIn's rules for single image ads. Check them before a big job against LinkedIn's own
pages: "Single image ads advertising specifications" in LinkedIn Marketing Solutions Help, and
"Single Image Ads specs" in LinkedIn's ads guide, which lists the buttons. The two pages don't
always agree; where they differ, the numbers below are the stricter ones.

| Shape | Make it at | Allowed range | Where it shows |
|---|---|---|---|
| Square, 1:1 | 1200 x 1200 | 360 x 360 to 4320 x 4320 | Desktop and phone |
| Horizontal, 1.91:1 | 1200 x 628 | 640 x 360 to 7680 x 4320 | Desktop and phone |
| Vertical, 4:5 | 1080 x 1350 | 360 x 640 to 2430 x 4320 | Phone only |

- File types: JPG or PNG, 5 MB or less. LinkedIn also takes GIF; this playbook makes stills.
- LinkedIn's own recommended size for 4:5 is 720 x 900. 1080 x 1350 is the same shape, inside the
  allowed range, and sharper on a phone.
- A vertical image is never shown on desktop. Don't deliver 4:5 alone.

| Text | Keep it to | Hard limit | Where it sits |
|---|---|---|---|
| Intro text | 150 characters | 3,000 | Above the image. Cut with "see more" after about 150 |
| Headline | 70 characters | 200 | Under the image, beside the button |
| Description | 70 characters | 300 | Only outside the feed, on LinkedIn's partner sites |

- Characters include spaces and punctuation.
- Any legally required wording goes in the intro text. That is LinkedIn's own instruction.
- **The button** comes from a fixed list: Apply, Download, View Quote, Learn More, Sign Up,
  Subscribe, Register, Join, Attend, Request Demo.
- Alt text is optional. Write one line for each ad.

## 1. Research the brand

This step costs almost nothing and decides the quality of everything after it.

- **The site.** Read the home, product, pricing, customers and about pages. If the site refuses a
  plain fetch, load it in a headless browser and read the page it renders.
- **The claims sheet.** Start a file, `claims.md`, with a row for every claim, number, customer
  name and offer you might use. Five columns: an id, the claim in the site's exact words, the
  page, what it is about, and its qualifiers and small print.
  - Copy the words exactly, with their qualifiers: "up to", "on average", an asterisk and what it
    leads to, the date of a study.
  - "What it is about" matters more than it looks. A brand often sells several things, and a
    number under one of them (a service arm, an older product, one plan) is not proof for
    another. Write down which product each claim sits under, and use it only for that.
  - This sheet is the only source of facts. If a fact is not on it, it is not in an ad.
- **Fonts.** Find the brand's real font files: the ones the client sent, or the files behind the
  site's font rules. Check which fonts the headlines actually use and at which weight: many B2B
  brands set headlines in regular, not bold. Never use a look-alike without saying so. Fonts from
  a font service or a type foundry are licensed to the brand: say so when you deliver.
- **Logo and colours.** Take the real logo, as an SVG if there is one, and the real colours from
  the site's styles. A logo drawn inside the page may take its colour from the text around it:
  set the fill yourself.
- **Real screens.** For software, collect real pictures of the product: the product images on the
  site, the docs, a public demo. Take your own screenshots at three times scale, so a crop stays
  sharp when enlarged. Product pictures on a site often animate: take the screenshot a few times
  and keep the frame that shows the most.
- **Their own LinkedIn ads.** `linkedin/ad-library/search` lists a brand's public LinkedIn ads.
  - Pass the brand's name as `company`. It matches by name, so other brands with similar names
    come back too: check `advertiser` on every result.
  - There is no filter for format. A page holds about 24 ads of every kind. Keep the ones whose
    `type` is "Single Image Ad".
  - The first page is the newest ads and may hold no image ads. Add a `keyword` (the buyer, such
    as "finance teams", or the product) or a date range, or take the next page with `cursor`.
  - Dates and impressions come back only for some ads. Without them, repetition is the sign of a
    winner: one picture under many ad ids, or one picture kept while the intro text changes.
  - Image links expire. To keep an ad, run `linkedin/ad-library/get` with its id: it saves the
    image as an asset. Then look at it.
  - Nothing found usually means the brand has run no LinkedIn ads lately: go on.
- **References.** Run the same search on a few other brands: competitors, and B2B brands known
  for good advertising. Keep three to five single image ads, and for each note the one thing
  worth taking: how the proof is set, how a screen is cropped, how little copy it uses. A
  reference is for its structure. Its product, logo, people and words stay behind.

## 2. Choose the proof points and write the ads

Do this before any picture is generated. It costs nothing to drop an idea here.

**What counts as a proof point.** Something a sceptic could check. From strongest to weakest:

1. A result with a number: time saved, cost cut, a rate improved.
2. A scale number: customers, users, volume handled.
3. A named kind of customer: an industry, a role, a size of company.
4. A plain fact about the product: the price, the free plan, what it connects to.

Not proof: "leading", "trusted", "powerful", "all-in-one", "the future of". If the site has
nothing checkable, the fourth kind always exists: say exactly what the product is and costs.

**Rules for claims.** These are where B2B ads go wrong.

- The claim is about the thing you are advertising. Check the "what it is about" column.
- A customer's name or logo is that customer's property, even when the brand's site shows it. Use
  one only when the person asks, and list it for the brand to confirm.
- A customer quote, if used, is word for word, with the name and title as the site gives them,
  and goes on the confirm list. Never put a generated face beside a real person's words.
- A number you worked out yourself (a count, a sum, a percentage) is not on the site. Use the
  site's own words, or put it on the confirm list.
- A result claim ("customers grow 3x faster") makes a sceptic ask whether the product caused it.
  Read the page behind the number. If the brand says what the figure does and doesn't show, that
  caveat travels with the claim, and the source is named in the image.
- Finance, health, legal, hiring and insurance claims often carry required wording. Take it from
  the site and put it in the intro text.

**Three ads, one system.** The three share one design: the same colours, type, logo position and
grid. They differ in one thing, the proof point, so the person can test which proof wins. The
picture follows the proof.

- Name them A, B and C, and write down what each one is testing.
- If the brand has only one strong proof point, hold it and vary the angle: the problem it ends,
  the result it gives, the offer.
- If the person wants a strict test of the words alone, keep one picture across all three.

**The parts of the ad, top to bottom, and the job of each.** No sentence appears twice. The easy
mistake is to say the proof point in the intro text, again in the image and again in the headline.

1. **The brand's name and logo**, with "Promoted". LinkedIn adds this.
2. **The intro text.** What the image has no room for: who it is for, the problem, how the product
   answers it. The number may come back here once, in passing. Keep all of it within 150
   characters when you can, so nothing is cut. Open with the buyer or their problem, not with the
   brand's name, which already sits right above.
3. **The image.** The proof point, large, and what the product is.
4. **The headline.** What the click gets: "See Acme on your own numbers". 70 characters or fewer.
5. **The button.** Match it to where the click goes: Request Demo for a demo page, Sign Up for a
   free plan or trial, Download for a guide. Learn More when nothing else is true.

**The image, written for the phone first.** At a third of its size, a 36 pixel line of type
becomes 12 pixels. That sets the limits:

- **One line that carries the proof**, eight words or fewer. If the proof is a number, the number
  leads. "85,000+ businesses run on Acme" is a complete image headline.
- **Maybe one support line**, six words or so, usually to say what the product is.
- **The category is in the words, every time.** Cover the logo and read the image: does it still
  say what kind of product this is? A person at a laptop could be selling anything, and so could
  a chart. "Nothing spends without your approval" over a person at a desk read as an expense
  card, not an ad tool, until it became "No ad spend without your approval". If neither line has
  room for the category, set three or four words beside the logo.
- **The logo.** Small, in a corner. The brand's name is already above the image.
- **Maybe a source or qualifier line**, when the claim needs one to be true. It must be readable
  too, so keep it short.
- No button drawn in the image, usually: LinkedIn puts its own under it. No paragraphs, no
  bullet lists, no second message.

**The picture.** Software and services have nothing to photograph, so decide what the picture is.
Four kinds work. Choose for each ad the one that shows its proof:

- **The real screen.** Best when the proof is what the product does. A real screenshot, cropped to
  one part (one card, one row, one panel) and enlarged until its own text reads on a phone. A
  whole dashboard at this size is grey noise.
- **A person in the buyer's role.** Best when the proof is who uses it. One person, in a workplace
  the buyer would recognise as their own, in the middle of a task. They stand for the audience
  and are never presented as a customer: no name, no title, no quote beside them. This kind is
  the weakest at saying what the product is, so the words must do it.
- **Type with one graphic.** Best when the proof is a number or a price. The number, set very
  large, is the picture. One graphic at most: the brand's own shape or pattern, or a real crop of
  the product.
- **A chart of a real number.** Only when the site gives every value the chart shows: a before and
  an after, the brand and the average. Two or three bars, drawn to scale, each labelled with the
  site's figure, the source in a line beneath. One number is a type ad, not a chart. Never draw a
  line that rises through data you don't have.

What never works: an invented dashboard with made-up figures, a glowing abstract "AI" shape, a
handshake, a stock team around a laptop.

**Copy.** Clear beats clever, and specific beats both.

- Write the way the buyer talks at work. Avoid unlock, elevate, seamless, effortless,
  game-changer, supercharge, and "AI-powered" with nothing after it.
- No em dashes, no hashtags, no full stop needed on an image headline.
- Don't open the intro text with "We're excited". Speak to the role, not to what LinkedIn knows
  about the reader.

Write the plan as a table: for A, B and C, the proof point and its claim ids, the image headline,
the support line, the picture and its kind, the intro text, the headline, the button and the
description, with a character count beside each text. If anyone is there to look, show it and get
a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. Ask for 1K when the picture
fills half the image or less, and 2K when it fills the whole square.

- **The real screen.** Start with the screenshot itself. Crop it to the one part you need and use
  it as it is: it is exact, and it costs nothing.
  - Crop on clean edges. Half a picture, a cut-off word or a sliver of the next panel reads as a
    rendering fault. If something dim sits behind the part you want, crop tighter or darken it
    away, and leave the words and figures untouched.
  - Check the crop holds nothing it shouldn't: a real customer's name, another company's logo, a
    person's photo, a button that makes the ad look clickable in two places. A company named in
    the brand's own sample data (the shop in a sample transaction) can stay as the site shows it:
    list it for the brand to confirm.
  - If the screenshot is too small or cluttered to crop, have `openai/gpt-image-2.6/sunburst`
    redraw that one part with the screenshot as image 1: "the same card, the same words and
    figures, larger and cleaner". Then compare every word and number with the real one. A figure
    the model changed is an invented figure.
- **A person.** Make the person with `higgsfield/soul-v2`: ask for four takes and pick one. Give
  them a specific, styled outfit that fits the job and the kind of company, down to the shoes.
  Then pose and place them with `google/nano-banana-3`, with the chosen take as image 1.
  - Describe a real workplace for this buyer, with real, named objects: "a desk in a small
    startup office in the evening, a 14-inch MacBook Pro in space black, a paper notebook with
    handwritten notes, a white mug, an iPhone 17 Pro". Not "a modern office".
  - They are doing something: reading a screen, writing, mid-conversation. Not smiling at the
    camera, which reads as stock. Any screen in the picture is turned away or dark, so the model
    can't invent an interface.
  - Say where the empty area for the type is, and ask for a plain wall there in the brand's own
    dark or light tone, so the photograph shares a ground with the other two ads.
- **Type with one graphic.** The number and the words are typeset in step 4. For the graphic, use
  a real crop of the product or the brand's own shapes drawn in HTML or SVG.
- **A chart.** Draw it in HTML or SVG, in the brand's colours and fonts, from the exact figures on
  the claims sheet. An image model never draws a chart: it will change the numbers.
- For more on making people, objects and screens look real, read the `meta-static-ads` playbook
  with `playbook_get`.

**Look at every picture before you use it.** Hands, eyes and teeth. Garbled text on screens,
badges, whiteboards and book spines. Logos the model invented. Then shrink it to 400 pixels wide
and look again. Allow two retakes; if it still fails, change to a different kind of picture.

## 4. Lay out and render

Build each ad as an HTML page at exactly 1200 by 1200 CSS pixels: the picture as an image, the
copy as text in the brand's font files, and the real logo file.

- **Layout.** Usually the logo in a top corner, the type in the top or left half and the picture
  in the rest. Use the same grid for all three ads, so they read as one family.
- **The ground.** The feed around the ad is white and pale grey. An image that is mostly white
  loses its edges there, so prefer the brand's dark tone or its strongest colour as the ground,
  and keep the one bright accent for the proof.
- **Type sizes on the 1200 pixel canvas.** The image headline 80 to 130 pixels. A lone proof
  number can go to 300. The support line 44 to 56. Nothing under 36, the source line included. If
  the copy doesn't fit at those sizes, cut words, not type size.
- Type over a photograph sits on a calm area, or on a soft gradient of the photograph's own dark
  tone. Keep type and the logo at least 60 pixels from every edge.
- **A screenshot crop** gets the treatment the brand's own site gives its screens, usually rounded
  corners. Size it so the text in it that matters is 28 pixels or taller on the canvas. If it
  can't be, crop to less of the screen.

**Render** each page with headless Chrome at a device scale of 1, so the file comes out at the
exact pixel size.

- Resize each picture to the pixel size it is shown at before the page uses it, with a good
  filter such as Lanczos.
- This usually works: `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars
  --window-size=1200,1200 --screenshot=out.png page.html`. Give each render its own fresh
  `--user-data-dir` and a time limit. A shared profile can hang.
- Save an ad with a photograph as JPG at a quality of about 92 with colour subsampling off
  (4:4:4). Save an ad of flat colour, type and screen crops as PNG. Both come out far under 5 MB.

Name each file with the brand, the letter, the proof and the size, such as
`acme_a-customers_1200x1200.png`.

**Other ratios, when asked.** Recompose; never crop or stretch the square.

- **1.91:1 at 1200 x 628.** A wide, shallow frame: the type on the left, the picture on the
  right. Cut the support line before you shrink the headline.
- **4:5 at 1080 x 1350.** A stack: type at the top, the picture below and larger than in the
  square. Deliver it with the 1:1 or the 1.91:1, never alone.

## 5. Check every ad

Look at each ad at full size, then at 400 pixels wide, which is about what a phone shows.

- The pixel size is exact and the weight is 5 MB or less. Measure both with a tool.
- At 400 pixels wide, every word in the image still reads.
- With the logo covered, a stranger can say what kind of product it is and why to believe it.
- One proof point in each ad, and the three look like one family.
- Every fact, in the image and in the text around it, points to a row of the claims sheet, with
  its qualifiers, and that row is about the thing being advertised.
- The intro text is 150 characters or fewer, or its point lands before character 150. The headline
  and the description are 70 or fewer. Count them with a tool.
- The button is from LinkedIn's list and matches where the click goes.
- The intro text, the image and the headline each say something different.
- The real logo and the real fonts. Every word spelled right.
- No signs of generation: waxy skin, extra fingers, warped text, invented logos.
- Every word and figure inside a product screen matches the real screenshot, and no crop ends on
  half a picture or a cut-off word.
- No person is shown as a customer, and no real person's face appears.
- Nothing in the image imitates LinkedIn itself: no fake reactions, "see more" or buttons.

Then have `google/gemini-4-argon` look at the ads shrunk to 400 pixels wide, as an ordinary viewer who has never heard of the brand: who is this from, what do they sell, what is the one claim, is every word readable, and does anything look wrong or like an ad for something else? One call can take all three images. It catches real faults: an ad that reads as a different kind of product, a crop that looks broken. Treat what it says as a lead, not a verdict.

Fix what fails. An ad that can't be made to work is better left out and named than delivered weak.

## 6. Deliver

- **The files**, in one folder, and a zip of the folder, wherever the person asks for them.
  `asset_upload` takes pictures, not zips, so hand over the zip itself.
- **One image of the whole set**, the three ads side by side with their letters, uploaded with
  `asset_upload` so there is a link to share.
- **A mockup in the feed**, also uploaded. Build a feed page in HTML for a made-up professional
  network and put one ad in it as it would run: the brand's small mark and name with "Promoted"
  under it, the intro text, the image, the headline with the site's domain, and the button.
  - For a phone: a page 402 pixels wide and 874 tall, rendered at a device scale of 3, which is an
    iPhone 17 Pro's screen. Put a plain phone frame around it in HTML: rounded corners, a thin
    dark edge, the pill-shaped camera cut-out at the top.
  - For a laptop: a feed column about 555 pixels wide in a 1440 by 900 window.
  - Fill the rest of the feed with grey placeholder posts. Never LinkedIn's name or logo, and
    never a real person's or company's name other than the advertiser's.
  - The mockup is also a test. If the intro text or the headline is cut in it, shorten it.
  - Maybe also place the phone in a hand in a real scene with `openai/gpt-image-2.6/sunburst`,
    giving the mockup as image 1 and asking for "exactly the screen from image 1". The model
    redraws the screen, so call it an illustration, not a proof.
- **The copy for each ad**, ready to paste into Campaign Manager: intro text, headline,
  description, button, alt text and a suggested ad name, each with its character count.
- **The claims sheet**, and beside each ad the ids of the claims it uses. This is what lets the
  brand's legal reviewer say yes quickly.
- **What each ad is testing**, in a line each, and **what it cost**, from `spend_get` with the
  job's budget tag.
- Anything the brand should confirm before the ads run: customer names, quotes, numbers you
  worked out, names inside sample screens, offers that may have ended, and any font licensed
  only to the brand.
- Offer more: the 1.91:1 and 4:5 versions of the winners, three more proof points, or the same
  proof for a second audience.

## Watch out for

- No invented statistics, reviews, quotes, prices, awards, customers or partnerships.
- A number that belongs to one product or service is not proof for another.
- No invented dashboards and no made-up figures inside a screen.
- No real people's faces. No generated person presented as a customer or an employee.
- No comparison with a named competitor unless the site makes it and gives the basis.
- Real objects, not invented ones: name the exact laptop, phone or chair, and keep it a prop.
- For plain clothes, say "plain, no print, no numbers, no lettering", or the model adds its own.
- If a picture comes back empty or refused, reword the scene. It is usually a harmless word read
  the wrong way.
