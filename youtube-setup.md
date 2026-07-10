the youtube extractor supports multiple backends for extraction. by default it uses the invidious api, but you can configure one or more backends and the order in which they are tried.

## backends

you can choose which backends to use, and in which order, via the `backends` option in your `private/config.yaml` file. each backend is tried in order until one succeeds, so you can set a preferred one and fall back to others if it fails.

```yaml
youtube:
  backends:
    - invidious
    - yt-dlp
    - yt-dlp-native
```

if `backends` is not set, it defaults to `invidious`, so previous configurations keep working unchanged.

the available backends are:

| backend | description |
|---------|-------------|
| `invidious` | uses the invidious api. requires one or more instances (see below). this is the default |
| `yt-dlp` | uses yt-dlp to resolve the stream urls, then downloads them with the bot's own downloader |
| `yt-dlp-native` | uses yt-dlp to both resolve and download the media, then hands the finished file to the bot. the most robust option, useful as a fallback |

### why invidious

using invidious as a backend for youtube extraction provides several advantages:

* avoids ip bans and rate limits from youtube
* removes the need to bypass captchas or bot protections
* allows you to use public or self-hosted invidious instances
* provides a stable, simplified api for accessing video info and streams

### why yt-dlp

public invidious instances are increasingly protected by bot challenges, which can make them unreliable. the yt-dlp backends resolve this by extracting directly, handling the download-time protections youtube applies. `yt-dlp` keeps using the bot's downloader, while `yt-dlp-native` lets yt-dlp handle everything, which makes it the most robust choice.

the yt-dlp backends require `yt-dlp` to be available in the container (it is included in the provided docker images).

## invidious instances

when using the `invidious` backend, you must specify one or more instances:

```yaml
youtube:
  instance:
    - https://invidious.example.com
    - https://another-invidious.example.com
```

the bot will try each instance in order until one succeeds. this provides redundancy in case an instance is temporarily unavailable.

you can combine `instance` with `backends`, for example to try invidious first and fall back to yt-dlp:

```yaml
youtube:
  backends:
    - invidious
    - yt-dlp
  instance:
    - https://invidious.example.com
```

### finding public instances

you can find a list of public invidious instances at:
* [docs.invidious.io/instances](https://docs.invidious.io/instances/)
* [api.invidious.io](https://api.invidious.io/)

### self-hosting invidious

for best results, consider running your own invidious instance. refer to the [official documentation](https://docs.invidious.io/installation/) for setup instructions.

## cookies

the yt-dlp backends can use youtube cookies to access age-restricted or otherwise gated videos. place your cookies file at `private/cookies/youtube.txt` and it will be used automatically.

## proxy

the yt-dlp backends support the `proxy` and `disable_proxy` options, following the same precedence as the rest of the bot: a per-extractor `proxy` overrides the global `.env` proxy, and `disable_proxy` disables it entirely.

the `download_proxy` and `edge_proxy` options are not supported by the yt-dlp backends, since yt-dlp runs as an external process and only accepts a standard http(s)/socks5 proxy. the `invidious` backend is unaffected and keeps supporting all proxy options as usual.