---
name: menu-boards
description: "Make a restaurant menu board from the restaurant's website: a digital menu screen (1920 x 1080 TV menu, one screen or a row) and a print-ready printed menu (Letter or Tabloid), every item, price and calorie count copied exactly, food pictures made only from the restaurant's own photos. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Menu boards"
  tags: "menu-board, restaurant, digital-signage, menu, print, food, static, qsr"
  homepage: "https://www.hypesonic.com/playbooks/menu-boards"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Menu boards

Use this when a restaurant, cafe, bar or food truck wants its menu on a screen above the counter,
on paper, or both. It makes still menus. For a poster about one offer, read `flyers-and-posters`
with `playbook_get`.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the
customer: third in the queue, ten to fifteen feet from the screen, with half a minute to choose.
They look for a section, then a dish, then its price. A menu board is not an ad. It is a price
list people act on, so a wrong price or a picture of a dish the kitchen does not make is worse
than no board.

Everything below is how strong sets were made. Treat it as what usually works, not as a script:
where it says "maybe" or "usually", use your judgment for this restaurant.

Three things make a menu board right:

- **Every word and number is the restaurant's own.** Names, descriptions, prices and calories go
  from the restaurant's site into one data file, and every page is built from that file by code.
  Nothing is typed into a layout by hand, so nothing can drift.
- **The food in the pictures is the food they serve.** A picture is made only from the
  restaurant's own photo of that dish. A dish with no photo gets no picture.
- **It reads from the queue.** The distance decides the type size, and the type size decides how
  many items one screen holds. Usually that is about twelve, not forty.

This playbook needs a shell with a browser (Chrome) and Python with Pillow. Without them, hand
over the data file, the pictures and the plan.

## Before you start

- You need the restaurant's website. Ask once, in one message, and use the defaults if nobody
  answers:
  - **Which location?** Prices often differ by location. Default: one location shown on the
    site. Name it everywhere.
  - **How big is the screen and how far is the queue?** Default: a 55 inch screen read from 10 to
    15 feet.
  - **Who prints the menu?** Default: files for a print shop and for an office printer.
  - **Which dishes to feature?** Default: version A features a dish the site marks as new or for
    a limited time, version B a long-standing one. You cannot see what sells, so say that.
- Defaults: one 1920 x 1080 screen and one printed page, each in two versions that differ only in
  the featured dish, a view of the screen as seen from the queue, and a mockup above a counter.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "menu-boards"` on every `run` call, an `idempotency_key` on paid ones, and one
  `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: what is done, the run ids, what was spent.

## The specs

**The screen.** Read today on the help pages of several signage players: 1920 x 1080 pixels,
landscape, JPG or PNG. Some players take nothing larger. Before a real install, read the
"supported media" page of the player the restaurant uses.

- A 4K screen takes the same layout at 3840 x 2160. An upright screen is 1080 x 1920 and a new
  layout. A row of screens is one 1920 x 1080 file for each screen.
- Keep every word 54 pixels or more from each edge. Some TVs crop the edge of the picture.

**Type size comes from distance.** Two signage guides read today agree closely. On a 1080 pixel
tall layout shown on a 55 inch screen: item names 48 pixels or more at 10 to 12 feet, 64 at 15
to 18 feet. A capital letter one inch tall reads from 10 feet with ease and from 20 at most.

- One inch on a 16:9 screen is 1080 divided by (0.49 times the diagonal) pixels: 40 on a 55 inch
  screen, 51 on a 43 inch, 34 on a 65 inch. A smaller screen needs larger type for the same
  distance.
- What one screen held in tests, with a featured dish taking the left third: 12 items in two
  sections with names at 48 pixels and numbers at 38. At 64 pixels that falls to about 9.

**Calories, in the United States.** A chain with 20 or more locations under one name must show
calories on menus and menu boards. Read today in the rule itself, 21 CFR 101.11, and on the
FDA page "Menu Labeling Requirements". Check both before a real job:

- The number sits next to the name or the price, in type no smaller than the name or the price,
  whichever is smaller, and as easy to see as the name.
- "Calories" or "Cal" stands above the column, or beside each number at the number's size.
- At the bottom of a menu board, and of each page of a menu, in type no smaller than the
  smallest calorie number: "2,000 calories a day is used for general nutrition advice, but
  calorie needs vary." and "Additional nutrition information available upon request."
- Two sizes of one item: a slash (150/250). Three or more: a range (100-250).
- Copy the site's calorie numbers as they are. Don't round them, and leave a blank where the
  site gives none: say on delivery which items have none.
- A small independent restaurant is usually not covered. If its site shows calories, show them
  and follow the same rule. You are not the restaurant's lawyer: say on delivery that the
  restaurant confirms what its board must carry, and check state and city rules too.

**The printed menu.** Letter (8.5 x 11 inches) or Tabloid (11 x 17). The print recipe is in
`flyers-and-posters` (read it with `playbook_get`): 0.125 inch bleed on every side, words 0.375
inch inside the file edge, 300 dpi, CMYK, PDF, plus a plain file for an office printer.

- Read at arm's length: names 9.5 to 11 points, numbers 8.5 to 9.5, descriptions 7.5 to 8,
  nothing under 7.
- What fitted in tests, in three columns: Letter held 66 items as name, calories and price with
  a line about each section. Tabloid held 60 items, 29 of them with full descriptions.

## 1. Get the menu, exactly

- **Find the page with prices.** A chain's main menu page often shows none. Look for a page for
  one location, or the menu inside online ordering. Use the page for the location the board
  hangs in.
- **Look for the menu as data first.** Many restaurant pages carry a block of structured data
  (type "Menu", with sections and items) that lists each item's name, description, price,
  calories and photo. It is exact and it is in menu order. Otherwise load the page in a headless
  browser and read what it renders.
- **If you cannot read a price, there is no price.** Never take one from a delivery app, a review
  site, an old photo or memory: they are marked up or stale. Never guess at the addresses of the
  ordering system behind the site. Ask the person for the price list. If nobody answers, build a
  proof: price cells empty, "PROOF, prices not set, not for display" in red on every page, and
  PROOF in every file name. One test brand ended this way.
- **Build one data file.** The restaurant, the location, the page and the date you read it. Then
  each section in the site's order with the site's line about it, and for each item: name,
  description, price, calories, the photo's address, and any label the site gives it (New,
  Limited time, Vegetarian).
  - Copy, don't retype. Names keep their capitals, accents and marks such as ® and ™.
  - Never add a dish, merge two sizes, rename or reword. A description may be shortened only by
    cutting whole parts off its end, such as the allergen sentence, and only on the screen.
  - An asterisk keeps its footnote, on the same page.
  - Leave off what is not sold at the counter: items marked online only, catering boxes, cutlery.
- **Two pages of one site can disagree.** In a test the main menu page and the location page gave
  different calories for the same bowl. The location's page wins. Say that they differ.
- **Fonts.** Find the real font files behind the site's font rules. Brands often have a display
  cut and a text cut of one family: take both. Fonts served by the site are licensed to that
  site: say so on delivery.
- **Logo and colours.** The real logo file, as SVG. If the site has only a symbol and no
  wordmark, use the symbol. Don't typeset the name to pass as a logo.
- **Photos.** Download the full-size photo of each dish you may feature. Check each one shows the
  dish named: file names mislead.
- Maybe see which dishes the restaurant pushes, to pick what to feature:
  `instagram/posts/by-account` for its posts, `meta/ad-library/search` for its ads.

## 2. Plan the board

- **Count before you design.** Take the type size for the distance, then count rows. The screen
  takes the sections most people order from, usually the main dishes. The rest goes on a second
  screen or stays on the printed menu, which holds everything. Say on delivery what the screen
  leaves off. Never shrink the type to squeeze a section in.
- **Order.** Sections in the site's order, items in the site's order. Don't sort by price: a
  column sorted by price teaches people to shop by price.
- **One featured dish per screen.** It gets the picture, its label from the site, its name, its
  full description, its price and calories, in a panel taking the left third. Its row in the
  list is tinted. The list itself is the same in both versions.
- **The two versions differ in the featured dish and nothing else,** on the screen and on paper.
- **Prices.** The site's figures to the cent, in one format everywhere: cents always shown,
  right-aligned in a column of equal-width figures, no rows of dots. Boards usually drop the
  dollar sign. Keep it if the person prefers. Never round 16.95 to 17.
- **A row of screens.** One group of sections per screen, mains where the queue forms, drinks
  and sides last, one featured dish for the row, the bottom statements on every screen.

Write out the plan: the location, the screen's sections, what is left off, the featured dish for
A and B, the page size. If anyone is there to look, get a yes.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run.

**The rule.** A dish is pictured only from the restaurant's own photo of that dish. Never ask a
model for a dish from its name or description: it returns a handsome picture of something the
kitchen does not make, and a menu picture is a promise.

- **Using the photo as it is always passes:** a clean cut-out on the board's colour.
- **To re-stage it** (a larger, sharper picture on the board's own colour), use `google/nano-banana-3` with the photo as the only reference, 1:1 at 2K. It returns 2048 pixels square. Ask for:
  - "the exact dish from image 1, unchanged", then every part you can see, in order: "a toasted
    bun, pale sauce, green leaf lettuce, two tomato slices, two patties each with a slice of
    yellow cheese". Add what is not there: "no sesame seeds, no extra toppings".
  - the same camera angle as the photo. A new angle makes the model invent the side it cannot
    see.
  - a plain surface and backdrop in the panel's colour, with its hex code, "seamless and even to
    every edge of the frame".
  - the dish "centred, filling about 70 percent of the frame width", and "nothing else in the
    frame: no cutlery, no hands, no text, no logo".
  - "Do not add, remove, move or change any food."
- **Look at the reference before you send it.** In a test a bad crop sent a sliver of a burger.
  The model built the rest from the words, with onion rings where the real burger has crispy
  onion strips. It looked excellent and it was not the dish.
- **Compare, part by part.** Put the restaurant's photo and the new picture side by side. Count
  the patties and the slices, name each topping, check the sauce and the container. If any food
  differs, retake once. If it still differs, use the photo itself.
- The backdrop comes back lit, not flat. Don't crop into the dish to hide that. Put the whole
  picture on a panel filled with the picture's own edge colour and fade its edges into it. Then
  look at each page: in tests a bowl and a bun were each cut by a panel edge the first time.
- No people are needed. For a hand or a guest in the picture, the craft is in `meta-static-ads`
  (read it with `playbook_get`).

## 4. Lay out the screen

Build one HTML page of 1920 by 1080 pixels for each version, from the data file.

- **The panel:** the left 620 pixels. The picture on top, then the label, the name in the
  brand's display font at 54 to 60 pixels, the description at 23 to 25, then price and calories
  on one line at about 50.
- **The list:** the rest of the width, with three columns on a grid: the name, calories, the
  price. Each section starts with its name in the display font and "Cal" above the calorie
  column, on a rule. Rows 60 pixels tall, names at 48 pixels bold, numbers at 38.
- **Calories and prices share one size,** because calories may not be smaller than the price.
  The bottom statements take that size too. So every pixel you add to the calories makes the
  bottom strip taller: at 38 pixels the two statements need a strip 116 pixels tall.
- **The bottom strip** runs the full width: the two statements on the left, the logo on the
  right. With no calories it holds the logo alone and can be thinner.
- **Small type in the text cut.** A display cut set small looks cramped: it did in a test.
- **A name never wraps and never shrinks alone.** If one is too wide, narrow the panel or step
  the whole list down one size.
- **Have the page measure itself:** a few lines of script that report any name wider than its
  cell, a list that reaches the strip, panel text that runs past the panel. Run it inside
  `document.fonts.ready`. In a test the check ran before the fonts loaded, measured the
  fallback font and passed a page that had lost six drinks.

**Render** with headless Chrome: `chrome --headless=new --force-device-scale-factor=1
--hide-scrollbars --window-size=1920,1080 --screenshot=screen.png page.html`, a fresh
`--user-data-dir` for each render, a time limit. Use a scale factor of 2 for a 4K file. Save PNG.

**Make the queue view.** Shrink the screen file to a width of 1920 times (the diagonal divided
by 55) times (5 divided by the distance in feet): 640 pixels wide for a 55 inch screen at 15
feet, 960 at 10 feet. Looked at full size on a laptop at arm's length, that is about what the
customer sees. Every name and every price must still read. It goes in the delivery.

## 5. Lay out the printed menu

One HTML page for each version at the size of the file with bleed, built from the same data
file. Follow the print steps in `flyers-and-posters` exactly: the vector PDF from Chrome's
print-to-PDF, the 300 dpi picture of it, the CMYK file made with a colour profile, the office
file, the preview, and the CMYK check of each brand colour.

- **A band across the top:** the logo, the location and the featured dish, as on the screen.
- **Then the whole menu in columns:** every section, each item as a row of name, calories and
  price, its description under it. Use CSS columns filled one after another. An item never
  splits across columns, and a section name stays with its first item.
- **When it does not fit,** drop descriptions first from drinks, desserts and sides, where the
  name says it all, then go from Letter to Tabloid. Keep full descriptions for main dishes:
  that is what a paper menu is for, and where allergens are read.
- **At the bottom:** the calorie statements when calories are shown, then the footnotes.
- **Check the columns by script, after the fonts load.** CSS columns push what does not fit
  into an extra column outside the page, where it vanishes without a sign. Count the items on
  the page against the data file, and check the band's text ends inside the band.
- A QR code to the ordering page is welcome on paper. The recipe is in `flyers-and-posters`.

## 6. Make the mockup

- Make the scene with `google/nano-banana-3`, 16:9 at 2K: "a straight-on photograph of the
  order counter in a modern salad restaurant, camera square to the back wall, taken from the
  queue". Then "one large landscape 16:9 screen with a thin black bezel, showing pure flat
  white, blank, centred, about 60 percent of the picture width, its centre 37 percent of the
  way down, edges straight, nothing overlapping it". Then "no people, no white walls, no other
  screens, no logos, no brand names, no readable words".
- Describe the kind of place, never the brand's own shops or anyone else's.
- Place the real screen file onto the blank by code: find the corners of the white area, warp
  the file to them, multiply by the scene's light. The words in the mockup are then the real
  ones. The blank came back a little narrower than 16:9 in tests. Within three percent is fine.

## 7. Check every file

- **Against the data file, by script.** Pull the text back out of the vector PDF and find every
  name, price and calorie number from the data file in it. Use `pdftotext -raw`: it keeps each
  name in one piece, where layout order mixes the columns. For the screen, read the rows out of
  the page. The count of items must match too.
- **Against the live site:** load the menu page again and compare it with the data file. Menus
  change during a job.
- The screen file measures 1920 x 1080. The PDFs pass the measurements in `flyers-and-posters`:
  page size, one CMYK image at 300 dpi, fonts embedded, bleed on all four sides.
- The queue view reads: every name and every price.
- Calories: beside each name or price, no smaller than the price, "Cal" above the column, both
  statements at the bottom at that size or larger.
- Each picture matches the restaurant's photo, part by part. No dish without a photo has one.
- Prices line up on the right, with cents. No name wraps or is cut. No asterisk lost its note.
- The two versions differ in the featured dish and in nothing else.
- A proof says PROOF on every page and in every file name.

Then have `google/gemini-4-argon` look, as a customer in the queue: at the queue view ("read out every dish and price you can read, row by row"), at one page of the printed menu, and at each pair of photo and picture ("list every difference in the food"). Compare what it reads with the data file: a row it misreads is a row a customer misreads. Treat the rest as leads to check. If the look is refused or fails, do the same three checks yourself.

## 8. Deliver

- **For each version:** the screen PNG, the CMYK print file with bleed, the vector PDF, the
  office-printer PDF and a preview. Names carry the restaurant, the version and the size, such
  as `acme_a-new_screen_1920x1080.png`. Hand them over as a folder and a zip.
- **One overview image** of both versions, the printed pages, the queue views and the mockup,
  and **the mockups**, uploaded with `asset_upload` so there are links to share.
- **The data file itself,** with a line saying a changed price means a changed data file and a
  new render, never an edited picture.
- **Where it came from:** the location, the page, the date read, and any place the site
  disagreed with itself.
- **What the screen leaves off,** and an offer to make the row of screens that would hold it.
- **For each picture:** which photo it was made from, and that it was compared with it.
- **For the restaurant to confirm:** every price and calorie number before anything is shown,
  what its board must carry by law, and any font licensed only to its website.
- **What it cost,** from `spend_get` with the job's budget tag.
- Offer more: a row of screens, an upright or 4K screen, a breakfast or lunch menu.

## Watch out for

- A price from anywhere but the restaurant's own page for that location.
- A dish pictured from words. No photo, no picture.
- Type shrunk to fit one more section. Cut items, not legibility.
- No invented dishes, prices, offers, awards, "best seller" or "customer favourite" tags. A
  label on the board is a label the site uses.
- No real people's faces. Nothing that belongs to another brand, in the picture or the mockup.
- Alcohol, allergens and health claims: the restaurant's own wording only.
