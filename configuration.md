configuring the bot is extremely easy thanks to the `private/config.yaml`, that allows you to customize the behavior of each extractor.
> [!NOTE]
> this configuration will override the global `.env` configuration. this is useful in case you want to set a global proxy and then override it for specific extractors.

## structure

the file uses yaml format. each top-level key is the name of an extractor. under each extractor, you can define options supported by that extractor, for example:

```yaml
instagram:
  edge_proxy: https://example.com
  impersonate: true
  disabled: true

reddit:
  proxy: https://example.com
  download_proxy: https://example2.com
```

## available options

| option | type | description |
|--------|------|-------------|
| `proxy` | `string` | the http(s)/socks5 proxy to use for this extractor |
| `download_proxy` | `string` | the http(s)/socks5 proxy to use for downloading media. if not set, the `proxy` option will be used |
| `edge_proxy` | `string` | the edge proxy to use for this extractor. see the [edge proxy](edge-proxy) page for more information |
| `disable_proxy` | `bool` | set to `true` to ignore the global `PROXY` for this extractor |
| `impersonate` | `bool` | whether to impersonate chrome. useful for extractors that require specific browser fingerprints to work. some extractors could have it enabled by default, set to `false` to override |
| `disabled` | `bool` | set to `true` to disable the extractor |
| `instance` | `[]string` | the instances to use for this extractor. useful for extractors that support multiple instances (e.g. [invidious for youtube](youtube-setup)) |
| `backends` | `[]string` | the backends to use for extraction, tried in order until one succeeds. useful for extractors that support multiple backends (e.g. [youtube](youtube-setup)) |
| `ignore_regex` | `[]string` | a list of regex patterns to ignore urls that match them. useful if you want to partially disable an extractor for specific urls |

## environment variables

the `.env` file contains the global configuration. only `BOT_TOKEN` and the database variables are required, see [getting started](getting-started).

boolean values can be `true` or `false` (also `1` or `0`). an invalid value stops the bot on startup.

| variable | default | description |
|----------|---------|-------------|
| `BOT_API_URL` | `https://api.telegram.org` | url of the telegram bot api (e.g. `http://bot-api:8081` for a local one), see [telegram bot api](telegram-bot-api) |
| `CONCURRENT_UPDATES` | `50` | how many messages are handled at the same time, a negative number removes the limit |
| `DOWNLOADS_DIR` | `downloads` | temporary folder for downloads, cleaned on startup and every 10 minutes |
| `MAX_DURATION` | `1h` | maximum duration of a video, with `s`, `m` and `h` (e.g. `1h30m`, `30m`, `15s`) |
| `MAX_FILE_SIZE` | `50` / `2000` | maximum file size in MB. the default is 50 with the official bot api and 2000 with a local one, `0` also uses the default |
| `CACHING` | `true` | sends again media already sent, without downloading them |
| `PROXY` | | global proxy: `http://`, `https://` or `socks5://`, also with `user:password@` |
| `WHITELIST` | | comma separated ids of the chats that can use the bot (group ids, or user ids for private chats and inline mode), admins are always included |
| `ADMINS` | | comma separated ids of the users that can use the admin commands, see [usage](usage) |
| `AUTOMATIC_LANGUAGE_DETECTION` | `true` | new chats use the telegram language of the user, if supported |
| `CAPTIONS_HEADER` | see `.env.example` | header of the captions in telegram html (`b`, `i`, `u`, `s`, `a`, `code`, `pre`, `blockquote`, `tg-spoiler`). placeholders: `{{url}}`, `{{username}}` (the bot), `{{text}}` |
| `CAPTIONS_DESCRIPTION` | see `.env.example` | html of the original description, `{{text}}` is cut at 600 characters |
| `REPO_URL` | crovd repo | link of the github button in `/start` |
| `LOG_LEVEL` | `info` | can be `debug`, `info`, `warn`, `error`, `dpanic`, `panic` or `fatal`, with `debug` the responses of the sites are also saved in `logs/` |
| `METRICS_PORT` | | port of the prometheus metrics, disabled if not set or `0` |
| `PROFILER_PORT` | | port of the go profiler, disabled if not set or `0` |

default settings for new chats (existing chats keep their own, see [usage](usage)):

| variable | default |
|----------|---------|
| `DEFAULT_LANGUAGE` | `en` (`ar`, `cs`, `de`, `en`, `es`, `fa`, `fr`, `hi`, `id`, `it`, `ja`, `ko`, `ms`, `nl`, `pl`, `pt`, `ro`, `ru`, `th`, `tr`, `uk`, `vi`, `zh`) |
| `DEFAULT_ENABLE_CAPTIONS` | `true` |
| `DEFAULT_ENABLE_SILENT` | `false` |
| `DEFAULT_ENABLE_NSFW` | `false` |
| `DEFAULT_MEDIA_ALBUM_LIMIT` | `10` (1–20) |
| `DEFAULT_DELETE_LINKS` | `false` |

## authentication

some extractors require or benefit from authentication through cookies. see the [authentication](authentication) page for more information. 