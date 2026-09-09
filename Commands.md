# Commands

All commands require the **Manage Server** permission.

## `/watch` — Configure bibliographic watch

### Channel management

| Command | Description |
|---|---|
| `/watch channel add #channel [name]` | Add a notification channel. Optionally provide a label (e.g. `name:ecology`) |
| `/watch channel remove #channel` | Remove a notification channel and its keywords |
| `/watch channel list` | List all watch channels with their keyword counts |

### Schedule

| Command | Description |
|---|---|
| `/watch schedule hour <0-23>` | Set a daily check time in UTC (e.g. `hour:8` for 8:00 AM UTC) |
| `/watch schedule cron <expression>` | Set a custom cron schedule (e.g. `expression:0 */6 * * *` for every 6 hours) |

### API key

| Command | Description |
|---|---|
| `/watch apikey set` | Opens a modal to set your SerpApi API key |
| `/watch apikey usage` | Shows your SerpApi plan and remaining searches |

### Other settings

| Command | Description |
|---|---|
| `/watch language <en\|fr>` | Set the bot language for this server |
| `/watch sources <source>` | Toggle a source on or off (at least one must remain enabled) |
| `/watch toggle` | Enable or disable the watch |
| `/watch status` | Show the full configuration: channels, schedule, language, sources, and API key status |
| `/watch run` | Force an immediate check (results are posted to watch channels) |

## `/keywords` — Manage watch keywords

```
/keywords [#channel]
```

Opens an interactive keyword manager for the specified watch channel. If no channel is specified, defaults to the current channel (which must be a watch channel).

The panel shows a paginated list of your keywords, each with a numeric ID. Use the buttons:

- **➕ Add** — Opens a modal to type a new keyword
- **➖ Remove** — Opens a modal where you enter the ID of the keyword to remove
- **◀ / ▶** — Navigate between pages

### Keyword syntax

Keywords are sent to Google Scholar as search queries. You can use:

- **Simple terms**: `machine learning`
- **Exact phrases**: `"deep reinforcement learning"`
- **OR operator**: `Formicidae OR Camponotus`
- **Combined**: `"ant colony" OR Formicidae`

### How searches work

All keywords for a single watch channel are combined with OR into **one SerpApi request per check**. This means adding more keywords to a channel does not increase your API usage — only the number of channels and check frequency matter.
