# Getting Started

This guide walks you through setting up ScholarWatch on your Discord server.

## Prerequisites

- A Discord server where you have the **Manage Server** permission
- A [SerpApi](https://serpapi.com) account (free tier includes 100 searches/month)

## Setup

### 1. Invite the bot

Add ScholarWatch to your server using the invite link. The bot requires the following permissions:
- Send Messages
- Embed Links

### 2. Set your SerpApi key

Run `/watch apikey set` in any channel. A modal will appear where you can paste your SerpApi API key. This key is stored securely and used to query Google Scholar on your behalf.

You can check your remaining quota anytime with `/watch apikey usage`.

### 3. Add a watch channel

Pick a channel where you want to receive publication notifications:

```
/watch channel add #my-research
```

You can optionally give it a label to help organize multiple channels:

```
/watch channel add #my-research name:ecology
```

### 4. Add keywords

Navigate to your watch channel and run `/keywords`. An interactive panel will appear with your keyword list.

Click **➕ Add** to open a modal and type your keyword. Keywords support Google Scholar search syntax:

| Example | What it does |
|---|---|
| `machine learning` | Matches articles containing both words |
| `"deep reinforcement learning"` | Matches the exact phrase |
| `Formicidae OR Camponotus` | Matches articles containing either term |
| `"ant colony" OR Formicidae` | Combines exact phrase and OR |

Repeat to add as many keywords as you need. All keywords for a channel are combined into a single search query per check.

### 5. Enable the watch

```
/watch toggle
```

The bot will now check for new publications on its default schedule (daily at midnight UTC).

### 6. Verify it works

Force an immediate check to make sure everything is set up correctly:

```
/watch run
```

If new articles matching your keywords are found, they'll be posted in the watch channel.

## Next steps

- **Customize the schedule** — See [[Commands]] for `/watch schedule hour` and `/watch schedule cron`
- **Add more channels** — Use `/watch channel add` to monitor different topics in different channels
- **Check status** — Run `/watch status` to see your full configuration at a glance
