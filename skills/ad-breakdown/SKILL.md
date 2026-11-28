---
name: ad-breakdown
description: "Breaks one video or image ad down into its parts: the hook and where it ends, the beats, the text on screen, the casting, the offer, and the spoken words with their timings, then what to borrow and what to leave. Use when the person shares an ad (a file, screenshots, or one found in a competitor look-up) and asks why it works, how it is built, or for its script. For finding a brand's ads use competitor-ad-research."
---

# Ad breakdown

Read one ad into its parts, so the person sees how it is built and what they could borrow for their own. The result is a written breakdown, not an ad.

## Steps

1. **The ad.** A video or an image: a file the person attaches, or an ad a competitor look-up returned. When it is not clear what they want from it (why it works, its script, its structure for an ad of their own), ask in one line.
2. **Store it, when this chat can.** The connector reads stored files only. Call `upload_asset` with the file's type and its exact size in bytes, then send the bytes to the address it returns, with the headers it returns copied exactly. Store an ad from a look-up at once: its media link stops working within minutes or hours. If this chat cannot send bytes that way, say so in one line and go to step 5.
3. **Price it.** `estimate_cost` with kind `analysis`, and for a video with speech also kind `transcript` with the ad's `assetId`. Show the sum and the balance, and wait for the yes.
4. **Read it.** After the yes, `analyze_ad` with the `assetId` and a short `question` that says what the person wants. It reads a video's opening unless told otherwise, and that is where it reads the hook best: raise `maxSeconds` to the ceiling its description gives only when they want the offer, the ending or the whole structure (the fee is the same). `transcribe_video` with the same `assetId` gives the spoken words with their timings; a video with no speech is refused and not charged.
5. **No stored file, or no plan:** read the ad from screenshots the person attaches, one a scene, and its words as they type them or as you read them off the screenshots. That reading costs nothing. Say that its timings are estimates.
6. **The breakdown,** in this order: what the ad is, in one line; the hook word for word, where it ends and what marks that point; the beats in a table (seconds, what is seen, what is said, the text on screen); who is cast and how they come across; the offer and what the viewer is asked to do; then three to five lines on why it works. When the reading returns no hook, say the opening has no clear end, and do not guess one.
7. **What to borrow, what to leave.** The order of the beats, the kind of hook, the pace and the layout can be borrowed. The creator, the footage, the voice, the brand's name and its claims cannot.
8. **Next.** Offer hooks and a script for their own product on that structure (the ad script skill).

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
