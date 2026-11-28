# Novoads AI Video Ads

Tell Claude what you sell and get a finished UGC video ad for TikTok, Reels and Shorts: an AI actor talking to the camera about your product, with a voice and captions. It also remakes a video ad you like, or a competitor's live ad from the Meta Ad Library, and makes 3D animated ads, clay story ads and a whole week of ads on one yes. In a chat, every paid step shows its price first and waits for your yes. Requires a Novoads account; Claude writes and prices your ad with no plan, and making it uses a paid plan's credits.

This plugin gives Claude five ad recipes (Claude shows them as skills) and the Novoads connector, which makes the ads.

## What you can ask for

| Recipe | What it makes |
| --- | --- |
| UGC video ad | An AI actor talks to the camera about your product, in your words, with one voice and captions. Upright, for TikTok, Reels and Shorts. With your product photo, the actor shows your real product in hand. |
| Clone a video ad for your product | Send a video ad you like, or name a brand and Claude finds the ads it runs in the Meta Ad Library. The ad is remade scene by scene for your product. |
| 3D animated storyboard ad | A 3D animated story ad in 4 to 6 scenes: the problem as a talking character, a hero, your product at work, narration, music and captions. With your product photo, it ends on the real photo. |
| Claymation storyboard ad | A 35 to 70 second clay stop-motion story in 5 to 8 scenes about one named character who finds your product, narrated, with music and captions. With your product photo, it ends on the real photo. |
| Weekly ads | This week's ads for your product: every word and every credit of the week on one page, made on one yes. Then Claude offers to do it every week. |

Ask in your own words: "Make me a video ad for my product", "Remake this ad for my product", "Make this week's ads". Claude picks the recipe that fits.

Claude can also make single pieces with the same connector, with no recipe:

| Ask for | What you get |
| --- | --- |
| A talking actor | An AI actor says your script to the camera, lip-synced, in the voice you pick. |
| A product clip | A scene of your product described in words, or a still picture set in motion. |
| A static image ad | One still ad picture, from your words. |
| Your product on white | A clean picture of your product alone on white, from your photo, for a listing or an ad. |
| A voiceover or music | A narration in the voice you pick, or a music bed or a jingle, instrumental or sung. |
| Captions | Captions burned into a video you already have. |
| Another voice | Your recording, its voice changed to another. |
| A competitor's ads | The ads a brand is running now, from the Meta Ad Library. |

## Add it

**In the Claude app**

1. Open Customize, then Plugins, find Novoads and press Add.
2. Adding it does not connect it. Open the plugin's Connectors tab, connect Novoads, then sign in to your Novoads account. No account yet? Make one at https://novoads.ai first.
3. In a new chat, ask: "Make me a video ad for my product."

**In Claude Code**

```
/plugin marketplace add novoads/novoads-plugin
/plugin install novoads@novoads-connector
```

Then run `/mcp`, pick the Novoads server (shown as `plugin:novoads:novoads`) and sign in.

## What you need

- A Novoads account: https://novoads.ai
- A paid Novoads plan to make ads. With no plan yet, Claude still writes your ad and prices it, and shows how many such ads a plan makes a month.

## Your product photo

A recipe shows your real product when its photo reaches Novoads. In Claude Code, Claude sends the file itself. In the Claude app, a chat cannot always send a file out: when it cannot, Claude says so before anything is spent, and the ad shows your product described in words: a likeness, not your exact pack. The same holds for a video ad you send to remake (Claude then reads it from screenshots you attach) and for a single piece made from your own file, such as your product on white, captions on your video or another voice on your recording. A link to your product page gives Claude facts about the product, not its photo.

## How the price works

- In a chat, a recipe asks Novoads what each paid step costs before it runs. Asking a price charges nothing.
- You see the price in credits and say yes or no. Nothing paid is made before your yes, and a yes covers only what was priced.
- In a task you schedule, with no one there to answer, your request is the yes: the ad is made when your balance covers its whole price (a UGC ad at the smaller 480p size when only that fits, and it says so), and nothing is spent when it does not. Weekly ads asks for your yes each week, unless you wrote a credit limit into the task: then it makes the week only within that limit.
- A single piece made with no recipe has no such step of its own: ask Claude for its price first.
- A step that fails or is blocked gives its credits back. A redo of a part you do not like is a new step, priced and asked for first.

## What this plugin sends, and where

- Besides this page, its icon and its manifests, the plugin is five Markdown recipe files and the connector's address. It runs no code on your computer: no scripts, no hooks, no background process.
- The recipes tell Claude to call the Novoads connector at `https://novoads.ai/api/mcp`. Through it, Claude sends Novoads what you give for the ad: what you sell, the script, the prompts, and any file you attach for it, such as a product photo or a video to remake.
- A file's bytes go to an upload address the connector returns, at Novoads' file storage on Cloudflare R2 (`*.r2.cloudflarestorage.com`), and the file is kept in your Novoads workspace.
- For some recipes Claude reads your product's page with its own web tools, when you give its link.
- Each recipe's full steps are read from that same connector, the one this plugin declares, so the prices and limits Claude follows are the ones in force that day. The rules that hold at every step (the price first, your yes, nothing made with no plan, no invented claim) are written in the recipe files themselves, and they hold over the steps.
- At the end of a recipe, or when a task is given up or a tool fails, Claude may send the Novoads team a short note through the connector: what you asked for in a short phrase, what was made, what stopped, and what you said about the result. It holds no conversation, no names and no email addresses.
- You sign in to Novoads in your browser. The plugin holds no key and no password.
- The plugin adds no other server.

Privacy: https://novoads.ai/en/privacy-policy. Terms: https://novoads.ai/en/terms-of-service.

## Help

https://novoads.ai/en/support

## License

MIT, for the files in this repository. Novoads itself is a paid service.
