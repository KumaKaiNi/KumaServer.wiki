## Commands

### General

- `!help` - Links to this page.

### Stream

- `!uptime` - Stream uptime.
- `!time` - rekyuu's local time.
- `!np` - Now playing info from last.fm, if music is playing.
- `!quote` - Random quote.

### Random

- `!coin` or `!flip` - Flip a coin.
- `!pick {options}` or `!choose {options}` - Pick from a list of choices, separated by commas.
- `!roll {number? | {dice}d{sides}}` - Roll a dice. `number` can be any number greater than 1, or can be left blank to roll between 1 and 6. Additionally, you can use the format `{dice}d{sides}` to roll multiple dice of the same amount of sides.
- `!predict {question}` - 8-ball prediction.
- `!markov` - Markov generation using Twitch chat as input.
- `!guidance` - Random Dark Souls message.

### Image

- `!smug` - Random smug anime girl.
- `!dan {tag?} {tag?}` - Image from Danbooru with two optional `tag`s. Can only be used in NSFW or private channels.
- `!safe {tag?}` - Safe image from Danbooru with an optional `tag`.
- `!ecchi {tag?}` - Questionable image from Danbooru with an optional `tag`. Can only be used in NSFW or private channels.
- `!lewd {tag?}` - Explicit image from Danbooru with an optional `tag`. Can only be used in NSFW or private channels.

See the [Danbooru](https://github.com/KumaKaiNi/KumaServer/wiki/Danbooru) page for more information.

### Coins

- `!jackpot` - Get the current jackpot.
- `!top5` - Get the top 5 users by level, then by coins.
- `!stats` - Get your current stats.
- `!coins` - Get your current coins. Can only be done in whisper or direct message.
- `!level` - Get your current level. Can only be done in whisper or direct message.
- `!slots` - Play a slot machine. Coins lost go to the jackpot.

### Moderator

- `!command {add | set | edit | change} {command} {response}` - Creates a new command, or edits an existing one. The `!` prefix is automatically added.
- `!command {delete | del | remove | rem} {command}` - Deletes a command.
- `!quote add {quote}` - Adds a new quote.
- `!quote {delete | del | remove | rem} {quote_id}` - Deletes a quote by it's ID.