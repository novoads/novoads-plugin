---
name: competitor-ad-research
description: "Finds the ads a brand or competitor is running now in Meta's public Ad Library and reads what they have in common: the openings and offers that repeat, the kinds of ad, since when each runs and how many versions the advertiser runs. Use when the person names a brand, a competitor or a category and asks what ads it runs, wants examples of ads in their market, or wants ideas from real ads before writing their own. For one ad read in depth use ad-breakdown; for writing the ad use ad-script."
---

# Competitor ad research

Find the ads a brand is running now, in Meta's public Ad Library, and tell the person what those ads have in common. The result is a written read with links, not an ad.

## Steps

1. **Who to look up.** The brands the person names, each by its name or its domain. When they name a category and no brand, propose three brands of that category and let them pick or change them. One look-up reads one kind of ad: ask whether they want video ads or image ads when they have not said (`mediaType` has no default; `all` reads both in one look-up). A country is optional: a two-letter code, or `ALL`.
2. **Price it.** `estimate_cost` with kind `competitor-ads`: one charge a look-up, the same whether it returns many ads or none. Show the total for the brands asked and the balance, say that a brand with no live ads is charged too, and wait for the yes.
3. **Look up.** After the yes, `find_competitor_ads` once a brand, with `query`, `mediaType` and, when given, `country`. The ads come back ranked by how many near-identical versions the advertiser is running, each with the page it runs from, its text, the day it started, the platforms it runs on, a lasting Ad Library link (`adLibraryUrl`) and media links that stop working within minutes or hours.
4. **Who is advertising.** The look-up is a keyword search: resellers, affiliates and other pages that run the brand's ads come back beside the brand's own page. Name the page of each ad, and keep the brand's own ads apart from the rest.
5. **The read.** Show the top ads in a table: the page, the first line of its text, video or image, since when it runs, how many versions, and its Ad Library link. Then, in a few lines each: the openings that repeat, the kinds of ad, the offers and what each asks the viewer to do, and which ads the advertiser seems to bet on (many versions, a long run).
6. **Say what the library does not show:** spend, views, clicks and sales. Many versions and a long run are signs that an ad is kept running, never a result.
7. **Nothing found** is an answer, and it was charged. It also comes back when the brand's only matching ads have no file to hand over (carousels, dynamic ads). Say both, and offer another spelling, the brand's domain or another country, priced again.
8. **Next.** Offer one step: a breakdown of the ad they pick (the ad breakdown skill), or hooks and a script for their own product from what the read showed (the ad script skill).

## What holds at every step

- **The connector first.** This skill works through the Novoads connector this plugin declares in its `.mcp.json` (`https://novoads.ai/api/mcp`). Check that its tools are in this chat (`estimate_cost` among them). If they are not, the connector is not connected yet: tell the person, in one line, to connect Novoads and sign in with their Novoads account (in the Claude app: this plugin's page, the Connectors tab; in Claude Code: `/mcp`). Until they have, do only what needs no tool, and say what you left out. Never give ads you remember as a brand's live ads, and never quote a price from memory.
- **The price comes first.** A look-up of a brand's ads and a reading of an ad spend credits. Before each, call `estimate_cost` with the kind this skill names (it charges nothing; say so in those words), show the credits and the balance, and wait for the person's yes in the chat.
- **A yes covers what was priced and asked, nothing more.** A second look-up or a second reading is a new paid step, priced first.
- **With no paid plan, nothing paid runs.** When a price answer says the workspace has no live plan (`livePlan: false`), no paid step runs, whatever the balance. Do what costs nothing (reading screenshots, writing, pricing), say which step a plan would add, and give the link the price answer returns for choosing one (`plansUrl`).
- **In a scheduled task, with no one to answer,** a paid step of this skill runs only when the task's own request names that step and the balance covers its price. Otherwise price it, spend nothing and say so.
- **Credits only,** as the balance shows them. Price answers also give centi-credits: never show those.
- **Claims come from the person,** or from the product page or listing they give. Never invent a claim, a number, a price, an offer or a result for their product, and leave out one you cannot source.
- **Another brand's ad is read, never used.** Its structure can teach. Its footage, its creator or any real person's likeness, its voice, its brand names and its claims never go into the person's ad.
- **Never pretend a file went up.** When this chat cannot send a file's bytes to the address `upload_asset` returns, say so in one line and work from screenshots.
- To the person, plain words. Tool names stay in your instructions. What charges nothing is said as "charges nothing" or "costs nothing", never with a one-word synonym.

## When the person wants the ad made

This skill ends at words on the page, unless a step above names a case that goes on to the making. Making an ad is the Novoads connector's own work, done with its own recipes: `list_ad_skills` lists them and `get_ad_skill` returns one recipe's steps. Each recipe prices every paid step first and, in a chat, waits for the person's yes. Start one only when the person asks for the ad itself, and read its steps, whole, before anything else.

## What goes to Novoads

What the person gives for this work (a brand to look up, an ad file they attach, what they sell, the words to be priced) goes to Novoads through that connector, under the account they signed in with. Novoads runs a brand look-up against Meta's public Ad Library. A file's bytes go to the upload address the connector returns, at Novoads' file storage on Cloudflare R2. When a task is given up or a tool fails, you may send the Novoads team a short note with `send_feedback`: what the person asked for in a short phrase, what was made or done, what stopped, and what the person said about the result. It holds no conversation, no names and no email addresses. This plugin runs no code of its own: besides its listing page and icon, it holds these skill files and the connector's address.
