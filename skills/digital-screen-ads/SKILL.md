---
name: digital-screen-ads
description: "Make digital out-of-home ads (DOOH) for roadside billboards and mall, station and airport screens from a brand's website. One idea in three lines, as silent 1920x1080 and 1080x1920 stills, an 8-second video with one slow move for screens that allow it, and roadside and mall mockups. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Digital screen ads"
  tags: "dooh, out-of-home, billboard, digital-screen, airport, mall, static, video"
  homepage: "https://www.hypesonic.com/playbooks/digital-screen-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Digital screen ads

Use this when someone wants ads for digital out-of-home screens: roadside and highway billboards,
bus-shelter and kerbside panels, and the screens in malls, stations and airports. It makes stills,
and a short silent video for the screens that allow motion. For printed posters use the
`flyers-and-posters` playbook.

Work on your own as far as you can: ask only for what you can't find, then go. Picture where the
ad runs. A driver gives the screen two or three seconds. A shopper walks by with a bag in each
hand. Nobody chose to look, nobody can tap, and there is no sound. Your ad shares the screen with
others, so most people get one glance, from far away, at whatever moment they look up.

Treat everything below as what usually works, not as a script: where it says "maybe" or
"usually", use your judgment for this brand.

Three things make a screen ad work:

- **It is a poster.** One picture, one line of seven words or fewer, and a logo far bigger than
  feels polite. If it needs a second sentence it is the wrong idea for this place.
- **Every frame is the whole ad.** People look up in the middle. Nothing builds, there is no
  end card. The line and the logo are there from the first frame to the last, and do not move.
- **The still is the ad. Motion is an extra.** Roadside screens take stills only. Where motion is
  allowed it is one slow thing moving inside the picture, never a cut or a flash.

The type is typeset, not generated: the line and the logo are set in HTML in the brand's own
fonts, rendered by a browser, and laid over the video by code. This needs a shell with Chrome
and ffmpeg. Without one, hand over the pictures and the copy.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once, if anyone is there: which screens are booked, in which country, and for the screen
  owner's spec sheet. If nobody knows yet, make the default.
- The default: one idea in three versions that differ only in the line. Each version as a still
  at 1920 x 1080 and at 1080 x 1920, and as a held 8-second video of that still. The strongest
  version also as an 8-second video with one slow move, upright. Two mockups: a roadside screen
  and a mall screen.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "digital-screen-ads"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

There is no single spec. Every screen owner publishes its own, screen by screen. These numbers
come from the public spec pages of two large US screen owners, two large UK ones and one buying
exchange. Before a booking, read the owner's "digital specifications" page for the exact
screen, or the buying platform's spec sheet. That sheet wins over this table.

| Where | Sizes seen most | Motion | One showing lasts |
|---|---|---|---|
| Roadside billboards | 1400 x 400, 840 x 400 (US). Odd sizes (UK) | Still only | 6 to 12 s |
| Street panels, bus shelters | 1080 x 1920 | Still. Some allow a subtle move | 10 to 12 s |
| Malls, stations, supermarkets | 1080 x 1920, 1920 x 1080 | Still or video | 6 to 10 s |
| Airports | 1920 x 1080, 1080 x 1920 | Still or video | 10 s |

- **Stills:** JPG or PNG, RGB, at the screen's exact pixel size. Owners ask for 1 MB or less.
  One buying platform caps a still at 500 KB.
- **Video:** MP4, H.264, no sound: the screens are silent. 30 frames a second in the US, 25 in
  the UK and Europe. An exchange asks for under 5,000 kbps and even pixel sizes, and one buying
  platform caps the file at 7 MB. Exchanges often want 15 seconds. Make 8 unless told otherwise.
- **Motion by place.** Roadside billboards: none. One owner's sheet says "no animated GIFs",
  another "video content is not permitted". Street panels: some owners allow "subtle animation"
  in some cities, never full video, with a still as backup. Malls, stations and airports take
  full video. So the still always ships, and motion is made for the indoor screens.
- **Rules on roadside sheets:** nothing that could distract a driver "through contrasting
  content or use of traffic signs/lights". One large US owner bans QR codes.
- **Approval:** the owner looks at every file before it plays. Allow three working days, seven
  for airports. Alcohol, politics and the like need the owner's yes first.
- **The US billboard strip** (1400 x 400) is a third layout, made when the person names highway
  billboards: a 3.5 to 1 band cut from the wide picture round the subject, the line on two rows
  at a quarter of the height, the logo under it 300 pixels wide. Run the same tests on it.

## 1. Research the brand

- **The site.** Read the home, product and about pages. Write down what they sell, every claim
  with its qualifiers exactly as written, and how they talk. This list is the only source of
  facts for the line. If the site refuses a plain fetch, load it in headless Chrome. Its font
  and picture files usually still download with the site named as referrer.
- **Fonts, logo, colours.** Find the real font files behind the site's font rules, and check
  which one the headlines use. Take the real wordmark as a vector file and make a white copy.
  Fonts served for the brand's site are licensed to that site: say so on delivery.
- **Product photos.** Two to four clean photos of one product, from several angles, uploaded
  with `asset_upload`. Check each is the product you mean and not a similar-named one.
- **What they already say.** Find the brand with `meta/ad-library/advertisers` (several pages can share a name: check the category), then list its ads with `meta/ad-library/search`. You are after the few words the brand repeats in its longest-running ads, not layouts. That is its proven message, and the screen ad says the same thing shorter.

## 2. Write the idea and the three lines

**One idea:** one benefit from the site, and one picture that shows it without help. Cover the
words: can a stranger still say what kind of thing is sold? A sneaker standing in a puddle
passes. A happy person on a sofa does not.

**The line.**

- Seven words or fewer, counting every word on the screen except the logo. Three or four is
  better. Screen owners' design pages give the same number, for four to five seconds of viewing.
- It says what the customer gets, in words read at a glance. No pun that needs a second look.
  A claim that needs an asterisk can't run here. Pick another claim.
- **Break it into rows before you fall for it.** At the sizes this format needs, a row holds
  about ten or eleven letters in either shape, and three rows is the comfortable most. "100% /
  waterproof / sneakers." fits. "Raining again?" is one row too wide. Short words win.
- Upper and lower case reads faster than capitals from far away.
- No web address, phone number or hashtag at the roadside. Nobody can write it down. The logo
  is the call to action.

**Three versions, one variable.** The picture, the layout and the logo stay the same. Only the
line changes, so the person can test wording screen against screen:

- **A, the plain benefit:** the claim itself. "100% waterproof sneakers."
- **B, the moment:** what the benefit feels like. "Step in it. Socks stay dry."
- **C, the place or the weather:** "Raining? Wear your sneakers." Screens can be bought by
  city, hour and weather, so such a line can be true every time it shows. Say on delivery that
  C needs that kind of buy.

Write the kit: the benefit, the picture in a sentence, the three lines in rows with word
counts, the colours and the font. If anyone is there, get a yes before you generate.

## 3. Make the pictures

Read each endpoint's schema with `endpoint_get` before its first run. You need two pictures with
no words in them, one for each shape: the same subject, composed twice. A crop of one into the
other fails, because the calm area for the type is in a different place.

**Compose for the type, in fractions of the frame.**

- **Wide (16:9):** "The left 55 percent of the frame is calm and dark: only [plain wet asphalt],
  nothing else. The subject sits in the right 40 percent, large, fully inside the frame."
- **Upright (9:16):** "The top 45 percent of the frame is calm and dark: only [plain wet
  asphalt]. The subject is in the lower half, large, no higher than 50 percent of the way down."
- **Upright needs its own camera angle.** Anything that stands, such as a person or a bottle,
  climbs into the type. Asking for standing legs and an empty top half returned two pictures
  stacked with a seam. Pick a view where the top of the frame is truly empty ground: looking
  down at the subject from above, or the subject low with open ground behind it.
- **Dark or strongly coloured, not white.** These screens are lights. White fields pick up a
  colour cast, and one owner's sheet says rich, bold grounds work best by day. Ask for a deep,
  even ground with the product the brightest thing.
- **Still enough to move later.** Avoid a frozen instant such as a splash in mid-air: it can't
  hold for eight seconds. Rain, rings spreading on water, steam or cloth in wind all hold.

**Which model makes what:**

- **Product scenes without a face:** `google/nano-banana-3` at 2K with the brand's real
  product photos as references, and the product's telling details in words too. Make the wide
  picture first. For the upright one pass the wide result as image 1, then the product photos:
  "the same shoes, the same wet street and the same light as image 1".
- **Fine print on a pack:** one more pass with `openai/gpt-image-2.6/sunburst`: "redraw only
  the label exactly as in image 2", the pack shot.
- **People:** rarely needed here. If so, `higgsfield/soul-v2` (four takes, pick one, a styled
  outfit), then placed with `google/nano-banana-3`.
- The product is drawn into the scene, never pasted on. For the wider craft read
  `meta-static-ads` with `playbook_get`.

Look at each picture at full size, then at 300 pixels wide. Compare the product with the real
photos part by part and fix any difference now: once a video is made from a picture, a fix
means paying for the clip again. To move the subject, generate again with the positions
restated. Don't edit. Allow two retakes, then change the idea.

## 4. Lay out and render the stills

Build one HTML page per shape at its exact size: the picture filling the page, the line as text
in the brand's font, the real logo file. Put each row of the line in its own block so its box
can be measured, and let one page render all three versions.

- **Fit the picture first:** resize it to fill the frame with a Lanczos filter, crop evenly.
- **Margins:** nothing you add comes within 5 percent of an edge, about 100 pixels. Screens
  sit in frames, and owners rescale files to odd sizes.
- **The line** sits in the calm area, left-aligned, one weight, white on a dark ground, with
  tight line spacing. Break the rows by hand. Never leave one word alone on the last row.
  - Wide: a font size near 160 pixels, never under 140. That makes capital letters a tenth of
    the frame's height.
  - Upright: near 170 pixels. The longest row should nearly fill the width inside the margins.
  - One size for A, B and C in each shape, set by the longest row of the three.
- **The logo:** the full wordmark in white, a quarter of the frame's width on the wide shape
  (bottom left) and two fifths on the upright one (right under the line, like a signature). It
  feels too big on your monitor. It is right on a street.
- **A soft dark gradient** under the type, fading out before the subject, steadies the contrast.
  Keep it in the type layer, not the picture, so the video gets it too.
- **Contrast is measured, not judged.** Render the page once with the type hidden. For the box
  behind each row and behind the logo, compute the contrast ratio between the type colour and
  the picture: 7 to 1 or more against the average, and 4.5 to 1 against the lightest tenth of
  the pixels (an exchange's design guide gives both numbers). A dark, calm ground reaches 10 to
  1. If a box fails, remake the picture calmer. No outlines, no hard shadows.

**Render** with headless Chrome, one render at a time: `chrome --headless=new
--force-device-scale-factor=1 --hide-scrollbars --window-size=1920,1080 --screenshot=out.png
page.html`, with a fresh `--user-data-dir` and a time limit. Save each still as a JPG at quality
92 with colour subsampling off, which lands near 500 KB. Name files like
`acme_a_wide_1920x1080.jpg`.

**The far-away test.** Put all six stills on one sheet shrunk to 480 pixels on the long side,
and again at 160. At 480 every word must read. At 160 you should still know the brand and the
product. Many roadside screens are only a few hundred pixels across.

## 5. Make the videos

**The held still**, for every still. Some platforms want a video file even for a still, and it
costs nothing: `ffmpeg -loop 1 -framerate 30 -i still.png -t 8 -c:v libx264 -pix_fmt yuv420p
-crf 16 -maxrate 4800k -bufsize 9600k -an -movflags +faststart out.mp4`.

**The moving version** is the same poster with one slow thing moving in the picture. Make it for
one version, usually A. Upright first: the screens that take motion are mostly upright. Make the
wide one too when airports or wide indoor screens are booked.

1. Upload the picture without type, at the exact frame size, with `asset_upload`.
2. Run `bytedance/seedance-2.5` with that picture as `first_frame`, `aspect_ratio: "adaptive"`, `duration: 8`, `generate_audio: false` and `draft: true`. A draft is 480p.
3. The prompt names one move and forbids the rest: "Locked-off camera on a tripod. No camera
   movement, no zoom, no cut, one continuous shot. Only this moves: [rain falls steadily, and
   raindrop rings spread slowly on the puddle]. The person stands perfectly still. The shoes,
   the ground and the light stay exactly as in the first frame for the whole shot. The top 45
   percent of the frame stays plain dark wet asphalt. No text, no logos, no new objects."
4. Render the type layer on its own: the same page with the picture hidden and Chrome's
   `--default-background-color=00000000`, saved as a PNG with a clear background.
5. Lay it over the clip with ffmpeg, so the type is the real type and never moves:
   `ffmpeg -i clip.mp4 -i type.png -filter_complex "[0:v]scale=1080:1920:flags=lanczos:
   force_original_aspect_ratio=increase,crop=1080:1920,fps=30[v];[v][1:v]overlay=0:0" -t 8 -an
   -c:v libx264 -pix_fmt yuv420p -crf 18 -maxrate 4800k -bufsize 9600k -movflags +faststart
   out.mp4`. Use `fps=25` for the UK and Europe. The clip arrives at 24 frames a second and a
   hair over 8 seconds. This fixes both and comes out near 4 MB.
6. Pull the frames at 0, 4 and 7.9 seconds and look at them next to the still. Each must pass
   as the poster: subject in place, calm area calm, type clear. If the subject drifted under
   the type or the camera moved, run it again with the fault named in the prompt.
7. A 480p draft is soft when scaled up. It is for judging the move. When the person approves it, remake it with `bytedance/seedance-2.5/from-draft` at 1080p. Ask first. Then repeat steps 5 and 6.

If the clip fails twice, deliver the held still and say so. A move that looks wrong is worse
than none.

## 6. Build the mockups

Show the wide still on a roadside screen and the upright one on a mall screen. Place the ad by
code: a model that redraws it changes the type.

- **Make each scene** with `google/nano-banana-3` at 2K: a straight-on photograph with one
  digital screen "showing a flat, pure magenta picture (#FF00FF) edge to edge", "a perfect
  rectangle with straight edges, seen square-on with no perspective tilt", nothing in front
  of it.
  - Roadside, 16:9: "one 16:9 digital billboard on a single steel pole beside a wet city road
    at dusk, about a third of the picture's width, seen from a car's distance".
  - Mall, 4:5: "one upright 9:16 freestanding digital totem in a bright mall walkway, about 65
    percent of the picture's height".
  - Add: "No logos, no brand or shop names, no readable words anywhere, every sign out of focus
    and blank, people seen from behind. The magenta stays on the screen only." Then look, and
    remake a scene that shows a real name.
- **Place the ad.** Find the four corners of the magenta area. Check its shape is within 5
  percent of the ad's. Shrink the still to about twice the screen's size in the scene, warp it
  to the corners, and soften the edge. A screen is a light, so don't darken the ad with the
  scene's shadows. Turn any magenta left outside the screen to grey.
- The roadside mockup is also a reading test. If you can't read the line there at phone size,
  a driver can't either.

## 7. Check every file

- Each still is exactly 1920 x 1080 or 1080 x 1920, RGB, a JPG under 1 MB. Measure the files.
- Seven words or fewer on screen, logo aside. Count them on the render.
- Nothing you added is within 5 percent of an edge, and contrast passes both numbers.
- The far-away test passes at 480 and at 160 pixels.
- No large white field. Nothing that looks like a road sign, a traffic light or a warning.
- Every claim is on the brand's site today and needs no small print.
- No signs of generation. The product matches its photos: stitching, soles, tabs.
- Each video: `ffprobe` shows H.264, the right size, 8.0 seconds, 25 or 30 frames a second, no
  audio stream, under 5,000 kbps and under 7 MB. The type does not move. No cut, no flash.

Then have `google/gemini-4-argon` look at both mockups and the moving video in one question, as a passer-by: "You glance at each screen for two seconds as you drive or walk past. Which brand is it, what does it sell, and what did the line say? Then look longer: what looks wrong, generated or hard to read? In the video, does the camera or the text move, and is there any cut or flash?" Treat what it says as a lead, not a verdict. If the call fails, do this look yourself and say so. Fix what fails and render again.

## 8. Deliver

- **The files** in a folder and a zip: six stills, six held-still videos, the moving video.
  `asset_upload` takes no zips, so upload the overview, the mockups and the moving video.
- **One overview image:** the three versions in both shapes, three frames of the video and the
  two mockups, at a size where the lines can be read.
- **A table:** each file with its version, its line and word count, its pixel size and weight,
  and where it may run. Stills and held stills: anywhere. The moving video: malls, stations,
  airports and street panels that allow subtle animation. Never roadside billboards.
- **What happens next:** with the owner's spec sheet for each booked screen, you re-export to
  its exact pixel size, slot length and frame rate.
- **Honest notes:** the video is a 480p draft until remade, the mockups are illustrations,
  version C needs a weather or place buy, any font licensed only to the brand's site, every
  claim to confirm, any known flaw.
- **What it cost,** from `spend_get` with the job's budget tag.
- Offer more: the 1080p remake, the wide moving version, the billboard strip, a second idea.

## Watch out for

- More than seven words, or a second message. It is the most common fault.
- Type that fades in, slides or pulses. White backgrounds, thin type, pastel on pastel.
- A QR code or a web address at the roadside. On a mall screen a short address is fine.
- No invented statistics, reviews, prices, awards or customers. No real people's faces.
- Regulated products need the brand's own wording. If the required small print can't be read
  from the street, the ad can't run there.
