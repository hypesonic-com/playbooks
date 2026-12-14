---
name: linkedin-video-ads
description: "Make a short video ad for the LinkedIn feed from a B2B brand's website. One finished 15 to 25 second sponsored video at 4:5 with burned-in captions that works with the sound off, built on real product screens, plus two more openings as scripts, the intro text and headline, and a feed mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "LinkedIn video ads"
  tags: "linkedin, video, b2b, sponsored-content, captions, saas, feed, silent"
  homepage: "https://www.hypesonic.com/playbooks/linkedin-video-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# LinkedIn video ads

Use this when someone wants a video ad for LinkedIn: sponsored video in the feed, usually for a B2B
product or service. It makes one finished ad and scripts two more openings for it. For a still
image ad use `linkedin-image-ads`. For vertical video on other apps use `meta-video-ads`.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the viewer.
They are at work, between two tasks, in a feed that is mostly text. Your video starts playing with
the sound off. They give it a second or two, and they read it more than they watch it.

Treat everything below as what usually works, not as a script: where it says "maybe" or
"usually", use your judgment for this brand.

Four things make a LinkedIn video ad work:

- **It reads with the sound off.** Every word that matters is typeset on screen. The voice and the
  music are a bonus for the few who tap for sound.
- **The first three seconds say who it is for and what it is.** In type, on the very first frame.
  That frame is also the still people see when video does not autoplay.
- **One proof point, shown.** Not a brand film. For software, the real product screen doing the
  one thing beats any acted scene.
- **Most of the ad is not generated.** Video is the cost. Screens, type and the end card are
  rendered from real files for nothing, and sharper. Footage is only the seconds with a person.

This playbook needs a shell with a browser (Chrome), ffmpeg and Python. Without one, stop after
step 3 and hand over the take, the screens, the script and the captions as text.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask who the buyer is and where the click goes, if the person knows. If not, work both out from
  the site and say what you assumed.
- Defaults when nobody says otherwise: one finished ad of 15 to 25 seconds at 4:5, captions burned
  in, footage generated at 480p, plus two more openings written as scripts and not made.
- Agree a spending cap, then quote before every paid run: every `run` call takes `estimate: true`.
- Pass `playbook: "linkedin-video-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note: what is done, the run ids, what was spent.

## The specs

These are LinkedIn's rules for video ads. Check them before a big job against LinkedIn's own pages:
"Video ads advertising specifications" in LinkedIn Marketing Solutions Help, and "Video Ads specs"
in LinkedIn's ads guide, which lists the buttons. Where the two differ, these are the stricter.

- **Shape and size:** 4:5 is the shape LinkedIn recommends, from 360 x 450 to 1080 x 1350. Make
  it at 1080 x 1350. Square, 1:1, is the usual second version, from 360 x 360 to 1920 x 1920.
  16:9 (up to 1920 x 1080) and 9:16 (up to 1080 x 1920) are also taken.
- **File:** MP4, H.264 video with AAC sound, 75 KB to 500 MB. Sound under 64 kHz: use 48 kHz.
- **Frame rate:** 30 frames a second or fewer. A generated take is 24. Keep it.
- **Length:** 3 seconds to 30 minutes is allowed. LinkedIn recommends 15 to 30 seconds, which
  runs in every feed placement. Stay inside it.
- **Thumbnail:** optional, JPG or PNG, 2 MB or less, the same shape and pixel size as the video.
- **Captions:** LinkedIn can draw its own from an SRT file. Here they are burned into the
  picture, so don't upload an SRT too or they show twice.
- **Intro text**, above the video: keep to 150 characters, cut with "see more" after that. The
  hard limit is 600. **Headline**, under the video beside the button: keep to 70, limit 200.
- **The button** comes from a fixed list: Apply, Download, View Quote, Learn More, Sign Up,
  Subscribe, Register, Join, Attend, Request Demo.
- LinkedIn publishes no safe zone. Its player lays a timer and a sound control over the bottom
  corners, so keep type and logos out of the bottom 10 percent of the frame.

## 1. Research the brand

The research is the same as for a LinkedIn image ad. `linkedin-image-ads` covers it in full: read
it with `playbook_get`. The short version:

- **The site and the claims sheet.** Read the home, product, pricing and customers pages (in a
  headless browser if a plain fetch is refused). Start `claims.md` with a row for every claim
  you might use: an id, the site's exact words, the page, which product it is about, and its
  qualifiers. It is the only source of facts.
- **Fonts, logo, colours.** The real font files behind the site's headlines, at the weight the
  site uses. The real logo, as an SVG if there is one. The colours from the site's styles.
- **Real screens.** For software these are the stars. Download the product pictures the site
  itself uses, at full size, and look at each. They are usually clean crops already: one card,
  one row, one message. Note which show one clear thing in words large enough to read.
- **Their own video ads.** `linkedin/ad-library/search` lists a brand's public LinkedIn ads.
  - First get the advertiser id: `linkedin/ad-library/advertisers` with the brand's LinkedIn page
    as `company`, its url or the name in it. It takes the page's address, not a name to search
    for, so find the page with a web search if you don't know it.
  - Then search with that `advertiser_id` and `format: "video"`. Every result is that company's
    video ad. LinkedIn's library has no format filter of its own, so the other formats are
    dropped after each page is read: a page can come back short or empty with a `skipped` count.
    Follow `next_cursor` until you have two or three.
  - If the id lookup fails twice, pass the brand's name as `company` in its place and check who
    ran each result: a name matches loosely and brings in other companies.
  - Run `linkedin/ad-library/get` on one or two. It saves the video as an asset. Download it,
    measure it, and lay frames two seconds apart on one sheet to see how it is built.
  - Many strong B2B video ads are ten seconds of one moving picture over a headline that never
    leaves the frame. That is the bar: every frame is a readable ad.
- **Their own posts.** `linkedin/posts/by-account` with the same `company` lists the page's
  posts, newest first: each one's text, link and date, not whether it carries a video. Read a
  page for how the brand talks to this buyer and what it is pushing now.
- **References.** Maybe do the same for two other B2B brands. Take structure only: where the type
  sits, how a screen moves, how long it runs. Interviews with real, named people are common on
  LinkedIn and can't be generated. Don't imitate them.

## 2. Plan the whole ad

Do all of this before anything is generated. A dropped idea costs nothing here.

**Choose one proof point** from the claims sheet: what the product does, a result with a number, or
a scale number. The ad makes that one claim. The end card may add one line of scale.

**The frame is split,** so the words never fight the picture:

- **A picture panel** fills the top 60 percent of the 4:5 frame, edge to edge: 1080 x 810 on a
  1080 x 1350 canvas, which is 4:3. It holds the footage, then the real screens.
- **A type panel** fills the bottom 40 percent in the brand's dark or strongest colour. At its
  top sits the brand strip: the logo and two to four words that say what the product is. Under
  it, the caption. Its bottom quarter stays empty.
- The brand strip stays for the whole ad, so every frame says who is talking and what they sell.

**The beats.** Four, in this order:

1. **Hook, 3 to 4 seconds.** The buyer's problem as a picture they know from their own week, with
   a caption that names them or the problem: "Finance teams: still chasing receipts?"
2. **Proof, 6 to 9 seconds.** The real screen doing the one thing, in two views: the whole card,
   then closer on the rows that prove it. The captions say what happens in the site's own words.
3. **Payoff, 3 seconds.** The same person with the problem gone, or the number.
4. **End card, 6 to 7 seconds.** The logo and one line, then the next step in words.

**Write the script as captions.** The captions are the ad. A narrator reads them word for word.

- One caption per beat or view, 3 to 9 words, in two rows of at most 22 characters, so it sets
  large. Five to seven captions make an ad.
- Each caption stays up at least 2 seconds, and a third of a second per word.
- Use the site's own words for what the product does. No slogans, no em dashes, no hashtags.
- Every caption that states a fact points to a row of the claims sheet, with its qualifiers.

**People.** A generated person stands for the buyer. They act; they don't testify.

- By default nobody speaks on camera. The person does one thing, and a narrator who is never
  seen carries the words. No lip-sync to fail, and it reads the same on mute.
- Never give a generated person a name, a job title or a first-person result ("we saved 40
  hours"). On LinkedIn that reads as a real customer or employee, and it is neither.
- If the idea needs someone talking to camera, every line they say comes from one request. A
  voice does not match from one take to the next: a retaken shot of the same person speaking
  sounds like someone else. If a speaking shot fails, retake the whole request or cover that
  line with a screen.

**Three openings.** A marketer tests the first three seconds, because that is where a feed ad is
won. Plan three hooks for the same proof, payoff and end card:

- **A, the problem:** the buyer's bad moment in footage. Usually the one you make.
- **B, the number:** the scale or result number, set large in the picture panel. No footage.
- **C, the product:** open cold on the real screen, close on the row that proves the claim.

Make one. Write the other two as scripts: timed beats, captions, and what each would cost. B and
C need only a new read, so they cost cents. Say on delivery that they are scripts, not films.

**The text around the video.** The intro text opens with the buyer or their problem, not the
brand's name, within 150 characters. The headline says what the click gets, in 70 or fewer. Pick
the button that matches where the click goes. Don't repeat a caption in either.

**Write the plan as a timed table:** each beat's start and end, what the picture panel shows and
where it comes from (the take, or a named screen file), the caption and the claim id. Add up the
seconds of footage: that times the price per second is most of the bill. If anyone is there to
look, get a yes on the table before you generate.

## 3. Make the parts

Read each endpoint's schema with `endpoint_get` before its first run.

**The voice.** Read all the captions as one script with `elevenlabs/eleven-v3` and a stock voice (the schema names one), with `timestamps` on. It returns the time of every word.

- Write full sentences with a full stop after each caption. Spell a web address as it is said:
  "acme dot com".
- The read leaves almost no gap between sentences. Don't let it set the pace: in the edit, cut
  it at the full stops, using the word times, and start each sentence with its beat.
- A beat must be at least as long as its sentence plus a quarter second. If one is not, cut
  words. Don't speed the voice up.
- A narrator needs no designed voice. Use `google/gemini-voice-design` only when the brand wants a voice of its own.

**The footage.** Two shots of one person, the hook and the payoff, in one request.

- Cast the person with `higgsfield/soul-v2` as a plain full-body casting photo: four takes, pick
  one, with a specific outfit that fits the job, down to the shoes. The casting template is in
  `meta-video-ads`.
- Generate with `bytedance/seedance-2.5`, both shots in one request. Pass the cast photo in
  `reference_images` and write "the woman in @Image1". References, not a start frame.
- Never mix shots from two takes. The same cast photo comes back a different age in a different
  room each time. If one shot fails, retake both.
- Ask for 4:3 at 480p with `draft: false`. The model has no 4:5, and 4:3 is the picture panel's
  shape. It comes back 752 x 560, which holds up when scaled to 1080 wide.
- Ask for each shot a second longer than its beat, with times that add up to the length. The
  model cuts where it likes, often half a second early. Find the real cut with ffmpeg's scene
  detection before you trim.
- One gesture per shot: reads a receipt and sighs; closes the laptop and leans back. A chain of
  actions (stands, lifts a bag, walks out) is rushed, and its last second has the worst hands.
- Describe each prop by its shape, not its name. "Crumpled receipts" came back as balls of
  paper. "Long, narrow paper till receipts, curled, with faint printed lines" came back right.
- Name real objects ("a 14-inch MacBook Pro in space black"), and turn anything with a maker's
  logo so the logo is not seen: "the laptop seen from the side, its lid edge-on". Any screen in
  the shot faces away, so the model can't invent an interface.
- Ask for "no on-screen text, no subtitles, no logos, nobody speaks" and quiet room sound only.
- Watch the take, then look at frames from each shot at full size: hands, the face in both
  shots, garbled print, logos. Allow one retake with the prompt fixed.

**The screens.** Use the real product picture, the file itself. Never redraw a screen with an
image model for video: a changed figure is an invented figure.

- Show less of it, larger. The words that matter should be 28 pixels tall or more on the 1080
  wide frame. A whole dashboard is grey noise at feed size.
- Check what the screen names. A company in the brand's own sample data can stay as the site
  shows it, and goes on the list for the brand to confirm. A real customer's name goes.
- Plan each view as a start and an end rectangle on the picture, both 4:3. A slow push in of
  about 5 percent keeps a screen alive. A frozen screen reads as a slideshow.

**Music, maybe.** A quiet bed from `elevenlabs/music`: instrumental, steady, a few seconds longer than the ad. Without it the ad still works.

## 4. Edit

Build the ad on a canvas of 1080 x 1350 at the take's own frame rate. The footage is scaled up;
the screens and the type are rendered at full size, so they stay sharp.

- **Type is typeset, not generated.** Set each caption with the brand strip, and the end card,
  in HTML in the brand's own font files. Render each as a PNG of the whole canvas with headless
  Chrome: `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars
  --window-size=1080,1350 --screenshot=out.png page.html`, with a fresh `--user-data-dir` for
  each render and a time limit.
  - For the caption layers, leave the picture panel empty, give the page a transparent
    background and add `--default-background-color=00000000`. The PNG comes out see-through
    there, and ffmpeg lays it over the picture for the seconds that caption is up.
- **Caption style.** One size for every caption, about 92 pixels on the 1080 wide canvas, in the
  weight the site's headlines use. Break the rows by hand. Left aligned, in the same place
  every time. One accent colour, on the words that carry the claim.
- **The first frame.** The video opens with the first caption and the brand strip already on
  screen. No fade from black, no logo sting: a black first frame is a black thumbnail.
- **Moving a screen.** ffmpeg's zoom on a still shimmers. Instead cut every frame from the
  picture in Python with Pillow: `resize((1080, 810), LANCZOS, box=(x0, y0, x1, y1))` takes
  fractional positions, so the move is smooth. Ease the start and the stop. Pipe the frames to
  ffmpeg as raw video.
- **Cuts.** Change the picture and the caption on the same frame. Plain cuts. No transitions.
- **End card.** The full frame in the brand's colour: the logo large and one line, then after a
  few seconds the next step in words, such as "Get started free at acme.com", maybe on a block
  of the accent colour, and maybe the one line of scale. Hold the last state 3 seconds or more.
- **Sound.** The voice sentences on top, each starting with its beat. The take's room sound
  under the footage at about a third of its level. Music at about a sixth, with a fade out.
  Master to about -14 LUFS with peaks under -1 dB.
- **Export.** H.264, yuv420p, AAC at 48 kHz, `-movflags +faststart`, the take's frame rate,
  CRF 18 or so. A 21 second ad comes out near 3 MB.
- **The thumbnail.** Save the first frame as a PNG at 1080 x 1350.
- **A 1:1 version, when asked.** Rebuild on a 1080 x 1080 canvas with a shorter type panel and
  smaller captions. Don't crop the 4:5 file.

## 5. Check the ad

Make the contact sheet first (see step 6) and check on it, at full size and at 400 pixels wide.

- The file: MP4, H.264 and AAC, 1080 x 1350, 30 frames a second or fewer, 15 to 30 seconds.
  Measure it with ffprobe; don't trust the edit you built.
- The first frame, alone, says who it is for and what it is.
- With the sound off, every caption can be read in the time it is up, at 400 pixels wide.
- The bottom 10 percent of every frame is ground colour only.
- One proof point. Every stated fact points to a row of the claims sheet, with its qualifiers.
- Every word and figure inside a product screen is the real one, and readable.
- The voice matches the captions word for word. Check with `elevenlabs/scribe-v2`. It takes
  sound only: save the final file's sound (`ffmpeg -i ad.mp4 -vn ad.mp3`), upload it with
  `asset_upload` and pass it as `audio`, with the brand and product names as `keyterms`. Compare
  its text with the captions word for word, and check by its word times that each sentence
  starts with its caption.
- The same person, clothes and room in both shots. Hands, faces, print, other makers' logos.
- No generated person has a name, a title or a quote. No real person's face appears.
- The real logo and fonts. Every word spelled right.
- The intro text is 150 characters or fewer and the headline 70 or fewer. Count with a tool.
- Nothing in the frame imitates LinkedIn itself: no fake reactions, comments or player controls.

Then have `google/gemini-4-argon` watch the file once as a stranger scrolling at work. Sound
off: who is this from, what do they sell, what is the one claim, was any caption too fast or
too small, does anything look wrong or generated? Sound on: every word said, and is the brand's
name said right? Treat the answer as leads, not a verdict. If the run fails, do the same check
yourself on the contact sheet and say so.

Fix what fails. Say plainly what you could not fix.

## 6. Deliver

- **The video and its thumbnail**, uploaded with `asset_upload` so there are links to share.
- **A contact sheet:** the first frame, then one frame from the middle of each caption and each
  end card state, in order, each labelled with its time, on one image. It is how a busy person
  reviews a video without playing it.
- **A mockup in the feed.** Build a feed page in HTML for a made-up professional network on an
  iPhone 17 Pro: a screen 402 points wide and 874 tall in a plain drawn phone frame, rendered at
  a device scale of 3. Show the ad as it would run: the brand's mark and name with "Promoted",
  the intro text, the thumbnail with a small timer over its bottom corner, the headline with
  the site's domain, and the button. Grey placeholder posts around it. Never LinkedIn's name or
  logo, and no name but the advertiser's. If the intro text or headline is cut, shorten it.
- **The copy, ready to paste into Campaign Manager:** intro text, headline, button and a
  suggested ad name, with character counts. The full caption text with times.
- **The two other openings as scripts**, each with what it tests and what it would cost to make.
- **The claims sheet**, with the ids each caption uses.
- **What it cost**, from `spend_get` with the job's budget tag.
- **To confirm before it runs:** names inside sample screens, offers that may have ended, any
  required wording, any font licensed only to the brand, and that the person is generated.
- Say that the footage is 480p scaled up. Offer it remade at 720p or 1080p, the 1:1 version, a
  clean copy without captions plus an SRT file, and openings B and C made.

## Watch out for

- An ad that needs sound, or a brand film. Mood shots and a logo at the end say nothing on mute.
- More than about 10 seconds of footage: a bigger bill and less proof.
- No invented statistics, reviews, quotes, prices, awards, customers or partnerships.
- No real people's faces or voices. No generated person presented as a customer or an employee.
- No comparison with a named competitor unless the site makes it and gives the basis.
- Finance, health, legal, hiring and insurance claims often carry required wording. Take it from
  the site and put it in the intro text.
