---
name: launch-meta-ads
description: "Put finished pictures and videos live as ads in a Facebook and Instagram ad account, from choosing where they go to a person switching them on. Everything is created paused, and a person approves anything that spends. Runs on the Hypesonic MCP."
license: MIT
compatibility: "Needs the Hypesonic MCP (https://www.hypesonic.com/mcp) and, for local typesetting and checks, a shell."
metadata:
  title: "Launch ads on Meta"
  tags: "meta, launch, ads-manager, campaign, media-buying, instagram"
  homepage: "https://www.hypesonic.com/playbooks/launch-meta-ads"
---
> This playbook runs on the Hypesonic MCP (`https://www.hypesonic.com/mcp`). If its tools (`run`, `run_wait`, `spend_get`) are not available to you, follow the `hypesonic` skill to connect it first, then come back here. Before any paid step, agree a spending cap with the person and quote the run with `estimate: true`.

# Launch ads on Meta

Use this when someone has ads ready (made here or uploaded) and wants them in their Meta ad account:
one ad or fifty.

You do the setting up. A person does the two things that are theirs: choosing which Page the ads
speak as, and switching the ads on. Nothing you create can spend: everything is created paused, and
turning it on waits for their approval on a page you send them.

## What you need

- A connected Meta ad account. `connection_list` shows what is connected; if nothing is, start
  one with `connection_start` and give the person the link.
- The ads themselves, as asset ids or links: pictures or videos.
- For each ad: the text above the picture, a headline, and the address a click goes to.

Ask only for what you can't find. The link and the copy usually come from the work that made the ads.

## 1. See what the ad account has

Run `meta/ads/options` with `campaigns: true`. It answers with:

- **Pages** the account can post as, each with its Instagram account. With one Page, use it. With
  several, ask the person which: never pick from the names.
- **Pixels.** A sales or leads campaign needs one to count conversions. With several, the first
  listed fired most recently and is usually the one in use; say which you chose.
- **Defaults** already saved on the account. If a Page is saved, you don't need to ask again.
- **Campaigns and ad sets** as they are now, with status and budget.

Once the person has chosen, save the Page and pixel with `connection_update { ad_account, page,
pixel }`. Later launches then need neither.

## 2. Decide where the ads go

There are three choices. Say which you are taking and why, in a line, before you create anything.

- **Into an ad set that exists.** The usual choice for new creative in a campaign that is already
  running: the ads share its audience and budget, and nothing new starts spending on its own. Pass
  `ad_set: { id }`. If sync is on, `meta/ads/report` shows which ad sets are doing well.
- **Into a copy of an ad set.** When the audience is right and the test should have its own budget
  and its own clean numbers. Pass `ad_set: { copy_of }`. The copy keeps the audience, budget and
  schedule and none of the ads.
- **Into a new campaign and ad set.** For a first launch, or something that is not like anything
  running. You give the objective, a daily budget, countries, and optionally an age range and
  gender. That is the whole audience: for interests or custom audiences, have the person build
  the ad set in Ads Manager and launch into it or a copy of it.

A budget is the person's decision. If they haven't given one, ask; don't choose a number for them.

## 3. Shape the ads

- **One ad, several shapes.** If the same ad exists as a square or 4:5 file and a tall 9:16 file,
  pass both as that ad's `media`. The tall one runs in Stories and Reels and the other in feeds,
  as one ad with one set of numbers. Don't launch them as two ads. Give each file its `ratio` when
  you know it (`{ file, ratio: "9:16" }`): the dry run can only catch two files of the same shape
  on one ad when it is told their shapes. Otherwise that ad fails in the real run instead.
- **Copy options.** Up to five primary texts or headlines on one ad let Meta rotate them. This
  works in a sales campaign. Under any other objective it needs an ad set made with
  `dynamic_creative: true`, which holds a single ad, so there it is usually better to launch each
  text as its own ad.
- **An ad has shapes or options, not both.**
- **Put what the ads share in `defaults`:** the link, the button, the tags added to the link
  (`utm_source=meta&utm_content={{ad.id}}` tells their analytics which ad a visit came from).
- **Name each ad so a person can read the test from the names:** what it shows and what is
  different about it, not a number.

## 4. Check, then create

1. Run `meta/ads/create` with `estimate: true`. That is a dry run: it checks the files, the copy
   and where the ads are going, has Meta check a new campaign's settings, and creates nothing. Fix
   what it lists and run it again until it is clean.
2. If the person wants to look it over or change it before anything exists, run it with
   `draft: true` and give them `edit_url`. They finish it on a page and create the ads themselves,
   and you are done here.
3. Otherwise run it for real, with an `idempotency_key`, and collect it with `run_wait`. Videos
   take Meta a few minutes each.

Read the result ad by ad. A launch that got part of the way still succeeds: the ads that were
created stay, and each of the others says where it stopped and gives Meta's reason. Fix those and
launch just them again into the same ad set (the result has its id). If nothing could be created,
a campaign and ad set made for the launch are removed again, so the account is left as it was.

## 5. Hand over

Give the person `review_url`. It shows every ad as it will look, with what was created and what
failed. Tell them in a sentence what is there: how many ads, in which campaign and ad set, at what
daily budget, and that all of it is paused.

## 6. Switch on, when they say

When the person says to go live, run `meta/ads/update` with the launch id and `status: "ACTIVE"`.
The run answers with `approval_url`: give them that link. The page lists what will be switched on
and what it can spend a day, and nothing changes until they approve. Then `run_wait` finishes with
how each ad stands.

- New ads go through Meta's review before they deliver, usually within a day. "In review" right
  after switching on is normal.
- Turning a launch on also switches on its ad set and campaign where they are paused, and with
  them any ads already switched on inside them. When the ads went into an existing ad set or
  campaign that is paused, say so before sending the link: other ads there may start spending too.
  To switch on only the new ads, run `meta/ads/update` with their ids in `ads` instead of the
  launch; they then deliver only once their ad set and campaign are on.
- Pausing needs no approval: `meta/ads/update` with `status: "PAUSED"` happens at once.
- Raising a daily budget needs approval the same way. Lowering one does not.

Never tell someone their ads are live because you asked for it. Say they are live when the result
says so.

## What goes wrong

- **"Isn't one this ad account can post as."** The Page has to be one the sign-in has an
  advertising role on. `meta/ads/options` lists the ones that work.
- **The sign-in needs connecting again.** Send a new link with `connection_start`. If it was
  connected before ads could be created here, the person has to leave every permission ticked.
- **Meta refuses an ad's text or picture.** Its reason comes back on that ad. Change what it names
  and launch that ad again; don't reword and retry blindly more than once.
- **A budget below Meta's minimum.** The dry run says what the minimum is for that account.
- **An ad set for people in the European Union** needs a payer and beneficiary that can't be set
  here yet. Have the person make that ad set in Ads Manager and launch into it.
