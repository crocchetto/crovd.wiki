<img alt="crovd" title="crovd" src="https://i.imgur.com/iy0VtWX.png" width="450">

## what is govd?

govd is an extremely lightweight telegram bot for downloading media from various platforms. it supports a vast number of extractors, uses minimal resources and is easy to deploy with docker. 

## what is crovd?

crovd is a fork of govd, up to date, with some fixes and more functionalities:
* youtube extractor now supports yt-dlp too ([how to set it up](https://github.com/crocchetto/crovd/wiki/youtube-setup))
* support for xiaohongshu/rednote, hoyolab, bluesky, bilibili, miyoushe, skport, kkinstagram
* supports twitter original quality for photos with proper fallback
* animated GIF/APNG/WEBP are now converted to MP4
* download directory now is automatically created without errors
* if instagram responds with an empty url the extractor doesn't just stop
* updated instagram api endpoints and 3rd backend key
* added an `impersonate` option to the config, useful for extractors that could require it
* updated action versions
* reddit extractor now supports redd.it short ids and u/ share links
* reddit extractor can work without cookies
* fix in m3u8 parser for reddit HLS stream videos
* instagram extractor now has more fallback (gql, embed, polaris)
* instagram stories work without cookies
* fixed extractor logs broken by % in urls
* fixed soundcloud so it detects more than just mp3
* added an option to resize jpeg thumbnails
* added threads share link
* fixed threads carousel order pick
* instagram age-restricted posts work with cookies
* cookies are sent to their site of origin, not elsewhere ( ͡• _•) 
* twitter can work without cookies (age-restricted tweets still need them)
* tiktok can work without cookies
* fixed a crash when multiple links load cookies at the same time
* fixed instagram share links
* max file size now works
* better error when a file is too big for the instance
* reddit galleries with gifs are now downloaded properly
* fixed a crash on startup with a non english default language
* fixed a crash on startup with an extractor with no options in the config
* a broken download no longer crashes the whole bot
* temporary files are always cleaned up

## communication

- [official bot](https://t.me/govd_bot)
- [crovd bot](https://t.me/crovd_bot)
- [support chat for govd](https://t.me/govdsupport)
- [support for crovd](https://t.me/amawolf)
- [govd issues](https://github.com/govdbot/govd/issues)
- [crovd issues](https://github.com/crocchetto/crovd/issues)