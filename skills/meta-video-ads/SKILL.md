---
name: meta-video-ads
description: "Make one or more finished vertical video ads for Facebook and Instagram (Reels, Stories and feed) from a brand's website. One speaker, in the format of a real ad that worked, made as one take with any bad part remade and stitched back in, with a voice chosen by ear, captions and an end card. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Meta video ads"
  tags: "meta, video, reels, ugc, vertical, captions"
  homepage: "https://www.hypesonic.com/playbooks/meta-video-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Meta video ads

Use this when someone wants video ads for Facebook or Instagram: one ad or a batch. Each finished
ad is usually 20 to 28 seconds, in 9:16, at 720p. For TikTok use `tiktok-video-ads`, which makes
the same kind of take in TikTok's sizes.

Work on your own as far as you can: ask only for what you can't find, then go. Picture the ad in
the feed between a friend's post and the best ad you saw today, with a thumb already moving. It
has to hold up there.

- **It borrows an ad that worked.** One real ad sets the format, the camera, the pace and the way
  it talks. Never its person, its voice, its sentences or its claims.
- **One speaker.** One person on camera or heard over the pictures. Skits, two-person scenes,
  songs and mashups of several creators are not made with this playbook.
- **Many formats.** The speaker can talk to their own phone, sit at a fixed camera as an expert,
  try the product on, show it in use, or stay off screen while their hands and the product carry
  the pictures. The reference decides which.
- **It looks real, not perfect.** One real place, a little messy, in ordinary light. An
  ordinary-looking person in everyday clothes, not a model. A clean, perfect picture is the
  first thing a viewer takes for an advert, or for generated.
- **It is talk, not a recital.** One claim, said the way a person says things, at the pace of the
  reference. An ad that reads the label in an even voice is heard as generated within seconds.
- **The first two seconds are the ad.** Frame one is already moving, and the kind of product is
  clear before second three.

The ad is made as one take of the whole script, from pictures of the speaker and the product and
the chosen voice, so there are no separate pieces whose face, clothes, room and voice must match.
If a part of it comes back wrong, only that part is cut out, remade with the video model's edit
mode and stitched back in on the same frames.

Two words used throughout: **the speaker** is whoever is on screen or heard in the ad, of any age
or gender, and **the person** is whoever asked for the ad. The product can be anything a brand
sells. Where it can't be held (an app, a service), read "the product in hand" as the speaker alone
or with the brand's real screens, as the reference shows it. Examples here are examples, not the
ad to make.

This needs a shell with ffmpeg for the edit and a browser (Chrome) for the captions and the end
card. Without one, stop after the take and hand over the take, the script and the captions as
text.

## Before you start

- You need the brand's website. Ask which product the ad is for if the site sells many.
- **Ask what the ad should be,** in the same message: who it is for, the one thing it should say,
  how it should feel, and anything to leave out. All of it is optional. Whatever the person said
  leads the plan: say in the plan where you used it. If they said nothing, choose yourself and say
  what you chose.
- Make as many ads as the person asked for. If they gave no number, make one and offer more.
- Defaults when nobody says otherwise: 20 to 28 seconds, 9:16 only, 720p, captions burned in and
  an end card.
- **720p from the start.** Make the take at 720p. Make 1080p only when asked, and then make the
  take at 1080p from the start: there is no draft to sharpen later.
- **Two stops when someone is there:** the plan (step 3) and the voice (step 5). Show each, with
  links, and wait for a yes or a choice before the next paid step. With nobody there, go on and
  say on delivery what nobody chose.
- Write down the take's prompt and references, and each edit's. A remake uses them again.
- Agree a spending cap for the whole job, then quote before you spend: every paid `run` call
  first with `estimate: true`. For a batch, quote one ad and multiply.
- Pass `playbook: "meta-video-ads"` on every `run` call, an `idempotency_key` on paid ones, and one
  `budget_tag` for the job, so `spend_get` reports it alone.

## The specs

Meta's numbers, read on 9 December 2026. Check them in Meta's Ads Guide before a big job.

- **Shape and size:** 9:16 at 720 x 1280 for Reels, Stories and the feed. A 4:5 copy for the feed
  only when asked, cropped from the 9:16.
- **Width:** a video ad of 30 seconds or longer must be at least 500 pixels wide, a shorter one at
  least 250. 720p passes both.
- **File:** MP4 or MOV, H.264 with AAC sound, 30 frames a second.
- **The safe area.** The app lays its name, caption and buttons over a Reels or Stories ad. Keep
  the top 14% and the bottom 35% clear, and 6% in from each side. For an ad with a disclaimer,
  keep the bottom 40% clear. At 720 x 1280, words go between about 180 and 830 pixels down and 45
  and 675 across. A 4:5 crop keeps the same band.

## 1. Learn the brand

- Read the website. Write down what the product is, who buys it, every claim with its qualifiers
  exactly as written, how it is used, today's offers, how the brand talks, its colours and its
  fonts. This list is the only source of facts for the script. Prices, counts and offers drift:
  check them on the live site.
- Collect real product photos on a plain background, from every side you will show. Check each is
  the product on offer in the right shade, flavour or size, then `asset_upload` it. The product in
  the ad is the real one, never a generated look-alike.
- **The brand's own Meta ads,** when its ad account is connected here with sync on:
  `meta/ads/report` at `level: "ad"` over the last 90 days, ranked by spend, with ROAS and
  three-second plays where they exist. Each ad's `media.url` is its video. These say which
  message, offer and audience already work for this brand. If no account is connected, say so in
  the plan and go on.
- Their own organic posts help too. `hypesonic/media-fetch` brings in a Reel or TikTok by link.
  `google/gemini-4-argon` watches it and gives the hook, the beats and every word. For YouTube,
  give the link straight to `google/gemini-4-argon`.

## 2. Pick a reference and find the idea

Great ads borrow a proven shape. Choose one real ad as the reference for each ad you make, and
say which.

**Where the reference comes from, in this order:**

1. **The brand's own best ad,** from step 1, if it has one speaker and a format below. The
   brand's best ad is the floor, not the ceiling: match its message and make it look real, not more polished.
2. **A search of the Meta Ad Library** for other brands' long runners:
   `meta/ad-library/search` with the category's plain words, `country: "US"`,
   `min_days_running: 90`, `sort: "impressions"` and `previews: false`. An ad that has run for
   months is usually one that works. Leave `media_type` at `all`: many video ads are ones Meta
   assembles itself, and `video` leaves them out.
   - Pick from the copy and `days_running`, then save the likeliest three to five with `meta/ad-library/get`. Keep those that are video.
   - Have `google/gemini-4-argon` watch them: the format (from the table below), how many people
     are on camera, the opening, the beats with times, and what to borrow. Keep ads with one
     person on camera, or none.
   - Pick by format first, then by category. A format match matters more than a category match.
   - Skip an ad that needs a real place you can't generate, several people, or screens the brand
     hasn't given you. A health or money claim in the reference is not yours to copy.

**The formats.** The reference sets the format. With one speaker, they split by who carries the
words.

The speaker is seen saying the lines:

| Format | How it is filmed |
|---|---|
| `selfie-talk`, `talk-with-product`, `reply-to-comment` | The speaker's own phone, held or propped, the product in hand |
| `expert-to-camera` | A fixed camera, work clothes, their job on screen |
| `worn`, `applied-on-camera`, `unboxing` | Propped or filmed by someone else, the product on or in the hands |
| `demo` | The product doing the thing people doubt, the speaker talking through it |
| `person-over-screen` | The speaker in a corner over the brand's real screens |

The speaker is heard, not seen speaking: `hands-and-voice`, a `demo` with a voice over it, and
`product-only`. These are made as silent pictures with the voice laid over them (step 6).

**From the chosen reference, take down:**

- **How it is filmed,** in your own words: whose hands, where the camera is, how close, how it
  moves, how it cuts. Step 6 puts those words in the prompt.
- **What it says,** word for word for its first 20 seconds, with the times: its sound through
  `elevenlabs/scribe-v2` (step 7 shows how) or `google/gemini-4-argon`. Count its words a second.
  Step 3 writes your script in its rhythm.

**Collect what the video model will see.** One reference sets the script. For the look and the
movement, gather more from two or three other ads of the same format, each by a different person:
the other ads you saved in the search are usually enough.

- **Look frames, three to five:** stills pulled with ffmpeg that show how such an ad looks: the
  framing, the light, the distance. Take them from different people, so no face repeats. Crop out
  any words on screen.
- **A movement clip:** 5 to 10 seconds, cut with ffmpeg and saved without sound
  (`-an`). A good clip is one continuous shot (a cut inside it comes back as a cut), framed like
  your take and moving the way most of your ad does.
- **The reference ads' sound never goes to the video model.** A real person's voice must never
  reach it.
- Record which frame and which clip came from which ad.

**The idea, in one sentence:** who the speaker is, where, doing what with the product, and the one
thing the viewer learns. If a stranger wouldn't get it from that sentence, pick a plainer one.

**When you are making several ads,** decide what the batch is for first:

- **Different ideas.** The usual choice. Each ad a different idea, format and reference, a
  different kind of speaker and setting, so the brand learns which direction works. Two ads that
  feel alike are one ad made twice.
- **Variations of one ad.** Right when there is already a winner. Keep its idea, beats and lines,
  and change one thing per ad: the hook, the speaker, the setting or the call to action.
- **A mix.** A few variations of what works plus a few new ideas.

## 3. Write it as beats

Do all of this before any paid run.

**One claim.** Pick the one thing on the site that matters most to this viewer and say it once,
with its qualifier. Everything else is talk, not claims. A script that lists the features, the
numbers and the benefits is the label read aloud. Facts still come only from the site.

**Who is speaking.** Someone talking to one viewer, not a presenter. The speaker can talk as a
customer ("I've used this for a month"), or as the expert or maker when the format is
`expert-to-camera`. They name a moment the viewer knows, have an opinion, and react to the
product.

**Write it the way the reference talks.** Lay your lines beside the reference's words, beat for
beat. Where it opens mid-thought, repeats itself, breaks off or asks a question, yours does too.
Borrow the rhythm and the kind of sentence, never the sentences.

- Match its pace, usually three to four words a second. A script at 2.5 sounds like a
  teleprompter.
- Fragments, contractions, a restart. Read it as a voice note to a friend. Any sentence that could
  be printed on the box comes out. An expert talks plainly too, as to one patient or customer.
- Say the brand's name once or twice, not in every line. Spell a web address the way it is said:
  "acme dot com".

**Write it as beats, not a shot list.** For each beat: what the speaker or the hands do, and the
line in quotes. The whole ad is made in one take (step 6): the beats give its prompt their order
and rough times, and the edit can cut between them.

- **Three to five beats** for a 20 to 28 second ad. **A beat is four to eight seconds** and ends
  on a finished sentence. Give it its length from its words: three to four words a second,
  rounded up to a whole second.
- One action a beat. A prompt with an exact position for every second comes back stiff.
- The hook is the first beat's first two seconds: the strangest image, the boldest line or the
  question. Frame one is already moving. No greeting.
- Show the product in the first beat and in the last.
- The last beat is the product held up or in use and the thing to do, said out loud. It ends on
  its last word: the end card is added after it in the edit (step 7).
- The beats add up to the take's length, which can't pass 45 seconds.

**Keep the hands simple.** Holding, turning, opening, setting down and putting on come back
right. Pouring, spooning, spreading, squeezing and drinking change size and shape on the way.
When the format needs the product in use (`demo`, `applied-on-camera`), give that one beat, kept
plain, not the whole ad. Keep the physics simple too: falling water, crowds and fast contact
usually look fake.

**Not too close.** Frame a speaking speaker from about the waist up, with the torso in frame,
unless the person or the format asks otherwise. In a frame filled by a face, the skin, the teeth
and the eyes are the first things a viewer spots as generated. A hands format frames the hands and
the product.

**Plan for the safe area.** The face in the upper half with a little room above the head, where
the captions usually go. The product held at the shoulder or higher whenever its name should be
read: the bottom third is under the app's caption.

**A generated demo is a picture, not proof.** Keep the before ordinary and the after modest. A
simulated result may need "Dramatization" on screen.

**The hook, three ways.** Write three openings for the same body: one shows it, one names a wish
or a moment the viewer knows, one says it straight or questions a habit. Make one. Deliver the
other two as scripts, with what each tests.

**Show the plan** if anyone is there: for each ad, the idea in a line, the format, the reference
and what you took from it, the beats with their lines, and the quote. Get a yes before anything
is generated.

## 4. Cast the speaker

Make the speaker with `higgsfield/soul-v2` at 9:16, as a plain casting photo. A template that has
worked, changing only the PERSON part:

    Full-body casting reference photo of one person, head to toe with the feet fully visible. Standing
    straight, weight on both feet, arms hanging naturally at the sides, hands relaxed. Calm, neutral
    face, mouth closed, eyes looking straight into the camera. Camera at chest height, straight on,
    50mm lens, not shot from above or below. PERSON: {age, features, build, hair with exact length
    and colour, face details}. Wears {every garment with exact colours and patterns, and shoes}.
    Plain pure white seamless studio background. Soft, even front light. Nothing else in the frame.
    Real skin texture, natural hair, natural proportions, unretouched, like a model agency digital.

- Make four and pick one. Give the speaker a specific, lived-in outfit, never "casual clothes".
  Always name the shoes, or the photo gets cropped at the thigh. For `expert-to-camera`, the work
  clothes of the job.
- **Crop a head-and-shoulders copy** of the chosen photo and upload both. The face is small in the
  full-body photo, and that alone gives the model too little face to hold on to.
- **Not too perfect.** An ordinary-looking person, not a model: an everyday face, hair a little out
  of place, the clothes people really wear, worn before. A flawless face is the first thing a viewer takes for
  generated.
- **The cast photo is the anchor.** Whatever it shows comes back in the take, stronger: a light
  flush becomes a rash, and jewellery and tattoos return whatever the prompt says. Pick the photo
  with calm skin and nothing you don't want in the ad, or edit it out with
  `google/nano-banana-3` before any take is made.
- If the ad shows a shade or a fit, cast the person it suits. If the speaker wears or holds the
  product, you may dress them with `openai/gpt-image-2.6/sunburst`, using the real product photos.
- **A hands format** still needs a cast photo: the hands in the take follow it.
- In a batch, give each ad its own speaker unless the ads are variations of each other.
- No real person, and no look-alike of one.

## 5. Design the voice

Design it, and let the person choose it by ear. A voice the video model invents on its own is
the first thing people call AI. The chosen clip is the voice the take speaks in.

- **Design three voices once the plan is approved,** with `google/gemini-voice-design`, all in one `run` call. Set `gender` and `language` when they matter.
- **Make the three differ in a way an ear catches:** one lower and drier, one brighter and quicker,
  one softer.
- **The description is the speaker,** in three or four sentences: their age and where they are
  from, two or three plain words for the voice, how it is recorded, how they talk. Record it the
  way the format records: on a phone in a room for a phone format, a clip-on microphone for an
  expert, close and quiet for a voice over the pictures. "Not a presenter, not an advert and not a
  narrator", unless the format is one.
  - A pace in numbers does nothing. How the speaker talks comes from the lines and the prompt.
- **The sample line is not the ad's script.** Write about 30 words of other talk, on another
  subject, with the rhythm and energy of your opening beats. The model then borrows the sound, not
  a performance of the lines.
- **Show the three clips and wait for a choice:** a link to each, with a line on how it differs.
  You can't hear them, so don't rank them. In a batch, show every ad's three at one stop. With
  nobody there, take the one whose description fits best, and say on delivery that nobody chose
  it by ear.
- Keep the chosen `voice_id`. A designed voice is kept for a year and can return in later ads.
- Never a real person's voice, and never the voice in your reference.

## 6. Generate the video

Use `alibaba/happywan/prime`. Read its schema with `endpoint_get` first.

At 1080p, about twice that. Pass the clip's length as `reference_video_seconds`, or the quote leaves it out.

- **One request for the whole ad:** `aspect_ratio: "9:16"`, `resolution: "720p"`, and the length
  of all the beats added up, plus a second. One take can't pass 45 seconds. In a batch, start
  every ad's take in one `run` call.
- **The references,** in this order. As `reference_images`: the head-and-shoulders crop, the
  product photo, the look frames, then the full-body photo when the take shows the speaker below
  the chest. As `reference_audios`: the chosen voice clip. As `reference_videos`: the one
  movement clip, 5 to 10 seconds, that moves the way most of the ad does.
- **Name each reference by its kind and number, and give each one job.** Open the prompt with
  lines like these, with your own nouns ("the jar", "the shoe") where the capitals are:
  - "References: Image1 is the PERSON. Image2 is the PRODUCT. Image3 to Image5 are LOOK guides.
    Video1 is a MOVEMENT guide. Audio1 is the VOICE."
  - "Image1 controls only who the PERSON is: the face, hair and skin. Do not copy the pose or the
    background from Image1."
  - "Image2 controls only the PRODUCT's design, wording and size."
  - "Image3 to Image5 are from other people's videos. They control only how the footage looks:
    its framing, colour, light and softness. Do not copy the people, faces, hair, hands,
    jewellery, clothes, rooms, objects or words on screen from them."
  - "Image6 is the PERSON's whole body. Image6 controls only the PERSON's build and the clothes
    below the chest." Pass it, and this line, only when the take shows the speaker below the chest.
  - "Video1 controls only movement: how the body, arms and hands move and how the camera moves.
    Do not copy the person, face, hair, hands, jewellery, clothes, the object held or its size,
    the room, the light, the cuts or the mouth movements from Video1."
  - "Audio1 controls only the sound of the voice. Do not copy its words or its pacing."
- **Then the prompt, in this order,** a short paragraph each:
  1. What it is: "a 24 second vertical video, filmed in one sitting, in one spot, in the same
     light and the same clothes. It starts with the PERSON already talking and ends right after
     the last word: nothing more is said, with no wave and no sign-off."
  2. The camera, in the words you wrote in step 2: whose camera it is, where it stands, how close,
     how it moves. For a phone format: "real phone footage, filmed by the PERSON on their own
     phone, set a little further away than a selfie so the frame shows the PERSON from the waist
     up". For an expert: "a fixed camera on a tripod at chest height". For a demo filmed by
     someone else: "handheld by a second person standing a step away, following the hands". Then:
     "One continuous shot. No on-screen text, no captions, no logos added, no music." Say where
     the camera is, never describe it, or it appears in the picture.
  3. The place, in one or two ordinary, specific lines. A room someone lives in or works in, a
     little messy the way it looks while someone is using it, with two or three things left about:
     a jacket over a chair, a mug on a shelf. No more: a real mess pulls the eye off the speaker.
     Ordinary light, not a studio's.
  4. The speaker: "the PERSON in Image1, with the same face, hair and clothes".
  5. The product: "the PRODUCT in Image2", its shape, colours and main wording, its real size
     against the hand, its state at the start ("closed, the lid on"), and where it is held.
  6. How the speaker talks, the way the reference does. For most: "offhand and quick, like a voice
     note to a friend, not a presenter and not an advert. Starts mid-thought. The pitch moves
     around and the words run together." Then how the brand's name is said, and: "The lips follow
     only the words written below, said once each, in order. The voice is the voice in Audio1."
     Say how the speaker talks, never what the voice sounds like: on this model a description of
     the voice wins over the clip.
  7. The beats, in order, each with its rough times ("0 to 6 seconds"), what happens, tied to
     real words in the line (the product lifted on its name), then the line in quotes. Say when
     the state of something changes (the lid comes off), so it stays changed.
- **A product that can't be held** has no product photo. Pass the full-body cast photo as Image2,
  with the job "Image2 controls only the PERSON's build and clothes", and leave paragraph 5 out.
- **A movement clip moves the speaker like a real ad, and loosens the script.** A few words may be
  dropped or changed. That is fine: the captions follow what was said.

**When the voice is laid over the pictures** (`hands-and-voice`, a `demo` with a voice over it,
`product-only`):

- **Make the voice first,** one clip of the whole script, with `google/gemini-3.8-flash-tts`: the lines as `text`, the chosen `voice_id` as `voice`, and how it is said as `style` ("offhand, quick, like a voice note to a friend"). Time its words with `elevenlabs/scribe-v2` (step 7). The take is that long, rounded up to a whole second.
- **Then the pictures,** silent: `generate_audio: false`, no `reference_audios`, and paragraph 6
  left out. Paragraph 7 gives each beat the times its words are heard, and what the hands and the
  product do then ("the lid comes off as the voice says 'just open it'").
- Without a face, the hands follow the full-body cast photo: pass it as Image1 with the job
  "Image1 controls only the PERSON's hands, skin and sleeves".
- If the format shows the speaker's face for a moment without speech, keep that moment silent too.

**No real person can be recognised in the take.** Put frames of it beside every look frame and
clip you passed. If a face, a tattoo or anything else that could identify someone came across,
drop that reference and make the take again.

**Look at the take before anything else.** Pull two frames a second into one sheet, with the time
on each, then look at full-size frames of the product. Is the framing what the plan says? Lay the
safe area over a frame: is the product's name clear of the bottom band, and is there calm room for
the words? Does anything change that shouldn't: the face, the clothes, the room, the product's
size or wording?

**Then the sound, which you can't hear.** Transcribe the take (step 7) and compare it with the
script. Measure the pace from the word times: it should be near the reference's. Ask
`google/gemini-4-argon` to listen for leads, with times: an even recital, a voice that changes
partway, a hiss or buzz. Its verdict is a lead, not a ruling: the person's ear is the judge, so say
on delivery that nobody has listened yet.

**Make the whole take again** when it is wrong all through: the wrong person, room or framing, the
product the wrong size, lines that sound read aloud, or a real person recognisable. Fix the prompt
first. Make the whole take at most twice. If the second is still wrong all through, stop and show
the person what is wrong; with nobody there, leave that ad out of a batch, or deliver it with the
flaw named.

**Repair a bad part, and keep the rest.** When a part of the take is wrong (a hand, a detail that
came undone, the product's print), cut that part out, have it remade with the model's edit mode,
and stitch it back on the same frames. In tests, edits that changed only the colour of a shirt,
took something off the hands, added print to the product and swapped one spoken word changed
nothing else: the words, the timing, the voice and the lip-sync came back the same. The print came
back a little out of place, with one garbled frame, so look closely at every result. Moving the
product this way has not yet been tested. The product under the app's caption is usually simpler to
fix in the edit, by moving the crop of a punch-in so the product sits higher (step 7).

1. **Mark each bad part** with its start and end in the take, from the frame sheet, the take's
   own word times and the leads.
2. **Choose the piece:** a whole number of seconds and at least 2, covering the problem with a
   little to spare. The take's own sound stays under it (item 5 below), so for a picture repair its
   ends can fall anywhere; a seam on a still moment hides best. For a wrong word, start and end it
   in pauses between words, from the word times.
3. **Cut it** with ffmpeg on the take's own frames. The take comes back at 24 frames a second, so a
   whole second is 24 frames: cut and stitch at 24, and convert to 30 only at export. Re-encode the
   piece so it starts on the exact frame, keep its sound in, and upload it.
4. **Edit it:** `alibaba/happywan/prime` with `mode: "edit"`, the piece as the only `reference_videos`, `duration` and `reference_video_seconds` set to its length, the take's resolution, and `generate_audio: false` for a voice over the pictures. The prompt is one change, then what to keep: "Edit Video1. Change only {the one thing}. Keep everything else exactly as it is in Video1: the face, hair, hands, the PRODUCT, the room, the light, the camera movement, every word, the voice, the mouth movements and the timing." Leave the thing you are changing out of that list: to fix a hand, don't ask to keep the hands.
5. **Stitch it back.** The edit comes back a few frames short (3 in every test so far), with its
   motion squeezed, not cut off. Stretch it back to the piece's frame count with ffmpeg
   (`setpts=PTS*N/M`, N the piece's frames and M the edit's): padding the end instead leaves the
   lips drifting out of sync. Take only its picture, and keep the take's own sound under the whole
   ad, so there is no seam in the voice. Look at the frames on both sides of each seam, and match
   the colour if it shifted. Watch the lips in the piece against the take's sound.
6. **Check it** as the whole take was checked. If two edits of one part fail, make the whole
   take again: it counts toward the two.

- **One change per edit.** Two problems in one piece are two edits, one after the other.
- **A wrong word** (the brand's or the product's name, the claim): edit the piece with the right
  words in quotes, and take its sound too. Its sound can come back 1 to 2.5 dB quieter: match its
  loudness to the take's over the same span, then fade each seam over 20 milliseconds. Transcribe
  it to check. This worked in one test; if it fails twice, make the whole take again. Where the
  mouth barely shows, re-voicing just that word is simpler (step 8).
- **Print on the product** that keeps coming back wrong: `google/gemini-omni-flash-1.2/edit` on
  the same piece (at most 15 seconds) has fixed a misspelled name. Keep the instruction to a
  sentence or two. Its colour can come back slightly different: match it. It refuses some clips,
  such as ones with children.
- **It sounds read aloud:** nothing in the edit fixes that. Rewrite the lines as talk, loosen the
  "how the speaker talks" paragraph, and make the take again.
- **The person wants another voice:** make the take again with the new clip, or a new TTS clip
  for a voice over the pictures. It is a new take, not the same one with a new voice: say so.

## 7. Edit

- **Trim the take** to just before the first word and just after the last. Keep the cut as a list
  of in and out times, so the edit can be run again.
- **Cut the pauses:** any silence longer than about 0.7 seconds, picture and sound together.
- **Cut at the beats, where the reference cuts.** In the pause between two beats, punch in on
  every other beat by about 12 percent, centred on the face and the product. A change of size
  reads as a cut. Check the crop keeps the product's name and anything the viewer has already
  seen in the room.
- **A voice over the pictures:** lay the TTS clip from the start of the picture, then trim the
  picture to the voice.

**Check the words and time them.** `elevenlabs/scribe-v2` takes sound only: save the cut's sound
(`ffmpeg -i cut.mp4 -vn cut.mp3`), upload it with `asset_upload` and pass it as `audio`, with the
brand and product names as `keyterms`. It returns the text and every word with its start and end.
After any later cut, transcribe again.

**Captions.** Most people watch with the sound off, so burn them in.

- Word by word or two to five words at a time, timed to the speech from the word times, in one
  bold style with an outline or a soft dark backing so they read over any shot. Maybe match the
  brand's own caption style if it has one.
- Set them in HTML in the brand's font, render them in headless Chrome on a see-through
  background (`--default-background-color=00000000`), and lay each over the video with ffmpeg's
  `overlay` and `enable='between(t,start,end)'`. The video model never draws words.
- One place for the whole ad, inside the safe area, chosen from where the face, the hands and the
  product really are in every shot. Have the script report any caption that crosses the safe
  area.
- A hook title for the first two or three seconds, for viewers with the sound off: up to six
  words, the plainest statement of the offer.

**End card.** A still of about 3 seconds after the last beat: the logo, one line, one call to
action, in the brand's real fonts and colours, inside the safe area. Build it in HTML once and
reuse it, with the caption style, across a batch.

- **Real screens and footage:** if the ad shows the app or a proof clip, use the brand's real
  recordings. Never cut in someone else's footage.
- **A 4:5 copy, only if asked:** crop the 9:16 to 4:5 and check every shot still frames the face
  and the product, and the captions still sit in the band.
- Other brands' logos in the background are usually fine on Meta. Ask if unsure.

## 8. Sound

- Keep the take's own voice and room. The video model gates the room between lines: lay a quiet
  looping room tone from `elevenlabs/sound-effects-v3` under the whole ad, about 30 dB under the
  voice. A voice laid over the pictures needs the same bed, or it sounds like a booth.
- Music is a maybe: an original bed from `elevenlabs/music`, well under the voice and dipped a
  little more under each line, never a chart song or a trending sound.
- A short sound for the end card is fine.
- Master to about -14 LUFS with peaks under -1 dB, with ffmpeg's `loudnorm` in two passes: measure
  first, then pass the measured values back.
- To fix one wrong word where the mouth barely shows, re-voice just that word with
  `google/gemini-3.8-flash-tts` in the chosen voice and splice it over the room tone. Where the
  mouth shows, repair the piece instead (step 6).

**Export:** H.264, AAC, 720 x 1280 (or the size made), 30 frames a second, named with the brand,
the ad and the size, such as `acme_meta_first-try_720x1280.mp4`.

## 9. Check before you show anyone

- **The file:** the planned size, H.264 with AAC, the planned length. Measure it.
- **The first two seconds, alone,** then frame one as a still. Would a stranger know what kind of
  product this is? Is something already happening?
- **Every word.** Transcribe the finished file's sound and compare it with the script and the
  captions. The brand's name, the web address and the claim are exact; list what else changed.
- **The voice.** It sounds like a person talking, and it is the chosen voice all through. You
  can't hear it: check the pace and the leads as in step 6, and say on delivery that it still
  needs a person's ear.
- **The script, read cold.** Count the claims: one. Could any line be printed on the box? Then it
  is not talk.
- **Every caption:** spelling, timing, inside the safe area, none over the mouth or the product's
  name. Draw the covered areas over a frame from each shot and look.
- **The take, every cut and every repaired seam:** one person, one room, one product at one size,
  its wording right. Hands, teeth, jewellery that appears and vanishes, a phone or car that is no
  real model, garbled print. Look at the last frame before each cut and seam beside the first
  frame after it, and watch the lips across each seam.
- **Fresh eyes.** Ask `google/gemini-4-argon` to watch once as someone scrolling: what is this,
  does it look made by a person or generated, does anything look staged or too clean, what looks
  wrong? Check its leads on the frames. It
  refuses large files: shrink a big one first
  (`ffmpeg -i in.mp4 -vf scale=480:-2 -c:v libx264 -crf 30 -c:a aac -b:a 64k small.mp4`). For a
  final look where small details matter, `google/gemini-4-neon` notices more, at about four times
  the cost.
- **Next to the reference.** Put a sheet of its frames beside a sheet of yours, then pass both
  videos to `google/gemini-4-argon` and ask what differs in how they are filmed and how they
  sound. Would yours pass in the same feed?

Run these on every ad, not a sample. Fix what fails. Whatever you can't fix, say so when you
deliver. In a batch, an ad that can't be fixed is better left out than shown.

## 10. Deliver

- **The ads,** uploaded with `asset_upload` so there are links, named so each says which ad it is.
- **For each ad:** the idea in a line, the format, the reference (the brand's own ad or an Ad
  Library search result) and what you took from it, the beats as made, the other two openings, the
  caption text, the voice clip chosen and by whom, and each part repaired and why.
- **A contact sheet** per ad: a frame from each beat, and the same frames with the covered areas
  drawn on.
- **What it cost,** from `spend_get` with the job's budget tag, in total and per ad, and the run ids.
- **What the brand should know:** each claim to confirm, that the speaker and any result shown are
  generated, and any flaw left in, per ad.
- Offer more: the other openings made, a 4:5 copy, 1080p for the ones they like, or variations of the strongest. Each other opening and each 1080p copy is a new take of the whole ad, repaired and checked again: the rest of the ad comes out a little different too, so a clean test of the openings alone is `hook-pack`'s job.
- A change is a part repaired (step 6), or the take made again for new lines, not a new ad.

## Watch out for

- No real people's faces or voices, and no claims the brand hasn't made on its site.
- An invented doctor, statistic or written review. A speaker talking as a customer is fine.
- Health, finance and other regulated products need the brand's own wording and any required
  disclaimer on screen, inside the safe area. Check Meta's ad policy for the category first.
- Meta labels some ads made with AI itself. An ad about a social issue, an election or politics
  must also be declared as digitally made when it is set up.
- Another brand's ad copied nearly frame for frame must never run. Borrow the shape, not the film.
- If a client says "replica", make a close remake: the same beats, staging and lines, with a new
  speaker.
- If a take comes back refused, reword the scene. It is usually a harmless word read wrongly.
