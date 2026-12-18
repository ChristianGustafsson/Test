# Epic Sounds

A phone app for writing new songs. Type the title and artist of a song you love and Epic Sounds plans, writes and edits a new, original song on the same theme and in the same sound, then renders it with Suno.

Open it: https://christiangustafsson.github.io/Test/

## Put it on your home screen

- iPhone: open the link in Safari, tap Share, then Add to Home Screen.
- Android: open the link in Chrome, open the menu, then Install app.

It then opens full screen with its own icon.

## What is in it

- Create: name a song and the app looks it up and finds its lyrics by itself. Then the clone engine: a forensic read of the original, a song plan, the writer, a craft check and an editor pass.
- Song: match meters for syllables, phonetics, vocal and instruments, lyrics on the grid of the original, the style paragraph for Suno with the voice described in detail, checks, rendering with the Suno API, takes.
- Library, playlists, a player with drive mode and follow-along lyrics.
- Sharing through the phone's share menu, WhatsApp, Facebook, Messenger, Telegram, X, SMS and mail.

## Research before writing

Before a word is written, the app looks the original up: MusicBrainz and Apple Music for the recording (title, artist, year, album, length, genre), AcousticBrainz for tempo and key estimated from its audio (the key is a rough guess, and the engine is told so), Wikipedia for what the song is, and LRCLIB for its lyrics. These lookups are free and need no key. With an Anthropic key saved, the engine can also search the web for instruments, form and theme. What was found, and where, is shown on the song.

If the recording cannot be identified, the engine stops and asks, instead of writing a song from guesswork.

## The lyric of the original

The lyrics window on Create is filled in from LRCLIB, an open lyrics database, and can be corrected or pasted by hand. The app measures the lyric on the device: syllables per line, rhymes, the sound each line ends on, repeated lines and parts and, where the database has line timings, how long each line takes, where the long notes are, how dense the singing is, the intro and the instrumental breaks. Backing vocals written in brackets are counted beside the lead words, and note signs, part names and repeat marks on the page are not counted as lines.

- One call, the forensic read, sees the lyric and the research and describes the original: theme, way with words, prosody, sound, and a detailed profile of the voice and of the band.
- The writer gets that description and the grid in numbers. It never gets the words of the original.
- Every new lyric is checked on the device against hashes of the original's word runs, and a copied line is flagged.
- The words of the original are not saved with the song, not put in share links and not sent to Suno.

Lyrics are protected by copyright. LRCLIB supplies them as an open database and leaves the rights for using them with you. Have that checked before running this as a paid service.

## Match

Each song shows four figures. Syllables and Phonetics are measured against the grid of the original. Vocal and Instruments show how much of the profile of the original the Style of Music paragraph carries, and one tap rewrites the paragraph to carry what is missing. They steer Suno toward the phrasing of the original. They cannot promise a melody, and how close a render lands is for your ears.

Suno gets the title, the Style of Music paragraph, the exclude list and the new lyrics, exactly as the Sound and Lyrics tabs show them, together with the length of the original and the lead voice the paragraph describes. A paragraph that comes back longer than the 1,000 characters the field takes is cut at the end of a sentence.

What a text prompt can carry over is the kind of record: genre, tempo feel, key and mode, the chord loop, the instruments and how they are played, the kind of voice, the form and the phrasing. It does not carry the tune, the instrumental hook or the singer. A render is a new song of the same kind, never a copy of the recording.

## Delivery cues

Every section tag in the lyrics carries a short cue after a colon, such as `[Verse 1: hushed, close, low register]` or `[Instrumental Break: lone guitar, long reverb]`: at most eight plain words on how that part is sung and what plays, taken from the forensic read of the original. The Style of Music paragraph describes the whole record. The cues say how each part differs, so the verses, the choruses and the breaks move the way the original moves.

A cue holds no names, numbers or gear, and the app cuts those out before a song is saved. Cues are not sung words: the syllable counts, the match figures and the guide track ignore them. A song built before version 7.5 gets its cues with one tap under Lyrics or Checks, which changes no sung word. Under Options on the render card the cues can be left out of a render.

## Guide track

Optional, on the render card. The app makes a backing sketch on the device from numbers only: tempo, time signature, home key and mode, the chord loop by function, and the length of every part as measured from the line timings. Drums, bass and chords are synthesised. The sketch holds no sound of the original recording and no note of its melody, its riffs or its bass line.

The sketch is uploaded to the file store of your Suno API account, where files are kept for three days, and the song is rendered with Suno's cover function on top of it. Tempo, key, chords and form then follow the original, and the tune is new. You can listen to the sketch first, correct tempo, key and chords, and set how closely Suno follows it.

## What a song costs with your own key

A build makes two calls, a forensic read and the writer, and a third for the editor pass. Claude's current models think before they write, and that thinking is billed as output. The app leaves room for it, keeps it in proportion with the effort setting, and shows on each song what the build cost at Anthropic's list prices. The lighter engines cost a fraction of the strongest one.

## Keys and data

There is no server. Your Suno API key and your Anthropic API key are typed on your own device, stay in that browser, and are sent only to api.sunoapi.org and api.anthropic.com. The lookups send the title and artist you typed to musicbrainz.org, itunes.apple.com, acousticbrainz.org, wikipedia.org and lrclib.net, and nothing else. The lyric of the original goes to the writing engine once, for the forensic read. Songs, playlists and your profile are saved on the device. Use Backup under You to move them.

This page is one self-contained `index.html` plus the web app manifest, a service worker and icons.
