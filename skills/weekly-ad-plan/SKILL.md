---
name: weekly-ad-plan
description: "Plans this week's ads for the person's product: which ads, every word of each and what the week costs in credits, on one page, with new ideas, not those of recent weeks. Use when the person asks for this week's ads, what to run this week, a plan or calendar of ads, or ads every week, or when a scheduled task asks for the week. It ends at the page: making the week needs the person's yes to its total, or a weekly credit limit written into a scheduled task's request."
---

# Weekly ad plan

Plan this week's ads for the person's product: which ads, every word of each, and what the week costs in credits, on one page. The result is that page, not the ads, unless a scheduled task's request holds a weekly credit limit: then the week's recipe can go on to make them (step 5).

## Steps

1. **Read the week's recipe.** `get_ad_skill` with `skill: "weekly-ads"`. It spends nothing. Its steps are how the week is planned: what the person already made this week and before, so recent ideas are not repeated; how many ads; which recipe each ad follows; every ad's words; and the week's price.
2. **Follow those steps up to the week's page.** Reading what was made (`list_generations`), reading the other recipes (`list_ad_skills`, `get_ad_skill`) and pricing (`estimate_cost`) spend nothing. Nothing paid runs before the page.
3. **The page,** as the recipe's own page step sets it out: every ad of the week with its words, the recipe it follows and its price in credits, then the week's total and the balance.
4. **With no paid plan** the page is still written and priced, as the recipe's steps say for that case.
5. **Stop at the page,** unless a scheduled task's request holds a weekly credit limit ("go ahead without asking, up to N credits a week"). The person can change an ad, drop one or ask for another angle, and each change is priced again. Making the week is the recipe's next step: it needs their yes to the page's total, or that written limit, which the recipe checks against this week's spend and the balance before anything is made.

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
