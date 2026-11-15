# Getting started

[Home](Home) / Getting started

Let's play one short sound first. Once that works, you can use another
Flow's trigger or an audio link from another app.

## Before you start

- A local Homey with the speaker feature required by the app.
- [Music Url Converter](https://homey.app/a/nl.qluster-it.MusicUrlConverter/)
  installed and running.
- A direct MP3 or WAV file URL reachable from Homey. Start with a file
  smaller than 900,000 bytes and a few seconds long.

If the App Store reports that your Homey is incompatible, check its speaker
support. This app plays through Homey's audio service, not directly on an
external speaker.

Your file server must return a supported audio type. For an MP3, use
`audio/mpeg` or `audio/mp3`. See [formats and limits](Formats-and-Limits)
if a link opens on your computer but the Flow does not play it.

## Play your first sound

1. Obtain a direct link to a short audio file you own or have permission to use.
2. Create a Flow you can run manually.
3. In its actions, choose **Music Url Converter** and **Play URL**.
4. Paste the direct audio address into the URL field.
5. Run the Flow and listen to Homey's speaker.

**Expected result:** you hear that sound from Homey. Check the Flow for an
error if nothing plays, then follow [troubleshooting](Troubleshooting).

For a file on your own server, an address might look like this:

```text
http://192.0.2.10/audio/doorbell.mp3
```

This is an example, not a working download. Replace the address and file path
with your own. `192.0.2.10` is reserved for documentation.

> [!TIP]
> A URL that works on your phone is not necessarily reachable from Homey.
> Use a server address that Homey can access without an interactive sign-in.

## Next steps

- Open the [Play URL reference](Flow-Actions-Play-URL) for timing and input details.
- Try an [audio link from FTP Client](Examples#play-a-file-from-ftp-client).
- Read [formats and limits](Formats-and-Limits) before playing large MP3 files.
