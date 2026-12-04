# Commands

`/watch` and `/keywords` require the **Manage Server** permission. `/help` is available to everyone. All replies are only visible to you.

## `/help`

Shows the main commands and useful links.

## `/watch`: configure the watch

### Watch channels

| Command | Description |
|---|---|
| `/watch channel add <channel> [name]` | Add a watch channel, optionally with a label (e.g. `name:ecology`) |
| `/watch channel remove <channel>` | Remove a watch channel, with its keywords and sources |
| `/watch channel list` | List watch channels with their keyword count and sources |

### Sources

| Command | Description |
|---|---|
| `/watch sources <source> [channel]` | Toggle a source for a watch channel (the current channel by default). A channel keeps at least one source |

Available sources: `serpapi` (Google Scholar, keyword-based) and `antcat` (new AntCat references, no keywords).

### Schedule

All times are in **UTC**. The default schedule is every day at 04:00.

| Command | Description |
|---|---|
| `/watch schedule hour <0-23>` | Check once a day at this hour (e.g. `hour:8` for 08:00 UTC) |
| `/watch schedule cron <expression>` | Custom schedule with a cron expression (e.g. `0 */6 * * *` every 6 hours, `0 8 * * 1` every Monday at 08:00) |

Cron expressions have 5 fields (minute, hour, day of month, month, day of week), or 6 with leading seconds.

### SerpApi key

| Command | Description |
|---|---|
| `/watch apikey set` | Open a form to set your SerpApi key. The key is checked, then stored encrypted |
| `/watch apikey usage` | Show your SerpApi plan and remaining searches |

### Other settings

| Command | Description |
|---|---|
| `/watch language <English\|Français>` | Language of the bot's messages on this server |
| `/watch toggle` | Pause or resume the watch (enabled by default) |
| `/watch status` | Show channels (with keywords and sources), schedule, language, state and whether a SerpApi key is set |
| `/watch run` | Run a check right away |

## `/keywords`: manage the keywords of a channel

```
/keywords [channel]
```

Opens the keyword manager of a watch channel (the current channel by default):

- **➕ Add**: type a new keyword (2 to 200 characters)
- **➖ Remove**: enter the number of the keyword in the list
- **◀ / ▶**: browse pages of 25 keywords

Keywords are only used by Google Scholar (`serpapi`).

### Keyword syntax

Keywords are Google Scholar queries:

- **Terms**: `machine learning`
- **Exact phrase**: `"deep reinforcement learning"`
- **OR**: `Formicidae OR Camponotus`
- **Combined**: `"ant colony" OR Formicidae`

## How checks work

On each scheduled check (or `/watch run`), for every watch channel:

- **Google Scholar**: all the channel's keywords are combined with `OR` into **one SerpApi search**, sorted by date. Adding keywords does not use more searches; the number of channels and checks does.
- **AntCat**: queried **once per check** for the whole server; new references are posted in every channel where AntCat is enabled (at most 10 per check).

Each article is posted **once per server**: the bot remembers what it already sent and never posts it again, even in another channel.
