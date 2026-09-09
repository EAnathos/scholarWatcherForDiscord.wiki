# FAQ

## How often does the bot check for new publications?

By default, once daily at midnight UTC. You can customize this with:
- `/watch schedule hour <0-23>` — set a specific hour
- `/watch schedule cron <expression>` — set a custom cron schedule (e.g. `0 */6 * * *` for every 6 hours)

## Does each channel need its own keywords?

Yes. Each watch channel has its own independent keyword list. This lets you organize monitoring by topic — for example, `#ecology-papers` and `#genetics-papers` with different keywords in each.

## How many keywords can I have?

There is no hard limit. All keywords for a channel are combined with OR into a single SerpApi request per check, so adding more keywords does not increase your API usage.

## What permissions does the bot need?

- **Bot permissions**: Send Messages and Embed Links in the watch channels
- **User permissions**: Manage Server to configure the bot (all commands require this)

## Is the bot free?

The bot itself is open source and free. However, you need a [SerpApi](https://serpapi.com) account to query Google Scholar. The free tier includes 100 searches/month, which is enough for a small number of channels checked daily.

## Can I use multiple channels?

Yes! Use `/watch channel add` for each channel you want to monitor. Each channel has its own keyword list, so you can organize by research topic. For example:

- `#ants` with keywords `Formicidae OR Camponotus`
- `#ecology` with keywords `"community ecology" OR biodiversity`

## What languages are supported?

The bot interface supports English and French. Set the language with `/watch language <en|fr>`. This changes the bot's responses and embeds, not the search language on Google Scholar.

## How do I check my SerpApi quota?

Run `/watch apikey usage` to see your plan type and remaining searches.

## Can I self-host the bot?

Yes! See the [[Self-Hosting]] guide. The bot runs with Docker Compose (includes PostgreSQL) or standalone with Node.js.

## The bot isn't posting notifications. What's wrong?

Check the following:
1. **Is the watch enabled?** Run `/watch status` — look for "Active: Yes"
2. **Do you have keywords?** Run `/keywords` in your watch channel
3. **Is the API key set?** Run `/watch apikey usage`
4. **Does the bot have permissions?** It needs Send Messages and Embed Links in the watch channel
5. **Are there new results?** The bot only posts articles it hasn't seen before. Try `/watch run` to force a check

## How do I remove all my data?

Remove all watch channels with `/watch channel remove`, or kick the bot from your server and request data deletion via the [GitHub repository](https://github.com/EAnathos/scholarWatcherForDiscord).
