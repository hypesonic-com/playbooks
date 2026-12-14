---
name: ctv-ads
description: "Make one or more ready-to-run streaming TV commercials (15, 30 or 60 seconds, 16:9) from a brand's website, with a cast, designed voices, an end card and a broadcast mix. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "CTV ads"
  tags: "ctv, tv, video, commercial"
  homepage: "https://www.hypesonic.com/playbooks/ctv-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# CTV ads

Use this when someone wants a commercial for streaming TV: one spot or several. Each finished spot
is 16:9, exactly 15, 30 or 60 seconds, with a mix made for television.

Work on your own as far as you can: ask only for what you can't find, then go. Be as creative as
you want. Commit to one specific idea rather than something generic, and direct the camera boldly
and on purpose. Picture the spot playing on a living-room TV between two real commercials. It has
to belong there.

Everything below is how past spots were made well. Treat it as what usually works, not as a script:
where it says "maybe" or "usually", use your judgment for this brand.

This playbook needs a shell with ffmpeg for the edit and the mix. Without one, stop after step 6 and
hand over the takes, the script and the end card copy as text.

## Before you start

- You need the brand's website or product page. Everything else you can usually find yourself.
- Make as many spots as the person asked for. If they gave no number, make one and offer more.
- Defaults when nobody says otherwise: 30 seconds, 16:9, one take.
- Work in two passes. First a draft at 480p (`draft: true`) that the person watches and approves.
  Then the same take finished at 1080p. Don't pay for 1080p on a spot nobody has seen.
- Agree a spending cap for the whole job, then quote before you spend: every `run` call takes
  `estimate: true`. For several spots, work out the cost of one first and multiply.
- Pass `playbook: "ctv-ads"` on every `run` call, and an `idempotency_key` on paid ones.
- Make one paid take of each spot unless asked for more. Show it, then offer more.
- Keep a ledger as you go: every take you use, with its run id, its prompt and its references. The
  1080p pass needs the draft run ids, and drafts can only be finished for about a week.

## 1. Learn the brand

- Read the website. Write down the product, the offer, who buys it, how the brand talks, its
  colours, its fonts and its logo file.
- Find the brand's own TV and video ads. `google/gemini-4-argon` watches a YouTube link directly
  and can tell you the structure, the pacing, the look and every word said. `hypesonic/media-fetch`
  brings in a video file from a social link.
- The bar is their best film, not their average promo. If they have strong ads, yours must reach
  that level. If they have none, the bar is the best photography and design on their site.
- Collect real product photos from every side you will show, cut out on white if you can. Upload
  them with `asset_upload`. The product in the spot must be the real one, never a look-alike.
- If the brand has a real end card, a tagline or a sonic logo, plan to use it as it is.
- Check every claim you plan to say or show against the live site. Prices, counts and offers drift.

## 2. Pick an inspiration

Great commercials borrow a proven shape. Choose one famous TV ad as the inspiration for each spot,
and say which one.

- Look for a fit between the ad's shape and the brand: the same kind of product moment, the same
  kind of joke or feeling, a format the audience already knows how to watch.
- Borrow the structure, the pacing and the camera language. Never the talent, the music, the
  lines or the look frame for frame.
- You may pass a clip of the inspiration to the video model as a reference for camera work.
- If the person wants options, pitch about five directions in a line each before you write one.
- When you make several spots, give each its own inspiration.

## 3. Write it as timed shots

- Write every shot with its start and end time, what happens, the camera, and each spoken line in
  quotes with who says it. Eight to eleven shots suits 30 seconds; four to six suits 15.
- Make the shot times add up to the exact length you will request. When they don't, some shots get
  squeezed and others turn into long static holds.
- Keep each line inside its own shot, so a trim in the edit only cuts silent frames.
- Aim for about 2.5 spoken words a second. A spot with no on-camera dialogue, only a narrator,
  avoids lip-sync problems entirely; maybe choose that when the idea allows.
- Introduce every character before they matter, or the model invents someone.
- Stage physical actions simply and exactly. "She peels the wrapper open and bites the bar" works;
  "she enjoys the snack" puts a sealed wrapper in her mouth. Give any decoy product a clearly
  different shape from the real one.
- Leave the last shot at least 5 seconds long if an end card goes over it.
- Don't expect cuts to land on the beat of the music. Plan the rhythm in the edit.
- Period or format looks, such as an old camcorder, a 4:3 frame or a date stamp, are done in the
  edit. Generate clean 16:9 and treat those shots afterwards.

## 4. Cast the people

Make every person with `higgsfield/soul-v2` at 9:16, as a plain casting photo. A template that has
worked, changing only the PERSON part:

    Full-body casting reference photo of one person, head to toe with the feet fully visible. Standing
    straight, weight on both feet, arms hanging naturally at the sides, hands relaxed with the fingers
    loosely curled and the palms facing the thighs. Calm, neutral face: mouth closed, eyes open and
    looking straight into the camera, eyebrows relaxed. No smile, no frown. Camera at chest height,
    straight on, 50mm lens, not shot from above or below. PERSON: {age, features, build, hair with
    exact length and colour, face details}. Wears {every garment with exact colours and patterns, and
    shoes}. Plain pure white seamless studio background. Soft, even front light. Nothing else in the
    frame: no props, no other people, no text, no logos. Real skin texture, natural hair, natural
    proportions, unretouched, like a model agency digital.

- Spell out every garment with its exact colours and patterns. Patterns drift unless described.
- Always name the shoes, even for someone only seen in bed, or the photo gets cropped at the thigh.
- Describe features, not only a label.
- Keep expression, props and place out of the cast photo. The video prompt does the acting; an
  expression baked into the cast comes out frozen in the performance.
- One image per character is enough.
- If they wear or hold the brand's product, you may dress them with
  `openai/gpt-image-2.6/sunburst`, using the real product photos as references.

## 5. Design the voices

Every character who speaks, and the narrator, usually gets a voice designed with
`google/gemini-voice-design`. The video model then performs the lines in that voice. Voices driven by a
good reference sound human; lines read straight by a speech model and laid over the picture
usually don't.

- Describe the person in the design: age, gender, accent, timbre, pace and attitude. Put the
  character into the description, not into heavy tags in the read.
- Give each voice at least 10 seconds of clean, continuous speech with natural pauses. For more,
  use `google/gemini-3.8-flash-tts` with the same voice.
- Write the reference read in different words from the script, with the same rhythm and energy.
- Listen before you use it. A designed voice can miss the description, down to the gender: set
  `gender` in the design when it matters. Maybe measure its pitch if you can't tell.
- Put at most three voices in one video request. An off-screen narrator counts as one.
- Never use a real person's voice, including the narrator of the inspiration ad.

## 6. Generate the draft

Use `bytedance/seedance-2.5`. Read its schema with `endpoint_get` first.

- **The whole spot in one request.** A request takes up to 30 seconds, so a 15 or 30 second spot is
  one request with the timed shot list inside the prompt, not a take per shot. Shots made in
  separate requests drift apart: faces, clothes and rooms change.
- **References, not start frames.** Pass the cast photos, the real product photos, the voice reads
  and maybe a clip of the inspiration as references, and describe the setting in words. Write "the
  woman in @Image1 …", not "animate @Image1". A generated still animated as a first frame usually
  looks fake. Use a first frame only where a shot must open on one exact existing image.
- Put a portrait or square image first among the reference images, so a wide one is not taken as
  the opening frame.
- **Real objects, not invented ones.** A phone nobody sells, a car that is no real model or a
  bottle with no label reads as generated. Name the exact thing in the prompt: "an iPhone 17 Pro",
  "a silver 2020 Toyota Camry", "an amber pharmacy bottle with a printed label". For an object
  the camera stays on, find a real photo of it online (the maker's site, a shop listing,
  Wikimedia Commons), look at it, upload it with `asset_upload` and pass it as a reference: "the
  car in @Image3". Bottles, bags, boxes and receipts carry print: maybe make that prop as a still
  first with `openai/gpt-image-2.6/sunburst`, with the wording written out, and pass the still.
  Real objects stay props: never the hero, no close-ups of their logos, never a competitor's
  product. Where a real brand name on a label would be a problem (food, drink, medicine, shops),
  keep the real kind of container and invent the name.
- **Tie each voice to its person:** "Maya, the woman in @Image1, speaks with the voice in @Audio1,
  and the narrator, who is never seen, with the voice in @Audio2. Use those voices only, never
  their words." Don't describe a voice in words; the description wins over the reference.
  Performance notes are fine: underplayed, real pauses, a whisper.
- Ask for 16:9 at 480p with `draft: true`. Watch every take before you edit it.
- **Several spots run side by side.** `run` takes several requests at once. Maybe make the first
  spot alone when the brand or the product is hard to get right.
- **Split into more requests only when you must:**
  - A 60 second spot is two 30 second requests with the same cast and voice references, and one
    music bed laid over both in the edit.
  - More than three people speak: split by scene, so each request carries only its own voices.
  - One shot came back wrong: fix just that shot with a short take using the same references, and
    cut it in. Don't regenerate shots that worked.
  - The spot needs a product-only insert, such as a pack shot, that the main take can't show.

**Fixing a shot that came back wrong.** Reshooting is not the only way.

- Show the model the good part, never the mistake. Trim a reference to the part that worked and
  ask it to continue from there, or to make what came before. Shown the bad clip, it copies it.
- Maybe use `google/gemini-omni-flash-1.2/edit` when the video model keeps getting one thing wrong:
  a mispronounced word or brand name, an object that shouldn't be there, a detail of how something
  looks. Cut out just the few seconds with the problem (it takes at most 15) and cut the result
  back in on the same frames.
  - Keep the instruction to a sentence or two: the one change, then "keep everything else the
    same". For example: Make her last word "alias" with a clearly spoken S at the end. Long
    instructions tend to come back unchanged.
  - It may take more than one try. Transcribe each result to confirm the word is right, and if a
    try is refused, reword it more simply.
  - You might then need to colour grade it. Its colour can come back slightly different, so match
    the edited clip to the grade of the footage around it before you cut it in.
  - It re-voices the whole line, not just the word, and can shift the timing a little or come back
    a frame short. Check the lip-sync and the sound at both joins, and that the voice still sounds
    like the same person.
  - Ask for no on-screen text and check anyway: it sometimes writes the corrected word on screen.
  - It doesn't re-stage movement, and it refuses some clips, such as ones with children. For those,
    reshoot the shot.

## 7. Edit

- Cut to the timed plan with ffmpeg, frame-exactly, from an edit list you keep. The same list then
  rebuilds the spot at 1080p without a second edit.
- Render each piece to its own file and join the files. Long single filter chains can silently
  drop frames. Count the frames of the result.
- **End card:** the logo, one line and one call to action, in the brand's real fonts and colours,
  built as an HTML page and rendered, then laid over the last shot. If the brand has a real end
  card, prefer it. Generated end cards come out soft or misspelled.
- **Screens and text:** if the spot shows an app, a sign or a label that matters, replace what the
  model drew with the real thing, tracked onto the shot. Text the model wrote is often garbled.
- **Other brands:** paint out or blur real logos of other companies. TV is stricter than social.
- **Safe area:** keep text and logos inside the middle 90% of the frame so TVs don't crop them.
- A move that came out backwards, such as someone climbing down instead of up, can maybe be fixed
  by reversing the picture of that shot.

## 8. Sound

- Keep the take's own voices, music and effects unless there is a reason not to. Never swap the
  soundtrack without saying so.
- The video model gates the room sound between lines, which sounds like dropouts. Lay a quiet,
  continuous bed under the whole spot: room tone, or wind for an outdoor scene.
  `elevenlabs/sound-effects-v2` can make one.
- Add music with `elevenlabs/music` only if the spot needs it. Describe it by genre, era and
  instruments, not by naming artists or songs. Its timing is loose, so arrange it to the picture
  in the edit.
- Dip the music a little under each line, with a slow release so it doesn't pump. A musical stop
  needs a tail, not a hard cut.
- To fix one wrong word, you may re-voice just that word with `google/gemini-3.8-flash-tts` in the same
  voice and splice it over the room tone. This leaves the picture untouched, so it suits a word
  where the mouth barely shows. When the lips have to change too, maybe use
  `google/gemini-omni-flash-1.2/edit` on that line instead (see step 6), and grade the result to
  match if its colour shifted.
- Master to -24 LUFS with the true peak at or below -2 dB. That is the level streaming TV expects,
  much quieter than social video.

## 9. Check before you show anyone

Run all of these on the finished file, fix what fails, and run them again.

- **The file:** exactly the planned length to the frame at 24 frames a second (360 frames for 15
  seconds, 720 for 30, 1440 for 60). 16:9, at 854 by 480 for a draft or 1920 by 1080 when finished.
  H.264 with stereo AAC sound as long as the picture. Networks reject spots that run long or short.
- **Every word:** separate the voices from the music if you can, transcribe them, and compare with
  the script word by word. This catches wrong, dropped and mispronounced words, a brand name said
  wrong, and a line spoken in another language.
- **Every voice:** each line is in its own character's voice, and it sounds like a person.
- **Every shot:** look at a frame from each shot at full size. Look for the tells people notice:
  hands, teeth and chewing, odd expressions, extra people, a face or outfit changing between shots,
  something arriving from the wrong side, an action happening backwards, garbled text, a product
  that isn't quite the real one, a blank label, or a phone or car that is no real model.
- **Fresh eyes:** ask `google/gemini-4-argon` to watch once as an ordinary viewer at normal speed
  and describe what happens, then ask specific questions. Give it one file per call. Don't ask it
  to "list every problem": it will invent some. Treat what it says as leads to verify on the
  frames, not as a verdict. For a final review where small details matter, you may use
  `google/gemini-4-neon` instead: it notices more, at about four times the cost.

Whatever you can't fix, say so when you deliver. A spot that can't be fixed is better left out than
shown.

## 10. Deliver the draft

- Upload the draft with `asset_upload` and share the link.
- Include the script, the inspiration you used, the run ids, and what it cost from `spend_get`.
- Name any known flaws plainly.
- Say what finishing at 1080p will cost, and that drafts can only be finished for about a week.
- Stop here until the person approves the draft or asks for changes.

## 11. Finish at 1080p

Only after the draft is approved. `bytedance/seedance-2.5/from-draft` remakes a draft take at 1080p
from the same generation: the same frames, the same cuts and the same sound. It is a re-render of
the edit you already have, not a new shoot.

- Finish every draft take that is in the cut, using the run ids in your ledger. Don't regenerate
  takes and don't re-edit.
- Point your edit list at the 1080p files and rebuild. Rebuild the end card and any graphics at
  1920 by 1080 too.
- Compare frame counts with the drafts. A finished take can come back one frame longer at the
  start, which puts everything after it one frame late. Shift that clip if so.
- The same mix lines up. Listen once to confirm.
- **Look at every shot again at full size.** Logos and lettering that were mush at 480p become
  readable at 1080p: laptop logos, labels, signs. Paint out what shouldn't be there.
- Run the checks in step 9 again on the 1080p file, then deliver it the same way.

## Watch out for

- No real people's faces or voices, no other companies' logos, and no claims the brand hasn't
  approved.
- Health, finance and other regulated products need the brand's own wording and any required
  disclaimer on screen, held long enough to read.
- A simulated product demo may need "Dramatization" on screen.
- An inspiration copied nearly frame for frame must never air. Borrow the shape, not the film.
- If a client says "replica", make a close remake of their own ad: same beats, staging and lines,
  with a new cast. Don't reinvent it.
