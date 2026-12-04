# Getting Started

This guide walks you through setting up ScholarWatcher on your Discord server.

## Prerequisites

- A Discord server where you have the **Manage Server** permission
- For Google Scholar: a [SerpApi](https://serpapi.com) account (a free plan is available). AntCat needs no account.

## 1. Invite the bot

Add ScholarWatcher to your server with the invite link. In the channels where it posts, it needs to **view the channel**, **send messages** and **embed links**.

When it joins, the bot posts a short welcome message. The watch is **enabled by default**, with a daily check at **04:00 UTC**.

## 2. Add a watch channel

Pick the channel where notifications should be posted:

```
/watch channel add channel:#research
```

You can give it a label to tell channels apart (`name:ecology`). Add as many watch channels as you like: each one has its own keywords and sources.

## 3. Choose the sources

New channels use **Google Scholar** (`serpapi`). Toggle a source for a channel with:

```
/watch sources source:antcat channel:#ants
```

Without the `channel` option, the command applies to the current channel. A channel keeps at least one source.

| Source | What it posts | Needs |
|---|---|---|
| `serpapi` | New Google Scholar articles matching the channel's keywords | A SerpApi key and keywords |
| `antcat` | Every new reference added to AntCat (no keywords) | Nothing |

Enable AntCat only on the channels that should receive ant references: each new reference is posted once per server.

## 4. Set your SerpApi key (Google Scholar only)

Run `/watch apikey set` and paste your key in the form. The bot checks it with SerpApi, then stores it encrypted. Check your remaining searches at any time with `/watch apikey usage`.

## 5. Add keywords (Google Scholar only)

In the watch channel, run `/keywords` (or `/keywords channel:#research` from anywhere). A panel lists the channel's keywords:

- **➕ Add** opens a form to type a keyword (2 to 200 characters);
- **➖ Remove** asks for the number of the keyword in the list;
- **◀ / ▶** browse pages of 25 keywords.

Keywords use Google Scholar search syntax:

| Example | Matches |
|---|---|
| `machine learning` | Articles containing both words |
| `"deep reinforcement learning"` | The exact phrase |
| `Formicidae OR Camponotus` | Either term |
| `"ant colony" OR Formicidae` | A phrase or a term |

All keywords of a channel are combined with `OR` into **one** Google Scholar search per check.

## 6. Check that it works

```
/watch status
/watch run
```

`/watch status` shows the configuration. `/watch run` starts a check right away: new articles are posted in the watch channels.

## Next steps

- **Change the schedule**: `/watch schedule hour` or `/watch schedule cron`, see [[Commands]]
- **Switch to French**: `/watch language lang:Français`
- **Pause the watch**: `/watch toggle`
