# Epic Sounds

A phone app for writing new songs. Type the title and artist of a song you love and Epic Sounds plans, writes and edits a new, original song on the same theme and in the same sound, then renders it with Suno.

Open it: https://christiangustafsson.github.io/Test/

## Put it on your home screen

- iPhone: open the link in Safari, tap Share, then Add to Home Screen.
- Android: open the link in Chrome, open the menu, then Install app.

It then opens full screen with its own icon.

## What is in it

- Create: the clone engine, with a song plan, a craft check and an editor pass.
- Song: lyrics on the syllable grid, sound, checks, rendering with the Suno API, takes.
- Library, playlists, a player with drive mode and follow-along lyrics.
- Sharing through the phone's share menu, WhatsApp, Facebook, Messenger, Telegram, X, SMS and mail.

## Research before writing

Before a word is written, the app looks the original up: MusicBrainz and Apple Music for the recording (title, artist, year, album, length, genre), AcousticBrainz for tempo and key measured from its audio, and Wikipedia for what the song is. These lookups are free and need no key. With an Anthropic key saved, the engine can also search the web for instruments, form and theme. What was found, and where, is shown on the song.

If the recording cannot be identified, the engine stops and asks, instead of writing a song from guesswork.

## What a song costs with your own key

Claude's current models think before they write, and that thinking is billed as output. The app leaves room for it, keeps it in proportion with the effort setting, and shows on each song what the build cost at Anthropic's list prices. The lighter engines cost a fraction of the strongest one.

## Keys and data

There is no server. Your Suno API key and your Anthropic API key are typed on your own device, stay in that browser, and are sent only to api.sunoapi.org and api.anthropic.com. The lookups send the title and artist you typed to musicbrainz.org, itunes.apple.com, acousticbrainz.org and wikipedia.org, and nothing else. Songs, playlists and your profile are saved on the device. Use Backup under You to move them.

This page is one self-contained `index.html` plus the web app manifest, a service worker and icons.
