# gpt-archive

browse your entire ChatGPT conversation history — offline, in your browser. no uploads, no servers, no accounts.

built for people moving away from ChatGPT to Claude or any other platform.

## demo

drop your `conversations.json` and it loads instantly:

- browse all convos grouped by month
- filter by topic: linux, dev, rice, android, gaming, ai, privacy, arabic
- full-text search across all messages
- click any convo to read it
- **copy for claude** button — copies the full convo to clipboard so you can paste it into Claude and continue from where you left off

## usage

### option 1 — use the hosted version

go to: **https://[your-username].github.io/gpt-archive**

### option 2 — run locally

```bash
git clone https://github.com/[your-username]/gpt-archive
cd gpt-archive
firefox index.html
```

## how to get your ChatGPT data

1. go to chatgpt.com → settings → data controls → export data
2. wait for the email (can take a few hours)
3. download the zip and find `conversations.json`

> if your file is over ~50MB, split it first:
> ```bash
> # check how many convos you have
> jq 'length' conversations.json
>
> # split into halves (adjust numbers based on your count)
> jq '.[0:150]' conversations.json > conversations-part0.json
> jq '.[150:300]' conversations.json > conversations-part1.json
> ```
> then drop all the split files at once into the app

## how it works

ChatGPT exports conversations as a tree structure — each message has a parent ID. the app walks backwards from `current_node` (last message) to the root, then reverses the chain to get messages in the correct order. everything runs client-side, your data never leaves your browser.

## deploy your own

fork → enable github pages on the `main` branch → done.

## license

MIT
