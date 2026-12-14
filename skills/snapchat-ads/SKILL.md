---
name: snapchat-ads
description: "Make a full-screen vertical Snapchat video ad from a brand's website, a 6 to 9 second 9:16 Snap ad built for sound on, with the brand in the first second, type inside Snapchat's safe zones, the headline and brand name text, two more versions as scripts, and a phone mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Snapchat ads"
  tags: "snapchat, snap-ads, vertical, video, short-video, sound-on, safe-zone, commercial"
  homepage: "https://www.hypesonic.com/playbooks/snapchat-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Snapchat ads

Use this when someone wants a Snapchat ad: one short vertical video that fills the whole phone
screen between friends' stories, in Spotlight or inside a show. Snapchat calls the format a Single
Image or Video ad. This playbook makes the video kind. For a longer vertical ad for Facebook or
Instagram, use the `meta-video-ads` playbook instead.

Work on your own as far as you can: ask only for what you can't find, then go. Picture where the ad
runs. Someone is tapping through friends' snaps, sound on, a second or two each. Your ad is the
next tap. It fills the screen, and the app writes the brand's name, a headline and a button over
the bottom of it. Three to six seconds does most of the work. What follows is what usually
works, not a script: use your judgment for this brand.

Four things make a Snapchat ad work:

- **It opens mid-action.** The first frame is already moving: a glove landing, a lid coming off.
  No fade in, no establishing shot. Snapchat's guidance warns against opening on a still frame
  with only a logo or a product.
- **The brand is there in the first second.** The logo is on screen from the first frame, over
  the action, and the first words say what the customer gets.
- **It is made for sound on.** A voice, a hit, a breath. It still has to make sense muted, so
  the words on screen carry the message too.
- **One thought.** One claim, one offer, one thing to do.

Video is the cost here: one second costs more than a whole still image. Plan the whole ad on
paper before you generate anything, and quote before every run.

This playbook needs a shell with ffmpeg and Chrome for the type and the edit. Without one, stop
after the take and hand over the take, the script and the text.

## Before you start

- You need the brand's website, and the page the ad should open. The button is not part of
  your video: the app draws it.
- The default job: **one finished ad** of 6 to 9 seconds at 9:16, **two more versions written as
  scripts** and not made, a contact sheet of key frames, the headline and brand name text, and a
  mockup of the first frame on a phone.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "snapchat-ads"` on every `run` call, an `idempotency_key` on paid ones, and one
  `budget_tag` for the whole job, so `spend_get` can report this job on its own.

## The specs

These are Snapchat's own numbers, from its Business Help Center (businesshelp.snapchat.com):
the articles "Single Image or Video Specifications", "Safe Zones for Ads on Snapchat", "Single
Image or Video Creative Best Practices", "Single Image or Video Restrictions", "Commercial
Specifications" and "Available Calls-to-Action by Attachment". Check them again before a big job.
A plain fetch returns an empty shell: load them in headless Chrome. The safe-zone numbers are in
a picture on the page, so look at the picture.

- **Canvas:** 1080 x 1920 pixels, 9:16, full screen.
- **File:** MP4 or MOV, H.264, 1 GB or less.
- **Length:** 3 seconds to 3 minutes. Snapchat recommends 3 to 5 seconds and says to keep ads
  "around 5-6 seconds".
- **Sound:** two channels, balanced. Target loudness -16 LUFS. AAC at 192 kbps or more, 48 kHz.
- **Brand name:** up to 32 characters with spaces. It must be the advertiser who pays.
- **Headline:** up to 34 characters with spaces. Not all capitals. Not the same as the brand name.
- **Button:** picked from Snapchat's list when the ad is set up. For an ad that opens a website:
  Apply Now, Book Now, Buy Tickets, Get Now, Listen, More, Order Now, Play, Read, Shop Now, Show,
  Showtimes, Sign Up, View, Watch, Donate. App installs and lead forms have their own lists.
- **Commercials:** the same file can run inside shows, with sound required. At 3 to 6 seconds
  none of it can be skipped. At 7 or more only the first 6 can't, so they must hold the message.

**The safe zones.** Text, logos, legal lines and the key part of the picture stay out of these
bands, because the app covers them:

| Band | Share | At 1080 x 1920 | What the app puts there |
|---|---|---|---|
| Top | 10% | 192 px | Its own bar and the timer |
| Bottom | 35% | 672 px | The brand name, the headline, the "Ad" tag, the button |
| Each side | 6% | 65 px | Cut on some phones |
| Right edge, low | right 15% of the bottom 45% | right of x 918, below y 1056 | A column of icons |

- The **safe box** is what is left: from x 65 to x 1015 and from y 192 to y 1248. Keep all type
  between x 65 and x 918 and the icon column never matters.
- One older page still says 150 pixels at the top and 330 at the bottom. Follow the larger
  bands. Snapchat lists key parts outside them among its restrictions, so it is a rule here.

**Not allowed in the video:** parts of Snapchat's own app (the ghost, a Snapcode, a username, its
icons or screens), a drawn call to action that says "Unlock", anything dressed up as a
publisher's show, and claims that can't be checked. It must suit viewers aged 13 and up.

## 1. Research the brand

- **The site.** Read the home, product and pricing pages. Write down what they sell and to whom,
  every claim with its qualifiers exactly as written, today's offer with its small print, and how
  they talk. This list is the only source of facts for the ad. If the site refuses a plain
  fetch, load it in a headless browser.
- **Fonts, logo, colours.** Take the real font files behind the site's headlines, the real logo
  with its white version, and the brand colours.
- **The product.** For a thing, upload clean photos of the real product with `asset_upload`.
  For an app or a service, show the result the customer gets, or real screenshots.
- **What they already say in ads.** There is no lookup for Snapchat's own ads today. Use the brand's Meta ads: find the brand with `meta/ad-library/advertisers`, then list its ads with `meta/ad-library/search`, passing the `advertiser_id` and the country. Skip the ads aimed at partners or resellers. In the ones aimed at customers, note the lines and the offer they repeat. Take the message from there, not the pacing: an ad cut for another app is longer and slower than Snapchat wants.
- **Their own Snapchat.** `snapchat/posts/by-account` with the brand's `handle` returns what the
  account shows publicly: its story, up to twelve highlights and up to twelve Spotlight videos,
  each with a title, a cover picture and links to its first two snaps. These are posts, not ads,
  but they are the nearest public reference for pacing on Snapchat.
  - The links expire. Pass two or three to `google/gemini-4-argon` while they are fresh and ask
    how each opens, how long each shot lasts and where any type sits.
  - Take the pacing and the structure. People, words and sounds in them stay out of your ad.
  - An account with nothing public comes back with its name alone. Then go on without.
- Check the offer's small print against your idea. A trial "limited to select gyms" can't be
  sold with a picture of something it leaves out.

## 2. Plan the whole ad on paper

Do all of this before any paid run.

**The idea in one sentence.** One claim from the site, and one moment that shows it moving. A
change the eye can follow in two seconds works best: this then that, before and after.

**The timed plan.** The usual shape is a 6 second take and a 1.5 second end card, 7.5 in all:

| Time | Picture | On screen | Sound |
|---|---|---|---|
| 0.0 to 2.0 | Shot 1: the action, already under way | Logo strip, first line | The action, loud |
| 2.0 to 4.0 | Shot 2: the turn, or a second proof | Second line, the offer arrives | Its own hit |
| 4.0 to 6.0 | Shot 3: the person, to camera | Third line, the offer | One short spoken line |
| 6.0 to 7.5 | End card, typeset | Logo, offer, small print | Music carries on and ends |

- Two or three shots of about two seconds, with the times adding up to the length you request.
  Give each a camera (framing, height, movement, lens) and change the framing at every cut.
- **Speech:** twelve words or fewer in the whole ad, about two a second. Usually the person says
  one line to the camera in the last shot. Their voice may also say the first lines over the
  action, with the mouth closed.
- **All speech comes from one request.** A voice is made new in every request, so the same person
  sounds different in a second take. Never cut together speech from two takes. A voice over every
  shot therefore means any retake is the whole take. Pictures are different: a silent shot may
  come from another take, under the chosen take's sound.
- Keep the physics simple: one clean contact is fine, water and thrown things look fake.
- The offer arrives on screen between seconds 2 and 3, as Snapchat advises, and stays.
- For a 6 second Commercial, lay the end card over the take's last 1.5 seconds instead.

**The words on screen.** Three short lines, one per shot, two or three words each, that read as
one sentence across the ad. A stranger who sees only the first frame should know what kind of
product this is: if the first line doesn't say it, put the category in the logo strip, in the
site's own words.

**The end card.** The logo, the offer, and the offer's qualifiers as small print, word for word
from the site. If the true version of a claim doesn't fit, pick another claim.

**The text around the ad.** Write the brand name (the advertiser's real name) and three headline
options, each a benefit or the offer, inside the limits in the specs. Count the characters. Pick
the button from the list.

**The three versions.** Version A is the one you make. B and C are scripts that change one thing,
so the brand can test it. Usually the thing is **the first two seconds**: a different opening shot
and first line on the same body. Write the changed seconds as a timed row, and write down what
each one tests.

If anyone is there to look, show the plan and get a yes before you generate.

## 3. Cast the person

Make each person with `higgsfield/soul-v2` at 9:16 as a plain full-body casting photo on white:
ask for four takes and pick one. Give a specific, styled outfit with every colour named, and name
the shoes or the photo is cropped at the thigh. The casting template and the rules for products
and real objects are in `meta-video-ads`: read it with `playbook_get`.

- One outfit must suit every shot.
- Pick the take whose clothes carry no logo. The model adds sportswear marks to plain tops and
  shoes even when told not to, and the video copies them.
- Skip a designed voice: one request keeps one voice anyway. Describe the voice in a few words
  in the prompt instead.

## 4. Generate the take

Use `bytedance/seedance-2.5`. Read its schema with `endpoint_get` first. Quote it, then run it.

- **One request for the whole take:** 9:16, 480p, `draft: false`, `duration` equal to the take
  (6), sound on. A take needs 3 to 10 minutes: build the type and the music while it runs.
- **References, not a start frame.** Pass the cast photo and any product photos as
  `reference_images` and write "the woman in @Image1".
- **Write the prompt as the timed plan,** shot by shot with start and end times. Add these lines:
  - "The video starts in the middle of the movement. No fade in, no title, no slow start."
  - "No text, captions, logos or watermarks anywhere in the picture."
  - "No music." You add the music, so it can run on under the end card.
  - "No logos, numbers or lettering on any clothing or equipment." Name plain things exactly:
    "plain matte black boxing gloves", "an iPhone 17 Pro".
  - Each spoken line in quotes with who says it, the voice in a few words, and each shot's sound.
- **Frame for the type.** Your lines will sit under the face, as captions do, so every shot needs
  the face in the upper third and the hands and the action in the middle.
  - The model mostly ignores positions given as numbers. It follows the kind of shot. Ask for a
    medium shot and say where it is cut: "framed from the knees up", "framed from the hips up".
  - Never "selfie" or "head and shoulders" for the shot to camera: the face fills the frame and
    leaves no room for a line. Write "a medium shot, as if a friend is filming her from one and
    a half metres away, framed from the waist up. Not a close-up."
  - Keep people upright. Someone lying down is small or foreshortened in a tall frame, and a
    camera at the foot end of a lying body reads as the wrong kind of picture.
- **Watch the take before you spend again.** Pull two frames a second onto one sheet and draw the
  app's bands and your type boxes over them. Look at the first frame, the faces, the hands, the
  cuts and any writing. Have `google/gemini-4-argon` write down every word and sound.
- Allow two retakes, each with a changed prompt that says what was wrong in plain words.

**Only if 1080p was asked for up front:** make the take with `draft: true`, and remake the
approved draft with `bytedance/seedance-2.5/from-draft`: the same take, sharp, at about six times
the price per second.

## 5. Build the ad

The master is 1080 x 1920, Snapchat's canvas. A 480p take is 480 x 854: scale it up with a
Lanczos filter and crop to 1080 x 1920. The type is rendered at full size, so the words stay
sharp over a slightly soft picture.

**Find the real cuts.** The model cuts a little before the planned times (1.88 for 2.0). Find the
frames with ffmpeg's scene detection (`select='gt(scene,0.3)',showinfo`) and change the type on
those frames, not on the plan's.

**Fit each shot.** A take rarely puts every face where the type needs it. Each shot is scaled up
anyway, so give each its own crop window: zoom in by up to 1.3 and slide the window until the
face sits between 16 and 48 percent of the way down and the action is clear of the line. A
face that is too big can't be fixed this way: that needs a new take.

**Trim.** The first frame must be the action under way: it is the ad's poster and the mockup.

**Type as overlays.** Build one HTML page of 1080 x 1920 with a see-through background for each
state of the screen (lines one, two and three), in the brand's font files with the real logo.
Render each with headless Chrome to a PNG and lay it over its shot with ffmpeg.

- This works: `chrome --headless=new --force-device-scale-factor=1 --hide-scrollbars
  --default-background-color=00000000 --window-size=1080,1920 --screenshot=out.png page.html`,
  with a fresh `--user-data-dir` for each render and a time limit.
- Place every block with `top` and `left` in pixels. The page the browser lays out is shorter
  than the window, so anything placed from the bottom lands about 90 pixels high.
- **The logo strip** sits at the top left of the safe box (x 65, y 212) from the first frame to
  the last: the white wordmark, about 40 pixels tall, on a solid block in a brand colour, maybe
  with three words beside it that say what the product is.
- **The line** sits low in the safe box, from about y 1000, left-aligned at x 65: a solid white
  rounded block that hugs the words. One typeface, 80 to 110 pixels. Set the size by the longest
  line so all three use one size and none passes x 918.
- **The offer tag** arrives with shot 2, right under the line, in a second brand colour, and
  stays. It must end above y 1248. Keep its place empty before that so the line never jumps.
- Change the type on the cut, with no fades. Nothing is smaller than 32 pixels.
- Have each page measure itself: a few lines of script that compare every text block with the
  safe box and report any that cross it.

**The end card** is one more page on a solid brand colour, with everything inside the safe box.
The bottom 35 percent stays plain colour, because the app writes there. Cut to it hard and hold
it 1.5 seconds.

**Sound.**

- Use one take's whole sound track, uncut, and let its last word run on under the end card.
- Add a music bed with `elevenlabs/music` from the first frame through the end card, so the
  sound doesn't stop dead when the card arrives. Ask for 10 seconds, "starts instantly at full
  energy on the first beat, no intro", and cut it. Any cue under a minute costs the same.
- Keep the music about 8 dB under the take's sound. Mix to stereo, then measure the loudness
  and correct it to -16 LUFS with peaks under -1 dB. One pass usually lands a little low.

**Export** H.264 in MP4, yuv420p, the take's frame rate, AAC stereo at 192 kbps and 48 kHz, with
the fast-start flag, named like `acme_snap_a_1080x1920.mp4`.

## 6. Contact sheet and mockup

**The contact sheet** is one image to judge the ad from without playing it: a frame from the
middle of each shot and the end card, each with its time, then the first frame again with
Snapchat's bands laid over it and the safe box outlined. Under them: the brand name, the
headlines with their character counts, the button, the timed plan, and versions B and C marked
"script only, not made". Take the frames from the finished file.

**The mockup** shows the first frame full screen on an iPhone 17 Pro, drawn in HTML and rendered
at a scale factor of 3.

- The phone: a dark rounded frame round a screen of 402 by 874 points, the time and the battery
  at the top on black. The ad sits under that at full width, 9:16, with black below.
- Over the bottom of the ad, draw what the app writes: a small round picture with the brand's own
  mark, the brand name, the headline, a small "Ad" tag and a wide rounded button. Over the top,
  a thin timer bar. Plain shapes only: no ghost, no app icons, no name but the brand's own.
- Use the real first frame of the finished file, placed by code, so the type stays true. Say it
  is a drawing of the app, not a screenshot of it.

## 7. Check the ad

Watch it at full size, then at phone size, about 400 pixels wide, with the sound on and then off.

- The file is 1080 x 1920, H.264 with AAC stereo sound, 6 to 9 seconds. Measure it.
- The first frame is in motion, has the logo on it, and says what the customer gets.
- Muted, the three lines and the end card still tell the whole ad.
- With sound, every word is the script's, and all of it is from one take. Check the words with
  `elevenlabs/scribe-v2`. It takes sound only: save the finished file's sound
  (`ffmpeg -i ad.mp4 -vn ad.mp3`), upload it with `asset_upload` and pass it as `audio`, with the
  brand and product names as `keyterms`. Compare its text with the script word for word.
- Every word and the logo are inside the safe box in every state.
- No face sits under the type or under the app's bands, and the action isn't hidden.
- The offer is on screen by second 3, and its small print is on the end card.
- Every claim is on the brand's site today, with its qualifiers.
- No signs of generation: hands, teeth, a face or outfit that changes at a cut, writing or logos
  the model invented. Look at one frame per shot at full size.
- Nothing from Snapchat's own app is in the video, and no drawn button.
- The loudness is near -16 LUFS and the sound runs to the last frame.
- The brand name and the headlines are inside their limits.

Then have `google/gemini-4-argon` watch the finished ad once as an ordinary viewer: who is it from, what is the offer, every word heard, and what looks wrong or generated? Treat what it says as leads to check. If it refuses, try `google/gemini-4-neon`. If both refuse, the words are already checked: look at the frames yourself, and say on delivery that nobody else watched.

Fix what fails. Say plainly whatever you can't fix.

## 8. Deliver

- **The ad**, the contact sheet and the mockup, uploaded with `asset_upload` for links to share.
- **The text:** the brand name, the three headlines and the button.
- **Versions B and C** as timed scripts, marked "script only, not made", with what each tests.
- The finished ad's script, the run ids, and the cost from `spend_get` with the budget tag.
- Say that the picture is a 480p take scaled up to Snapchat's canvas: right for a test, soft on a
  large phone. Offer a 1080p version, and say it will be a new take unless a draft was kept.
- Say that the people in it are generated. Name any claim the brand should confirm, any known
  flaw, and any font that is licensed only to the brand's own site.
- Tell them to switch on the safe zone toggle in Snapchat's Ads Manager preview before the ad
  goes live.
- Offer more: version B or C made, a 6 second cut for the Commercial slot, or a longer ad for
  other apps with `meta-video-ads`.

## Watch out for

- A slow start. If the first second could be cut and nothing is lost, cut it.
- Type or a logo in the bottom 35 percent. The app's own text lands on it.
- No invented statistics, reviews, prices, awards or customers. No real people's faces or voices.
- Regulated products need the brand's own wording and small print, inside the safe box.
