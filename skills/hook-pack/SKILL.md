---
name: hook-pack
description: "Take one finished vertical video ad and make ten versions with ten different openings (hooks), identical after the first seconds, to test which opening stops the scroll on Reels, Stories and feed. Needs the brand's website and the ad. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Hook pack"
  tags: "meta, video, reels, hooks, hook-test, creative-testing, variations, strategy"
  homepage: "https://www.hypesonic.com/playbooks/hook-pack"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Hook pack

Use this when someone has a video ad that works, or might, and wants to know which opening gets
it watched. It makes ten versions of that one ad. Each has a different first two or three seconds
and the same body after it, frame for frame.

The reason is simple. The first seconds decide whether anyone sees the rest, so the opening is the
cheapest thing in video advertising to test: the body is already paid for.

Work on your own as far as you can: ask only for what you can't find, then go. Everything below is
how strong packs were made. Treat it as what usually works, not as a script: where it says "maybe"
or "usually", use your judgment for this ad.

Three things make a hook pack worth running:

- **Only the opening changes.** After the join, every version is the same picture and the same
  sound at the same level. If the bodies differ, the test can't say what won.
- **Ten kinds of opening, not ten wordings of one.** A question, a result shown first and a
  problem acted out are three tests. The same question said three ways is one.
- **The join can't be seen or heard.** The background sound runs across the cut, the captions are
  in the body's own style, and nobody's face or voice changes on the way through.

This playbook needs a shell with ffmpeg and a browser (Chrome). Without one, stop after step 3 and
hand over the ten openings as a written table.

## Before you start

- You need the brand's website and one finished vertical video ad: a file, or a link to the post.
  `hypesonic/media-fetch` brings in a public TikTok or Instagram post. If there is no ad yet, make
  one first with the `meta-video-ads` playbook (read it with `playbook_get`), then come back.
- Ask once for anything that makes the job cleaner. None of it is required:
  - The same cut without captions, and the voices, music and background sound as separate files.
  - If the ad was generated: the cast photos, the product photos, the voice ids and the fonts.
  - Any results the ad already has. If it runs today, the opening it has is the one to beat.
- Ask whether the people in the ad are real (a creator, a founder, a customer, an actor) or
  generated. This decides which openings you may make: see "People" in step 3.
- Defaults when nobody says otherwise: ten new openings plus the untouched ad as the control, at
  the ad's own size, frame rate and resolution. New footage at 480p when the ad is 480p.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`. Half of a pack usually costs nothing, so a small cap still gets a real test.
- Pass `playbook: "hook-pack"` on every `run` call, an `idempotency_key` on paid ones, and one
  `budget_tag` for the whole job, so `spend_get` can report this job on its own.
- Keep a progress note as you go: what is done, the run ids, and what was spent.

## The specs

The pack inherits the ad's format. These are Meta's rules for a Reels video ad, read on 3 December
2026 from the Meta Ads Guide page "Instagram Reels" (video). Check that page before a big job.

- **File:** MP4 or MOV, H.264 video, stereo AAC sound at 128 kbps or more, a fixed frame rate.
- **Shape:** 9:16. Meta recommends 1440 x 2560 pixels.
- **Smallest width:** 250 pixels for an ad under 30 seconds, 500 pixels for 30 seconds or longer.
  This matters here: an opening placed in front of the ad makes it longer, and a 480p file that
  passes 30 seconds is under the limit. Scaling it up adds no detail. Treat a 480p pack as a draft
  for review, and remake the winners at 720p or above before they run.
- **Length:** up to 15 minutes. **Weight:** up to 4 GB.
- **Safe area:** keep text and logos out of the top 14%, the bottom 35% and 6% at each side. The
  app's own buttons sit there. With a disclaimer on screen, Meta says to keep the bottom 40% clear.
- **Sound and captions:** both recommended. No licensed music.

Meta counts a **3-second video play** when the video plays for at least three seconds, and a
**ThruPlay** when it plays to the end or for at least 15 seconds (Meta's help page "About video ad
metrics"). Those two numbers are how the pack is read, so every opening must do its work inside
three seconds.

## 1. Learn the brand and watch the ad

- **The site.** Read the home page and the page for the product in the ad. Write down every claim
  and number with its qualifiers, exactly as written, and the offers live today. This list is the
  only source of facts for a new opening. If the site refuses a plain fetch, load it in a headless
  browser and read the page it renders.
- **How the brand already opens.** Find the brand with `meta/ad-library/advertisers`, list its
  video ads with `meta/ad-library/search` (pass `advertiser_id`, set `media_type` to `video`), and
  open three or four that have run longest with `meta/ad-library/get`. Ask `google/gemini-4-argon`
  about the first four seconds of each: the first frame, the words, the text on screen, and what
  kind of opening it is. Pass at most two videos per question: more is refused for size. The kinds
  a brand keeps running are a strong hint. Plan some openings of those kinds, and one or two of a
  kind the brand has not tried.
- **Watch the ad.** Upload it with `asset_upload` and ask `google/gemini-4-argon` for: every shot
  with its start and end, every spoken line with its times and whether the speaker's mouth is on
  screen, the music and background sound, the caption style, and the two or three strongest
  moments later in the ad.
- **Then measure it.** The model's times are close, not exact. With ffmpeg and ffprobe, find:
  - the size, the frame rate and the length;
  - the shot cuts, with a scene filter such as `select='gt(scene,0.3)',showinfo`;
  - the gaps in the speech, with `silencedetect`;
  - the loudness of the whole ad with `ebur128`, and the level of a spoken stretch and of a pause
    with `volumedetect`.
- **Write the ad's sheet.** Size, frame rate, loudness, music or none, the background sound, and
  the caption style: the font, the case, the size, the colours, the outline, how many words at a
  time, and where on the frame they sit. Note any notice the ad carries, such as "Dramatization".
  Every new opening has to match this sheet.

## 2. Find the join

The join is the frame where the opening ends and the body begins. Every version is identical from
there on.

- It is usually the first shot cut, somewhere between one and four seconds in. Put it on a cut
  that falls in a gap in the speech. Never inside a word, and with music, on a beat.
- **Write the hand-off in one sentence:** what must the viewer already know, at the join, for the
  body to make sense? If the body's first line answers the opening ("Would you do it?" "Absolutely
  not."), the hand-off is that question, and every new opening has to deliver it or sit in front
  of it.
- Play the body alone from the join, once with sound and once without. Whatever is missing is the
  hand-off.

An opening meets the body in one of three ways. Choose one for each opening:

| Way | What changes | When to use it |
|---|---|---|
| **Over** | The opening shot stays. New text, or a new spoken line. | The picture already works. |
| **Swap** | New or re-cut pictures replace the opening. | The new opening gives the hand-off. |
| **In front** | A short piece goes ahead of the whole ad. | The body needs its own opening. |

Keep a piece that goes in front to about two seconds, three at most. It delays everything behind
it, and the ad's own opening still has to play.

## 3. Write ten openings

Write all ten before you make any. Each is a different kind. Kinds that have worked:

- **A text line over the first shot.** One line that teases the best moment. It also makes the ad
  work with the sound off.
- **The result first.** One or two seconds of the pay-off shot from later in the ad, then the ad.
- **The reaction first.** A bystander's face or last line from the end of the ad, then the ad.
- **Start late.** Drop the opening and begin on the next shot, usually a face. Put what the
  opening said on screen as a line of text.
- **Proof first.** A number or a fact from the site, typeset on a card with the real product
  photo: a rating, a count of reviews, a guarantee.
- **A new line over the same picture.** The same shot, with different words: a bet, a claim, a
  warning.
- **A call to a kind of person.** "If you own white sneakers, look away."
- **A question to the viewer.** As text, over a shot from the viewer's own point of view.
- **A problem acted out.** Two seconds of the bad thing the product ends.
- **A visual surprise.** The product doing something a viewer has to look at twice.
- Also: the offer first when a real one is live, a comparison, a strange object in the first
  frame, a sound that starts before the picture explains it.

Rules for every opening:

- **It does its work in three seconds.** One thought. Six to ten spoken words at most.
- **The first frame is the poster.** It is what shows before the video plays. No black frame, no
  fade up from black, no logo card. A face, the product, or the strange thing, from frame one,
  and above the bottom third of the frame, where the app's own text sits.
- **It keeps its promise.** The opening may tease only what the body delivers. A hook that wins
  the first three seconds and loses the next ten has only bought the wrong viewers.
- **It fits the ad's own story.** If the body is a chance meeting in the street, nobody in it can
  tell the camera beforehand what is about to happen. An opening that breaks the premise feels
  bolted on, however well it is made.
- **Facts come from the site**, with their qualifiers. No invented numbers, reviews or quotes.
- **It delivers the hand-off**, or it goes in front.
- **It reads with the sound off.** Put its words on screen in the body's caption style.
- **Keep hard words out of new spoken lines** when you can: the brand name most of all. Video
  models say them wrong, and the body and the end card already name the brand.

**People.** A face or a voice that carries over the join is the hardest thing in this job to
match. In testing, new footage of an ad's own person talking to the camera came back with a
different skin, a flatter voice and a stiff mouth, twice, and a viewer could tell at the cut.

- New footage joins best when it shows nobody who speaks in the body: the product, hands, feet,
  the place, a stranger who is plainly someone else.
- A new line from someone who is off screen joins well: only the voice has to match.
- If the ad's own person has to appear, keep them silent, or small in the frame. Bring them back
  talking in close-up only when asked, and budget for several tries.
- If the people in the ad are real, don't generate new footage of them, don't generate speech in
  their voice, and don't change their words. Their openings come from re-cuts, text, cards, and
  new footage that doesn't show them.

**Order the ten from cheapest to dearest** and number them in that order, 01 to 10. Then someone
with a small budget can stop at five and still have a fair test.

| Tier | What it is | Usual cost at 480p |
|---|---|---|
| Free | Text over a shot, re-cuts, a typeset card | Nothing |
| Cheap | A new spoken line with no new picture | Least, with a voice id |
| Dear | New footage | Most, for each try of 4 seconds |

Aim for about five free, two cheap and three dear. If the cap won't cover ten, make the free and
cheap ones in full and at least two that need new footage, and deliver the rest as scripts.

Write the plan as a table: number, kind, the line, the picture, the way it meets the body, what
has to be made, and the quote. If anyone is there to look, show it and get a yes before you spend.

## 4. Make the openings

Read each endpoint's schema with `endpoint_get` before its first run.

**Text and cards (free).** Typeset them in the brand's own font files.

- A line over a shot: render it in HTML with headless Chrome to a PNG with a clear background at
  the video's size (add `--default-background-color=00000000`), and lay it over the shot with
  ffmpeg's `overlay`. Keep it in the safe area, clear of the captions already there, and off
  every face. Hold it for the whole opening, or at least a second and a half.
- A card: build it in HTML at twice the video's size, with the real product photo. Give it a slow
  push-in with ffmpeg's `zoompan` so it is not a dead still, and lay the ad's background sound
  under it.

**Re-cuts (free).** Take the frames from the clean cut if you have it, so no old caption rides
along, and caption them again in the body's style. If you only have the finished file, a caption
that was burnt in comes with the shot: use a stretch where it helps, or one that has none.

- For "wait for it", play the shot at its real speed and hold its last frame (`tpad` with
  `stop_mode=clone`). Don't slow footage down with ffmpeg's motion interpolation: it warps edges
  and reflections, and a viewer sees it.

**A new spoken line (cheap).**

- If the ad was made with a designed voice and you have its voice id, `google/gemini-3.8-flash-tts` says the new line. A voice id from `minimax/voice-design` goes to `minimax/speech-2.6-hd` instead.
- Without a voice id, make a short take with `bytedance/seedance-2.5`: pass five to ten seconds
  of that person's clean speech, cut from the ad itself, as an audio reference, describe a plain
  shot with the speaker off screen, and write the line. Keep the sound and throw the picture
  away. One six-second take can carry two lines if you ask for a second of silence between them.
- This works for a line said off screen, or over a shot where no mouth shows. Use ffmpeg's
  `atempo` to fit a line that runs a little long, up to about 1.15 times.
- `google/gemini-omni-flash-1.2/edit` can fix one wrong word in a clip. In testing it refused to
  re-speak a whole line, four times out of four, so don't plan an opening around it.
- A narrator who is nobody in the ad can be a stock voice from `elevenlabs/eleven-v3`. Use one
  only where a new voice makes sense: a narrator who speaks once and never again can feel odd.

**New footage (dear).** `bytedance/seedance-2.5`, at the ad's shape and resolution, with
`draft: false`. Four seconds is the shortest it makes, and you will usually use two or three.

- Drive it with references, not a start frame: the real product photos, and for a person, the
  cast photo plus a clean, sharp frame of them from the ad. The frame from the ad pulls the skin,
  the hair and the light toward the body.
- Describe the body's place, weather, light and camera in words, taken from your notes on the
  ad, so the new shot looks shot on the same day. Name the clothes again, garment by garment.
- Ask for the action to start in the first frame and any line to finish half a second before the
  end. Speech often starts late anyway: find it with `silencedetect` and trim to it.
- Ask for quiet, even background sound, no music, no on-screen text and no logos. You lay the
  body's own background under it in the edit.
- Real objects, not invented ones: name the exact thing. Never show a competitor's product as the
  bad example. Use a plain one with no logo.
- Start the takes for all the dear openings together: `run` takes several requests at once.
- For the cast method and voices follow `meta-video-ads`, and for a shot that came back wrong, its
  step 6, "Repair a bad part, and keep the rest".

**Look at every opening before you stitch it.**

- Transcribe anything spoken and compare it with the script, word for word. Ordinary words go
  wrong too: one take said "snookers" for "sneakers".
- Look at frames at full size: hands, faces, the product against its real photos, garbled signs.
- Allow one retake for each. If it fails twice, change the idea to something simpler: a re-cut,
  or a shot with no speaking face. Say what you dropped when you deliver.

## 5. Stitch

Build all the versions with one script, so the body is cut and encoded the same way every time.

**The body.** Cut it once, on the join frame, from the finished ad. Don't re-edit it, re-caption it
or re-mix it. For an opening that goes in front, the body is the whole ad.

**Make each opening match the body's format** before joining: the same size, frame rate and pixel
format, and sound at the same sample rate in stereo. For example:

    scale=480:854:flags=lanczos,setsar=1,fps=24,format=yuv420p
    aresample=48000,aformat=channel_layouts=stereo

**Cut on frames, not seconds.** Use `trim=start_frame=A:end_frame=B,setpts=PTS-STARTPTS` for the
picture, and `atrim` at the same times (frame number divided by frame rate) with
`asetpts=PTS-STARTPTS` for the sound. A cut that lands between two frames shows as a flash of the
old shot.

**Colour.** New footage often comes back a little warmer or harder than the body. Compare a frame
of each side by side, and nudge the opening with `eq` and `colorbalance` until they sit together.

**Sound across the join.** This is where a hook pack usually gives itself away.

- Carry one background sound across the cut. If you have the ad's background or music as its own
  file, lay it under the opening from the first frame, at the level it has in the body's pauses.
  If you don't, lift a stretch of the ad with no speech, at least a second long, loop it with a
  crossfade, and use that. `elevenlabs/sound-effects-v2` can make one when the ad has no clean
  stretch.
- A new take's own background must not be louder than the body's, or the sound drops at the cut.
  Clean it lightly with `afftdn`, fade its last quarter second, and set a take with no speech to
  the body's background level, not to its speech level. Fade the body in over 20 milliseconds,
  so nothing clicks.
- If the ad itself fades up from silence, let the background under the opening run on for a
  third of a second into the body, fading out, so the sound doesn't dip at the join.
- **Music.** With the music as a separate file, start it under the new opening and let it run
  through. Without one, don't try to extend it: for an opening that goes in front, use only the
  background sound and let the music come in where it always did. For a swap, keep the ad's own
  soundtrack under the new picture if the opening has no speech you need to lose. Never cut into
  the middle of a musical phrase.
- **Loudness.** Bring the opening's speech to the level of the body's speech: measure a spoken
  stretch of each with `volumedetect` and set the difference with `volume`. Then put a limiter on
  the opening's sound only, about 3 dB under full scale (`alimiter=limit=0.7`), which keeps true
  peaks under -1 dB after encoding. Do not normalise each finished file as a whole: that would
  shift the body's level from one version to the next, and the bodies must match.

**Captions on the opening.** Burn them in the body's style from your sheet: the same font file,
size, case, colours, outline and position, the same number of words at a time, timed to the
speech. A styled subtitle file and ffmpeg's `subtitles=file.ass:fontsdir=fonts` does it. For word
times, use a speech-to-text tool on your machine if there is one. Otherwise ask
`google/gemini-4-argon` for each word's start and check the phrase edges with `silencedetect`.
If the body carries a notice such as "Dramatization", every opening carries it too.

**Join and encode once.** Feed the opening and the body to one `concat` filter and encode a single
time, with the same settings for every version, and `-t` set to the exact length:

    -c:v libx264 -crf 17 -preset slow -pix_fmt yuv420p -r 24
    -c:a aac -b:a 192k -ar 48000 -ac 2 -movflags +faststart

Don't join already-encoded files with a stream copy: files from different encoders often stutter
or lose sync at the join. The control is the ad's own file, copied and renamed, not re-encoded.

**Names.** A media buyer reads results by the ad's name, so the file name says everything:
brand, the ad, the hook number and its kind. For example `acme_puddle-dare_h03-start-late.mp4`,
and `acme_puddle-dare_h00-control.mp4` for the untouched ad. Use the same text as the ad name in
Ads Manager.

## 6. Check every version

- **The body is the same.** For each version, compare its body with the control's, frame against
  frame, with ffmpeg's `ssim` filter (trim both to the body first). Expect 0.98 or higher. Lower
  means the cut is off by a frame or something was laid over the body. A start-late version has
  its line of text on the body's first seconds: compare from where the text ends.
- **The body is as loud.** Measure the body alone in each version. It should match the control's
  within a few tenths of a LU.
- **The length adds up:** the opening plus the body, to the frame.
- **The join.** Look at the frames either side of it. No flash, no half-faded caption.
- **Every word** of each new opening, transcribed from the finished file.
- **The first frame** of each is a strong picture, not black and not a blur.
- **Text** is spelled right, inside the safe area, off every face, and in the brand's font.
- **The notice**, if the body has one, is on every opening.
- **Claims** are on the brand's site today, with their qualifiers.
- **The file:** the size, frame rate and codecs of the original, peaks under -1 dB, and the width
  against Meta's limit for its length.
- **Ten kinds.** Read the ten first lines in a row. If two feel alike, change one.

Then have `google/gemini-4-argon` watch the first 15 seconds of every version with new sound or new footage, as an ordinary viewer. Ask: what is said, word for word; does a voice or a person who returns later sound and look the same; is there a moment where the picture, the colour or the background sound changes in a way that feels like a mistake; and does the opening fit what follows or feel bolted on? It catches what you can't hear. Treat what it says as a lead to check, not as a verdict.

Fix what fails. An opening that can't be made to join cleanly is better left out and named than
delivered weak.

## 7. Deliver

- **The files:** the ten versions and the control, in one folder and one zip. `asset_upload` takes
  pictures and video, not zips: hand over the zip itself, and upload the videos one by one only
  if the person wants links.
- **A contact sheet:** one image with the first frame of every version, its number and kind, its
  first line, its length and its cost underneath. Upload it with `asset_upload`.
- **A mockup in place:** the first frame of one opening on an iPhone 17 Pro, as it would sit in a
  feed of vertical video. Build the phone and a plain player in HTML: the frame filling the screen,
  the brand's own name as the account, a "Sponsored" label, a button, and plain icons down the
  right side. Screenshot it with headless Chrome and upload it. Never use a real app's logo or
  another brand's name, and say that any counts shown are placeholders.
- **A table:** for each version, its number, the kind of hook, the line, the way it meets the
  body, what was made new, what it cost, and its length.
- **What it cost**, from `spend_get` with the job's budget tag.
- **How to run it**, in a few lines:
  - Put the control and the versions in one ad set as separate ads, with the same text, headline
    and button on all of them, so only the opening differs. With a small budget, run the first
    five. Meta's own A/B test tool is the stricter way to compare two or three finalists.
  - Read the opening by its hook rate: 3-second video plays divided by impressions. Read the
    hand-over to the body by ThruPlays divided by 3-second video plays. Both are in Ads Manager
    under Columns, Video engagement.
  - Then look at cost per result. An opening that wins the hook rate and loses on sales drew the
    wrong people. Wait for a few thousand impressions on each before you judge.
- Say plainly: any opening you dropped or left as a script and why, any known flaw, any claim the
  brand should confirm (a rating or a review count changes daily), any font licensed only to the
  brand's own site, and whether the pack is a draft that needs a higher resolution before it runs.
- Offer more: the winners at a higher resolution, ten more openings in the winner's kind, or the
  winning opening on a second ad.

## Watch out for

- Don't touch the body. No new captions, no trims, no grade, no louder mix.
- Ten wordings of one idea is not a hook pack.
- An opening may not promise what the body doesn't show.
- No invented statistics, reviews, quotes, prices, awards or customers. No fake comments or
  messages made to look like a real person wrote them.
- No real people's faces or voices in anything you generate, and no new words in a real person's
  mouth.
- Health, finance and other regulated products need the brand's own wording, and any disclaimer
  the body carries, in the opening too.
- A simulated demo in a new opening may need "Dramatization" on screen.
- Reference ads are for structure. Their people, products, lines and music stay behind.
- If a take comes back empty or refused, reword the scene. It is usually a harmless word read the
  wrong way.
