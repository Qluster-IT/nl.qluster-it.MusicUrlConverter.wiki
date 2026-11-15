# Formats and limits

[Home](Home) / Formats and limits

Start with a short MP3 or WAV. These advanced notes explain why a longer
file or a server link may behave differently.

**On this page**

- [Supported server types](#supported-server-types)
- [File sizes](#file-sizes)
- [Playback timing](#playback-timing)
- [Choosing a source](#choosing-a-source)

## Supported server types

An HTTP server sends a **Content-Type** header describing the file it returns.
The app checks that header against these exact values:

| Format | Accepted Content-Type |
| --- | --- |
| MP3 | `audio/mpeg`, `audio/mp3` |
| WAV | `audio/wave`, `audio/wav`, `audio/x-wav`, `audio/x-wave` |

The app compares the complete header value. An extra parameter such as
`audio/mpeg; charset=utf-8` is not one of the accepted values.
Changing `.wav` to `.mp3` in a filename does not convert the sound.

A page returning `text/html`, a generic download returning
`application/octet-stream`, or an `.m3u` playlist is not supported.
Use the direct audio file with the correct server type.

## File sizes

- **WAV:** the app accepts at most **900,000 bytes**. It checks both the
  server's reported size and the downloaded buffer. It does not split WAV files.
- **MP3:** files at or below **900,000 bytes** use a single playback call.
  Larger files are prepared as timed parts.
- The MP3 download check accepts a server-reported **Content-Length** up to
  **15,000,000 bytes**. This is a check of the reported length, not a separate
  hard limit on the downloaded bytes. A missing or inaccurate header can
  behave differently; do not rely on it to make an oversized file safe.

**Content-Length** is the file size reported by the server. The app loads
the audio into Homey's memory, and preparing larger MP3 files needs additional
memory. The original forum post estimated 50 MB of free memory for a 15 MB MP3;
that historical estimate is not a guaranteed current memory requirement.

Use short files first and increase size gradually. Several heavy apps or
frequent large recordings can leave less memory available.

## Playback timing

Larger MP3 files are divided using their duration, with the following parts
started by timers. The app prepares roughly 750,000-byte-sized portions
through chapter boundaries; this is not a guarantee of perfectly equal
part sizes or gap-free playback.

The Flow action can finish while later parts are still scheduled.
Starting a new URL cancels the earlier queue. Stopping the app also clears
queued parts and timers; it does not provide an "entire track finished" token.

## Choosing a source

- Use a direct HTTP or HTTPS file address Homey can open.
- A server on your home network needs to be reachable from Homey itself.
- A link requiring a browser login or custom authentication headers will not
  work simply because it opens in your signed-in browser.
- Use a finite audio file, not a continuous radio stream.
- Keep private access tokens out of URLs because the requested address is logged.

The format behavior is checked against the current app implementation.
See the [community discussion](https://community.homey.app/t/43546) for
the original MP3/WAV examples and size explanation.
