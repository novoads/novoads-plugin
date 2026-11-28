---
name: claymation-ad
description: "A 35 to 70 second hand-sculpted stop-motion clay ad, a named character's small life story in five to eight scenes, narrated, with music and captions. The person asks for a clay, stop-motion or plasticine ad, or shows a clay ad and wants theirs. Pick it over pixar-ad when the pain is a season of someone's life rather than a moment, over the clone recipe, where listed, when the found ad is clay, and over one generate_video for a narrated story."
---

# Claymation storyboard ad

A 35 to 70 second hand-sculpted stop-motion clay ad, a named character's small life story in five to eight scenes, narrated, with music and captions.

This file is the short form of a Novoads ad recipe. Its full steps come from the Novoads connector this plugin declares in its `.mcp.json` (`https://novoads.ai/api/mcp`), the same server that makes the ad, so the prices and limits they name are the ones in force when you read them.

## How to run it

1. Check that the Novoads connector's tools are in this chat (`get_ad_skill` and `estimate_cost` among them). If they are not, the connector is not connected yet. Tell the person, in one line, to connect Novoads and sign in with their Novoads account (in the Claude app: this plugin's page, the Connectors tab; in Claude Code: `/mcp`), and stop until they have. Never make the ad from memory or from this file alone.
2. Call `get_ad_skill` with `skill: "claymation-ad"`. Read the steps it returns, whole, before you write or make anything.
3. Follow those steps in this chat, in their order, for what the person asked; where a step and the rules below differ, the rules below hold. Where the steps name a second part (`part: "craft"`), read it when they say so.

## What holds at every step

- **The price comes first.** Every paid step is priced before it runs, with `estimate_cost` or the quote the steps name, and a price check charges nothing. In a chat, the person sees the price in credits and says yes before anything paid is made.
- **A yes covers what was priced and asked, nothing more.**
- **With no paid plan, nothing is made.** When a price answer says the workspace has no live plan (`livePlan: false`), no paid step runs. The steps say what to show the person instead.
- **In a scheduled task, with no one to answer,** the steps say when the request itself counts as the yes, and when the run stops and spends nothing. Follow them as written, and never widen them.
- **Claims come from the person**, or from the product page or listing they give. Never invent a claim, a number, a price, an offer or a result for their product, and leave out one you cannot source.
- **Never pretend a file went up.** When this chat cannot send the person's photo or video to the address `upload_asset` returns, say so in one line, as the steps say.

## What goes to Novoads

What the person gives for the ad (what they sell, the script, a product photo or a video they attach) goes to Novoads through that connector, under the account they signed in with; a file's bytes go to the upload address the connector returns, at Novoads' file storage on Cloudflare R2. At the end, or when a task is given up or a tool fails, the steps may send the Novoads team a short note: what the person asked for in a short phrase, what was made, what stopped, and what the person said. This plugin runs no code of its own: besides its listing page and icon, it holds these recipe files and the connector's address.
