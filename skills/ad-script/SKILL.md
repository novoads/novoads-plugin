---
name: ad-script
description: "Writes five hooks from different angles and a full scene-by-scene script for an ad of the person's product, in their language, to the limits of the Novoads recipe it would be made with. Use when the person asks for ad copy, hooks, a UGC or voice-over script, or to write them an ad, with or without a competitor's ad to learn from. It ends at the words; the price and the making come after, on the person's ask."
---

# Ad script

Write hooks and a full script for an ad of the person's product. The result is words on the page, not an ad.

## Steps

1. **The brief.** What they sell, who buys it, the one result that buyer wants, the proof or the offer the ad may name, where it will run, and the language it speaks (the one they write in, unless they name another). Take what this chat already holds, a product page they link included, and ask only for what is missing, in one message.
2. **The shape it would be made in.** `list_ad_skills` lists the ad recipes Novoads offers, each with when to use it. Pick the one that fits what they asked and read its steps with `get_ad_skill`: they set how long a script can be, how it splits into scenes and how many words a scene holds. Both calls spend nothing. Write to those limits. With no connector in this chat, write a script of about 30 seconds and say its limits were not checked.
3. **Five hooks.** Five opening lines from five different angles (the problem; the result the buyer wants, said as a wish unless the person gave it as a fact; a proof; a doubt answered; a surprise), each named by its angle and short enough to say in about three seconds. Where a competitor read or a breakdown is in this chat, say which hook borrows which pattern from it.
4. **The script.** For the hook they pick, or your own pick when they ask you to choose: the full script scene by scene, with what is seen and what is said in each, and what the viewer is asked to do at the end.
5. **Check it against the brief.** Every claim, number, price and offer in the script is one the person gave. Mark any line that needs a fact from them, and leave out what you cannot source.
6. **The price, when they ask.** What the ad would cost to make is the recipe's to say: its own steps price the whole ad with `estimate_cost`, which charges nothing, before anything is made. Follow them from their start, with this script, when the person asks for the price or for the ad itself.
7. **Next.** They can change the words, ask for more hooks or another angle, or ask for the price.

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
