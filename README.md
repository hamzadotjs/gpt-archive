# gpt-archive

> Browse your entire ChatGPT conversation history — offline, in your browser.

No uploads. No servers. No accounts. Your data never leaves your machine.

---

## What it does

ChatGPT lets you export your data, but the resulting file is massive and unreadable. gpt-archive turns that raw JSON into a searchable, browsable archive — locally, with zero setup.

- **Browse** all conversations grouped by month
- **Filter** by topic — linux, dev, rice, android, gaming, ai, privacy, arabic
- **Search** across all messages and titles in real time
- **Read** any conversation in a clean chat UI
- **Copy for Claude** — one click copies the full conversation to your clipboard so you can paste it into Claude and pick up right where you left off

---

## Usage

### Hosted

**hamzadotjs.github.io/gpt-archive**

### Local

```bash
git clone https://github.com/your-username/gpt-archive
cd gpt-archive
firefox index.html
```

---

## Getting your ChatGPT data

1. Go to **chatgpt.com → Settings → Data Controls → Export Data**
2. Wait for the email (can take a few hours)
3. Download the zip and find `conversations.json`
4. Drop it into the app

> **Large files:** If your export is over 50MB, split it first:
> ```bash
> jq 'length' conversations.json          # check how many convos you have
> jq '.[0:150]' conversations.json > part0.json
> jq '.[150:300]' conversations.json > part1.json
> ```
> Then drop all parts into the app at once — it merges them automatically.

---

## How it works

ChatGPT exports conversations as a linked tree — each message node contains a parent ID. gpt-archive walks backwards from the `current_node` (the last message) to the root, reverses the chain, and renders the conversation in the correct order. All processing happens client-side in JavaScript.

---

## Deploy your own

Fork the repo → Settings → Pages → deploy from `main` branch. Done.

---

## License

Gnu v3.0
