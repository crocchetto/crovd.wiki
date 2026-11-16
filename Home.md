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
* added an option to set the impersonate as default for extractors that require it (xiaohongshu, instagram) 
* updated action versions
* reddit extractor now supports redd.it short ids and u/ share links
* reddit extractor has a vxreddit fallback
* fix in m3u8 parser for reddit HLS stream videos
* instagram extractor now has more fallback (gql, embed, polaris)
* instagram stories work without cookies
* no cookies for igram
* fixed extractor logs broken by % in urls
* fixed soundcloud so it detects more than just mp3
* added an option to resize jpeg thumbnails
* added threads share link
* fixed threads carousel order pick

## communication

- [official bot](https://t.me/govd_bot)
- [crovd bot](https://t.me/crovd_bot)
- [support chat for govd](https://t.me/govdsupport)
- [support for crovd](https://t.me/amawolf)
- [govd issues](https://github.com/govdbot/govd/issues)
- [crovd issues](https://github.com/crocchetto/crovd/issues)