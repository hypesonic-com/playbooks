---
name: packaging-mockups
description: "Make realistic 3D packaging mockups from a brand's website, showing its real box, jar, bottle, pouch, tube, can or shipping box as an object (front, three-quarter, range, unboxed or in hand) in three settings, for ads, pitch decks and packaging decisions. Not print-ready packaging files. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Packaging mockups"
  tags: "packaging, mockups, product-shots, unboxing, pitch, static, image, ecommerce"
  homepage: "https://www.hypesonic.com/playbooks/packaging-mockups"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Packaging mockups

Use this when someone wants to see a pack as an object: the brand's box, jar, bottle, pouch, tube,
can or shipping box, photographed from several sides in several places, without a shoot. The
pictures go into ads, pitch decks and decisions.

A mockup is a picture of a pack. It is never a file for the printer: no dielines, no bleed, no
print colours, no legal sign-off. Say so when you start and again when you deliver.

Work on your own as far as you can: ask only for what you can't find, then go. Where this says
"maybe" or "usually", use your judgment. It was tested on a wrap-label jar, a printed kraft shoe
box and a corrugated mailer box. The other pack types follow the same method.

Three things make a packaging mockup worth showing:

- **The print is copied, never invented.** Every word, number and mark comes from the brand's own
  pack photos or flat artwork, and you read each one back against the real thing. A model that
  redraws a label gets the big words right and quietly changes the small numbers.
- **The pack is an object.** It has a construction, a material, a real size and a light falling on
  it. Say all four in words. Left to itself a model swaps in the commonest pack of that kind.
- **One thing changes between versions.** Make the pack once on a plain studio set, check it, then
  move that same checked picture into the other settings. The pack, its angle and its size stay
  put, so three versions compare the setting and nothing else.

This playbook needs a shell with Python and Pillow (cropping, the proof sheet, exact placement) and
a browser (Chrome) for the mockup in place. Without one, stop after step 5 and hand over the
pictures.

## Before you start

- You need the brand's website. The rest you can usually find yourself.
- Ask which product, or pick the one the brand pushes hardest. Ask what the pictures are for (an
  ad, a pitch, a decision) and whether the pack exists or is a new design.
- Defaults when nobody says otherwise: one product as four views (front, three-quarter, group or
  range, unboxed or in a hand) in three settings, twelve pictures at 4:5, plus an overview, a
  real-beside-mockup sheet and one mockup in place.
- Agree a spending cap, then quote before you spend: every `run` call takes `estimate: true`.
- Pass `playbook: "packaging-mockups"` on every `run` call, an `idempotency_key` on paid ones, and
  one `budget_tag` for the whole job, so `spend_get` can report this job alone.
- Keep a progress note: the run ids and what was spent.

## What has to be true

- **Picture size.** 4:5 upright, delivered at 1440 x 1800, JPG or PNG, 30 MB or less. That is
  what Meta's ads guide asks of a feed image (facebook.com/business/ads-guide, format "Image",
  placement "Facebook Feed"). Re-check that page before a job for ads. Make 16:9 only when asked.
- **The pack's real size.** From the product page, or estimated from the photos: say which.
- **Barcodes are licensed.** Each number is issued to one company for one product (gs1us.org,
  "Get a barcode"). An invented one can scan as somebody else's goods. Never draw one.

**Real or concept.** Decide this for every pack and every face before you make anything.

- **Real:** the pack exists and you have its photo. Copy it exactly. These pictures may run as ads.
- **Concept:** a new design, or a pack you had to imagine, such as a shipping box the site never
  shows. Keep it plain, put only the real logo on it, mark the file name and the overview
  "concept", and never let it run in an ad as what the customer will receive.
- Never restyle a real pack and call it theirs. Don't "improve" a label, a colour or a logo.

## 1. Gather the pack

- **The site.** Read the product page and the pages about packaging, shipping and returns: they
  often hold the only picture of the box. If the site refuses a plain fetch, load it in a headless
  browser. Picture files usually still download when the request names the site as the referrer.
- **Pack photos.** The straight-on pack shot on a plain ground matters most. Take it at full size,
  plus any other angle. Check each is the product on offer, not a similar-named one. Upload them
  with `asset_upload`.
- **List the faces you have.** Front, back, sides, top, base, inside. A face with no photo stays
  out of view or stays plain. This one list prevents most invented print.
- **Write the print list.** Every word and number on each face you have, in reading order, the
  smallest line included. It goes into every prompt and is what you proof against.
- **Note the construction** in words: how it opens, where the seams run, whether a lid sits flush
  or has a skirt, a notch, a flap, a cap. Then the material and finish (uncoated kraft board,
  glossy wrap label on white plastic, matt film) and the size.
- **Flat artwork,** if the person has it: for a flat face it lets you place the print exactly.
- **The range.** One pack shot of each sister product, for the group view.
- **Logo and colours.** The real logo as a transparent PNG, and a backdrop colour as a hex value.
- **What they push.** Maybe find the brand with `meta/ad-library/advertisers` and list its image
  ads with `meta/ad-library/search`. The products that repeat tell you which pack to make.

## 2. Plan the set

**Four views.**

1. **Front.** The face with the name on it, square to the camera, at the pack's own height. For a
   flat box carried lid up, the "front" is the lid seen from straight above.
2. **Three-quarter.** For a box: three faces at once, and only faces on your list. For anything
   round: turn the camera, not the pack. The camera rises about 40 degrees and stays on the pack's
   centre line, so the top shows as an ellipse and the label still faces you. Rotating a round
   pack brings side panels into view, and the model fills them with invented small print.
3. **Group or range.** The sister products together, or a stack of the same box. Two rows of two
   on a low step keeps each pack large. Four in a line makes them small, and small print breaks.
4. **Unboxed, or in a hand.** The open shipping box with the pack nested in paper fill, or someone
   holding the pack, cropped so no face shows. Choose unboxed when the brand's rules bar generated
   people, or when delivery is part of the story.

**Three settings.** The versions differ in the setting and nothing else.

- **A. Studio.** A seamless backdrop in a brand colour, one soft light. This is the master.
- **B. Where it lives.** The kitchen worktop, the bathroom shelf, the hallway bench.
- **C. Where it arrives or goes.** The porch, the doorstep on a wet day, the gym bag.
- Take B and C from the brand's own world, and give each one or two real, named props: "a coiled
  navy rope dog leash with a brass clip", not "pet accessories". No other brand's pack, ever.

**What to say for each kind of pack.** The words that stop the model swapping in a generic one:

- **Folding box or shoe box:** how the lid meets the sides ("the lid lies flush, no skirt hanging
  over the sides, no tuck flap showing"), the board, crisp edges, the thumb notch or window.
- **Jar or tub:** the body and lid ("white plastic wide-mouth jar, white ribbed screw lid"), a
  wrap label or direct print, a soft highlight down one side.
- **Bottle:** glass or plastic, the liquid's colour, the cap, pump or dropper, a front label or a
  full wrap. Glass wants one soft strip reflection, not a mirror of a room.
- **Pouch:** matt or gloss film, the gusset at the base, the zip line and tear notch, "filled and
  slightly bulging, with soft dents". A perfectly flat pouch reads as a sticker.
- **Tube:** the crimped end and the cap, laminate or aluminium, standing on its cap or lying down.
- **Can:** the size, printed metal or a sleeve, the rim and tab. Condensation only on a cold drink.
- **Shipping box:** corrugated board with fluting visible at cut edges, a mailer with a tuck lid
  or a taped carton, one-colour print. Never a carrier's label, an address or a tracking code.

Write out the kit: the faces you have, the print list, the construction, the size, real or concept
for each pack, the views and the settings. If anyone is there to look, get a yes before you
generate.

## 3. Make the studio set

Read each endpoint's schema with `endpoint_get` before its first run. Make the four views with `google/nano-banana-3` at 4:5 and 2K, the pack shots as references, in one `run` call. It copied a busy label closely from a single pack shot.

Every prompt carries the same six parts, in this order:

1. **The view:** "seen straight on, the camera level with the middle of the label".
2. **The object:** kind, material, construction, size. "A white plastic wide-mouth supplement jar
   with a white ribbed screw lid, about 9 cm wide and 10 cm tall, with a glossy wrap label."
3. **The print:** "Reproduce the printed label exactly as in image 1: the same words, spelling,
   letter shapes, colours and positions. The words on it are:" then the print list. "Do not add,
   remove, move or reword anything on the label."
4. **What is not there:** "No other print, word, logo, barcode, sticker or shipping label
   anywhere. The long side is plain kraft with no print."
5. **The set and the light:** "a seamless plain backdrop in pale aqua #D3EFEA with no horizon line,
   one large soft light from the upper left, a soft contact shadow to the lower right".
6. **The framing, as fractions:** "the pack is centred, about 45 percent of the frame tall, its
   base 70 percent of the way down, the top 25 percent plain backdrop". Keep the pack large:
   print holds when a pack fills two fifths of the frame's width and breaks when it is small.

Things each view needs said:

- **Three-quarter of a round pack:** "The camera is directly in front of the pack, on its centre
  line, and only higher: about 40 degrees above level. The picture is symmetrical, the pack's axis
  is upright and the camera is not rolled. Each line of text bows gently down in the middle, the
  same on both sides. No line slants from one side to the other." Without this the label comes
  back slanted, as if printed crooked.
- **Group:** one reference for each product, each named by its image number and its product name,
  with its place stated: "the jar from image 2 at back left". "No pack hides any part of another
  pack's label. Do not swap or mix anything between labels."
- **Unboxed:** say the shipping box's kind and size ("only a little larger than the pack it
  holds"), the lid open and upright, the fill, and the pack's label facing the camera with two
  thirds of it above the rim. For a concept shipper, either ask for the real logo "printed in one
  flat colour, copied exactly from image 2, and no other print", or leave the box plain and print
  it by code (step 6).
- **In a hand, no face:** the same model, directly. "Cropped from the chest to the hips: no neck,
  no chin, no head." A specific outfit ("a zipped mustard yellow rubberised rain jacket, plain
  black trousers: plain, no print, no logos"). "Natural adult hands, five fingers each, holding
  the box by its short ends without covering the print." A sliver of chin often survives: crop
  it off afterwards.
- **A person with a face:** make them first with `higgsfield/soul-v2` (four takes, pick one), then
  place them with `google/nano-banana-3`. The `meta-static-ads` playbook has the craft.

## 4. Proof the print

Do this on every picture, before anything is built on it. It is what makes the set safe to show.

- **Crop and compare.** Cut each pack's print out of the picture at full size and set it beside
  the same area of the real pack shot. Read your print list down both, line by line.
- **Read the numbers twice.** In tests the words came back right and the numbers did not: "NET WT
  9.3 OZ/264 G" returned as 9.2 OZ, 364 G and 8.1 OZ in seven of twelve pictures, all of which
  looked perfect at a glance. Weights, counts, percentages and sizes are where it goes wrong.
- **Check the object.** Is the construction the real one? A flush lid came back as a lift-off lid
  with a skirt, and a shoe box as a mailer with a flap. Is print on a face that should be plain?
- **Small print you never had.** A sliver of a side panel may show a blur of lines, as it does in
  the real pack shot. Readable text that is not on the real pack fails.

**Fix wrong print with a fidelity pass,** an edit that touches only the print:

- Give the picture as image 1 and the clean pack shot as image 2. "Change only the printed label
  on the jar: redraw it exactly as the label in image 2, every word and number spelled exactly as
  in image 2, following the curve of the jar and the light of image 1. The words on the label
  are:" then the print list. "Keep everything else exactly the same:" then name the things.
- Use `openai/gpt-image-2.6/sunburst` when the pack is small in the frame or there are several packs: pass every pack shot and say which pack takes which image. It fixed every label it was given.
- For one large pack the same pass on `google/nano-banana-3` worked too, at about the same price.
- Proof again after the pass. Allow two tries, then make the pack larger in the frame.

**Fix a wrong object by generating again,** with the construction spelled out as what it is and
what it is not.

## 5. Move the checked pack into the other settings

Don't generate B and C from nothing: the angle, the size and the print all drift, and then three
things differ between versions. Edit the approved studio picture instead, with
`google/nano-banana-3`:

- "Edit image 1. Keep the jar exactly as it is: the same jar and lid, the same label with every
  word and number unchanged, the same size and position in the frame, the same camera angle. The
  words on the label stay exactly:" then the print list. "Change only the surroundings and the
  light."
- Then the place, with its named props and where they sit. Then the light: "Relight the jar to
  belong there: warm low sun from the right, a long soft shadow to the left on the boards, a dark
  contact shadow under the base. The jar is in the scene, not pasted on it."
- Keep print readable: "soft even light on the lid, no sunbeam or glare across the print". A
  bright patch across white print on kraft wiped out half a wordmark in one take.
- **Proof every one again.** A large pack kept its print through the move. Small packs (a jar in
  an open box, four in a group) did not, and needed the fidelity pass again.
- The in-hand view is the exception: generate it fresh for each setting, in clothes that suit the
  place.

## 6. Exact print on a flat face, by code

Use this when the design is new and people will judge the artwork itself, when you were given flat
artwork, or when a model has failed twice on a flat face. The print is then the real file.

- Generate the pack with that face blank: "the inside of the lid is plain unprinted kraft board,
  flat, evenly lit, facing the camera, with nothing in front of its upper half".
- **Run every model pass first.** A pass redraws the whole picture, your placed artwork included.
- Draw a numbered grid over the picture, 100 pixels a square, and read off the face's corners.
- Warp the artwork to those corners with a perspective transform, sized and placed as fractions of
  the face. Blend it by the kind of print: dark ink on board is a multiply, so the fibre and the
  shadows show through. An opaque label replaces the face and takes the photo's shading.
- Soften it by half a pixel. It should read as ink, not as a layer.
- Flat faces only. For a curved pack give the model the flat artwork as a reference, say which
  part faces the camera, and proof it harder.

## 7. Finish, lay out and show in place

- **Size.** A 2K take is 1817 x 2272 or 2048 x 2560. Crop to 4:5 from the centre, or from the top
  down to lose a chin, and resize to 1440 x 1800 with a Lanczos filter. Save as JPG at quality 92,
  colour subsampling off.
- **Names.** `acme_tea-tin_b-kitchen_3-range_1440x1800.jpg`, with `concept` added where it applies.
- **The overview.** One image: settings as rows, views as columns, labelled. A band on every
  concept picture says so. The line under the title says "Not print-ready packaging".
- **Real beside mockup.** One sheet: the brand's own pack shot next to the same view of the
  mockup, then both prints close up, then the print list you read. It is the proof that nothing
  was invented.
- **One mockup in place,** built in HTML and rendered by the browser, with the finished file
  itself as the picture so nothing is redrawn:
  - for an ad: a feed post on an iPhone 17 Pro drawn as plain shapes (a screen of 402 by 874
    points, the brand's own name, "Sponsored", a call to action), with no app logo. Use a picture
    of a real pack, and a caption made only of facts from the site.
  - for a pitch or a decision: a 16:9 slide with one view across the three settings, a title,
    and a footer that says the pictures are generated mockups.
  - Render with `chrome --headless=new --hide-scrollbars --force-device-scale-factor=3
    --window-size=W,H --screenshot=out.png page.html`, a fresh `--user-data-dir` each time and a
    time limit. Use a scale factor of 1 for the slide.

## 8. Check every picture

Look at each one at full size, then at 400 pixels wide.

- Every word and number on every pack matches the real pack. You read them, line by line.
- No invented print: no barcode, no ingredients or facts panel, no warning, no recycling or
  certification mark, no "made in" line, no award, no claim, unless it is on the real pack and
  copied from it.
- Only faces you had a reference for carry print. The rest are out of view or plain.
- The construction, proportions, material and colours are the real pack's, and it is the right
  size against the props and the hands around it.
- It sits in the scene: a contact shadow, light from the same side as everything else.
- Hands have five fingers and cover no print. No face.
- Nothing from another brand: no logo, no pack, no readable sign, no number plate.
- The settings differ in the setting only. The pack's angle and size match across a view.
- Every concept is marked. Every file measures 1440 x 1800.

Then have `google/gemini-4-argon` look at the three or four hardest pictures on one sheet, as a
shopper: what is the product, read out every word on the pack, and what looks pasted, floating or
wrongly built? Treat what it says as a lead. If the run fails, your reading in step 4 stands.

Fix what fails. Leave out a view rather than deliver a pack with a wrong word on it.

## 9. Deliver

- **The twelve pictures** as a folder and a zip. `asset_upload` takes pictures, not zips.
- **The overview, the real-beside-mockup sheet and the mockup in place,** uploaded with
  `asset_upload` so there are links to share.
- **A short table:** each file with its setting, its view, real or concept, and how its print was
  made: copied and proofed, fidelity pass, or placed by code.
- **What it cost,** from `spend_get` with the job's budget tag.
- **Say plainly:** these are mockups, not print-ready packaging. Say which faces were never shown
  because no reference existed, which sizes were estimated, which packs are concepts, and any
  flaw you know of.
- **Before any runs as an ad,** the brand confirms the pack shown is the one on sale today.
- Offer more: another product, other crops, or the winning setting as a finished ad with the
  `meta-static-ads` playbook.

## Watch out for

- A number that changed. It is the commonest fault, and the one that matters most on a pack.
- Regulated goods: supplements, food, cosmetics, alcohol, medicines, anything for children or
  pets. Their packs carry required wording. You copy what is there. You never write it, complete
  it or tidy it, and you never add a claim to the pack or to the scene.
- A real pack in a setting that makes a claim: a medal beside it, a doctor's desk, a "new" burst.
