# Kuyo link-preview providers

Updated December 18, 2026

[Privacy Policy](PRIVACY.md) · [Terms of Service](TERMS.md)

Kuyo can replace a message containing supported public links with a Discord webhook message. This feature is on by default. Server managers can disable it in the settings website. To skip conversion for a link, put it in angle brackets or prefix it with `!`.

**Adult content can appear in any channel with previews enabled.** Kuyo does not enforce age restrictions on Pixiv, BOOTH or Steam Workshop previews. Disable this feature if the server audience is unsuitable.

## What the services receive

Discord can fetch a rewritten link, embedded media or the original address to display a preview. The receiving service can see the public address or parts of it, such as a site username, post ID, media selection or language. Kuyo does not forward surrounding chat text or the sender’s Discord ID to preview providers. Providers may retrieve and cache public content.

## Supported sites

| Site | Preview service |
| --- | --- |
| Twitter/X | fxtwitter.com, vxtwitter.com for GIFs and photo galleries with more than four items, g.fxtwitter.com for additional media |
| Instagram | oginstagram.com |
| Reddit | fxddit.com |
| TikTok | tnktok.com |
| Bluesky | fxbsky.app |
| Threads | fzthreads.com |
| Facebook | facebed.com |
| Mastodon | fxmas.to |
| Truth Social | fxtruthsocial.com |
| Tumblr | tpmblr.com |
| Pixiv | www.phixiv.net and galleries assembled by Kuyo |
| DeviantArt | fixdeviantart.com |
| Fur Affinity | xfuraffinity.net |
| Newgrounds | fixnewgrounds.com |
| Imgur | fximgur.com |
| Twitch Clips | fxtwitch.seria.moe |
| Bilibili | fxbilibili.seria.moe |
| Spotify | fxspotify.com |
| 4chan | boards.fx4chan.org |
| PTT | fxptt.seria.moe |
| eBay | fxebay.com |
| Kick Clips | clkick.com |
| AliExpress | ali.tdy.app |
| BOOTH | Original URL and extra product photos from booth.pximg.net |
| Steam Workshop | Kuyo draws a card from Steam's public data and images.steamusercontent.com, or leaves the link to Steam's own preview |

## Lookups made by Kuyo

- **X.** Kuyo queries `api.fxtwitter.com` with the status ID to check media, language and linked content. A rewritten address can include a translation language or a selected media item.
- **Pixiv.** Kuyo requests illustration details from `www.pixiv.net` and page information from `www.phixiv.net`. A multi-page post can use a gallery or extra page links.
- **BOOTH.** Kuyo requests the product page from `booth.pm` using its item ID and can include extra image links from `booth.pximg.net`.
- **Steam Workshop.** Kuyo requests item or collection details from `api.steampowered.com` and may look up the game by app ID at `store.steampowered.com`. Cards can display images from `images.steamusercontent.com`.

Steam store links keep their original addresses. Kuyo sends supported TikTok short codes to `tnktok.com` in the rewritten URL without following the short link itself. A supported link does not guarantee a working preview.
