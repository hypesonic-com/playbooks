---
name: youtube-shorts-ads
description: "Make a finished 9:16 vertical video ad for YouTube Shorts from a brand's website. One 15 to 25 second Shorts ad with a voice, burned-in captions and an end card inside YouTube's safe zone, plus two more openings as scripts, the headline and description text, and a phone mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "YouTube Shorts ads"
  tags: "youtube, shorts, google-ads, vertical, video, demand-gen, captions, safe-zone"
  homepage: "https://www.hypesonic.com/playbooks/youtube-shorts-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# YouTube Shorts ads

Use this when someone wants a video ad for YouTube Shorts: a short vertical video that plays
between other Shorts. For Reels or Stories video use `meta-video-ads`, and for a 16:9 commercial
use `ctv-ads`. This playbook builds on `meta-video-ads` for the shared craft (casting, the video
model, repairing a bad part): read it with `playbook_get` before step 3.

Work on your own as far as you can: ask only for what you can't find, then go. Treat what follows
as what usually works, not as a script.

A Shorts ad is TikTok craft with less slang. What is different here:

- **The viewer also searches.** Shorts sit in YouTube's search results and beside long videos,
  and people come to YouTube to look things up. Talk like a person explaining something, in full
  sentences, and say the plain words someone would type: "waterproof sneakers", not a nickname.
- **Sound is on.** Shorts play with sound by default, and Google's own guidance asks for a human
  voice. A clear voice carries the ad. Captions are burned in for viewers who mute.
- **The product comes first.** Show it in the first two seconds and say the brand's name in the
  first five. A swipe costs the viewer nothing.
- **YouTube adds the button.** Its call-to-action button, the channel name and a row of text
  sit over the bottom of your video, and a column of buttons runs down the right side. You never
  draw a button. You keep what matters out from under theirs.

Video is the cost here. Plan the whole ad on paper, quote every run, and make one take.

This playbook needs a shell with ffmpeg and a browser (Chrome). Without one, stop after step 4
and hand over the take, the script and the caption text.

## Before you start

- You need the brand's website. Everything else you can usually find yourself.
- Ask once: which page the ad opens, and which Google campaign type will carry it, if they know.
  It changes when the button appears (see the specs). If nobody knows, plan for Demand Gen.
- The default job is **one finished ad** of 15 to 25 seconds, 9:16, with captions and an end
  card; **two more openings written as scripts**, not filmed, because filming all three triples
  the cost; the text that goes around the ad; a contact sheet; and a phone mockup.
- Generate at 480p in the normal mode (`draft: false`), and keep a 480p ad under 30 seconds.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "youtube-shorts-ads"` on every `run` call, an `idempotency_key` on paid ones,
  and one `budget_tag` for the whole job, so `spend_get` can report this job on its own.

## The specs

These are Google's own numbers, from Google Ads Help: "YouTube Shorts ads: Asset specs and best
practices", "About video ad specs" (it holds the safe zone picture and an overlay to download)
and "About video assets specifications and ad format guidelines for Demand Gen campaigns".
Search the help centre for those titles and re-check before a big job.

- **Shape and size:** 9:16. Google recommends 1080 x 1920 pixels and calls 720 x 1280 the least
  for HD. It accepts down to 480 x 640 but does not recommend it.
- **File:** the ad is a YouTube video. The brand uploads it to its channel, public or unlisted,
  and picks it in Google Ads. MP4 is accepted. The size limit is far above anything you make.
- **Length:** only the first 60 seconds play in the Shorts feed. Google suggests 10 to 30 seconds
  for an ad that asks for an action. A video under 10 seconds can't also run before long videos,
  so 15 to 25 keeps every door open.
- **The button:** YouTube shows its call-to-action button 3 seconds in for Demand Gen,
  Performance Max and App campaigns, and 10 seconds in for Video view and Video reach campaigns.
  A click on a Shorts ad means a click on that button.
- **Text around the ad:** a headline of 40 characters, a long headline of 90, a description of
  90 and a business name of 25. On Shorts the viewer sees the channel's name and one row of
  text, and Google may use any of the three texts there.
- **Labels:** YouTube requires the uploader to disclose realistic generated video with the
  "AI use" setting. Google Ads has its own AI label setting for places whose law asks for one.

**The safe zone.** Google gives one safe area for all vertical video ads, on a 1080 x 1920 frame:

| Band | Pixels | Share | What YouTube puts there |
|---|---|---|---|
| Top | 288 | 15% | The Shorts header and its icons |
| Bottom | 672 | 35% | Channel name, the text row, the call-to-action button |
| Right | 192 | 18% | Like, dislike, comment and share buttons |
| Left | 48 | 4% | A margin |

- What is left is the **safe box**: 840 x 960 pixels, from 48 across and 288 down. Every caption
  and logo belongs inside it, and so do the speaker's face and the product when they matter.
- The right band is three times wider than Meta's. Type centred on the frame is safe when it is
  no wider than 696 pixels. The picture still fills the frame: the bands hold picture, not type.

## 1. Research the brand

- **The site.** Read the home, product and policy pages. Write down what they sell and to whom,
  every claim and number with its qualifiers exactly as written, today's offers, and how they
  talk. This list is the only source of facts for the script. If the site refuses a plain fetch,
  load it in headless Chrome. Font and picture files usually still download when the request
  names the site as the referrer.
- **Fonts, logo, colours.** Take the real font files behind the site's headlines, the real logo
  and the brand colours. Fonts from a font service are licensed to the
  brand's own site: say so when you deliver.
- **Product photos.** Clean photos from every side you will show, of the exact product and
  colour on offer. Look at each one, then upload them with `asset_upload`.
- **Their own YouTube ads.** List them with `google/ad-library/search` and `format: "video"`. A search by `domain` can include other advertisers' ads. To stay on the brand, find its id with `google/ad-library/advertisers` (the brand's name as `query`) and pass it as `advertiser_id`. Open five or six with `google/ad-library/get`: the newest, and the ones with the longest run between first and last shown.
  - A version can carry a headline, a description, a call to action, the landing link and a
    YouTube link. Many versions come back empty.
  - The library does not say whether a video ad is vertical. Pass a version's YouTube link as
    `post` to `youtube/posts/get`: it returns the length in seconds and whether the video is a
    Short, and a Short is vertical. If that fails twice, open the video's id under YouTube's
    "shorts" address: a vertical video stays there. The landing link's campaign name often says
    "shorts" too. No lookup gives a video's file or its pixel size.
- **Shorts that work, theirs and the category's.**
  - `youtube/posts/by-account` with the channel's `handle`, `type: "short"` and
    `sort: "popular"` lists the brand's most-watched Shorts: title, views, likes and length.
  - `youtube/posts/search` with a `query` in the words a buyer would type, `type: "short"` and
    `sort: "popular"` does the same for the category. `youtube/posts/trending` reads about 48
    Shorts trending now, on any topic.
  - Read how five or six of them open with `youtube/transcripts/by-post`: the link as `post`,
    and `to: 6` for the opening line alone. It returns YouTube's own caption lines with start
    and end seconds, often typed by a machine: good for the words and the timing, not for
    names. No public captions, no lines.
  - Give the YouTube links of two or three, Shorts ads first, to `google/gemini-4-argon` and ask
    for the shots with times, every spoken word, the on-screen text and where it sits, when the
    product first shows, and how it ends.
  - If the watch is refused, don't stall. The transcripts, headlines and descriptions already
    show how they sell on YouTube. For the pictures, study the brand's vertical videos
    elsewhere: list posts with `tiktok/posts/by-account` or `instagram/posts/by-account`, bring
    one or two in with `hypesonic/media-fetch`, and have it watch those files.
- Note who speaks, the first picture, the first sentence and the proof. Take the structure.
  Their people, lines and music stay behind. Write down what you borrowed.

## 2. Plan the whole ad on paper

Nothing is generated in this step. An idea dropped here costs nothing.

**One benefit, one proof.** Pick the one claim from the site that this ad proves, and the plain
picture that proves it: the shoe standing in water, the stain wiping off, the screen doing the
job. If a stranger would not get the idea from one sentence, pick a plainer one.

**Who speaks.** Usually one person: on camera for one line, heard over the other shots. One
voice explaining and showing is how YouTube already looks.

**The shape that works in Shorts:**

1. **0 to 3 seconds: the product doing the surprising thing.** The first frame shows the product,
   large. The first sentence says what is happening in plain words.
2. **3 to 6: who it is and what it is.** The brand's name and the category, said aloud and in the
   caption: "These are Acme. They're one hundred percent waterproof."
3. **6 to 16: the proof, in two or three shots.** Each shot adds one fact.
4. **The last 4 seconds: what to do.** A calm product shot. The voice says the next step, and
   the end card comes up over it.

**Write it as timed shots.** `meta-video-ads` step 3 has the craft (one claim, simple hands, the
product early and late). Here it is one timed shot list for one take, with these rules on top:

- Five or six shots. The times add up to the exact length you will request.
- About two spoken words a second, a little slower than TikTok. Full sentences. No slang, no
  "POV", no "run, don't walk", no shouting.
- Say the brand's name by second five and again in the last line. Write an odd name the way it
  sounds, and a web address as words: "acme dot com".
- **Plan two bands.** The subject (the face, or the product) lives in the upper half of the
  frame, between 15 and 50 percent of the way down. The captions live just under it, between 54
  and 64 percent. Below that is ground, legs or a table, and YouTube's text. For something low
  such as shoes, put the camera on the ground, close.
- **One voice, one request.** Voices do not match across separate takes. Whoever speaks does all
  their speaking inside one video request. Any shot made on its own later shows nobody speaking.
- Keep the physics simple: gentle, slow actions. Splashes, pours and crowds usually look fake.
- A demonstration that is acted or generated carries the word "Dramatization" on those shots.

**Two more openings, as scripts.** Write openings B and C: each replaces only the first 2 to 4
seconds and tests one different way in. Three that differ well: the result first (usually the
one you film), the problem first, and a question in the words a person would search. For each,
write the picture, the line, the caption and where it joins the body. Don't film them. If the
person wants them, the `hook-pack` playbook builds new openings onto a finished ad.

**The text around the ad.** Write these now and count the characters:

- Headline, 40 or fewer: what it is, in search words. "Waterproof sneakers for rainy days".
- Long headline, 90 or fewer, and description, 90 or fewer. The first 40 characters of the
  description must stand alone, because a phone cuts it after one row.
- The call to action from Google's list ("Shop now", "Learn more", "Sign up"), the business
  name, 25 or fewer, and a plain, searchable title for the YouTube upload.

If anyone is there to look, show the plan and get a yes before you generate.

## 3. Cast and voice

Follow `meta-video-ads` step 4. The short version:

- Make the person with `higgsfield/soul-v2` at 9:16: a plain full-body casting photo on white,
  four takes, pick one. Give a specific styled outfit, "plain, no print, no lettering", and name
  the shoes.
- If they wear or hold the product, put the real product on them with `google/nano-banana-3`:
  the casting photo first, then the real product photos, and "change only her shoes". Use
  `openai/gpt-image-2.6/sunburst` when a label has fine print. Compare with the real photos.
- **The voice.** With one speaker in one request, describe the voice in the prompt and let the video model make it: age, accent, "calm, clear, warm, unhurried, like explaining something to a friend, the same voice in every shot". It held across five shots in testing. Design a voice with `google/gemini-voice-design` when the brand wants the same voice in later ads, and then pass its read as a reference audio.

## 4. Generate the take

Use `bytedance/seedance-2.5`. Read its schema with `endpoint_get` first.

- **One request for the whole ad**, at its full length, 9:16, 480p, `draft: false`, sound on. Quote it with `estimate: true`.
- Pass the dressed cast photo first, then two or three product photos, as `reference_images`.
  Name them in the prompt in that order: "Mei, the woman in @Image1", "the sneakers in @Image2
  and @Image3". Describe the product in words too: colour, material, the detail that marks it.
- The prompt is the timed shot list: for each shot its start and end, the action, the camera, and
  the line in quotes, with who says it and whether they are on camera or heard over the shot.
- Add once, for the whole take: "No on-screen text, no captions, no logos added, no music." Ask
  for the subject in the upper half of every shot, but expect that to be followed loosely. In
  testing a second take with stricter framing words framed no better. Step 5 fixes it for free.
- **Watch the take before you spend again.** Look at a frame from each shot, and check what the voice said with `elevenlabs/scribe-v2`. It takes audio only: save the sound (`ffmpeg -i take.mp4 -vn take.mp3`), upload it with `asset_upload` and pass the asset as `audio`, with the brand and product names as `keyterms`. It returns the text and every word's start and end in seconds. Compare the text with the script word for word.
  - Framing a little low, or dead air between lines: fix both in the edit.
  - A wrong word or one bad shot: see `meta-video-ads` step 6, "Repair a bad part, and keep the
    rest". Its edit runs on HappyWan, and has not yet been tried on a Seedance take.
  - The product wrong or the person changing in most shots: write a clearer prompt and make the
    take once more. Two takes is the usual limit for this job.

## 5. Edit

Build the master at **1080 x 1920**, at the take's frame rate, H.264 with AAC sound.

- **Enlarge the take** to 1080 wide with a Lanczos filter and crop the height to 1920. A 480p
  take is 480 x 854, under Google's HD floor. Enlarged, the footage is no sharper, but captions
  and the end card are set at full size and stay crisp.
- **Lift a subject that sits too low.** Enlarge that shot by up to 15 percent more and keep the
  lower part of the picture. Everything moves up the screen, clear of the caption band. Past 20
  percent the picture goes soft.
- **Cut the dead air:** the silence before the first word and any pause over a second. Find the
  pauses from the sound itself (a silence detector on the voice band), which places a cut more
  exactly than word times from speech to text. Make each cut land on a shot change, so nothing
  jumps.
- **Captions.** Phrases, not single flashing words: two to five words that match the voice,
  changing with the speech.
  - Set them in the brand's font, about 58 to 66 pixels, white with a dark outline, centred, 696
    pixels wide at most, between 54 and 64 percent of the way down (1040 to 1230 pixels).
  - Take each caption's start and end from the word times of `elevenlabs/scribe-v2`, run as in
    step 4 on the sound of the cut once the dead air is out. Times count from the file's start.
  - Break a two-row caption by hand so no word is left alone. A caption ends at the cut.
  - Render the captions in the browser from one HTML page that loads the brand's font file, on
    a transparent background, cut the screenshot into one PNG each, and lay each over the video
    for its time span with ffmpeg. A web font file works in the browser as it is.
  - Spell the brand's name right even where the voice slurs it.
- **End card**, over the last 3 seconds: the real logo, one line that says what the product
  is, and the next step in the same words the voice uses ("Find yours at acme.com"). Build it in
  HTML in the brand's fonts and colours, centred, inside the safe box. Fade it in as the last
  line starts and hold it almost a second after the voice ends. No button shape, no arrow, no
  "tap here": YouTube's real button sits just below, and Google's guidance says a drawn one
  confuses people.
- **Sound.** Keep the take's voice and room sound. Maybe add quiet music with `elevenlabs/music`, about 16 dB under the voice. If the background drops out between lines, lay a bed from `elevenlabs/sound-effects-v2` under it. Master to about -14 LUFS, peaks under -1 dB.

## 6. Contact sheet and mockup

**The contact sheet.** One image: a frame from each shot and the end card with their captions
and times, and under each the same frame with Google's bands laid over it (top 288, bottom 672,
right 192, left 48, the safe box outlined). Add what the voice says, the two scripted openings
and the texts with their character counts.

**The mockup.** Show the first frame of the finished ad in a Shorts-like player on an iPhone 17
Pro, drawn in HTML and rendered by the browser at a scale factor of 3.

- The phone: a dark rounded frame round a screen of 402 by 874 points, time and battery on top.
- The video sits under the status bar at the full width of the screen, 9:16. A row of five plain
  tab icons fills the space under it.
- Over the video, draw what the player draws, as plain shapes: small icons at the top; a column
  of round buttons down the right side; and at the bottom left a round picture with the brand's
  initial, the brand's name, "Sponsored", the first row of your description, and a card with
  your headline and call to action.
- No platform logo, and no account name except the brand's own. Say it is a drawing of a player,
  not a screenshot. Place the real frame by code: a model that redraws it changes the ad.

## 7. Check before you show anyone

- **The file:** 1080 x 1920, H.264 with AAC, the length you planned, under 30 seconds.
- **Every word:** run `elevenlabs/scribe-v2` on the final sound, as in step 4, and compare its
  text with the script. The brand's name and the web address are where it goes wrong.
- **The first five seconds:** the product is on screen, large, from the first frame, and the
  brand's name has been said and shown in a caption.
- **The safe box:** on the contact sheet, no caption, logo or end-card word touches a band, and
  the face and the proof of the claim are clear of them.
- **Captions:** spelling, timing against the voice, none across a cut, none over a face or over
  the part of the product that proves the claim.
- **Every shot at full size:** hands, teeth, extra people, a face or outfit that changes,
  garbled print, and above all the product: compare it with the real photos part by part.
- **Claims:** every spoken and written claim is on the site today, with its qualifiers.
- **No drawn buttons or player parts** inside the video.
- **Fresh eyes:** have `google/gemini-4-argon` watch the final once as someone swiping through
  Shorts: what is this, who is it from, what did the voice say, what looks generated or wrong,
  would you keep watching after three seconds? Treat what it says as leads, not a verdict. If it
  is refused or down, look at three frames a second from every shot yourself, and say on
  delivery that no second viewer saw it.

Fix what fails. Say plainly what you could not fix.

## 8. Deliver

- **The ad, the contact sheet and the mockup**, each uploaded with `asset_upload` for a link,
  and the files themselves.
- **The texts**, ready to paste, with character counts, and the title for the YouTube upload.
- **Openings B and C**, marked as scripts that were not filmed, each with what it tests.
- **How to run it:** upload the video to the brand's YouTube channel as public or unlisted, turn
  on the "AI use" disclosure because the footage is generated, pick the video in a Google Ads
  campaign that serves Shorts, and check Google's own preview before it goes live.
- **What it cost**, from `spend_get` with the job's budget tag, and the run ids.
- **What to know:** the footage is 480p enlarged to 1080; every claim the brand should confirm;
  fonts licensed only for the brand's site; any known flaw; what you borrowed from which ad.
- **Offer more:** the same ad remade at 1080p; openings B and C filmed with `hook-pack`; a cut
  for Reels with `meta-video-ads`, where the safe area differs.

## Watch out for

- Type or the product under the bottom 35 percent or the right-hand 192 pixels. It is the most
  common fault.
- Slang, a shouted hook or flashing one-word captions. It reads as another platform's ad.
- No invented statistics, reviews, prices, awards or customers. No real people's faces or voices.
- Health, finance and other regulated products need the brand's own wording and any required
  line, readable and inside the safe box.
- Don't pose as a creator's own review. It is the brand's ad on the brand's channel.
- Headless Chrome sometimes exits with an error after it has written the picture. Check for the
  file before you call the render failed, and try again if it is missing.
