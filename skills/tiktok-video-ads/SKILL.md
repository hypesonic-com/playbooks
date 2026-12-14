---
name: tiktok-video-ads
description: "Make a TikTok video ad (in-feed ad, UGC-style or creator-style video, 9:16) from a brand's website: one finished 15 to 25 second ad that looks filmed on a phone, with a hook in the first two seconds, burned-in captions clear of TikTok's buttons, two more openings as scripts and a phone mockup. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "TikTok video ads"
  tags: "tiktok, video, ugc, creator-style, in-feed, vertical, hook, captions"
  homepage: "https://www.hypesonic.com/playbooks/tiktok-video-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# TikTok video ads

Use this when someone wants a video ad for TikTok: an in-feed ad that looks like a creator's post.
For a TikTok ad made of still pictures, use `tiktok-slideshow-ads`. For Reels, Stories or the
Facebook feed, use `meta-video-ads`. This playbook builds on `meta-video-ads`: read it with
`playbook_get` for the shared craft. What is different on TikTok is here.

Work on your own as far as you can: ask only for what you can't find, then go. Picture where the ad
runs: full screen, sound on, between two videos people made on their phones, with a thumb already
moving. An ad that looks like an advert is gone before its first word ends.

- **It looks filmed on a phone by a person.** One real room, a little untidy, window light,
  jump cuts where the pauses were. An ordinary-looking person, not a model. No studio, no
  logo sting, no end card.
- **The first two seconds are the ad.** It opens mid-action and mid-sentence, the product in
  hand. The kind of product is named, aloud or in the hook title, before second three.
- **Sound is on, and the words are on screen too.** One person talks plainly and fast, as to a
  friend. Captions repeat the words, clear of the app's buttons.
- **It is talk, not a recital.** One claim, said the way a person says things. An ad that
  reads the label aloud in an even voice is heard as generated within two or three seconds.
- **The speaker is not too close.** Seen from about the waist up, not a face filling the
  frame, unless the person asks for something else.
- **It borrows a post that worked.** One real TikTok ad is the reference for its format, its
  pace and the way it talks. Never for its person, its sentences, its claims or its voice.

Video is most of the cost, and 480p is about half the price of 720p. So plan the whole ad on paper, make one ad, and write the other openings as scripts.

The ad is made as one take of the whole script, from pictures of the speaker and the product and
the chosen voice clip, so there are no separate pieces whose face, clothes, room and voice must
match. If a part of it comes back wrong, only that part is cut out, remade with the video
model's edit mode and stitched back in on the same frames.

Two words used throughout: **the speaker** is whoever is on screen or heard in the ad, of any
age or gender, and **the person** is whoever asked for the ad. The product can be anything a
brand sells. Where it can't be held (an app, a service), read "the product in hand" as the
speaker alone or with the brand's real screens, as the reference shows it. Examples here are
examples, not the ad to make.

This needs a shell with ffmpeg for the edit and a browser (Chrome) for the captions and the mockup.
Without one, stop after the take and hand over the take, the script and the captions as text.

## Before you start

- You need the brand's website. Ask which product the ad is for if the site sells many, and which
  page it opens. The button, the link and the ad's caption are set in TikTok Ads Manager.
- **Ask what the ad should be,** in the same message: who it is for, the one thing it should
  say, how it should feel, and anything to leave out. All of it is optional. Whatever the person
  said, there or in their first message, leads the plan: say in the plan where you used it. If
  they said nothing, choose yourself and say what you chose.
- If a real creator will post it from their own account (a Spark Ad), they film it in their own
  words. This playbook then supplies only the script and the hooks.
- Defaults: one ad of 15 to 25 seconds at 9:16, captions burned in, plus two more openings as
  scripts, a contact sheet, the caption text and a phone mockup.
- Make the take at 720p. Use 480p, at about half the price, when the person asks for the
  cheapest version. There is no second, sharper pass: a take at a higher resolution is a new
  take, not a sharper copy, so the ad the person approves is the ad that runs.
- **Three stops when someone is there:** the plan (step 2), the voice (step 3) and the ad
  (step 8). Show each, with links, and wait for a yes or a choice before the next paid step.
- Write down the take's prompt and references, and each edit's. A remake uses them (step 5).
- Agree a spending cap, then quote before every paid run with `estimate: true`. Quote the video
  take first: it is most of the cost of the ad.
- Pass `playbook: "tiktok-video-ads"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the job, so `spend_get` reports it alone.

## The specs

TikTok's numbers, read on 3 December 2026. Check them before a big job on the TikTok Business
Help Center: "TikTok Auction In-Feed Ads" (size, file, caption, the safe zone files), "TikTok
reservation in-feed ad specifications" (length, caption lines), "Creative best practices" and
"About ad disclaimers in TikTok Ads Manager".

- **Shape and size:** 9:16, at least 540 x 960 pixels.
- **The take is smaller than the file:** a 720p take is 720 x 1280, and a 480p take is
  480 x 854, under the minimum. Either is scaled up in the edit, to 1080 x 1920, so the
  captions are set at full size and stay sharp.
- **File:** .mp4 or .mov, 500 MB or less, bitrate of 516 kbps or more.
- **Length:** up to 10 minutes in the auction; 5 to 60 seconds for reserved buys, where TikTok
  recommends 9 to 15. This playbook makes 15 to 25. One take can't pass 45.
- **Ad caption:** set in Ads Manager, shown in white in the app's own type. In a plain ad: no
  hashtags, no @, no links. About four lines show before "See more", so keep it to 100 characters.
- **AI label:** TikTok requires its "AI-generated content" label on an ad whose video or sound is
  fully generated. It is a switch in Ads Manager. Say so on delivery.

**The safe zone.** The app lays its own things over every video. TikTok gives no numbers on the
page, only a drawing to download ("In-Feed - Standard Version LTR", 720 x 1280). Measured from it:

| Area | Share of the frame | At 1080 x 1920 | Covered by |
|---|---|---|---|
| Top | 12.5% | 240 px | Tabs, search |
| Bottom | 34.4% | 660 px | Name, caption, sound line, button |
| Each side | 11.1% | 120 px | Cropping on other phones |
| Right column | right 27.8%, lower 56% | right 300 px, lower 1080 px | Like, comment, save, share |

- Every word you add goes inside the box from 120 to 960 across and 240 to 1260 down, and anything
  lower than 840 down also stops at 780 across.
- The same goes for what must be seen in the picture: the product's name, a mouth, the action.

**How this differs from a Reels ad made with `meta-video-ads`:**

- The buttons run down the right side as well as along the bottom.
- No end card and no brand typeface. It ends on the product in hand and a spoken thing to do.
- TikTok needs at least 540 x 960, and the ad labelled as generated.
- It is shorter, and always the speaker talking to their phone: no expert at a fixed camera, no
  voice over the pictures.

## 1. Research the brand

- **The site.** Write down what the product is, who buys it, every claim with its qualifiers
  exactly as written, how it is used, today's offers and how the brand talks. This list is the
  only source of facts for the script. If the site refuses a plain fetch, load it in a headless
  browser.
- **Product photos.** The real ones, on a plain background. Check each is the product on offer in
  the right shade, flavour or size, then `asset_upload` it.
- **Their own TikTok.** `tiktok/posts/by-account` with the brand's handle (often its plain name)
  and `sort: "popular"`. Note the settings and how they talk. Real people there stay out of
  your ad.
- **Creator posts to learn from.** `tiktok/posts/search` with the category's plain words, the
  way a shopper would type them, `sort: "most-liked"`, `posted: "last-3-months"`. Skip any
  result with `type: "photo"`: that is a slideshow, not a video. Pick three of 10 to 40 seconds.
  Posts marked `is_ad` are creator-made ads, the closest thing to yours.
  - Bring each in with `hypesonic/media-fetch`, then ask `google/gemini-4-argon` for the first two
    seconds, a timed shot list, every word said, and where any text sits. If it refuses or is
    down, pull one frame a second into a sheet with ffmpeg and look yourself.
  - Keep one thing from each: how it opens, where the phone is, how the product is held, how it
    ends. A reference is for its structure and the way it talks. Its person, voice, sentences,
    claims and product stay behind. Record what you took from which post.
- **Paid ads.** `tiktok/ad-library/search` with the brand's name as `advertiser`, `format: "video"`
  and `sort: "impressions"` lists its ads, the most seen first.
  - The library holds ads shown in Europe and none shown only in the US. Search a US brand
    anyway: an empty list says nothing about its US ads. It covers the last 30 days unless you
    pass `start_date` and `end_date`.
  - `tiktok/ad-library/get` with the `ad` id or url saves the video as an asset. Study one or two
    as above. Where TikTok gives no file, pass the search's video link to `google/gemini-4-argon`
    while it is fresh.
- **Comments, for the hook.** `tiktok/comments/by-post` with the `post` url of the two or three
  posts above with the most comments returns a page each, with likes. Note the words buyers use,
  what they ask and what they doubt, and write the hooks in those words. A comment gives a
  phrase, not a fact or a review to quote. An empty page proves nothing: TikTok hides some by
  country.
- **The reference ads.** `hypesonic/reference-ads/search` with `platform: "tiktok"` returns US
  TikTok ads that ran with money behind them, each broken down: format, length, opening, and
  what to borrow. It is free. Its answer also lists every format with what it means, and the
  categories to filter by.
  - Search with the `format` that fits this product. A format match matters more than a
    category match. Search again for a different handful.
  - `hypesonic/reference-ads/get` with an entry's `id` returns the full breakdown (where the
    phone is, the beats with times) and `video_url`, our copy of the ad. Watch it and take down
    how it is filmed and what it says, as below. When `has_video` is false, save the ad from
    its `source_url` with `tiktok/ad-library/get` instead.
  - `use: "opening only"` lends its first line and framing, not its action. Skip
    `use: "needs screens"` unless the brand gave you real screenshots.
  - An entry carries `likes` and `clicks_top_percent`, its click-rate rank in its category:
    1 is the top 1%, so lower is better. Between two that fit, take the stronger.
- **Choose one as the reference.** Great ads borrow a proven shape. Start with the reference ads.
  Use a post or ad you found yourself only when nothing in it fits. Say which you picked. It
  sets the format, the camera, the pace and the way your ad talks. Prefer an ad that many people saw, or
  that ran for weeks: that is one that works.
  - **How it is filmed,** in your own words: where the phone is, how the speaker moves, how
    it cuts. Step 4 puts those words in the prompt.
  - **What it says,** word for word, for its first 20 seconds, with the times: its sound through
    `elevenlabs/scribe-v2` (step 6 shows how), or `google/gemini-4-argon`. Count its words a
    second. Step 2 writes your script in its rhythm.
- **Collect what the video model will see.** One reference sets the script. For the look and
  the movement, gather more, from two or three more ads or posts of the same format, each by a
  different person. Save each with `tiktok/ad-library/get` or `hypesonic/media-fetch`.
  - **Look frames, three to five:** stills, pulled with ffmpeg, that show how such a post
    looks: one person a little back from the phone, the torso in the frame, in light like
    yours. Take them from
    different people, so no one face repeats. Crop out any words on screen. Step 4 passes them
    for the look alone.
  - **A movement clip:** 5 to 10 seconds, cut with ffmpeg and saved without sound (`-an`).
    Step 4 passes it to the take. A good clip:
    - is one continuous shot. A cut inside the clip came back as a cut in the take.
    - is framed like your take and moves the way most of your ad does: talks with the product
      held up, turns its name to the lens, lifts it to the lens.
  - **The reference posts' sound never goes to the video model.** A real person's voice must
    never reach it.
  - Record which frame and which clip came from which post.
- Don't build on `tiktok/posts/trending` or a trending sound: the trend is old before the ad
  runs, and the sound is not cleared for ads.

## 2. Plan the whole ad on paper

Do all of this before any paid run.

**One idea, one person, one place.** Write the ad in one sentence: who is on screen, where, doing
what with the product, and the one thing the viewer learns. Start from what the person asked
for, and take the format from your reference. The safest are one speaker talking to the phone
with one opinion and the product in hand.

**Keep the hands simple.** Holding the product up came back right on past ads. Using it did
not: things poured, spooned, spread or drunk changed size and shape on the way, and each of
those ads spent about half its length on it. So the speaker holds it, turns it, opens it, sets
it down. Pouring, mixing, spooning, stirring, squeezing, spreading and drinking stay out. If
the product has to be seen in use, give that one shot of two or three seconds, not the middle
of the ad.

**Who is speaking.** Someone talking to one viewer, not a presenter reading the label. The
speaker can talk as a customer: "I've used this for a month" is fine. They name a moment the
viewer knows, have an opinion, and react to what is in their hand. What the product is and
does still comes from the site.

**One claim.** Pick the one thing on the site that matters most to this viewer and say it once,
with its qualifier. Everything else in the script is talk, not claims. A script that lists the
features, the numbers and the benefits is the label read aloud: a test ad with six claims in
20 seconds was the first thing its viewer called AI. Facts still come only from the site.

**Write it the way the reference talks.** Lay your lines beside the reference's words, beat for
beat. Where it opens mid-thought, repeats itself, breaks a sentence off or asks a question, yours
does too. Borrow the rhythm and the kind of sentence, never the sentences.

- Match its pace, usually three to four words a second. A script at 2.5 sounds like a
  teleprompter.
- Fragments, contractions, a restart, an "okay" or a "like". Read it as a voice note to a
  friend. Any sentence that could be printed on the box comes out.
- Say the brand's name once or twice, not in every line. Spell a web address the way it is
  said: "acme dot com".

**Write it as two to four beats, not a shot list.** For each beat: what the speaker does, and
the line in quotes. The whole ad is made in one take (step 4): the beats give its prompt their
order and rough times, and the edit's jump cuts fall between them.

- **A beat is four to eight seconds** and ends on a finished sentence. Give it its length from
  its words: three to four words a second, rounded up to a whole second. In a test, 18 words
  fitted in 5 seconds and 23 in 8.
- One action a beat, and few of them: the product held near the shoulder, its name turned to
  the lens. A take with an exact position for every shot came back stiff, and the positions
  were not obeyed anyway.
- The last beat is the product lifted to the lens and the thing to do, said out loud.
- The beats add up to the take's length, which can't pass 45 seconds.

**The hook** is the first two to three seconds. Write three openings for the same body. Make
one. Deliver the other two as scripts.

- Frame one is already moving: the product in hand, the mouth already open. No greeting.
- The spoken hook is one short sentence, said to one kind of viewer ("Okay, if you also
  dread Mondays") or begun mid-thought.
- A hook title sits on screen for the first three seconds, for viewers with the sound off: up to
  six words, the plainest statement of the offer. It names the kind of product when the spoken
  hook doesn't.
- Usually: **A shows it** (the product in hand, the one claim). **B names a wish or a moment**
  the viewer knows. **C says it straight** or questions a habit. Write down what each is
  testing. The speaker says "watch" only when the next thing they do is the proof.

**A generated demo is a picture, not proof.** When the ad shows a result, keep the before
ordinary and the after modest. No split screen.

**Not too close.** Frame the speaker from about the waist up, with the torso in the frame, the
phone a little further away than a selfie. In a frame filled by a face, the skin, the teeth
and the eyes are the first things a viewer spots as generated. This is the default when nobody
said otherwise: if the person asks for a closer shot, or any other framing, do as they say. A
reference filmed closer still lends its format, not its distance.

**Plan for the safe zone, lightly.** Ask for two things, in words, and check the take when it
arrives.

- The speaker's face in the upper half of the frame, with a little wall above the head: the
  words usually go there.
- The product held up, at the shoulder or beside the face, whenever its name should be read.
  The app's caption covers the bottom third of the frame, so a product held low is under it.
  The lower right is where the buttons are, so its name is only clear there above 44 percent
  down.

**The ad caption.** 100 characters or fewer, no hashtags, @ or links: what the product is and
the offer. Also write a longer one with three to five hashtags, for a Spark Ad.

If anyone is there to look, show the plan and get a yes before you generate.

## 3. Cast the speaker

Make the speaker with `higgsfield/soul-v2` using the casting template in `meta-video-ads`: full
body, plain white background, four takes, pick one, in a specific lived-in outfit, not "casual
clothes". Cast whoever the plan calls for: any age, any gender, someone who would post about
this product.

- **Crop a head-and-shoulders copy** of the chosen take and upload both. The face is small in
  the full-body photo, and that alone gives the model too little face to hold on to.
- **Not too perfect.** Cast an ordinary-looking person, not a model: an everyday face, hair a
  little out of place, clothes that have been worn. A flawless face is the first thing a
  viewer takes for generated. Keep it slight: one strong mark comes back stronger, as
  below.
- If the ad shows a shade or a fit, cast the person it suits.
- **The cast photo is the anchor.** Whatever it shows comes back in every shot, stronger. A
  light flush in one cast photo became a red rash in a test, and it returned at the end though
  the prompt said it was gone. Pick the photo with calm, ordinary skin and clothes, and put any
  "before" in the first beat's words only. Jewellery and tattoos on it come
  back too, whatever the take's prompt says: pick a take without them, or edit them out of
  the photo with `google/nano-banana-3` before any take is made.
- No real person, and no look-alike of one.

**The voice.** Design it, and let the person choose it by ear. On a test ad the person called
the video model's own voice "really sounding like AI", picked one of three designed voices and
kept the take made with it.

- **Design three voices once the plan is approved,** with `google/gemini-voice-design`. Set `gender` and `language` when they matter. If it fails, `minimax/voice-design` takes the same description and sample line but costs much more: say the price and ask first.
- **Make the three differ in a way an ear catches:** one lower and drier, one brighter and
  quicker, one softer. Three near-copies leave the person nothing to choose.
- **The description is the speaker,** in three or four sentences: their age and where they are
  from, two or three plain words for the voice, how it is recorded, how they talk. A shape to fill
  in with your own speaker: "A [age]-year-old [what they do, in a word] from [place] with a [two or
  three plain words] voice. Recorded on a phone in a [room], not on a studio microphone. [How the
  words come out: running into each other, dry and slow to start, quick with small breaths], the
  way a person leaves a voice note for a friend. Not a presenter, not an advert and not a
  narrator."
  - A pace in numbers does nothing: a voice asked for four words a second spoke at 2.5.
- **The sample line is not the ad's script.** Write about 30 words of other talk, on another
  subject, with the rhythm and energy of your opening beats: the same restarts, repeats and
  breaks. The video model then borrows the sound, not a performance of the lines.
- **Show the three clips and wait for a choice:** a link to each, with a line on how it
  differs. You can't hear them, so don't rank them. With nobody there, take the one whose
  description fits the brief best, and say on delivery that nobody chose it by ear.
- **The chosen clip goes into the take,** as it came (step 4). Its sound carries over and its
  pace does not: a sample at 2.5 words a second gave a take at 3.6.
- How the speaker talks matters more than the voice. Step 4 gives it its own lines.
- Never a real person's voice, and never the voice in your reference post.

## 4. Generate the take

Use `alibaba/happywan/prime`. Read its schema with `endpoint_get` first.

- **One request for the whole ad:** 9:16, `resolution: "720p"`, and the length of all the beats added up, plus a second.
- **A movement clip's seconds are charged too.** Pass the clip's length as `reference_video_seconds`, or the quote leaves it out.
- **At 480p both rates are about half.** Make every repair at the take's resolution.
- **The references,** in this order. As `reference_images`: the head-and-shoulders crop, the
  product photo, the look frames from step 1, then the full-body cast photo when the take shows
  the speaker below the chest, as the usual framing does (step 2). As `reference_audios`: the
  voice clip the person chose. As `reference_videos`: the movement clip from step 1.
- **Name each reference by its kind and number, and give each one job.** Open the prompt with
  the lines below. The words in capitals stand for yours: write what your speaker and your
  product are ("the nurse", "the jar", "the shoe"), and use your own numbers.
  - "References: Image1 is the PERSON. Image2 is the PRODUCT. Image3 to Image5 are LOOK guides.
    Video1 is a MOVEMENT guide. Audio1 is the VOICE."
  - "Image1 controls only who the PERSON is: the face, hair and skin. Do not copy the pose or
    the background from Image1."
  - "Image2 controls only the PRODUCT's design, wording and size."
  - "Image3 to Image5 are from other people's videos. They control only how phone footage looks:
    its softness, its colour, its light and how the phone sways. Do not copy the people,
    faces, hair, hands, jewellery, clothes, rooms, objects or words on screen from them."
  - "Image6 is the PERSON's whole body. Image6 controls only the PERSON's build and the clothes
    below the chest." Pass it, and this line, when the take shows the speaker below the chest.
  - "Video1 controls only movement: how the head and shoulders move, how the arm lifts and
    turns what the hand holds, how the body leans toward the lens and back, and the sway of
    the phone. Do not copy the person, face, hair, hands, jewellery, clothes, the object held
    or its size, the room, the light, the cuts or the mouth movements from Video1."
  - "Audio1 controls only the sound of the voice. Do not copy its words or its pacing."
- **A clip moves the speaker like a real post, and loosens the script.** In three takes of
  three made with a clip, a few words were dropped or changed, and in two, words that mean
  nothing were added. Small changes are fine: the captions follow what was really said
  (step 6). Repair or remake only for the reasons in step 5.
- **Then build the prompt in this order,** a short paragraph each. In your prompt, say what the
  speaker and the product are, where the lines below say PERSON and PRODUCT:
  1. What it is: "a 20 second vertical video that looks like an ordinary person's post,
     filmed in one sitting, in one spot, in the same light and the same clothes. It starts with
     the PERSON already talking and the PRODUCT already held up, and it ends right after the
     last word: nothing more is said, with no wave and no sign-off."
  2. The phone look: "real phone footage, filmed by the PERSON on their own phone, set a
     little further away than a selfie so the frame shows the PERSON from the waist up, not
     the face alone. Daylight from a window on one side, slightly soft, a little handheld
     sway, no colour grade, no studio light. One continuous shot. No on-screen text, no
     captions, no logos added, no music." Say where the phone is, never describe the phone, or
     it appears in the picture. Then how your reference is filmed, in the words you wrote in
     step 1. Use another distance only when the person asked for one (step 2).
  3. The place, in one or two ordinary, specific lines. Make it a little messy, the way a
     room someone lives in is: a jacket over a chair, a mug left on a shelf, a cable across
     the desk. Two or three such things, no more: a real mess pulls the eye off the speaker.
  4. The speaker: "the PERSON in Image1, with the same face, hair and clothes".
  5. The product: "the PRODUCT in Image2", its shape, its colours and the main wording on it,
     its real size against the hand ("about as long as the hand that holds it") and its state
     at the start ("closed, the lid on"). Then which hand holds it, and where. Words alone
     have not held the side: on a past test the product came back in the other hand. Check
     the side in the frames, and repair or remake if it swaps.
  6. How the speaker talks, the way your reference does. For most: "fast and offhand, like a
     voice note to a friend, not a presenter and not an advert. Starts mid-thought. The pitch
     moves around and the words run together." Then how the brand's name is said, and: "The
     lips follow only the words written below, said once each, in order. The voice is the
     voice in Audio1." Say how the speaker talks, never what the voice sounds like: on this
     model a description of the voice wins over the clip.
  7. The beats, in order, each with its rough times ("0 to 5 seconds"), what happens, tied to
     real words in the line (a shrug on one word, the product lifted on its name), then the
     line in quotes. Say when the state of something changes (a lid off, a sleeve rolled up),
     so it stays changed.
- **A product that can't be held** (an app, a service) has no product photo. Pass the
  full-body cast photo in its place, as Image2, with the job "Image2 controls only the
  PERSON's build and clothes". Leave the product out of the prompt: all of paragraph 5, and
  "the PRODUCT already held up" in paragraph 1.
- **Don't stage every second.** A prompt with a height in percent for every shot came back
  stiff, with the heights not obeyed. Say where the product is in words, and check the frames.

**No real person can be recognised in the take.** Put frames of it beside every look frame and
clip you passed. If a face, a tattoo or anything else that could identify the person came
across, drop that reference and make the take again.

**Look at the take before anything else.** Pull two frames a second into one sheet, with the
time on each, then look at full-size frames of the product. Is the speaker far enough back, with
the torso in the frame? Lay the safe zone over a frame: is the product's name clear of the bottom
band and the right column, and is there calm wall for the words? Does anything change that
shouldn't: the face, the clothes, the room, the product's size, side or wording?

**Then the sound, which you can't hear.** Transcribe the take (step 6) and compare it with the
script. Measure the pace from the word times: it should be near the reference's. Ask
`google/gemini-4-argon` to listen for leads, with times: even pacing, no breaths, a voice that
changes partway, a hiss or buzz. Its verdict is a lead, not a ruling. In a test it rated lowest
the take the person liked best. The person's ear is the judge, so say on delivery that nobody
has listened yet.

## 5. Repair a bad part, and keep the rest

**Make the whole take again** when it is wrong all through: the wrong person, room or framing, the
product the wrong size, lines that sound read aloud, or a real person recognisable. Fix the prompt
first. Make the whole take at most twice. If the second is still wrong all through, stop and show
the person what is wrong; with nobody there, leave that ad out of a batch, or deliver it with the
flaw named.

**When a part of the take is wrong (a hand, a detail that came undone, the product's print), cut
that part out, have it remade with the model's edit mode, and stitch it back on the same frames. In
tests, edits that changed only the colour of a shirt, took something off the hands, added print to
the product and swapped one spoken word changed nothing else: the words, the timing, the voice and
the lip-sync came back the same. The print came back a little out of place, with one garbled frame,
so look closely at every result. Moving the product this way has not yet been tested. The product
under the app's buttons is usually simpler to fix in the edit, by moving the crop of a punch-in so
the product sits higher (step 6).

1. **Mark each bad part** with its start and end in the take, from the frame sheet, the take's
   own word times and the leads.
2. **Choose the piece:** a whole number of seconds and at least 2, covering the problem with a
   little to spare. The take's own sound stays under it (item 5 below), so for a picture repair its
   ends can fall anywhere; a seam on a still moment hides best. For a wrong word, start and end it
   in pauses between words, from the word times.
3. **Cut it** with ffmpeg on the take's own frames. The take comes back at 24 frames a second, so a
   whole second is 24 frames: cut and stitch at 24, and convert to 30 only at export. Re-encode the
   piece so it starts on the exact frame, keep its sound in, and upload it.
4. **Edit it:** `alibaba/happywan/prime` with `mode: "edit"`, the piece as the only `reference_videos`, `duration` and `reference_video_seconds` set to its length, the take's resolution. The prompt is one change, then what to keep: "Edit Video1. Change only {the one thing}. Keep everything else exactly as it is in Video1: the face, hair, hands, the PRODUCT, the room, the light, the camera movement, every word, the voice, the mouth movements and the timing." Leave the thing you are changing out of that list: to fix a hand, don't ask to keep the hands.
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
  mouth barely shows, re-voice just that word with `google/gemini-3.8-flash-tts` in the chosen
  voice and splice it in over the room tone.
- **Print on the product** that keeps coming back wrong: `google/gemini-omni-flash-1.2/edit` on
  the same piece (at most 15 seconds) has fixed a misspelled name. Keep the instruction to a
  sentence or two. Its colour can come back slightly different: match it. It refuses some clips,
  such as ones with children.
- **It sounds read aloud:** nothing in the edit fixes that. Rewrite the lines as talk, loosen the
  "how the speaker talks" paragraph, and make the take again.
- **The person wants another voice:** make the take again with the new clip. It is a new take,
  not the same one with a new voice: say so.

The other two openings, when someone asks for them made, are each a new take of the whole ad with the other hook as its first line. The rest of the ad comes out a little different too: say so, and for a clean test of the openings alone, use `hook-pack`.

## 6. Edit, caption and mix

**Trim the take** to its first frame of speech and just after its last word. ffmpeg's
`silencedetect` filter at about -32 dB with a 0.2 second gap lists each burst of speech.

- **Cut the pauses:** inside the take, cut any silence longer than about 0.7 seconds, picture and
  sound together. These are the jump cuts a phone video has.
- **Punch in at the beats.** In the pause between two beats, cut and punch in on every other beat
  by about 12 percent, centred between the face and the product. A change of size reads as a
  jump cut. Check what it crops: the product's name stays in the frame, and so does anything in
  the room the viewer has already seen, or that thing seems to vanish at the cut. Move the crop
  sideways to keep it.
- Scale to 1080 x 1920 with a Lanczos filter. Keep the cut as a list of in and out times in
  seconds, so the edit can be run again.

**Check the words and time them.** `elevenlabs/scribe-v2` takes sound only, so save the cut's sound (`ffmpeg -i cut.mp4 -vn cut.mp3`), upload it with `asset_upload` and pass it as `audio`, with the brand and product names as `keyterms`. It returns the text and every word with its start and end in seconds, counted from the start of that file.

- Compare the text with the script. A word dropped, swapped or said twice is fine when the
  line still means the same: keep the take, and set the captions from what was said.
- Repair that part (step 5) when the brand's or the product's name is wrong, when the claim
  or its qualifier changed, when the line says something the site doesn't, or when it has words
  that mean nothing. Find it by the raw take's own word times from step 4, not the cut's, then
  run the cut again.
- The word times time the captions. After any later cut, transcribe again.
- If it fails twice, the bursts of speech counted against your phrases still give the timing,
  but nothing has checked the words. Say so on delivery.

**Captions, typeset, in the app's look.** Set them in HTML in TikTok Sans, the app's typeface,
which TikTok publishes under an open licence (it is on Google Fonts). Render one page with every
caption in its own cell in headless Chrome on a see-through background
(`--default-background-color=00000000`), cut the cells out, and lay each over the video with
ffmpeg's `overlay` filter and `enable='between(t,start,end)'`. The video model never draws words.

- **The hook title:** black words on white rounded boxes, one box a line, about 62 px, centred,
  from frame one for about three seconds. It stands in for the first line's caption.
- **The spoken captions:** white words on dark see-through rounded boxes, about 56 px, two to
  five words on one line, changing with the speech. Split each phrase into chunks and show each
  from its first word's start to its last word's end, by the word times.
- **One slot for the whole ad, chosen from the take.** Look at where the mouth, the hands and the
  product really are in every shot, and pick the slot that is clear in all of them.
  - Usually the top of the safe box, over the wall above the head: top edge near 250 px, up to
    840 px wide.
  - Or under the chin when the face sits high: top edge near 1000 px, centred on 450 px across,
    no wider than 660 px, ending above 1260.
- Embed the font in the page as a data URL, and have the script compare every caption's box with
  the safe box and report any that cross it.
- Don't draw any of the app on the video: no fake buttons, hearts, counts or usernames.

**Sound.** The take's own voice and room are the sound. The video model gates the room between
lines, so lay a quiet looping room tone from `elevenlabs/sound-effects-v3` under the whole ad,
about 30 dB under the voice. Music is a maybe: an original bed from `elevenlabs/music`, far under
the voice, never a chart song or a trending sound. Master to about -14 LUFS, peaks under -1 dB,
with ffmpeg's `loudnorm` in two passes: measure first, then pass the measured values back. A
single pass landed about 1 dB low.

**Export:** H.264, AAC, 1080 x 1920, 30 frames a second, named with the brand, the opening and
the size, such as `acme_tiktok_a-show_1080x1920.mp4`.

## 7. Check before you show anyone

- **The file:** 1080 x 1920, H.264 with AAC, the planned length. Measure it.
- **The first two seconds, alone,** then frame one as a still. Would a stranger know what kind of
  product this is? Is something already happening?
- **Every word.** Run `elevenlabs/scribe-v2` on the finished file's sound, as in step 6, and
  compare it with the script and with the captions. The brand's name, the web address and the
  claim are exact; the rest may differ a little, as step 6 allows. List what changed.
- **The voice.** Every line sounds like a person talking, not a presenter and not
  text-to-speech, and it is the voice the person chose, the same all through. A flat, even or
  over-pronounced voice is the first thing a viewer hears as generated. You can't hear it:
  check the pace and the leads as in step 4, and say on delivery that the voice still needs a
  person's ear.
- **The script, read cold.** Count the claims: one. Read each line and ask whether it could be
  printed on the box. If it could, it is not talk.
- **Every caption.** Spelling, in step with the voice, inside the safe box, none over the mouth
  or the product's name. Draw the covered areas over a frame from each shot and look.
- **The take, every cut and every repaired seam.** One person, one room, one product at one size
  on one side, its wording right. No result that comes and goes. Hands, teeth, jewellery that
  appears and vanishes. Look at the last frame before each cut and seam beside the first frame
  after it, and watch the lips across each seam.
- **It is a post, and honest:** no logo sting or end card; every claim about the
  product is on the site; the result is modest.
- **Fresh eyes.** Ask `google/gemini-4-argon` to watch once as someone scrolling: what is this,
  does it look filmed by a person or generated, what looks wrong? Check its leads on the frames.
  It refuses a large video file: 19 MB failed and 13 MB worked. Shrink a bigger one first:
  `ffmpeg -i in.mp4 -vf scale=480:-2 -c:v libx264 -crf 30 -c:a aac -b:a 64k small.mp4`.
- **Next to the reference.** Your reference post is the bar. Put a sheet of its frames beside a
  sheet of yours, then pass both videos to `google/gemini-4-argon` and ask what differs in how
  the two are filmed and how the two voices sound. Would yours pass in the same feed?

Fix what fails. Whatever you can't fix, say so plainly when you deliver.

## 8. Deliver

- **The ad,** uploaded with `asset_upload` so there is a link, and the file itself.
- **The script:** the beats as made, the other two openings with what each one tests, and each
  part repaired and why.
- **The reference:** which post you borrowed from, and what you took from it.
- **The voice:** the clip the person chose, as a link, so it can be used again.
- **A contact sheet:** a frame from each shot, and under each the same frame with TikTok's
  covered areas drawn on it.
- **A mockup in place:** frame one of the finished file on an iPhone 17 Pro, in a feed drawn in
  HTML and rendered by the browser, so the type stays true. Draw the app's furniture where the
  safe zone puts it: two tab words at the top, plain icons down the right, the brand's name and
  logo mark (check the mark is not a person's face), a "Sponsored" tag, the ad caption, a sound
  line and the button. No TikTok logo, no other account, no like or comment counts: those would
  be invented numbers. Say it is a drawing of the app, not a screenshot.
- **The words:** the burned-in captions with their times, both ad captions, the button.
- **How to set it up:** a plain in-feed ad, the "AI-generated content" label on, and the preview
  in Ads Manager checked on a phone.
- **What it cost,** from `spend_get` with the job's budget tag.
- **What the brand should know:** the size the take was made at, scaled up to 1080 x 1920;
  each claim to confirm; that the speaker and any result shown are generated; any flaw left
  in.
- Offer more: the other openings made (each a new take, step 5), or the idea as a slideshow.
- Wait for the person to approve the ad or ask for changes. A change is a part repaired, or the
  take made again for new lines (step 5), not a new ad.

## Watch out for

- An invented doctor, statistic or written review. A speaker talking as a customer is fine.
  No real person's face or voice.
- Health, finance and other regulated products need the brand's own wording and any required
  small print on screen, inside the safe box. Check TikTok's ad policy for the category first.
- If a take comes back refused, reword the scene. It is usually a harmless word read wrongly.
