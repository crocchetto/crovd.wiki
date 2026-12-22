## sending links

send a link in a private chat or in a group where the bot is added, and it replies with the media

you can also use it in any chat with inline mode: type `@crovd_bot <link>` (albums aren't supported inline)

## tags

add one of these to the message with the link:

| hashtag | what it does |
|---------|--------------|
| `#skip` | the bot ignores the message |
| `#spoiler` or `#nsfw` | media are sent with a spoiler |

## settings

use `/settings` to change them

in a private chat you can only change the language, in a group all of these:

| setting | description |
|---------|-------------|
| language | language of the bot messages |
| captions | adds the original description to the media, if available |
| media album limit | maximum number of files in a single album |
| silent mode | the bot doesn't send error messages |
| nsfw | allows nsfw content in the group |
| delete links | deletes the message with the link after the media is sent |
| disabled extractors | links from these sites are ignored |

## admin commands

available only to the users in `ADMINS`.

| command | description |
|---------|-------------|
| `/stats` | show statistics (last day, week, month or all time) |
| `/derr <code>` | shows the full error behind the code of a error message |
