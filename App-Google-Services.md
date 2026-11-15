# Google Services integration

[Home](Home) · [Examples](Examples)

Google Services can optionally generate a speech URL for Music Url Converter.
It produces the speech; this app supplies playback on a supported Homey
speaker.

## Set up and test

1. Make [Google's announcement example](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-an-announcement)
   and [this app's first sound](Getting-Started#play-your-first-sound) work.
2. Follow [Google's Homey-speaker route](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-on-a-supported-homey-speaker).
3. Connect the speech trigger's **Url** token to **Play URL**'s URL field.
4. Test a short sentence and listen for one playback.

Use a supported audio response and reachable URL; see [formats and limits](Formats-and-Limits).
Do not enable both a trigger route and a direct route to the same player.
An action completing is not proof that a listener heard the whole sentence.
