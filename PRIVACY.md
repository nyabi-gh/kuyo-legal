# Kuyo Privacy Policy

Effective December 18, 2026

[Terms of Service](TERMS.md) · [Link-preview providers](UNFURL_PROVIDERS.md)

Kuyo reads selected Discord messages aloud in voice channels. Server members can also use polls, reminders, timers and mini-games. Server managers can publish posts on the settings website and control link previews, which are on by default. The operator can enable character replies and message translation. This policy explains what these features use, where information goes and how to remove stored data.

## Information we use

Kuyo uses only the information needed to provide its features:

- Discord server, channel, user, and original/preview message IDs
- Server settings, voice preferences, and custom join greetings and leave farewells
- Messages in designated reading channels. By default, Kuyo reads messages from members in her voice channel. Server managers can also enable reading from people outside the call. Of the voice channels’ built-in chats, only the one for Kuyo’s current channel is eligible.
- Supported public-post URLs in accessible server channels when link previews are enabled
- Messages that call Kuyo by mentioning her or her roles, or by replying to her even with reply notifications off, and the number of images attached
- When the optional character-reply feature is enabled and someone calls Kuyo, the recent messages of that channel or thread, with their authors' server display names, as described below
- Text selected for translation, including forwarded text or card titles and descriptions when the original message has no text
- The translation language a member chooses on the settings website
- Display names, the names of mentioned users, roles, or channels, the display name of the member a message replies to, and the names of stickers sent without text, when needed to read a message naturally
- The pages (tab names, titles, bodies, and images) and link buttons of posts a server manager writes on the settings website
- Poll questions, options, duration, member IDs and selections while a poll is active
- While a word-chain game is running, messages in its channel to check submitted words
- The text, channel, and time of a reminder a member sets with `/remind`, and the channel and time of a timer set with `/timer`, until it rings or is cancelled
- Per-member game counts in each server, including rock-paper-scissors results, words played and word-chain wins against Kuyo
- If you turn on Kuyo memory, short facts about you that Kuyo picked from your conversations with her
- When you sign in to the settings website, your Discord user ID and the IDs of the servers you belong to
- Server-level usage counts, request and token limits, and the network address used to limit sign-in attempts

Kuyo does not collect passwords, payment information, contacts, or direct messages. Outside the selected TTS channels, Kuyo checks supported URLs when link previews are enabled and processes messages that call Kuyo, together with the recent messages of the same channel or thread, when character replies are enabled. It translates a message only when a member picks it from the message's Apps menu. It ignores messages from other bots and webhooks for link previews.

## How information is used

### Voice and chat

Kuyo plays prepared text to everyone in the connected voice channel. A message in a designated reading channel may be heard by people who cannot see that text channel. Server managers can enable reading from people outside the call. Automatic joining still requires a message from someone in voice.

Microsoft Edge Read Aloud is the default voice. Supertonic and VOICEVOX run locally. Microsoft receives prepared text for Edge voices, when a selected voice cannot read a language and the default voice is Edge, or when a local engine fails before returning audio and Kuyo falls back to Edge. Voice announcements can include display names, greetings and reminder content as described below.

### Character replies and translation

When character replies are enabled, mentioning Kuyo without text can trigger a local reply in the recent conversation language. A model-generated reply sends the current message and recent context from the same channel or thread to the Anthropic Messages API. Kuyo limits text length and filters Discord identifiers, links, code blocks and spoilers. The filters cannot remove every personal detail a member writes.

- Kuyo reads up to 20 preceding messages from the past 30 minutes, including other members’ messages and Kuyo’s own replies. Members who never called Kuyo can be included. Messages from other bots and webhooks are excluded.
- Each context message is limited to 200 characters and can include the author’s server display name, the name of the person they replied to, image counts and Kuyo’s reactions. Mentions can become display names. Recognized encoded text is replaced with a marker.
- When the current message replies to another in the same channel or thread, Kuyo can include up to 500 characters from that message and its author’s display name. Kuyo reads recent history as it appears on Discord, so edits and deletions affect the context.
- Kuyo sends a one-way identifier derived from the caller’s Discord ID with a secret key for abuse prevention. It does not send the raw account ID as that identifier. Anthropic processes API requests under its own terms and privacy policy.

Kuyo checks the generated answer for length, links, mentions and potentially sensitive numbers. The model may also select an emoji reaction in the same request. Some requests receive a local response without calling the model. Adult language may appear in replies.

If the operator offers memory and you opt in, the model can select a short fact from your current message, such as your preferred name or interests. Kuyo checks that the fact comes from your own unquoted words, limits it to 60 characters and filters links, mentions, sensitive numbers and known sensitive phrases. The model is instructed to avoid personal details about others and sensitive topics such as contact information, health, finances, religion, sexuality, politics and school or work locations. Filters can miss sensitive information. Avoid sharing anything you want to keep private.

Kuyo keeps up to 20 facts per member per server, dropping the oldest first. A correction can replace a fact from the same channel. Only memories from the current channel go to the model in future conversations. Older memories without a source channel remain visible to you in settings and are excluded from automatic recall. Memory is off by default.

Images attached to a message that calls Kuyo are never sent to the model provider. Only their number is sent, so that Kuyo does not pretend to have seen them.

Where translation is enabled, a member can choose `Translate with Kuyo` on another person’s message. The target language is the member’s preference or their Discord language. Kuyo masks mentions, custom emoji, links, code blocks and timestamps with numbered placeholders before sending the text to Anthropic. It restores them in the translation. Names and other details written in plain text can still be included. Kuyo sends a keyed, one-way identifier for the requester for abuse prevention. It does not include raw requester or author IDs as account metadata.

Kuyo can skip messages with no words or an identifiable target script. The result, including the author’s display name and avatar, is visible only to the requester. A new translation request reads the current message from Discord, so changes and deletions affect subsequent translations.

### Link previews

For supported links, Kuyo can repost the text, rewritten URLs, server display name and avatar through a Discord webhook. The replacement identifies the original sender and is an application message. Kuyo checks the original before removing it and needs Manage Messages to do so. It retains originals when attachments or other context would be lost, the copy is too long, the message calls Kuyo or the original changed.

Discord and the [preview services](UNFURL_PROVIDERS.md) can see the linked address, public account or post identifiers, and selected media or language. Kuyo does not send surrounding chat text or the sender’s Discord ID to the preview services. They may retrieve and cache public content. Kuyo assumes an adult audience for previews and does not filter adult material based on the channel’s age restriction.

### Games, reminders and posts

The mini-games opened with `/game` use the Discord user IDs of the people playing, the titles, results, and candidate names an organizer types for a ladder or winner draw, and, for a word chain, the words they type. The word-chain feature checks messages in the game channel for Korean words. Other messages do not count as plays. When the service operator has configured a dictionary key, a single word played into the game, or the single syllable the next answer must begin with, is sent to the National Institute of the Korean Language's 표준국어대사전 open API to check that it is a noun and to find Kuyo an answer. No Discord server, channel, user identifier, or surrounding message text is sent with those lookups. Rock-paper-scissors, the ladder game, and winner draws send nothing outside Discord. The rankings in the `/game` menu show the server's five members with the most duel wins and the most word-chain words, by mention, together with the viewer's own counts, only to the member who opens them. Nobody is notified.

When a reminder set with `/remind` comes due, Kuyo posts its text in the channel where it was set, mentioning the member who set it. If that member is then in the voice channel Kuyo is reading in, Kuyo announces the reminder with their server display name and reads the text to everyone in the call only if the member opted in with `read_aloud`. The announcement is in Kuyo's own voice, which is a Microsoft Edge voice unless the operator configured another. A timer set with `/timer` rings the same way, saying only that the time is up. A reminder or timer is visible to others only when it rings. The list of a member's reminders and timers is shown only to them.

When a server turns on time-in-call notices, Kuyo says aloud in her voice channel, at the interval the server chose, how long the call there has lasted since the first person joined. The notice names nobody.

Kuyo uses a Discord webhook to publish a manager’s post under the writer’s server display name, avatar and role color. It sends the text, links and attached images to Discord. Kuyo checks image formats and stores the original PNG, JPEG, GIF or WebP files with the post in its database. Managers with access to the channel can open the editor and load those originals from Kuyo’s server. Kuyo can use them to replace missing Discord attachments. Older posts may rely on Discord until edited. An image lost before a copy was stored needs to be uploaded again.

### Settings website

The website uses Discord sign-in with the `identify` and `guilds` permissions. It reads your Discord user ID and server IDs and requests revocation of the Discord access token after use. It does not retain that token. Kuyo checks server membership and permissions for restricted operations. The website looks up display names and avatars through the bot. Voice previews use a fixed sample sentence. For Edge voices, Microsoft receives that sample.

When the website runs behind Cloudflare Tunnel, Cloudflare handles web requests and responses, including uploaded images. Kuyo uses network address information to limit sign-in attempts.

Kuyo does not sell personal information, show advertising, or use message content for tracking. Apart from the memory a member chooses to turn on and the mini-game counts described below, Kuyo does not create user profiles.

## Storage and retention

### Speech and conversations

Kuyo keeps ordinary TTS messages, generated speech and recent conversation context out of persistent storage. A size-limited audio cache holds completed speech in memory for up to 15 minutes. It uses one-way hashes as keys and clears entries on expiry, eviction or restart.

Kuyo reads recent conversations from Discord for each model reply. It temporarily keeps its own last reply and the recent language for each member in each channel or thread. This helps with consecutive calls when a reply is still being posted. The short-term context expires after 30 minutes of inactivity and clears on restart, removal from the server or deletion of the member’s data. Kuyo also tracks voice channel membership and timing in memory for call notices.

After a member deletes all personal data, Kuyo excludes that member’s earlier messages and Kuyo’s replies to them from recent context for 30 minutes. This exclusion is held in memory and ends on restart. Deleting personal data, disabling memory or removing a memory stops a reply in progress for that member.

### Translation and usage limits

Kuyo caches translations in memory for up to one hour. Cache keys use a one-way hash of the masked text and target language. The cache is size-limited and clears on restart. The selected translation language stays with the member’s ID until reset or deletion.

For translation and character replies, Kuyo records daily totals and per-server request and token counts in SQLite. Daily and monthly server limits use these counts across restarts. A dispatched request counts even if it fails. Token counts come from responses. Cache hits and local replies do not count as model calls. Per-member limits use counters in process memory.

### Polls and games

For anonymous polls (`/poll`), Discord sends Kuyo the member’s user ID and selections. Kuyo derives an identifier using a random key unique to each poll and tracks the latest choices. Polls last up to 14 days. The question, options and live totals are visible in the channel. Voters can privately check or withdraw their choices before closing. Kuyo does not publish voter names or individual selections, but changes in totals can reveal choices, especially in small groups.

The running poll, key, identifiers and choices stay in memory until closing or restart. A restart ends voting without a final tally. The last posted results remain on Discord.

Games in progress are held in process memory only. A game keeps the participants' user IDs, the words already played, the hands chosen, and any titles, results, and candidate names entered for it, and it is discarded when the game ends, when it is left alone (three minutes for a word chain, ten for the others), or when the bot restarts. Dictionary lookups are cached in memory for up to one hour. When a rock-paper-scissors round or a duel ends, or a word is accepted into a word chain, only the counts listed above are written to the database with the server and member IDs. The hands, words, titles, results, and candidate names are not. The ladder game and winner draws record nothing. A member's counts are kept until they delete all personal data, and a server's are deleted when Kuyo is removed from it.

### Preferences and memory

Server settings and custom API limits remain until reset or removal of the bot. Voice preferences, custom greetings and farewells apply across servers and remain until deleted or the service ends. Kuyo memories are removed when the member deletes them, turns memory off or deletes all personal data. Removing Kuyo from a server deletes its memories. Deleting a channel or parent channel also removes memories associated with it.

### Posts, previews and reminders

Link-preview records contain original/preview message IDs, server/channel/author IDs, dismissal/replacement flags, and a SHA-256 fingerprint of the message text and normalized links. These preview records exclude raw URLs, media, avatar URLs and webhook tokens. Dismissal records prevent a removed preview from reappearing after edits or restarts. When Kuyo has replaced and removed an original, its tracking record remains until the replacement is deleted, the channel is deleted, or Kuyo leaves the server. For originals that remain, records are removed when Kuyo processes deletion of the original message or channel, or leaves the server. Removing only the preview keeps a dismissal record. Events missed while offline are not replayed. For removal of remaining tracking records, contact the server administrator.

For each published post Kuyo stores the message, server, channel, parent channel and author IDs, page names, titles, text, original images and filenames, links, revision number, and the last editor’s ID and edit time. Removing an image in an edit removes its active copy. Deleting a post, deleting its channel or thread, or removing Kuyo from the server removes the post and its stored images. Kuyo checks stored posts and memory channels on startup and repeats the check 24 hours after each pass to catch missed deletions.

When the author deletes their data, Kuyo clears their author ID, post content, links and images from the active database. A record identifying the post and its location remains so a manager can still manage it. Deleting an editor’s personal data clears that editor’s ID. These actions do not remove the message or attachments already on Discord.

A reminder is stored with its server, channel, and user IDs, its text, whether to read it aloud, and when it is due. It is deleted when it rings, when the member cancels it, when they delete all personal data, or when Kuyo is removed from the server. A reminder that came due more than ten minutes before Kuyo starts again is deleted without being posted.

### Website sessions, backups and logs

Kuyo sets a random session cookie. Its database stores a one-way hash of the cookie, your user ID, the server IDs read at sign-in and an expiry time. Sessions expire after seven days or end earlier on sign-out or deletion of personal data.

The operator keeps database backups for up to 30 days, excluding website sessions. Backups include published images and can contain earlier versions of posts. Removing an image or editing a post does not rewrite older backups. Restoring a snapshot may restore an earlier version of an edited post.

A separate deletion log records the affected identifiers, type of deletion and time for 35 days, without the deleted content. It covers personal data deletion, disabling or deleting memories, clearing a greeting, farewell, voice or translation preference, cancelling reminders, deleting whole posts, deleting channels and removing Kuyo from a server. Kuyo reapplies logged deletions after restoring a backup. Individual post edits are not replayed. Only the sequence number remains after the log entry expires.

The operator can see daily counts of commands, character requests, model calls and tokens, speech characters, cache use, previews and external lookups. These records use the date, server ID, feature and aggregate values. They contain no user IDs or message text. Usage and per-server API counts expire after 180 days, even when Kuyo has already left the server.

Service logs may contain server, channel, message or user IDs, timings and errors. Kuyo avoids logging message bodies. The VOICEVOX engine includes speech text in request URLs, so the deployment discards that engine’s log output.

## Service providers

Kuyo relies on the following providers:

- [Discord](https://discord.com/privacy) for messages, commands, voice connections, and link previews
- [Cloudflare](https://www.cloudflare.com/privacypolicy/) for website traffic when Cloudflare Tunnel is used
- The external services in the [preview provider list](UNFURL_PROVIDERS.md) for supported links
- [Microsoft](https://privacy.microsoft.com/privacystatement) for selected Edge voices and local-backend fallback speech
- [Anthropic](https://www.anthropic.com/legal/privacy), for writing Kuyo's short character reply and for translating a message a member asks to translate, each only when the optional feature is enabled
- The National Institute of the Korean Language's [표준국어대사전 open API](https://stdict.korean.go.kr/openapi/openApiInfo.do) for checking a word in the word-chain game, only when the service operator has configured a key

Kuyo also runs Supertonic and [VOICEVOX](https://github.com/VOICEVOX/voicevox_engine) inside the service operator's own deployment. Text processed by these local engines is not sent to their providers as a speech-generation request, although first-time model installation may download model files from their distributors.

These providers may process information in countries outside your own and apply their own privacy terms.

## Your choices and rights

Open `My settings` from `/kuyo` to review your voice, greetings, farewells and optional memories. Memory consent applies across servers. You can delete individual memories or turn memory off to clear all of them. If the operator pauses memory, you can still review or delete existing facts.

Deleting all personal data clears personal settings, memories, website sessions, game counts and reminders across servers. It removes your stored post content and image copies. Ask a server manager to remove the Discord post itself. Separate preview records and backups follow the retention rules above.

You can also choose the language translations are shown in, or go back to following your Discord language, under `My settings`. Server administrators can turn translation off for their server on the server's page.

Removing Kuyo from a server deletes its settings, quota overrides, stored posts and image copies, mini-game counts and reminders. Its usage counts expire after 180 days.

Server administrators can disable link previews on the server's page on the settings website. The original author or a member with Manage Messages can delete the entire replacement, including text, links, and embeds, using the Delete message button. An older Hide preview button first updates to the new label and explains the change. Pressing the new button deletes the message. Tracking and dismissal state remain until the applicable message/channel/server cleanup described above. Prefix a link with `!`, surround it with angle brackets, or use code/spoiler formatting to prevent automatic conversion.

For any other privacy request, contact the administrator who added Kuyo to your Discord server. Do not post personal information in a public issue or channel.

## Age requirements

Kuyo’s character replies and automatic previews are intended for adult audiences. A channel’s age restriction does not control whether Kuyo generates a preview. Server managers should disable previews wherever adult content would be inappropriate and restrict character replies to suitable channels and members. Kuyo is not directed to children.

## Changes

This policy may be updated when Kuyo changes. The effective date at the top will be revised when material changes are made.
