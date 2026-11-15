# Universal Media Player integration

[Home](Home) · [Examples](Examples)

Universal Media Player can optionally select a UPnP media file and return
its URL for playback here. This app is the Homey-speaker destination, not
the media-server browser.

## Set up and test

1. Add a [UPnP Player](https://github.com/Qluster-IT/nl.qluster-it.UniversalMediaPlayer/wiki/Getting-Started)
   with one short known-good audio file.
2. Follow [its Homey-speaker example](https://github.com/Qluster-IT/nl.qluster-it.UniversalMediaPlayer/wiki/Examples#play-on-homeys-own-speaker).
3. Use **Play a UPnP file** with **Finish** off, then connect its direct **Url**
   output to **Play URL**.
4. Check that Homey can fetch and play that response.

The direct-output route avoids the source app's current URL-trigger filter
limitation. Check [formats and limits](Formats-and-Limits), and do not equate
either action's completion with the end of an entire split MP3 track.
