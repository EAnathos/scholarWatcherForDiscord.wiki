# FAQ

## How often does the bot check for new publications?

Once a day at 04:00 UTC by default. Change it with:
- `/watch schedule hour <0-23>`: a daily hour (UTC)
- `/watch schedule cron <expression>`: any cron schedule, e.g. `0 */6 * * *` for every 6 hours

## What is the difference between Google Scholar and AntCat?

- **Google Scholar** (`serpapi`) searches for articles matching the keywords of each channel. It needs a SerpApi key.
- **AntCat** (`antcat`) is a feed of every new reference added to the [AntCat](https://antcat.org) ant catalog. It uses no keywords and needs no key.

Sources are enabled **per channel** with `/watch sources`. For example, enable AntCat only in `#ants`, and keep Google Scholar alone in `#ecology`.

## Does each channel need its own keywords?

Yes, each watch channel has its own keyword list, used by Google Scholar. A channel that only uses AntCat needs no keywords.

## Can the same article be posted twice?

No. Each article is posted once per server, even if several channels would match it. If two channels have overlapping keywords, the article goes to the first one checked.

## How many SerpApi searches will I use?

One search per channel using Google Scholar, per check, whatever the number of keywords. With a daily check, that is about 30 searches per month and per channel. AntCat uses no SerpApi search.

## What permissions does the bot need?

- **Bot**: View Channel, Send Messages and Embed Links in the watch channels
- **Users**: Manage Server for `/watch` and `/keywords`; `/help` is open to everyone

## Is the bot free?

Yes, it is open source. Google Scholar requires a [SerpApi](https://serpapi.com) account, which has a free plan with a limited number of searches per month. AntCat is free.

## What languages are supported?

English and French, with `/watch language`. This changes the bot's messages, not the search language.

## How do I check my SerpApi quota?

Run `/watch apikey usage` to see your plan and remaining searches.

## Can I self-host the bot?

Yes. It is a single binary that needs a PostgreSQL database. See [[Self-Hosting]].

## The bot isn't posting notifications. What's wrong?

1. **Is the watch active?** `/watch status` should show "Active: Yes". Otherwise run `/watch toggle`.
2. **Does the channel have the right sources?** `/watch status` lists them per channel.
3. **For Google Scholar: are there keywords and a key?** Check `/keywords` in the channel and `/watch apikey usage`.
4. **Can the bot write in the channel?** It needs View Channel, Send Messages and Embed Links.
5. **Is there anything new?** The bot only posts articles it has never sent. Run `/watch run` to check right away.

## How do I remove my data?

Remove the watch channels with `/watch channel remove` (their keywords go with them). Removing the bot from the server stops the watch. To delete everything, open an issue on the [GitHub repository](https://github.com/EAnathos/scholarWatcherForDiscord).
