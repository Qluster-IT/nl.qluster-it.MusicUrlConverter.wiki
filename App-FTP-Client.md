# FTP Client integration

[Home](Home) · [Examples](Examples)

FTP Client can optionally supply a file address to Music Url Converter.
The converter downloads and plays the audio; it does not browse an FTP
folder or accept an FTP login directly.

## Set up and test

1. Configure [FTP Client](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Getting-Started)
   and upload a short supported audio file.
2. Follow [Play a file from FTP Client](Examples#play-a-file-from-ftp-client).
3. After **Get file URL** succeeds, connect **URL** or **Cloud URL** to
   **Play URL**'s URL field.
4. Run the Flow and listen on a Homey with the speaker feature.

Choose the address Homey can reach and check [formats and limits](Formats-and-Limits).
Generate temporary URLs just before playback. The file extension alone does
not establish its response type or compatibility.
