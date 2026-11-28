# Novoads Ad Research and Scripts

See what ads your competitors run and get your own written. Claude finds a brand's live ads in the Meta Ad Library, ranked by how many versions run, breaks one down into hook, beats and script, writes yours, and plans a week of ads, every word and credit on one page. Novoads then makes the ads you approve as AI video. In a chat, each paid step here shows its price first and waits for your yes. Requires a Novoads account. Writing and pricing need no plan; paid steps use a plan's credits.

This plugin gives Claude four skills for the work that comes before an ad is made, and the Novoads connector, whose tools they use.

## What you can ask for

| Skill | What you get |
| --- | --- |
| Competitor ad research | Name a brand: its live ads from the Meta Ad Library, ranked by how many versions the advertiser runs, each with its text, since when it runs, where it runs and its link. Then what those ads have in common. |
| Ad breakdown | Send an ad: its hook and where it ends, its beats, the text on screen, who is cast, and the spoken words with their timings. Then what you can borrow and what to leave. |
| Ad script | Say what you sell: five hooks from different angles and a full script, scene by scene, in your language, with every claim taken from you. |
| Weekly ad plan | This week's ads for your product on one page: every word of every ad and every credit of the week, with new ideas, not those of recent weeks. |

Ask in your own words: "What ads is this brand running?", "Why does this ad work?", "Write me an ad script for my product", "Plan this week's ads". Claude picks the skill that fits.

## Making the ad

A script or a plan you like can become the ad itself. That is the Novoads connector's own work, not a skill of this plugin: on your ask, its tools make the ad with AI on Novoads' servers (the scenes as video, a presenter, a voice-over, music and captions) and put it together into one finished video, following Novoads' own ad recipes. More about the connector: https://novoads.ai/en/mcp

## Add it

**In the Claude app**

1. Open Customize, then Plugins, find Novoads and press Add.
2. Adding it does not connect it. Open the plugin's Connectors tab, connect Novoads, then sign in to your Novoads account. No account yet? Make one at https://novoads.ai first.
3. In a new chat, ask: "Write me an ad script for my product."

**In Claude Code**

```
/plugin marketplace add novoads/novoads-plugin
/plugin install novoads@novoads-connector
```

Then run `/mcp`, pick the Novoads server (shown as `plugin:novoads:novoads`) and sign in.

## What you need

- A Novoads account: https://novoads.ai
- A paid Novoads plan for the steps that spend credits: a look-up of a brand's ads, a reading of an ad file, and making an ad. With no plan yet, Claude still reads an ad from screenshots, writes your hooks and your script, and plans and prices your week.

## An ad file or a photo from a chat

A breakdown reads an ad file once it is stored at Novoads. In Claude Code, Claude sends the file itself. In the Claude app, a chat cannot always send a file out: when it cannot, Claude says so before anything is spent and reads the ad from screenshots you attach, which costs nothing and gives estimated timings. The same holds for your product photo when you ask for an ad to be made: when it cannot be sent, the ad shows your product described in words, a likeness, not your exact pack. A link to your product page gives Claude facts about the product, not its photo.

## How the price works

- In a chat, a skill asks Novoads what each paid step costs before it runs. Asking a price charges nothing.
- You see the price in credits and say yes or no. Nothing paid runs before your yes, and a yes covers only what was priced.
- A look-up of a brand's ads costs the same whether it finds many ads or none.
- In a task you schedule, with no one there to answer, a skill's look-up or reading runs only when your task asks for it by name and your balance covers its price. Nothing is spent when it does not.
- Making an ad follows the connector's own recipes, which price every paid step before it runs and, in a chat, wait for your yes. In a scheduled task a recipe takes your request as the yes when your balance covers the whole price, and the week's recipe asks for your yes each week, unless you wrote a credit limit into the task.
- A single piece made with no recipe has no such step of its own: ask Claude for its price first.
- A making step that fails or is blocked gives its credits back. A redo of a part you do not like is a new step, priced and asked for first.

## What this plugin sends, and where

- Besides this page, its icon and its manifests, the plugin is four Markdown skill files and the connector's address. It runs no code on your computer: no scripts, no hooks, no background process.
- The skills tell Claude to call the Novoads connector at `https://novoads.ai/api/mcp`. Through it, Claude sends Novoads what you give for the work: a brand to look up, an ad file you attach, what you sell, and the words to be priced or made.
- A look-up of a brand's ads is run by Novoads, through a data provider it uses, against Meta's public Ad Library. What is searched is the brand's name or its domain.
- A file's bytes go to an upload address the connector returns, at Novoads' file storage on Cloudflare R2 (`*.r2.cloudflarestorage.com`), and the file is kept in your Novoads workspace.
- Claude may read your product's page with its own web tools, when you give its link.
- The script and week-plan skills read Novoads' ad recipes from that same connector, the one this plugin declares, so the limits and prices Claude follows are the ones in force that day. The rules that hold at every step (the price first, your yes, nothing paid with no plan, no invented claim, another brand's ad read and never used) are written in the skill files themselves.
- At the end of a recipe, or when a task is given up or a tool fails, Claude may send the Novoads team a short note through the connector: what you asked for in a short phrase, what was made or done, what stopped, and what you said about the result. It holds no conversation, no names and no email addresses.
- You sign in to Novoads in your browser. The plugin holds no key and no password.
- The plugin adds no other server.

Privacy: https://novoads.ai/en/privacy-policy. Terms: https://novoads.ai/en/terms-of-service.

## Help

https://novoads.ai/en/support

## License

MIT, for the files in this repository. Novoads itself is a paid service.
