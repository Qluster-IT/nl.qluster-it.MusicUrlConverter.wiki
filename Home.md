# Music Url Converter

Have a sound file you want Homey to play? Music Url Converter lets a Flow
play an MP3 or WAV file from a web address on Homey's built-in speaker.
Larger MP3 files are played in smaller parts.

| I want to... | Start here |
| --- | --- |
| Check whether my Homey can use the app | [Getting started](Getting-Started#before-you-start) |
| Play my first sound | [First playback test](Getting-Started#play-your-first-sound) |
| Find the Flow card | [Flows](Flows) |
| Use a file link from another app | [Examples](Examples) |
| Check file types and size limits | [Formats and limits](Formats-and-Limits) |
| Fix a sound that will not play | [Troubleshooting](Troubleshooting) |

## Before you start

You'll need a local Homey with the **speaker** feature supported by this app.
Having an external speaker on your network is not enough: this card uses
Homey's own audio service.

You also need a direct link to an MP3 or WAV file that Homey can open.
A **URL** is a web address. A direct audio URL returns the sound file itself,
not a web page with a player or a playlist.

Start with a short, small file and check that it plays before trying a
larger track or an automatic schedule.

## How it works

Add **Play URL** to your Flow and enter the sound's address. Homey downloads
the file and plays it through its own speaker. The app can split larger
MP3 files into timed parts; WAV files must stay within the smaller limit.

You don't need programming knowledge for the first test. The
[advanced format notes](Formats-and-Limits) explain server headers, file
sizes, and timing when you need more detail.

## Help and installation

- [Install Music Url Converter](https://homey.app/a/nl.qluster-it.MusicUrlConverter/).
- Read the [community topic](https://community.homey.app/t/43546) for discussions.
- [Report a reproducible problem](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/issues).