---
name: app-store-screenshots
description: "Make the screenshots that sell an app on its App Store or Google Play page from the brand's website, six framed iPhone screenshots built on the app's real screens with short benefit captions in the brand's font, three versions of the first screenshot to test, and a store search mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "App Store screenshots"
  tags: "app-store, screenshots, aso, google-play, mobile-app, static, image, product-page"
  homepage: "https://www.hypesonic.com/playbooks/app-store-screenshots"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# App Store screenshots

Use this when someone wants the screenshots for an app's store page: the row of tall pictures under
the app's name on the App Store or Google Play. It makes stills only, not the preview video.

Work on your own as far as you can: ask only for what you can't find, then go. Picture where these
run. Someone searched the store for "yoga classes" and is scrolling a list of apps. Each app gets
its icon, its name and its first three screenshots, each about as wide as a thumb. Most people
decide there, and of those who open the page most never swipe. So the first three screenshots are
the pitch, and the rest are for the few who want detail.

Where it says "maybe" or "usually" below, use your judgment. Three things make a set work:

- **The screens are real.** Every screen is the app's own, taken from its store listing, its site
  or the person. You never draw, generate or retouch an interface, and never show a feature the app
  does not have. Both stores require it.
- **What you add is the frame.** A caption above the screen in the brand's font, a plain phone
  frame, a background in the brand's colour, and the order.
- **One benefit per screenshot.** A caption of two to five words says what the customer gets, and
  the screen under it shows exactly that.

The captions are typeset in HTML in the brand's own font files and rendered by a browser. This
needs a shell with Chrome and Python with Pillow. Without them, stop after step 2 and hand over
the plan and the cropped screens.

## Before you start

- You need the brand's website. From it you find the app's store listing, which has the screens.
- Ask once, and don't wait for the answer: can they send raw captures of the screens, taken on the
  largest iPhone? They are sharper than anything recovered from a listing.
- Defaults when nobody says otherwise: one set of six iPhone screenshots, upright, at 1320 by 2868
  pixels, in English, in three versions that differ only in the first screenshot.
- Agree a spending cap. Read an endpoint's schema before its first run. Quote with
  `estimate: true` before you spend.
- Pass `playbook: "app-store-screenshots"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job.

## The specs

These come from Apple's and Google's own pages. Check them before a big job: sizes change with
every new phone.

**App Store.** Sources: App Store Connect Help, "Screenshot specifications"; the App Review
Guidelines, section 2.3; Apple's marketing guidelines, for the phone frame.

- **Size:** the largest iPhone class ("iPhone with Dynamic Island, large display") takes 1320 x
  2868 pixels upright. Apple scales that set down for smaller phones. Its page names the medium
  display (1206 x 2622) as the one size it requires, so deliver a copy at that size too.
- **Count:** one to ten for each device size. **File:** JPG or PNG, with no transparency.
- **In search results** the first three upright screenshots show beside the app's name, unless the
  app has a preview video.
- **What a screenshot may show** (section 2.3): the app in use, "not merely the title art, login
  page, or splash screen". Overlaid text is allowed. No prices or terms. Nothing the app does
  not offer. Fit for all ages. Made-up account details. No other mobile platform's name or icon.
- **The phone frame:** Apple allows its own product bezel files, unchanged, or a generic device
  with no details unique to Apple products. A drawn copy of an iPhone is not allowed. A status bar
  shows full signal, full Wi-Fi and a full battery.
- **Testing:** product page optimization tests up to three treatments against the current page,
  for up to 90 days. App Review approves each one first. That is why you make three openers.

**Google Play.** Source: Play Console Help, "Add preview assets to showcase your app".

- Two to eight phone screenshots, JPG or 24-bit PNG with no transparency, each side between 320
  and 3,840 pixels, 9:16 upright. For recommendations: at least four at 1080 x 1920 or larger.
- Google asks for more restraint. Captions cover 20% of the picture at most. No device pictures.
  No "best", "#1", "top", "new", "sale" or download counts. No calls to action. Nothing
  time-bound. A clean status bar. The first three put the interface first.

## 1. Find the screens and the facts

- **The site.** Read the home, features, pricing and about pages. Write down what the app does
  and for whom, every claim and number with its qualifiers exactly as written, and how the brand
  talks. If the site refuses a plain fetch, load it in headless Chrome and read the rendered page.
- **The store listing.** The site links to it, and the link holds the app's id. Apple's public
  lookup (itunes.apple.com, path "lookup", with id=<id>&country=us) returns the name, the
  description, the rating, the icon and the screenshot addresses. In each address, replace the
  size at the end (such as 392x696bb.jpg) with 3000x3000bb.png to get the file as uploaded. The
  subtitle is only on the store page. For Google Play, fetch the listing page and take the
  pictures whose alt text starts "Screenshot", ending each address with =w2560-h2560. Use both
  listings: one often shows screens the other hides.
- **The claims list** is the site plus the listing's description: your only source of facts.
- **Fonts and colours.** Find the brand's real font files behind the site's font rules, and which
  one the headlines use. Some sites load fonts from a script: search the page source for "woff2".
  Take two or three brand colours from the site or the logo file.
- **Their current set is the control.** Note its order and captions. Your set has to beat it.
  Maybe look up two or three other apps in the category the same way, for structure only:
  never their captions, colours or screens.

**Recover each real screen.** A listing's screenshots are already dressed in the brand's captions
and frames. You want the screen inside. Listings come in two kinds:

- *A phone in a picture.* Crop to the screen, inside the listing's bezel. Find the edges by
  reading pixel values along a row and a column, not by eye: a three-pixel outline left on a
  crop shows. The crop's own rounded corners are fine: your frame's rounder corners hide them.
- *The raw screen with a caption laid over part of it.* Crop from the top down to just above
  the caption. What is under the caption is gone.

Rules for both:

- Use only screens shown straight on. A tilted or overlapped screen can't be recovered.
- Keep only what shows. Never paint in a hidden part, and never ask a model to extend, clean,
  sharpen or enlarge a screen: it redraws the letters. Resize with a Lanczos filter only.
- Your frame shows the screen 1,060 to 1,180 pixels wide. Enlarging a crop by more than about
  a fifth looks soft: prefer the other listing's copy.
- Skip a screen that shows a price, a dated offer ("40% off your first visit"), a login or an
  award badge. Note other companies' names inside a screen (a studio, a song) for delivery.
- Make an inventory: for each screen, the listing picture it came from, the feature, and the largest thing on it. You can lay the pictures on one numbered sheet and ask `google/gemini-4-argon` in one question. If it is unavailable, look yourself.
- If the listing has fewer than six different kinds of screen, say so and ask for captures. Two
  maps in one set read as the same screenshot twice.

## 2. Plan the six

**List the benefits, then rank them.** From the claims list, write every reason a stranger would
install this app. Rank them by how many people in the search results would care. Then pair each
with the screen that proves it. The caption must name the largest thing on its screen, not a
detail in small print: over a home screen headed "Picked for you", write about picks, not about
the three sports named in the fine print. A benefit with no screen is dropped or reworded.

**The order.**

- **1: what kind of app this is and the main thing you get.** It must work alone, for a
  stranger. Usually the screen where the app's main job happens.
- **2 and 3: the next two strongest reasons.** Each could be why someone installs.
- **4 to 6: depth.** Range, a second use, friends, progress, proof shown on the screen.
- Make the first three look different from each other (a map, a photo page, a list), so three
  thumbnails don't read as one picture three times.

**Captions.**

- Two to five words on two lines. Three lines only when every word is short. Break by hand.
- **Lines of 14 to 18 characters at most.** This is the hard limit of the format. In search a
  screenshot is about 115 points wide, so type shrinks to 0.087 of its size: 126 pixels becomes
  11 points, and under 120 it stops reading. A long line forces small type. Cut words instead.
- Say what the customer gets, starting with a verb or the thing itself: "Read reviews before you
  book", "Studios and gyms, one membership". Not a feature's name, not a slogan.
- One style for all six: same case, same grammar, no full stop, no em dashes. Match the brand's
  own habit (some brands write in lower case).
- Never in a caption: a price, "free", trial terms, a call to action, a ranking or award ("#1",
  "best", "top"), "new", a date, or a review quote. Apple bars prices, Google bars the rest, and
  all of them go stale. A number is welcome when the site states it and the screen shows it.

**Three versions of the first screenshot.** Screenshots 2 to 6 are identical in all three, so a
test measures the opener and nothing else. A against B tests the words. A against C tests the
picture. Write down what each tests.

- **A, the benefit.** The main benefit as the caption, over the main screen.
- **B, another claim.** Same layout and screen, different words: what is nearby, the range, or
  the most concrete number on the site. The screen has to prove the new words too: "gyms, spas
  and salons" over a map that shows no spa fails.
- **C, another picture.** A's caption with a stronger picture. Choose by the brand's own style:
  - *A photo opener,* for brands that sell with photographs. A photo of the moment the app is
    for fills the top of the frame, and the phone rises from the bottom over it. The screen
    stays: Apple rejects an opener that is only art.
  - *A more pictorial screen with a pop-out,* for brands that draw. Use another real screen that
    proves the same caption with bigger pictures, and enlarge one element of it.

**Maybe a wide pair.** Some sets run one picture across two neighbouring screenshots: one page
2640 wide, cut at 1320, with no word crossing the cut. The sets behind this playbook did not.

Write the plan as a table: slot, benefit, caption with its line breaks, screen and where it came
from. If anyone is there to look, show it and get a yes before you build.

## 3. Design the frame

One design for all six, decided on the screenshot with the longest caption line. All numbers
are for a 1320 x 2868 page.

- **Background:** one flat brand colour, edge to edge, or two brand colours taking turns. It must
  contrast with the screens: a white app on a white field loses its edges.
- **Phone:** a plain generic phone, centred. A dark rounded border 22 pixels thick round the
  screen, outer corners rounded 150 pixels, a soft shadow. No notch, no camera island, no
  buttons, no logo: Apple's rule on device pictures.
- **The phone runs off the bottom edge.** Draw it with no bottom border, ending at the page's
  edge. The screen's last row must reach that edge, so the crop's height decides where the phone
  sits: phone top = 2868 minus the shown screen height minus the border. A whole iPhone screen
  shown 1,060 wide puts the top near 590. The shortest crop decides for all six.
- If the shortest crop is short (a listing caption hid its lower part), widen the screen, up to
  about 1,180, before you let the phone drop below a third of the way down the page.
- **Don't let the bottom edge cut a tab bar or a button in half.** Slide the phone until the
  bar shows whole or not at all. A list or a picture may run off.
- **Caption:** centred in the space between 110 pixels from the top and 60 above the phone.
  Heavy weight, leading about 1.05, at least 90 pixels clear at each side. Size: the largest
  that fits the longest line of the six, usually 124 to 144. One size for all six.
- The screen is never tilted or recoloured. No logo is needed: the store shows the icon and the
  name right above the screenshots.

**A pop-out.** Pick one element narrower than half the screen (a selected card, a button, a
number). Crop it from the same real screen, enlarge it to 1.3 times its size on the phone, and
lay it over its own place with rounded corners and a soft shadow. Real pixels enlarged, never
redrawn, one per screenshot. An element as wide as the screen can't pop: it looks misaligned.

**A photo opener.** Make the picture the way the `meta-static-ads` playbook describes (read it
with `playbook_get`): the person with `higgsfield/soul-v2`, four takes, in a specific styled
outfit, then posed and placed with `google/nano-banana-3`.

- Pick a cast take with no sportswear logos, and say "no logos, no print, no lettering, no
  phone, no screen, no text" in the scene prompt. A generated picture never has a screen.
- No model offers the iPhone's shape. Ask for 9:16 at 2K and place it at the page's full width
  from the top: it covers the top 82%.
- Give positions as fractions: "the top 20 percent is only the plain wall; her head sits between
  22 and 30 percent of the way down; her waist at 50 percent; below that only legs and floor".
  The model lands near them, not on them, so lay out to forgive: a light brand-colour tint over
  the top 600 pixels, and a fade into the background colour from about 1,500 to 2,200.
- Ask for a plain dark wall behind the caption ("painted deep matte navy blue"): white type on
  a bright wall is hard to read. Ask for nobody behind the subject: classmates in the same pose
  read as extra arms at thumbnail size. Put other people small at the far edges.
- The phone keeps its size and starts lower, near 1,440, so the person shows from the waist up
  between the caption and the phone.

## 4. Build and render

- Build each screenshot as an HTML page at 1320 by 2868 CSS pixels: the caption as text in the
  brand's font files (one element per line, no wrapping), the phone as plain shapes, the screen
  as an image already resized to its shown size.
- Have the page measure itself: a few lines of script that report each caption line's width and
  whether the brand's font loaded. Fail any line wider than 1,140.
- Render with headless Chrome, one at a time: `chrome --headless=new
  --force-device-scale-factor=1 --hide-scrollbars --window-size=1320,3108 --screenshot=out.png
  page.html`, with a fresh `--user-data-dir` and a time limit. The window is 240 taller than
  the page on purpose: crop the result to 1320 x 2868. On a busy machine Chrome sometimes lays
  the page out shorter than the window and leaves a dark band across the bottom of the picture.
- Compare each file's bottom corners with the same columns 300 pixels up. If they differ, a
  band got in: render again.
- Save each as RGB with no alpha channel: both stores refuse transparency. PNG for flat colour
  and type, JPG at quality 92 with colour subsampling off for a photo.
- Resize the finished files with a Lanczos filter to make the 1206 x 2622 copies.
- Name files so they sort in store order: `acme_02_read-reviews_1320x2868.png`, with the
  openers as `acme_01A_...`, `acme_01B_...` and `acme_01C_...`.

**The mockup comes next, not last.** The set is judged there, so build it as soon as the first
three exist and settle the type size on it. Draw one search result on a phone in HTML and
render it at a scale factor of 2 or 3.

- A phone screen of 402 by 874 points (an iPhone 17 Pro) in a plain dark rounded border, with
  the time and a battery shape at the top.
- A search field holding the words a customer would type. Then one result: the app's real icon,
  name and subtitle, a rounded "Get" button, the rating count and category from the listing,
  and under them the first three finished files side by side, each 115 points wide with
  rounded corners. Start a second result below as grey blocks.
- Plain shapes only: no store logo, no other app's name or icon. Say it is a drawing of a store
  page, not a capture of one. Put versions A, B and C side by side in one image.

**The overview.** One image with a row per version, each row the six in store order at a quarter
size, labelled.

**A Google Play set, when asked.** Same plan, different frame: 1080 x 1920, no phone border (the
screen is a card 920 wide with rounded corners, running off the bottom), the caption in the top
384 pixels at about 84, and alt text of 140 characters or fewer for each. This shape shows only
the top two thirds of a phone screen, so choose screens whose point is near the top. Screens
with an iPhone status bar need Android captures before they go on Play.

## 5. Check every screenshot

Look at each one at full size, then in the mockup. Check:

- The file is 1320 x 2868, upright, RGB with no alpha. Measure it.
- The screen matches the picture it was cropped from: nothing redrawn, extended or sharpened.
- The caption is true, it is on the claims list, and it names the largest thing on its screen.
- In the mockup every caption reads, and a stranger can say what the app does from the first
  screenshot alone.
- No price, no "free", no terms, no call to action, no ranking or award, no date, no quote.
- No other platform's status bar, badge or logo. The status bar is clean or absent.
- No real person's name, face or data on a screen. Listings usually use made-up accounts. If
  you can't tell, say so on delivery.
- The bottom edge cuts no tab bar or button in half.
- No two of the six show the same kind of screen.
- Versions A, B and C differ in the first screenshot only, and you can tell A from C at
  thumbnail size. If you can't, the picture test tests nothing.

Then get a second pair of eyes on the mockup and the overview. Ask `google/gemini-4-argon`, as someone searching the store: what does this app do, which opener would you tap, does each caption match its screen, and what looks fake, cut off or repeated? If it is unavailable, ask a fresh agent that has not seen your plan. Treat what it says as leads, not a verdict. Fix and render again.

## 6. Deliver

- **The files** as a folder and a zip: the six, the three openers, and the 1206 x 2622 copies.
  Upload the overview and the mockup with `asset_upload` for links to share.
- **The plan table,** with the listing picture each screen came from and what each opener tests.
- Screens recovered from a listing are a little soft. Ask for raw captures at 1320 x 2868 from
  the largest iPhone, with the clock at 9:41 and full bars, to drop in before uploading.
- The three openers are three treatments in one product page optimization test.
- **What it cost,** from `spend_get` with the budget tag.
- Claims the brand should confirm, other companies' names that show inside screens, that the
  site's web fonts are licensed to the site, a generated person if there is one, and that
  Apple's own bezel files can replace the plain phone if they want an iPhone in the picture.
- Offer more: a Google Play set, an iPad set (2064 x 2752), other languages, or a set for one
  search term to use as a custom product page.

## Watch out for

- A drawn or generated interface, or a real one "cleaned up" by a model. It is the one thing
  this format can't forgive, and review teams and customers both catch it.
- Six features and no benefit. "Smart filters" is a feature. "Find a class near you" is not.
- Award badges, ratings and press quotes are the brand's to add. No invented statistics,
  reviews, prices, awards or customers. No real people's faces.
