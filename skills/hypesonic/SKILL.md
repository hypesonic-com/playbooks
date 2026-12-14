---
name: hypesonic
description: "Start here for Hypesonic. Use when someone wants ads or creative made with Hypesonic (TV spots, Meta, TikTok, LinkedIn, YouTube, billboards, banners, product photos and more), asks which Hypesonic playbook to use, or when a Hypesonic playbook's tools (run, run_wait, playbook_get, spend_get) are not available yet. Connects the Hypesonic MCP, then picks the playbook."
license: MIT
metadata:
  homepage: "https://www.hypesonic.com/playbooks"
---

# Hypesonic: connect, then pick a playbook

Hypesonic runs the latest image, video, voice and music models through one MCP server, priced in
dollars, and holds the playbooks in this repo. Every playbook needs that server. Do two things.

## 1. Make sure Hypesonic is connected

Look for Hypesonic tools among the tools you can call: `playbook_get`, `endpoint_search`, `run`,
`run_wait`, `spend_get` (often prefixed, for example `mcp__hypesonic__run`). If they are there, call
`account_get` to confirm, and go to step 2.

If they are not there, stop and help the person connect. It takes about a minute and they sign in
with Google or email (OAuth; there is no key to paste). Give them the steps for the agent you are:

- **Claude Code:** run `claude mcp add --transport http hypesonic https://www.hypesonic.com/mcp` in a terminal, then `/mcp`
  in Claude Code, pick `hypesonic` and sign in. (If they installed this repo as a Claude Code
  plugin, the server is already added: only `/mcp` and the sign-in are left.) Guide:
  https://www.hypesonic.com/agents/claude-code
- **Codex:** `codex mcp add hypesonic --url https://www.hypesonic.com/mcp`, which opens the browser to sign in
  (`codex mcp login hypesonic` if they closed it).
- **Cursor:** add `"hypesonic": { "url": "https://www.hypesonic.com/mcp" }` under `mcpServers` in `~/.cursor/mcp.json`,
  then sign in from Cursor's MCP settings.
- **Claude (claude.ai or the desktop app):** Customize, Connectors, Add custom connector, paste
  `https://www.hypesonic.com/mcp`. Guide: https://www.hypesonic.com/agents/claude
- **ChatGPT:** add a custom connector (an app) with the URL `https://www.hypesonic.com/mcp`. Guide: https://www.hypesonic.com/agents/chatgpt
- **Anything else that speaks MCP:** add a remote (streamable HTTP) server at `https://www.hypesonic.com/mcp` with OAuth.

Most agents only load a new server in a new session, so tell them to start a new chat once it is
connected and ask again.

**Credit.** Runs are paid in dollars from the workspace balance, and every run can be quoted first.
A new workspace gets $5 of free credit when an admin adds a card at https://www.hypesonic.com/top-up. If a run is refused
for want of credit, send them there; never ask for card details in chat.

## 2. Pick the playbook

Match what they want to one playbook below, say which one you picked in a sentence, and follow it:
read its SKILL.md if it is installed beside this one, otherwise fetch it with `playbook_get`. If two
fit, ask which. If none fits, say so and offer the closest; do not improvise a new one.

Before anything paid: agree a spending cap, quote with `estimate: true`, and pass
`playbook: "<slug>"` on every `run` call.

**Social ads**

- `instagram-carousel-ads`: A swipeable carousel cut from one wide canvas, with three openers to test.
- `linkedin-image-ads`: Three sponsored image ads for B2B, each built on one sourced proof point.
- `linkedin-pdf-ads`: A swipeable PDF guide built from your own articles, with three covers.
- `meme-ads`: Five funny feed ads in five meme formats, with pictures made new.
- `meta-static-ads`: Agency-level image ads for Facebook and Instagram, one or fifty.
- `pinterest-ads`: Three Pins built to be saved, written around real Pinterest searches.
- `stories-ads`: Three full-screen Story ads with the type inside Meta's safe zones.
- `testimonial-ads`: Real customer reviews turned into image ads, quoted word for word.
- `tiktok-slideshow-ads`: A photo-mode slideshow that reads like a creator's post, in three hooks.
- `x-ads`: Three promoted posts with text that reads like a person wrote it.

**Video and TV**

- `ctv-ads`: A ready-to-run streaming TV commercial with a cast, voices and a broadcast mix.
- `linkedin-video-ads`: A captioned B2B video ad that works with the sound off.
- `meta-video-ads`: Finished vertical video ads for Reels, Stories and feed.
- `snapchat-ads`: A 6 to 9 second full-screen Snap ad, built for sound on.
- `tiktok-video-ads`: A creator-style TikTok ad that looks filmed on a phone.
- `youtube-pre-roll-ads`: A 15-second pre-roll built around the skip button, plus a 6-second bumper.
- `youtube-shorts-ads`: A vertical Shorts ad with voice, captions and an end card.

**Out of home and print**

- `billboard-ads`: One idea in seven words or fewer, as a print-ready bulletin and a roadside mockup.
- `bus-shelter-ads`: A print-ready shelter panel with an offer and a QR code that scans.
- `campus-posters`: An 11x17 campus poster with your student offer, a QR code and tear-off tabs.
- `digital-screen-ads`: Stills and an 8-second loop for roadside, mall, station and airport screens.
- `direct-mail-postcards`: A postcard laid out to US Postal Service rules, with three fronts to test.
- `flyers-and-posters`: A print-ready flyer or poster for an offer or an event.
- `menu-boards`: A digital menu screen and a printed menu, every item and price copied exactly.
- `shop-window-posters`: A storefront poster readable from across the street, print-ready.

**Campaigns and testing**

- `audience-by-angle-grids`: A 3 by 3 test grid: three audiences, three angles, nine ads.
- `borrow-from-another-niche`: Winning ad styles from other industries, adapted to yours.
- `competitor-ad-remakes`: A competitor's longest-running ads, remade for your brand.
- `every-placement`: One approved ad recomposed for every placement and channel.
- `holiday-sprints`: Six ads for one holiday or sale, with a calendar worked back from the date.
- `hook-pack`: One video ad with ten different openings, to find the one that stops the scroll.
- `iterate-your-winner`: Five variants of your best ad that each change exactly one thing.
- `product-launch-kits`: Teaser, launch day, proof and last chance ads in one look, with a calendar.
- `retargeting-sets`: Different ads for visitors, cart abandoners and past buyers.
- `spec-ads-for-a-pitch`: Three spec ads and a one-page pitch sheet to win a new client.
- `webinar-promo-sets`: Every promo graphic for a webinar or event, in one design.

**Display, search and web**

- `display-banner-ads`: One idea recomposed for every standard banner size, each under 150 KB.
- `email-headers`: An email header in three versions, with alt text and a dark mode check.
- `landing-page-headers`: The top of a landing page that matches the ad people clicked.
- `performance-max-sets`: The full Performance Max asset set, inside Google's character limits.

**Product and store**

- `app-store-screenshots`: Six framed App Store screenshots built on your app's real screens.
- `packaging-mockups`: Your real packaging as a 3D object, in three settings.
- `product-photos`: A six-shot styled photo shoot of your real product, label kept exact.

**More playbooks**


**More**

- `launch-meta-ads`: Put finished pictures and videos live as ads in a Facebook and Instagram ad account, from choosing where they go to a person switching them on. Everything is created paused, and a person approves anything that spends.
